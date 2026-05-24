# BGP 命令速查表（华为 CE / USG）

## 一、BGP 进程管理

| 命令 | 视图 | 说明 |
| :--- | :--- | :--- |
| `bgp <as-number>` | system | 启动 BGP 进程，进入 BGP 视图 |
| `undo bgp <as-number>` | system | 停止 BGP 进程 |
| `router-id <ip>` | bgp | 设置 router-id（必配，建议用 Loopback IP） |
| `confederation id <as>` | bgp | 配置 BGP 联盟 ID |
| `confederation peer-as <as-list>` | bgp | 指定联盟内子 AS |

## 二、邻居（Peer）配置

| 命令 | 视图 | 说明 |
| :--- | :--- | :--- |
| `peer <ip> as-number <as>` | bgp | 创建邻居并指定对端 AS |
| `peer <ip> connect-interface <iface>` | bgp | 指定建立邻居用的源接口 |
| `peer <ip> ebgp-max-hop <hop>` | bgp | EBGP 多跳（用 Loopback 建邻居时必配） |
| `peer <ip> description <text>` | bgp | 邻居描述 |
| `peer <ip> password cipher <pwd>` | bgp | MD5 认证 |
| `peer <ip> keep-alive 30 hold 90` | bgp | 调整保活/老化时间 |
| `peer <ip> bfd enable` | bgp | 启用 BFD 联动 |
| `peer <ip> group <group-name>` | bgp | 加入对等体组 |

## 三、地址族（Address-Family）

| 命令 | 视图 | 说明 |
| :--- | :--- | :--- |
| `ipv4-family unicast` | bgp | 进入 IPv4 单播地址族 |
| `ipv6-family unicast` | bgp | 进入 IPv6 单播地址族 |
| `l2vpn-family evpn` | bgp | 进入 EVPN 地址族（VXLAN 场景） |
| `ipv4-family vpnv4` | bgp | 进入 MPLS L3VPN 地址族 |
| `ipv4-family vpn-instance <name>` | bgp | 进入 VPN 实例地址族 |
| `peer <ip> enable` | bgp-af | 在地址族内激活邻居 |

## 四、路由通告

| 命令 | 视图 | 说明 |
| :--- | :--- | :--- |
| `network <ip> <mask-len>` | bgp-af | 精确通告本地路由 |
| `network <ip> <mask-len> route-policy <name>` | bgp-af | 通告时应用路由策略 |
| `import-route direct` | bgp-af | 引入直连路由 |
| `import-route static` | bgp-af | 引入静态路由 |
| `import-route ospf <process-id>` | bgp-af | 引入 OSPF 路由 |
| `default-route-advertise` | bgp-af | 向所有邻居通告默认路由 |
| `peer <ip> default-route-advertise` | bgp-af | 向指定邻居通告默认路由 |

## 五、路由控制

| 命令 | 视图 | 说明 |
| :--- | :--- | :--- |
| `peer <ip> route-policy <name> import` | bgp-af | 入方向应用路由策略 |
| `peer <ip> route-policy <name> export` | bgp-af | 出方向应用路由策略 |
| `peer <ip> filter-policy <acl> import` | bgp-af | 入方向 ACL 过滤 |
| `peer <ip> as-path-filter <name> export` | bgp-af | AS-Path 过滤 |
| `peer <ip> ip-prefix <name> import` | bgp-af | 前缀列表过滤 |
| `peer <ip> next-hop-local` | bgp-af | IBGP 强制改下一跳为本地 |
| `peer <ip> allow-as-loop <num>` | bgp-af | 允许 AS 环路（默认禁止） |

## 六、路由反射器（RR）

| 命令 | 视图 | 说明 |
| :--- | :--- | :--- |
| `peer <ip> reflect-client` | bgp-af | 配置为反射器客户端 |
| `reflector cluster-id <id>` | bgp-af | 设置反射器集群 ID |
| `undo reflect between-clients` | bgp-af | 禁止客户端之间反射（客户端已全互联时） |

## 七、团体属性（Community）

| 命令 | 视图 | 说明 |
| :--- | :--- | :--- |
| `peer <ip> advertise-community` | bgp-af | 向邻居通告团体属性 |
| `peer <ip> advertise-ext-community` | bgp-af | 通告扩展团体属性 |
| `community-filter <num> permit <community>` | system | 定义团体过滤器 |

## 八、路由聚合与衰减

| 命令 | 视图 | 说明 |
| :--- | :--- | :--- |
| `aggregate <ip> <mask> [ detail-suppressed ]` | bgp-af | 路由聚合，抑制明细 |
| `dampening` | bgp-af | 启用路由衰减（默认参数） |
| `dampening <half-life> <reuse> <suppress> <ceiling>` | bgp-af | 自定义衰减参数 |
| `nexthop recursive-lookup restrain` | bgp | 下一跳迭代震荡抑制 |

## 九、查看与诊断

| 命令 | 说明 |
| :--- | :--- |
| `display bgp peer` | 查看所有邻居状态摘要 |
| `display bgp peer <ip> verbose` | 查看指定邻居详情 |
| `display bgp routing-table` | 查看 BGP 路由表 |
| `display bgp routing-table <ip>` | 查看指定路由详情 |
| `display bgp routing-table peer <ip> received-routes` | 查看从邻居收到的路由 |
| `display bgp routing-table peer <ip> advertised-routes` | 查看向邻居通告的路由 |
| `display bgp group` | 查看对等体组 |
| `display bgp statistics` | BGP 统计信息 |
| `reset bgp <as> \| <ip> \| all` | 重置 BGP 会话 |
| `reset bgp <ip> [ ipv4-unicast ] [ in \| out ]` | 软复位（推荐，不断邻居） |

## 十、邻居状态详解

| 状态 | 含义 | 排查方向 |
| :--- | :--- | :--- |
| `Idle` | 初始状态 | 检查配置、对端是否启动 |
| `Connect` | 正在建立 TCP 连接 | 检查 IP 互通、TCP 179 |
| `Active` | TCP 建立失败重试中 | 检查路由、ACL、防火墙策略 |
| `OpenSent` | 已发送 Open 报文 | 检查 AS 号、router-id 冲突 |
| `OpenConfirm` | 等待 Keepalive | 检查认证密码 |
| `Established` | 邻居正常 ✅ | — |

## 十一、平台差异

| 操作 | CE 数据中心 | USG 防火墙 | S 系列 |
| :--- | :--- | :--- | :--- |
| 配置提交 | `commit`（必须） | 直接生效 | 直接生效 |
| EVPN 地址族 | ✅ `l2vpn-family evpn` | ❌ | ❌ |
| 典型 AS 规划 | 64512-65535 私有 AS | 公网 AS 或私有 | 一般不跑 |
