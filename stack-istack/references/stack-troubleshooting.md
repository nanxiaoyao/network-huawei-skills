# 堆叠故障排查指南

适用 S 系列 V200R011C10+

## 一 排错总流程

```
堆叠异常
  |
  v
[1] display stack
  |
  ├─ 成员不全 → 走分支 A 堆叠建不起来
  ├─ 双主 → 走分支 B 堆叠分裂
  ├─ 主备倒换异常 → 走分支 C
  └─ MAD 异常 → 走分支 D
```

## 二 分支 A 堆叠建不起来

### 症状
重启后只看到本机 看不到其他成员

### 排查
1. `display interface stack-port` 看堆叠口物理 UP
2. `display stack peers` 看是否识别到邻居
3. `display version` 两端软件版本是否一致
4. `display stack configuration` 看 ID 是否冲突
5. 物理：堆叠线/光纤/光模块

### 常见原因
- 业务口没转为 stack-port（漏 `stack-port <id>/<port>`）
- 转之前没 shutdown
- 两端版本不同 → 主自动让从升级 但跨大版本不行
- ID 冲突 → 两台都是 1
- 堆叠口反 vs 业务口连错

### 处理
```
# 在新加入设备上
system-view
stack
 stack member 1 renumber 3       # 改成不冲突的 ID
 quit
interface 10GE 0/0/1
 shutdown
 stack-port 1/1
 undo shutdown
save
reboot
```

## 三 分支 B 堆叠分裂双主

### 症状
两台都显示自己为 Master 业务严重异常（IP/MAC 冲突）

### 紧急处理
1. 立刻关闭其中一台业务口 防止双主冲突扩散：
   ```
   interface range GigabitEthernet 0/0/1 to GigabitEthernet 0/0/24
    shutdown
   ```
2. 让它进入 Recovery 模式：
   `display mad` 显示已检测到双主 进入 Recovery
3. 修复堆叠线 → 物理恢复后会自动合并

### 长期处理
- 必须配 MAD：`mad enable` + 一种检测模式
- 拓扑改环形（不要链式）

## 四 分支 C 主备倒换异常

### 症状
主切备后 业务大量断 或备机不接管

### 排查
1. `display switchover state` 看倒换状态
2. `display stack` 看新主是否真的成 Master
3. 配置是否同步？`display this | include` 比较
4. ISSU 状态：`display issu state`

### 处理
- 配置不同步：手动 `save` 后再切
- 升级期间倒换异常 → 跑完升级再切

## 五 分支 D MAD 异常

### 症状
`display mad` 显示 MAD 协议异常 或 detected dual-master

### 排查
1. MAD 模式是否合理
   - 两台堆叠用 direct 最简单
   - 三台以上用 relay 或 proxy
2. 检测口物理 UP？
3. MAD 域是否一致？多个堆叠相邻时易冲突
4. ACL 是否拦了 MAD 协议报文

### 处理
- 切换到 direct 模式（最稳）
- 配 `mad domain <unique-num>`
- 关 ACL 排除

## 六 堆叠合并失败

### 症状
两个独立堆叠想合并 但有一边一直 reboot

### 原因
- 优先级低的一端不断 reboot 让位
- 版本不一致 自动 sync 不成功

### 处理
- 合并前先把要合入的一端配置清干净
- 版本一致
- 用 `stack upgrade fast` 强制同步

## 七 跨框聚合异常

### 症状
配了跨框 Eth-Trunk 但流量不跨

### 排查
1. `display eth-trunk <id>` 成员是否在不同堆叠成员上
2. `display local-preference enable` 是否开了本地优先
3. 单流（如单个 TCP）→ 算法本来就只走一条

## 八 一键收集

```
display stack
display stack configuration
display stack peers
display stack mad
display stack troubleshooting
display interface stack-port
display device
display version
display switchover state
display issu state
display logbuffer | include STACK
display logbuffer | include MAD
display logbuffer | include SWITCHOVER
```

## 九 典型告警

| 日志关键字 | 含义 |
|---|---|
| STACK_SWITCHOVER | 主备倒换 |
| STACK_TOPOCHG | 堆叠拓扑变化 |
| STACK_MEMBER_LEAVE | 成员离开 |
| STACK_MEMBER_JOIN | 成员加入 |
| MAD_DETECT | MAD 检测到事件 |
| MAD_DUAL_MASTER | 双主检测 |

## 十 维护 SOP

### 加入新成员
1. 新成员设好 ID 与优先级（应低于现有 Master）
2. 业务口转 stack-port
3. 接堆叠线
4. `save` + `reboot`
5. 重启后自动加入 现有 Master 不变

### 移除成员
1. 业务低峰
2. 关闭该成员所有业务口
3. 拆堆叠线
4. 该成员单独成堆 重新规划

### 升级
1. 备份配置 `save backup`
2. 上传新版本 `display version` 看现状
3. `stack upgrade fast`（推荐 ISSU 路径）
4. 等 `display issu state` 完成
5. `issu commit`（提交）
