# USG NAT 巡检与排错指南

适用 USG6000E V600R007C20+

## 一 巡检命令清单

### 基础巡检
| 命令 | 检查点 |
|------|--------|
| display nat-policy rule all | NAT 策略规则总数与状态 |
| display nat address-group | 所有地址池及配置 |
| display nat server | 所有 NAT Server 配置 |
| display nat statistics | NAT 转换次数 / 命中数 |
| display nat_resource_usage_address-group | 地址池端口资源使用率 |

### 详细巡检
| 命令 | 关注点 |
|------|--------|
| display nat-policy rule all verbose | 完整规则配置 |
| display server-map | 反向 server-map 表 |
| display firewall session table verbose | 包含 NAT 的会话详情 |
| display nat_nopat_statistics | No-PAT 模式统计 |
| display nat discard logging configuration | NAT 丢包日志状态 |

## 二 健康判定标准

### 地址池利用率
| 利用率 | 评级 |
|--------|------|
| <60% | 健康 |
| 60-85% | 警告 应规划扩容 |
| >85% | 异常 立即扩容 |

### 端口耗尽
display nat_resource_usage_address-group 输出中
- Port usage 持续 >80% 警告
- 出现 No port available 异常 必须扩容

### NAT 策略数量
| USG 平台 | 健康 | 警告 | 异常 |
|---------|------|------|------|
| USG6300E | <500 | 500-1500 | >1500 |
| USG6500E/6600E | <2000 | 2000-5000 | >5000 |

### NAT Server 数量
单台 USG 推荐 NAT Server 不超过设备 server-map 表规格 80%
display server-map count 查看

## 三 典型排错场景

### 场景 1 内网用户上不了网
排错步骤
1 检查 NAT 策略命中
display nat-policy rule all
找到对应规则 看 Hit count 是否增长

2 检查地址池
display nat address-group <name>
看 Section 是否配置 mode 是否正确 route enable 是否启用

3 检查路由
display ip routing-table
确认默认路由出接口正确

4 检查安全策略
display security-policy rule all
NAT 不替代安全策略 必须有对应 permit 规则

5 检查会话
display firewall session table source <ip> verbose
看 NAT 转换是否生效 转换后地址是否合理

### 场景 2 NAT Server 外网访问不通
关键点 USG 上 NAT Server 的安全策略目的地址必须是私网 IP 不是公网 IP

排错步骤
1 确认 NAT Server 存在
display nat server name <name>
display nat server global-ip <pub-ip>

2 确认服务器在线
ping <inside-ip>

3 检查安全策略 关键点
display security-policy rule destination <inside-ip>
目的地址必须是私网 IP

4 检查 server-map
display server-map
应能看到对应的正向反向映射

5 检查回程路由
服务器默认网关应指向 FW 内网接口
否则回包不会回到 FW 做反向 NAT

### 场景 3 NAT 端口耗尽
症状 部分内网用户访问异常 业务时通时不通

排错步骤
1 查看地址池利用率
display nat_resource_usage_address-group

2 查看 NAT 统计
display nat statistics

3 查看告警
display alarm active | include NAT

解决方案
- 扩大地址池 nat address-group <name> section X.X.X.X Y.Y.Y.Y
- 改用 Easy-IP + No-PAT 混合策略
- 启用端口块分配 nat port-range
- 部署多个地址池分流不同业务

### 场景 4 NAT 转换异常 IP 错乱
排错
display firewall session table verbose
看 Nat-Info 字段 转换前后地址是否符合预期

如果 NAT 后地址不是预期 检查
- 多条 NAT 策略顺序 上方规则先命中
- 地址池 mode 配置 PAT vs No-PAT
- VPN 实例隔离

### 场景 5 ALG 协议 FTP/SIP 不工作
症状 FTP 控制连接通 数据连接不通

解决
firewall interzone <zone1> <zone2>
 detect ftp
 detect sip
 detect rtsp

display firewall detect protocols
确认 ALG 已开启

## 四 优化建议

### 4.1 地址池规划
- 单个地址池规模建议 NAPT 单 IP 支持 ~60000 端口
- 1000 用户场景 至少分配 16 个公网 IP
- 关键业务用独立地址池

### 4.2 策略顺序
- 精确匹配规则放上方
- 通用 NAT 规则放下方
- 例外 no-nat 规则必须在 NAT 规则上方

### 4.3 日志启用
nat port block syslog enable
nat port block syslog host <syslog-server>
合规要求场景必须启用

### 4.4 告警阈值
nat alarm ip-pool port-number threshold 80
nat alarm ip-pool port-number threshold trap enable
端口使用率 >80% 触发 SNMP trap

## 五 巡检报告模板

```
# {{FW名称}} NAT 巡检报告
巡检时间 YYYY-MM-DD HH:MM
设备 {{hostname}} ({{model}})

## 1 NAT 策略
- 规则总数 X
- 启用规则 X / 禁用 X
- Top 10 命中规则
- 零命中规则 X 条

## 2 地址池
- 地址池数量 X
- 总公网 IP 数 X
- 平均端口利用率 X%
- 高利用率池 [列表]

## 3 NAT Server
- NAT Server 总数 X
- 重复公网 IP 列表
- 未使用的 NAT Server

## 4 会话与统计
- NAT 会话数 X
- 转换速率 X/秒

## 5 告警与建议
- [优先级] [建议项]
```

## 六 相关参考
- references/nat-commands.md 完整命令清单
- 主 SKILL.md
- 关联 security-policy 必须配合放通
