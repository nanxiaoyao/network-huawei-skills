# USG 攻击防范命令完整速查

适用 USG6000E V600R007C20+

## 一 Anti-DDoS 防 DDoS 总开关

| 命令 | 视图 | 说明 |
|---|---|---|
| anti-ddos flow-statistic enable | interface | 接口启用流量统计（前置） |
| ddos-mode { detect-clean \| detect-only } | system | 运行模式 V500 需明确设置，V600 默认 detect-clean |
| anti-ddos baseline-learn start | system | 启动基线学习 |
| anti-ddos baseline-learn stop | system | 停止学习 |
| anti-ddos baseline-learn tolerance-value <num> | system | 容忍度 0-200 默认 50 |
| display anti-ddos baseline-learn information | - | 学习进度 |
| display anti-ddos baseline-learn result | - | 学习结果（阈值参考） |

## 二 SYN-Flood

| 命令 | 说明 |
|---|---|
| anti-ddos syn-flood defend alert-rate <pps> | 启用 SYN-flood 防御与告警阈值 |
| anti-ddos syn-flood source-detect | 源认证 主要 |
| anti-ddos syn-flood source-detect mode { basic \| advanced } | basic 反向探测 advanced 重定向 |
| anti-ddos syn-flood tcp-proxy enable | TCP 代理 强保护 |

## 三 UDP-Flood

| 命令 | 说明 |
|---|---|
| anti-ddos udp-flood defend alert-speed <kbps> | UDP flood 阈值 |
| anti-ddos udp-flood dynamic-fingerprint-learn alert-speed <kbps> | 动态指纹 自适应 |
| anti-ddos udp-frag-flood dynamic-fingerprint-learn alert-speed <kbps> | UDP 分片 flood |

## 四 HTTP-Flood / DNS-Flood

| 命令 | 说明 |
|---|---|
| anti-ddos http-flood defend alert-rate <pps> | HTTP flood 阈值 |
| anti-ddos http-flood source-detect mode { basic \| advanced \| extreme } | 源认证模式 |
| anti-ddos dns-request-flood defend alert-rate <pps> | DNS 请求 flood |
| anti-ddos dns-reply-flood defend alert-rate <pps> | DNS 响应 flood |
| anti-ddos sip-flood defend alert-rate <pps> | SIP flood |

## 五 ICMP / Other

| anti-ddos icmp-flood defend alert-rate <pps> | ICMP flood |
| anti-ddos icmpv6-flood defend alert-rate <pps> | ICMPv6 flood |
| anti-ddos ack-flood defend alert-rate <pps> | TCP ACK flood |
| anti-ddos fin-flood defend alert-rate <pps> | FIN flood |
| anti-ddos rst-flood defend alert-rate <pps> | RST flood |

## 六 自动防御 auto-defend

| 命令 | 说明 |
|---|---|
| anti-ddos auto-defend traffic-policy enable | 启用流量策略型自动防御 |
| anti-ddos auto-defend car <bps> | 异常源限速值 |
| anti-ddos auto-defend base-session enable | 基线会话 |
| anti-ddos auto-defend base-session alert-rate <num> max-rate <num> | 告警与最大限值 |

## 七 单包攻击防范

| 命令 | 说明 |
|---|---|
| firewall defend land enable | LAND 攻击 |
| firewall defend smurf enable | SMURF 反射 |
| firewall defend fraggle enable | UDP 反射 |
| firewall defend tcp-flag enable | TCP 标志位异常 |
| firewall defend winnuke enable | WinNuke |
| firewall defend ip-fragment enable | 分片攻击 |
| firewall defend ip-spoofing enable | 源 IP 欺骗 |
| firewall defend route-record enable | IP 记录路由选项 |
| firewall defend source-route enable | IP 源路由选项 |
| firewall defend time-stamp enable | IP 时间戳选项 |
| firewall defend tracert enable | Tracert 探测 |
| firewall defend large-icmp enable | 超大 ICMP |
| firewall defend ip-sweep enable [ max-rate <pps> blacklist-timeout <s> ] | IP 扫描 |
| firewall defend port-scan enable [ max-rate <pps> blacklist-timeout <s> ] | 端口扫描 |
| firewall defend teardrop enable | Teardrop |
| firewall defend ping-of-death enable | Ping-of-Death |

## 八 URPF

| 命令 | 视图 | 说明 |
|---|---|---|
| ip urpf { strict \| loose } [ allow-default-route ] [ acl <num> ] | interface | IPv4 URPF |
| ipv6 urpf { strict \| loose } [ allow-default-route ] [ acl6 <num> ] | interface | IPv6 URPF |
| display ip urpf [ interface <if> ] | - | 查看 URPF 状态 |

## 九 IP-CAR 限速

| 命令 | 说明 |
|---|---|
| firewall defend ipcar enable | 启用 IP CAR |
| firewall defend ipcar rate <bps> | 默认限速 |
| firewall defend ipcar table aging-time <s> | 表项老化 |
| firewall defend ipcar log enable | 日志 |
| display ipcar table | 查看限速表 |

## 十 连接数限制

| 命令 | 说明 |
|---|---|
| firewall defend connection-limit enable | 启用连接限制 |
| firewall defend connection-limit max-num <num> | 最大连接数 |
| firewall session-rate-limit ip <ip> <pps> | 单 IP 会话新建限速 |

## 十一 黑名单

| 命令 | 说明 |
|---|---|
| firewall blacklist enable | 启用黑名单 |
| firewall blacklist item source-ip <ip> [ timeout <min> ] | 手工拉黑 |
| display firewall blacklist item | 查看黑名单 |

## 十二 SACG 终端准入

| 命令 | 说明 |
|---|---|
| right-manager server-group | 进入 SACG 服务器组 |
| server authentication <ip> <port> shared-key cipher <key> | 配置认证服务器 |
| server authentication source ip <local-ip> | 源地址 |
| default authentication policy { permit \| deny } | 默认动作 |
| right-manager | 全局 SACG 配置 |
| firewall id <id> | FW 标识 |

## 十三 查看 总览

| 命令 | 说明 |
|---|---|
| display anti-ddos statistics | 全局 DDoS 统计 |
| display anti-ddos abnormal source-ip | 异常源 |
| display anti-ddos syn-flood defend | SYN flood 状态 |
| display anti-ddos http-flood defend | HTTP flood 状态 |
| display anti-ddos baseline information | 基线值 |
| display firewall defend flag | 已开启的单包防御 |
| display firewall blacklist item | 黑名单 |
| display firewall statistic system | 全局统计 |
| display zone statistics | 区域级统计 |
