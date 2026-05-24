# USG 双机热备 故障排查指南

适用 USG6000E V600R007C20+

## 一 排错总流程

```
双机异常
  |
  v
[1] 看 VGMP 角色 → display hrp state verbose
  |
  ├─ 双主 (both active)  → 心跳通道异常 → 走分支 A
  ├─ 双备 (both standby) → 仲裁失败 → 走分支 B
  ├─ 主备正常但业务不通 → 走分支 C
  └─ 切换后丢包多 → 走分支 D
```

## 二 分支 A 双主 脑裂

### 症状
两侧都显示 Role: active 业务双向都通 但会话不同步 切换异常

### 定位
1. `display hrp interface` 看心跳口 state 是否 UP
2. `display hrp statistics packet` 看 Recv/Send 是否对称增长
3. 进心跳口 `display interface <if>` 看物理状态 错包

### 常见根因
- 心跳线没插好 / 中间过了交换机但 VLAN 隔离
- 心跳口 IP 不在同网段
- 心跳口被加入安全区域 被策略丢包
- 双侧 `hrp interface ... remote <ip>` 配错对端 IP
- MTU 不匹配 心跳大报文被丢

### 处理
- 心跳口必须直连或同一个 VLAN
- 心跳口不加入任何区域 不下任何策略
- 两侧 remote IP 互指 IP 段一致

## 三 分支 B 双备

### 症状
两侧都 Role: standby 业务全断

### 常见根因
- VGMP 优先级被外部 track 拉到 0
- 接口被 hrp track 监控但都 down
- 配置冲突触发 VGMP 自降

### 处理
1. `display hrp track` 看监控接口 排除全 down
2. `display hrp configuration` 看配置同步状态 必要时 `hrp auto-sync config enable`
3. 手工指定主：在期望主侧 `undo hrp standby-device`

## 四 分支 C 主备角色正常但业务不通

### 症状
`display hrp state verbose` 正常 一侧 active 一侧 standby 但流量不过

### 排查清单
1. **会话表** `display firewall session table` 看有无新建
2. **安全策略** 主侧 `display security-policy rule all` 是否放通
3. **VRRP 虚 IP** 终端网关是否指向 VRRP 虚 IP 而不是物理 IP
4. **NAT** 双活场景下 NAT 资源池要 `hrp nat resource enable`
5. **路由** 上下游设备路由是否指向 VRRP 虚 IP

## 五 分支 D 切换丢包多

### 症状
拔主侧业务口 ping 丢包超过 5 秒或大量丢包

### 调优点
- `hrp mirror session enable` 必开 否则备侧没会话需重建
- `hrp auto-sync connection-status enable` 默认开 检查别被关
- 上游路由器 ARP 老化时间调短 或开 gratuitous ARP
- VRRP `preempt-mode timer delay` 给配置同步留 30-60s
- 心跳口带宽 ≥ 业务口 10% 避免备份拥塞

## 六 一键收集排障信息

```
display hrp state verbose
display hrp interface
display hrp configuration
display hrp track
display hrp statistics packet
display vrrp
display firewall session table verbose
display interface <heartbeat-if>
display logbuffer | include HRP
display logbuffer | include VRRP
```

## 七 典型告警与含义

| 日志关键字 | 含义 | 处置 |
|---|---|---|
| HRP_HEARTBEAT_TIMEOUT | 心跳超时 | 检查心跳链路 |
| HRP_STATE_CHANGE | 角色切换 | 看是否预期 |
| HRP_CONFIG_INCONSISTENT | 主备配置不一致 | 在备执行 `hrp auto-sync config enable` 或主侧 reapply |
| VRRP_STATE_TRANSITION | VRRP 切换 | 一般跟随 VGMP 触发 单独切换说明 track 异常 |
| HRP_INTERFACE_FAULT | 心跳口故障 | 物理层排查 |

## 八 维护操作 SOP

### 计划性切换 主侧 升级补丁
1. 主侧：`hrp standby-device` 主动降备
2. 等业务平稳 `display hrp state` 确认切换完成
3. 升级 / 重启
4. 服务恢复后 `undo hrp standby-device` 抢占回主（如开启 preempt）

### 拆双机
1. 业务低峰窗口
2. 备侧先：`undo hrp enable`
3. 主侧：`undo hrp enable`
4. 清 VRRP：`undo vrrp vrid <id>`
5. 检查路由 安全策略 NAT 是否对单机仍可用
