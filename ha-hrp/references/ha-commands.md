# USG 双机热备 HA/HRP 命令完整速查

适用 USG6000E V600R007C20+

## 一 VRRP 备份组

| 命令 | 视图 | 说明 |
|---|---|---|
| vrrp vrid <id> virtual-ip <ip> [<mask>] { active \| standby } | interface | 创建 VRRP 备份组并指定本机角色 |
| vrrp vrid <id> priority <num> | interface | 优先级 1-254 默认 100 越大越优 |
| vrrp vrid <id> preempt-mode timer delay <s> | interface | 抢占延时 默认 0 |
| vrrp vrid <id> authentication-mode { simple \| md5 } <key> | interface | 备份组认证 |
| vrrp vrid <id> timer advertise <ms> | interface | hello 发送间隔 默认 1000ms |
| vrrp vrid <id> track interface <if> reduced <num> | interface | 跟踪接口 失效则降优先级 |

## 二 HRP 与 VGMP

| 命令 | 视图 | 说明 |
|---|---|---|
| hrp enable | system | 启用 HRP 双机功能 |
| hrp interface <if> [ remote <peer-ip> ] | system | 指定心跳接口与对端心跳 IP |
| hrp standby-device | system | 强制本机为备 维护用 |
| hrp preempt [ delay <s> ] | system | 抢占模式与延时 |
| hrp auto-sync config enable | system | 配置自动同步（默认开） |
| hrp auto-sync connection-status enable | system | 会话自动同步（默认开） |
| hrp mirror session enable | system | 镜像会话备份 双活/异步路由场景必开 |
| hrp track interface <if> | system | 监控接口 异常时整机切换 |
| hrp track vlan <vid> | system | 监控 VLAN |
| hrp adjust ospf-cost enable | system | 备机自动加 OSPF cost 主推流量 |
| hrp adjust ospfv3-cost enable | system | 同上 OSPFv3 |
| hrp adjust bgp-cost enable | system | 同上 BGP |
| hrp loadbalance-device | system | 配置为负载分担 双主模式 |
| hrp ip route-static synchronize enable | system | 同步静态路由（默认开） |
| hrp nat resource enable | system | 同步 NAT 资源池（双活需开） |

## 三 查看与诊断

| 命令 | 说明 |
|---|---|
| display vrrp [ interface <if> \| brief ] | 看 VRRP 状态 |
| display hrp state [ verbose ] | 看整机 VGMP 角色 |
| display hrp interface | 心跳通道状态 |
| display hrp configuration | 配置同步统计 |
| display hrp track | 监控接口列表 |
| display firewall session table | 看 Remote 标记 表示会话已备份 |
| display hrp statistics packet | 心跳报文统计 |

## 四 命令行提示符

启用 HRP 后命令行出现状态前缀
- `HRP_M[FW_A]`  主机 master
- `HRP_S[FW_B]`  备机 standby
- `HRP_A[FW_A]`  负载分担时双方都可能为 A active

只在 HRP_M 提示符下配置 改备机会触发配置冲突告警

## 五 推荐基线参数

| 项 | 推荐值 | 说明 |
|---|---|---|
| 心跳间隔 hello | 1000ms | 默认 不调 |
| 抢占延时 preempt | 60s | 给配置同步留时间 |
| 心跳口 | 独立物理口 千兆以上 | 不混用业务口 |
| 心跳口 zone | 不加入任何区域 | 避免策略拦截 |
| mirror session | 双活开 主备关 | 减心跳压力 |
