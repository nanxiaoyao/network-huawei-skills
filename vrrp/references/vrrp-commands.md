# VRRP 命令速查

适用 S 系列 V200R011C10+ ｜ CE 系列 V200R022C00+

## 一 备份组基础

| 命令 | 视图 | 说明 |
|---|---|---|
| vrrp vrid <id> virtual-ip <ip> | interface | 创建/加入备份组 |
| vrrp vrid <id> virtual-ip <ip> <ip2> | interface | 第二个虚 IP |
| undo vrrp vrid <id> | interface | 删除 |
| vrrp vrid <id> priority <0-255> | interface | 优先级 默认 100 |
| vrrp vrid <id> preempt-mode | interface | 抢占（默认开） |
| undo vrrp vrid <id> preempt-mode | interface | 关抢占 |
| vrrp vrid <id> preempt-mode timer delay <0-3600s> | interface | 抢占延时 |
| vrrp vrid <id> timer advertise <s> | interface | 通告间隔 默认 1s |
| vrrp vrid <id> shutdown | interface | 手动让出 |

## 二 认证

| 命令 | 视图 | 说明 |
|---|---|---|
| vrrp vrid <id> authentication-mode simple <key> | interface | 明文 |
| vrrp vrid <id> authentication-mode md5 <key> | interface | MD5 |
| vrrp vrid <id> authentication-mode none | interface | 无认证 |

## 三 版本与协议

| 命令 | 视图 | 说明 |
|---|---|---|
| vrrp vrid <id> version { v2 \| v3 } | interface | 版本 默认 v2 |
| vrrp version-3 send-packet-mode { v2-only \| v3-only \| v2v3-both } | system | v3 发包模式 |
| vrrp un-check ttl | interface | 不检查 TTL |
| vrrp gratuitous-arp timer <s> | system | 免费 ARP 间隔 |

## 四 Track 联动

| 命令 | 视图 | 说明 |
|---|---|---|
| vrrp vrid <id> track interface <if> [ reduced <num> \| increased <num> ] | interface | 跟踪接口 |
| vrrp vrid <id> track interface <if> reduced <num> | interface | 接口 down 减 num |
| vrrp vrid <id> track bfd-session <session-id> reduced <num> | interface | BFD 联动 |
| vrrp vrid <id> track nqa <admin> <name> reduced <num> | interface | NQA 联动 |
| vrrp vrid <id> track ip route <ip> <mask> reduced <num> | interface | 路由可达性 |
| vrrp vrid <id> track admin-vrrp interface <if> vrid <id> | interface | 管理 VRRP |

## 五 管理 VRRP（堆叠/CSS 用）

| 命令 | 视图 | 说明 |
|---|---|---|
| admin-vrrp vrid <id> | interface | 创建管理 VRRP |
| display admin-vrrp | - | 查看 |

## 六 虚 IP Ping 与 ARP

| 命令 | 视图 | 说明 |
|---|---|---|
| vrrp virtual-ip ping enable | interface | 允许 ping 虚 IP（默认禁） |
| vrrp send-gratuitous-arp | system | 发送免费 ARP |
| vrrp gratuitous-arp timer <30-1200s> | system | 免费 ARP 周期 |

## 七 IPv6 VRRP

| 命令 | 视图 | 说明 |
|---|---|---|
| vrrp6 vrid <id> virtual-ip <ipv6> link-local | interface | IPv6 link-local 虚地址 |
| vrrp6 vrid <id> virtual-ip <ipv6> | interface | IPv6 全局虚地址 |
| vrrp6 vrid <id> priority <num> | interface | IPv6 优先级 |
| display vrrp6 | - | IPv6 VRRP |

## 八 查看与诊断

| 命令 | 说明 |
|---|---|
| display vrrp | 全部 VRRP |
| display vrrp brief | 简表 |
| display vrrp interface <if> | 接口 VRRP |
| display vrrp vrid <id> | 单组详情 |
| display vrrp statistics | 统计 |
| display vrrp statistics interface <if> | 接口统计 |
| display vrrp state-change | 状态变化历史 |
| display vrrp configuration | 配置 |
| reset vrrp statistics | 清统计 |

## 九 通告时间矩阵

| 通告间隔 | 备机心跳超时 = 3 × 间隔 + skew_time |
|---|---|
| 1s（默认） | 约 3-3.6s 检测主失效 |
| 100ms（毫秒级 部分款型） | 约 300-360ms |

毫秒级配置：
```
vrrp vrid <id> timer advertise 100        # 100ms（部分款型支持）
```

## 十 系统级

| 命令 | 视图 | 说明 |
|---|---|---|
| vrrp recover-delay <s> | system | 上电恢复延时 |
| vrrp ping-enable | system | 全局允许 ping 虚 IP |
| vrrp gratuitous-arp send disable | system | 关闭定期免费 ARP |
