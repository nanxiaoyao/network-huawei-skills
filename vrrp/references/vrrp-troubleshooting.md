# VRRP 故障排查指南

适用 S 系列 V200R011C10+ ｜ CE 系列 V200R022C00+

## 一 排错总流程

```
VRRP 异常
  |
  v
[1] display vrrp → 看 State
  |
  ├─ 两台 Master → 走分支 A 脑裂
  ├─ 两台 Backup → 走分支 B 双备
  ├─ 主备颠倒 → 走分支 C
  ├─ 频繁切换 → 走分支 D
  └─ 切换丢包 → 走分支 E
```

## 二 分支 A 双主脑裂

### 症状
两台设备都显示 State: Master 终端出现 IP/MAC 冲突告警

### 常见原因
1. 通告报文丢失（中间链路问题）→ 两端都认为对端死了
2. 认证密钥不一致 → 报文被丢
3. VRID 配置不同 → 两端各自独立 都成 Master
4. VLAN 隔离 → 通告报文不互通

### 排查
1. `display vrrp` 看 VRID 是否一致
2. 看认证模式与密钥是否一致
3. 抓通告报文：`capture-packet vrrp` 或 mirror 抓
4. `display vrrp statistics` 看 Recv/Send 是否对称

### 处理
- VRID 改一致
- 认证模式与密钥一致
- 链路通畅性排查（中间 trunk 是否透传 VLAN）

## 三 分支 B 双备 Backup

### 症状
两台都 Backup 业务无网关

### 常见原因
1. Track 联动让两台都减优先级到 0
2. 都配 `vrrp vrid <id> shutdown`
3. 虚 IP 与物理 IP 段不同 → 协商失败 不竞选

### 排查
1. `display vrrp` 看 Priority 是不是都被减成 0 或负
2. `display vrrp vrid <id>` 看 Track 状态
3. 看是否被手动 shutdown

### 处理
- 找谁 Track 失效 → 修复源（如上联接口）
- `undo vrrp vrid <id> shutdown` 恢复

## 四 分支 C 主备颠倒

### 症状
期望主反成备 期望备反成主

### 排查
1. `display vrrp` 看实际 Priority
2. 是否预期高优先级设备的 Track 在减优先级
3. 抢占模式是否关了 → 备升主后高优不能抢回

### 处理
- 优先级数值核对（120 > 100 高优先）
- 关 Track 减分项 或调减分值
- 开抢占：`vrrp vrid <id> preempt-mode`

## 五 分支 D 频繁切换 flapping

### 症状
state-change 历史显示频繁 Master ↔ Backup 切换

### 常见原因
1. 上联或 BFD 抖动 → Track 反复触发
2. 通告报文偶尔丢 → 心跳超时反复
3. 抢占延时太短 → 抢占抢回时新主就 down 了
4. CPU 高负载 → 通告处理不及时

### 排查
1. `display vrrp state-change` 看切换频率与时间点
2. `display logbuffer | include VRRP` 看告警
3. `display cpu-usage` 看 CPU
4. `display interface <Track 接口>` 看抖动

### 处理
- 修复 Track 源
- 加抢占延时 `preempt-mode timer delay 60`
- 加大通告间隔 `timer advertise 3`
- 关闭某些不必要的 Track

## 六 分支 E 切换后丢包多

### 症状
切换发生后 终端 ping 丢 5-30 秒

### 原因分析
- VRRP 默认通告 1s 检测 3s → 至少 3s 丢包
- 切换后免费 ARP 发送 → 上游设备 ARP 更新延迟
- 终端 ARP 老化时间长

### 优化方案

1. **加 BFD**：
```
vrrp vrid <id> track bfd-session <id> reduced <num>
```
毫秒级感知

2. **缩短通告间隔**（部分款型支持毫秒级）：
```
vrrp vrid <id> timer advertise 100   # 100ms
```

3. **增加免费 ARP 频率**：
```
vrrp gratuitous-arp timer 30          # 默认 120s 调到 30s
```

4. **新主上电延时**（防上电立刻抢占）：
```
vrrp recover-delay 60
```

## 七 BFD 联动不生效

### 排查
1. `display bfd session all` 看 BFD 是否 UP
2. BFD 是否 commit 了
3. `display vrrp vrid <id>` 看是否真绑了 track bfd-session
4. reduced 数值是否足够大让优先级低于对端

### 处理
- BFD 配置必须 commit
- reduced 至少 30（确保 120-30=90 < 100）

## 八 NQA 联动不生效

### 排查
1. `display nqa results test-instance <admin> <name>` 看探测结果
2. NQA 启动了？要 `start now`
3. frequency 太低 → 切换感知慢

### 处理
- frequency 设 5s
- 检查目标 IP 是否真不可达

## 九 一键收集

```
display vrrp
display vrrp brief
display vrrp interface <if>
display vrrp vrid <id>
display vrrp statistics
display vrrp state-change
display vrrp configuration
display interface Vlanif <vid>
display interface <track-if>
display bfd session all
display nqa results
display ip routing-table
display logbuffer | include VRRP
display logbuffer | include BFD
```

## 十 典型告警

| 日志关键字 | 含义 |
|---|---|
| VRRP_STATECHG | 状态变化（Master↔Backup） |
| VRRP_NEWMASTER | 新主诞生 |
| VRRP_PROTOERR | 协议错误（认证/版本/校验） |
| VRRP_VIRTUAL_MAC_INCONSISTENT | 虚拟 MAC 不一致 |
| VRRP_TIMER_INCONSISTENT | 计时器不一致 |

## 十一 维护操作

### 计划主备倒换
1. 主：`vrrp vrid <id> shutdown` → 让出主权
2. 备升主
3. 操作完毕：`undo vrrp vrid <id> shutdown`
4. 抢占回主（如开了抢占）

### 调整优先级
切换有窗口期，建议低峰执行
```
interface Vlanif 10
 vrrp vrid 1 priority 150     # 实时生效
```

### 删除 VRRP
```
interface Vlanif 10
 undo vrrp vrid 1
```
确保终端网关已切到其他设备 否则业务断
