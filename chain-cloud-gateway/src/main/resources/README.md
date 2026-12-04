# 智链云途网关

管理端、司机端、快递员端和客户端都可以通过网关访问各自的后端。网关看请求路径的第一段，决定转给谁。需要登录的接口会先检查 Token，再按该终端的规则判断用户能否访问。

## 一条请求怎么走

管理端读取菜单时，前端发出 `GET /manager/menus`。

1. 网关用 `/manager/**` 匹配到管理端路由。
2. `ManagerToken` 检查 `Authorization` 请求头中的 Token，并向权限系统查询用户角色。用户需要拥有至少一个配置在 `role.manager` 中的角色。
3. `StripPrefix=1` 去掉第一段 `/manager`，管理端后端实际收到的是 `GET /menus`。
4. 网关通过 Nacos 查找 `chain-cloud-ms-web-manager` 的可用实例，将请求转给它。管理端的 `AuthController.myMenus()` 负责查询菜单并返回结果。[菜单接口](../../../../chain-cloud-ms-web-manager/src/main/java/com/itheima/ms/web/manager/controller/auth/AuthController.java#L60)

登录走同一条路由。`POST /manager/login` 在网关白名单中，所以无需先带 Token。管理端后端收到 `POST /login` 后，先调用 AIGC 做风控，再按登录流程调用认证服务。页面能打开、网关也能转发时，登录仍可能卡在这些后端依赖上。

## 现有入口

| 请求前缀 | Nacos 服务名 | 本地后端端口 | 终端鉴权 |
| --- | --- | --- | --- |
| `/courier/**` | `chain-cloud-ms-web-courier` | `18090` | `CourierToken` 读取 `Authorization`，检查快递员角色 |
| `/customer/**` | `chain-cloud-ms-web-customer` | `18091` | `CustomerToken` 读取 `access_token`，用公钥校验 JWT |
| `/driver/**` | `chain-cloud-ms-web-driver` | `18092` | `DriverToken` 读取 `Authorization`，检查司机角色 |
| `/manager/**` | `chain-cloud-ms-web-manager` | `18093` | `ManagerToken` 读取 `Authorization`，检查管理员角色 |

支付通知 `/trade/notify/**` 另走交易服务路由，由交易服务处理回调。接入需要登录的终端时，参考表里的终端路由。

- [bootstrap.yml](bootstrap.yml) 指定应用名、默认 `local` 环境和 WebFlux 模式。
- [bootstrap-local.yml](bootstrap-local.yml) 配置本地网关端口 `9527`、Nacos、路由和免登录路径。`lb://服务名` 表示通过服务名选实例，表中的后端端口主要用于本地联调。

配置里的 `server-addr` 是 Nacos 地址，`discovery.ip` 是服务注册给 Nacos 的地址。换开发机器时，要确认其他服务能访问注册的地址。

## 接入一个新终端

下面以新增**仓库端**为例。假设对外前缀为 `/warehouse`，后端注册名为 `chain-cloud-ms-web-warehouse`，仓库员工使用权限系统签发的 Token。

### 1. 先让后端注册到 Nacos

新建后端模块时，把模块加入父工程 `pom.xml`。给后端设置独立端口，使用与网关一致的 Nacos 服务发现命名空间和分组，并在 `bootstrap.yml` 中设置 `spring.application.name: chain-cloud-ms-web-warehouse`。启动后在 Nacos 确认实例健康、注册的 IP 和端口可达。

前端调用 `/warehouse/login` 时，后端 Controller 提供 `/login` 即可。其他接口也一样，例如 `/warehouse/tasks` 对应后端 `/tasks`。

### 2. 接入终端鉴权

仓库端用同一套权限系统时，可以参考 [CourierTokenGatewayFilterFactory.java](../java/com/itheima/gateway/filter/CourierTokenGatewayFilterFactory.java) 新建 `WarehouseTokenGatewayFilterFactory`。

- 用 `@Component` 注册工厂，实现 `AuthFilter`，在 `apply` 中返回 `new TokenGatewayFilter(myConfig, this)`。公共流程由 `TokenGatewayFilter` 处理。
- 在 `check` 中校验 Token 并读出用户身份。在 `auth` 中查询用户角色，并与仓库端允许的角色比较。给网关所在环境配置实际的角色 ID，例如通过 `role.warehouse` 读取，和权限系统中的角色保持一致。登录返回的 Token、前端使用的请求头、网关解析方式需要对得上。比如仓库员工能否修改某张任务单，仍由仓库端后端判断。
- 后端若复用 `UserInterceptor` 和 `TokenInterceptor`，联调时确认受保护请求下游能收到 `X-Request-From`、`userInfo` 和 `token`。这三个头用于服务间传递来源和身份，前端只提交约定的登录 Token。

如果新终端使用自己签发的 JWT，可以参考 `CustomerTokenGatewayFilterFactory` 对接对应的验签公钥和请求头，再按终端需求实现权限检查。

### 3. 配路由和登录白名单

把下面这一项加入 [bootstrap-local.yml](bootstrap-local.yml) 现有的 `spring.cloud.gateway.routes` 列表。`WarehouseToken` 对应上一步的 `WarehouseTokenGatewayFilterFactory`。

```yaml
- id: chain-cloud-ms-web-warehouse
  uri: lb://chain-cloud-ms-web-warehouse
  predicates:
    - Path=/warehouse/**
  filters:
    - StripPrefix=1
    - WarehouseToken
    - AddRequestHeader=X-Request-From, chain-cloud-gateway
```

在同一文件的 `cc.noAuthPaths` 列表中加入 `/warehouse/login`。`TokenGatewayFilter` 在代码里设了更高的执行优先级，所以白名单检查先于 `StripPrefix`。白名单按路径开头匹配，条目应尽量具体。如果后端也启用了拦截器，要同步放行它实际收到的 `/login`。前端的 API 基地址则指向网关，例如本地的 `http://localhost:9527/warehouse`。

当前配置还启用了 Nacos 服务发现生成的默认路由。接入时检查对外可访问的入口，确保受保护接口走配置了终端鉴权的显式路由。

## 联调时怎么定位

改完配置后重启网关和新终端后端，从网关地址按顺序验证以下请求。

| 验证 | 预期结果 |
| --- | --- |
| 不带 Token 调登录接口 | 请求进入后端登录逻辑 |
| 不带 Token 或使用失效 Token 调受保护接口 | 网关返回 `401` |
| 使用有效但没有仓库端角色的 Token 调受保护接口 | 当前网关返回 `400` |
| 使用有仓库端角色的 Token 调受保护接口 | 请求进入后端，能拿到当前用户信息 |

遇到 `404`，先对照路由前缀和后端 Controller 收到的路径。遇到 `503`，先看 `lb://` 后面的名字是否和 Nacos 一致、是否有健康实例。鉴权通过后如果后端返回 `403`，检查后端拦截器读取的来源和身份头。浏览器提示跨域错误时，检查实际请求的网关地址和 [CorsConfig.java](../java/com/itheima/gateway/config/CorsConfig.java) 中的跨域配置。

管理端登录请求已经进入后端时，先查管理端的异常日志，再确认 Nacos 中的 `chain-cloud-ms-aigc` 和 `chain-cloud-ms-auth` 是否健康。出现验证码错误时，再查 Redis 和验证码接口。[管理端登录代码](../../../../chain-cloud-ms-web-manager/src/main/java/com/itheima/ms/web/manager/service/impl/AuthServiceImpl.java#L73)
