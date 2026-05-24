# OSPF 故障排查指南

适用 S 系列 V200R011C10+ ｜ CE 系列 V200R022C00+ ｜ USG6000E V600R007C20+

## 一 排错总流程

```
OSPF 异常
  |
  v
[1] display ospf peer brief
  |
  ├─ 没有邻居 → 走分支 A
  ├─ 邻居状态不是 Full → 走分支 B
  └─ Full 但路由缺失 → 走分支 C
```

## 二 分支 A 没有邻居

### 排查
1. `display ospf interface` → 接口是否在 OSPF 中？
2. `display interface Vlanif <vid>` / `display interface <if>` → 物理/协议 UP？
3. 两端 `network` 宣告是否覆盖了该接口 IP 网段？
4. 两端区域 ID 是否一致？
5. 防火墙：`display security-policy rule all` → OSPF 报文放通了没？
6. 两端 hello/dead timer 是否匹配？

### 常见原因
- 交换机 VLANIF down（VLAN 里没有 UP 的物理口）
- network 反掩码写错（写了 255.255.255.0）
- 防火墙安全策略漏配
- 区域 ID 不一致（一端 Area 0 另一端 Area 0.0.0.0 → 其实一样，但十进制和点分混写易错）

## 三 分支 B 邻居状态不是 Full

### 状态含义
| 状态 | 含义 |
|---|---|
| Down | 没收到 hello |
| Init | 收到对端 hello 但对端没看到我 |
| 2-Way | 双向 hello 正常（广播网络非 DR/BDR 到此即可） |
| ExStart | 协商主从和 DD 序列号 |
| Exchange | 交换 DD 报文 |
| Loading | 交换 LSR/LSU |
| Full | 邻接完成 ✅ |

### ExStart/Exchange 卡住
- **MTU 不匹配**：一端 `ospf mtu-enable` 后 MTU 不一致 → 卡在 ExStart
- **认证不匹配**：一端 MD5 另一端没认证

### Init 卡住
- 单向通：对端没收到我的 hello
- 防火墙策略单向放通

## 四 分支 C Full 但路由缺失

### 排查
1. `display ospf routing` → OSPF 内部有没有该路由？
2. `display ip routing-table protocol ospf` → 全局路由表有没有？
3. `display ospf lsdb` → LSDB 里有没有该 LSA？

### 常见原因
- Stub/NSSA 区域过滤了该路由
- filter-policy 过滤
- 路由优先级低被其他协议覆盖
- 下一跳不可达

## 五 防火墙特有排查

### OSPF 报文被策略拦截
1. `display security-policy hit-cnt all` 看策略命中
2. OSPF 协议号 89 → 确认策略里 `service ospf` 放通
3. 两方向都要放：local→untrust + untrust→local

### OSPF 与 NAT 冲突
NAT 策略先于路由 → OSPF 报文被 NAT 转换 → 对端不认
排查：`display nat-policy hit-cnt` 看是否有误命中

## 六 交换机特有排查

### VLANIF Down
VLANIF 没有活跃成员口 → 协议 down → OSPF 不生效
```
display interface Vlanif <vid>     # 看 protocol 是否 UP
display vlan <vid>                 # 看有没有端口
```
处理：确保至少一个物理口 UP 且属于该 VLAN

### Trunk 没放通 VLAN
OSPF 跑在 VLANIF 上 但 trunk 没放通对应 VLAN → 对端收不到
```
display port vlan active           # 看实际放通列表
```

## 七 一键收集

```
display ospf peer brief
display ospf peer
display ospf routing
display ospf lsdb
display ospf interface
display ospf error
display ospf abr-asbr
display ip routing-table protocol ospf
display interface brief | include UP
display vlan all                     # 交换机
display security-policy rule all     # 防火墙
display current-configuration | include ospf
display logbuffer | include OSPF
```

## 八 典型告警

| 日志关键字 | 含义 |
|---|---|
| OSPF_NBR_CHG | 邻居状态变化 |
| OSPF_IF_CHG | 接口状态变化 |
| OSPF_ADJACENCY | 邻接建立/断开 |
| OSPF_MTU_MISMATCH | MTU 不匹配 |
| OSPF_AUTH_FAIL | 认证失败 |
| OSPF_BAD_PACKET | 报文错误 |

## 九 维护 SOP

### 计划重启 OSPF
1. 确认 GR 开启：`display ospf graceful-restart`
2. `reset ospf process` → 会中断邻居（慎用）
3. 或：`ospf <pid> shutdown` / `undo ospf <pid> shutdown`（部分款型支持）

### 新增区域
1. 在 ABR 上新增 area + network
2. 对端设备同步配置
3. `display ospf peer brief` 验证

### 变更 DR
1. 调整 `ospf dr-priority`
2. `reset ospf process`（改优先级必须重启进程才生效）
3. 验证：`display ospf interface Vlanif <vid> | include DR/BDR`
