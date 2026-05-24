# USG SSL VPN 命令完整速查

适用 USG6000E V600R007C20+

## 一 虚拟网关

| 命令 | 视图 | 说明 |
|---|---|---|
| v-gateway <name> interface <if> [ private <domain> \| public ] | system | 创建虚拟网关 |
| v-gateway <name> max-user <num> | system | 最大用户数 |
| v-gateway <name> cur-max-user <num> | system | 并发在线上限 |
| v-gateway <name> | system | 进入网关视图 |
| undo v-gateway <name> | system | 删除虚拟网关 |

## 二 网关基础配置 (basic)

| 命令 | 说明 |
|---|---|
| ssl version { tls1.1 \| tls1.2 \| tls1.3 } | SSL 版本 |
| ssl ciphersuit custom <suite> | 加密套件 |
| ssl timeout <minute> | 会话超时 默认 5 分钟 |
| ssl renegotiation enable | 重协商 |
| bind acl <num> | 绑定 ACL 限制源 |
| login-verify-code enable | 登录验证码 |
| language { chinese \| english } | 登录页面语言 |

## 三 网络扩展 (service → network-extension)

| 命令 | 说明 |
|---|---|
| network-extension enable | 启用网络扩展 |
| network-extension mode { manual \| auto \| full } | 路由模式 manual 手动 / auto 自动推送 / full 全隧道 |
| network-extension netpool <id> <start> <end> <mask> | 虚拟 IP 地址池 ⚠️ V500 无 ID 直接 `netpool <start> <end> <mask>` |
| network-extension permit-route <network> <mask> | 推送路由到客户端 ⚠️ V500 用 `network-extension manual-route` |
| network-extension keep-alive enable | 保活探测 |
| network-extension keep-alive interval <s> | 保活间隔 默认 120 |
| network-extension mtu <bytes> | MTU |
| network-extension split-tunneling enable | 分离隧道 |
| network-extension dns <ip> | 推送 DNS |
| network-extension wins <ip> | 推送 WINS |
| network-extension proxy-arp enable | 代理 ARP |

## 四 Web 代理 (service → web-proxy)

| 命令 | 说明 |
|---|---|
| web-proxy enable | 启用 Web 代理 |
| web-proxy link-mode { web-link \| web-rewrite } | 模式 Web链接 / Web改写 |
| proxy resource <name> link <url> | Web 资源 |
| proxy resource <name> single-sign-on enable | SSO |
| proxy resource <name> hide-link enable | 隐藏链接 |

## 五 文件共享 (service → file-share)

| 命令 | 说明 |
|---|---|
| file-share enable | 启用文件共享 |
| share-resource <name> resource-server <ip> <share-path> | 共享资源 |
| share-resource <name> protocol { cifs \| nfs } | 协议 |

## 六 端口转发 (service → port-forwarding)

| 命令 | 说明 |
|---|---|
| port-forwarding enable | 启用端口转发 |
| port-forwarding resource <name> host <ip> port <port> [ protocol { tcp \| udp } ] | 转发资源 |
| port-forwarding local-port <port> | 本地监听端口 |

## 七 认证

### AD
| 命令 | 说明 |
|---|---|
| ad-server template <name> | 创建 AD 模板 |
| ad-server authentication <ip> <port> [ no-ssl ] | 主 AD |
| ad-server authentication <ip> <port> secondary | 备 AD |
| ad-server authentication base-dn <dn> | 搜索基准 DN |
| ad-server authentication manager <dn> <pwd> <pwd> | 管理员 |
| ad-server authentication host-name <name> | AD 主机名 |
| ad-server authentication ldap-port <port> | LDAP 端口 默认 389 |
| ad-server user-filter <attr> | 用户过滤属性 |
| ad-server group-filter <attr> | 组过滤属性 |
| test-aaa <user> <pwd> ad-template <name> | 测试认证 |

### LDAP
| 命令 | 说明 |
|---|---|
| ldap-server template <name> | 创建 LDAP 模板 |
| ldap-server authentication <ip> <port> | LDAP 服务器 |
| ldap-server authentication base-dn <dn> | 基准 DN |
| ldap-server authentication manager <dn> <pwd> | 管理员绑定 |
| ldap-server user-filter <filter> | 用户过滤 |
| test-aaa <user> <pwd> ldap-template <name> | 测试 |

### RADIUS
| 命令 | 说明 |
|---|---|
| radius-server template <name> | RADIUS 模板 |
| radius-server authentication <ip> <port> | 认证服务器 |
| radius-server accounting <ip> <port> | 计费服务器 |
| radius-server shared-key cipher <key> | 共享密钥 |

### AAA 域
| 命令 | 说明 |
|---|---|
| aaa | 进入 AAA |
| authentication-scheme <name> | 认证方案 |
| authentication-mode { ad \| ldap \| radius \| local } | 认证方式 |
| domain <name> | 域 |
| service-type ssl-vpn | 域服务类型 |
| authentication-scheme <name> | 绑定认证方案 |
| ad-server / ldap-server / radius-server <name> | 绑定认证服务器 |
| reference user current-domain | 引用当前域用户 |
| new-user add-temporary group <path> auto-import <policy> | 新用户自动导入 |

## 八 用户导入

| 命令 | 说明 |
|---|---|
| user-manage import-policy <name> from { ad \| ldap } | 导入策略 |
| server template <name> | 绑定服务器模板 |
| server basedn <dn> | 搜索基准 |
| server searchdn <dn> | 搜索路径 |
| destination-group <path> | 导入目标组 |
| import-type { all \| user \| group } | 导入类型 |
| import-override enable | 覆盖已有 |
| sync-mode incremental schedule interval <min> | 增量同步间隔 |
| sync-mode full schedule daily <hh:mm> | 全量同步时间 |
| execute user-manage import-policy <name> | 执行导入 |

## 九 角色与授权

| 命令 | 说明 |
|---|---|
| role | 进入角色视图 |
| role <name> | 创建角色 |
| user-group <path> | 绑定用户组 |
| domain-resource <type> <name> enable | 开放域资源 |
| network-resource enable | 开放网络扩展 |

## 十 查看

| 命令 | 说明 |
|---|---|
| display v-gateway | 网关列表 |
| display v-gateway <name> verbose | 详情 |
| display v-gateway <name> user | 在线用户 |
| display aaa online-user | AAA 在线 |
| display user-manage user verbose | 已导入用户 |
| display ad-server template <name> | AD 模板 |
| display ssl statistics | SSL 统计 |
