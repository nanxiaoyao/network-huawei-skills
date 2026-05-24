# 堆叠 iStack 命令速查

适用 S 系列 V200R011C10+

## 一 堆叠成员管理

| 命令 | 视图 | 说明 |
|---|---|---|
| stack | system | 进堆叠视图 |
| stack member <id> priority <num> | stack | 优先级 数值越大越优先 默认 100 |
| stack member <old-id> renumber <new-id> | stack | 改成员 ID |
| stack member <id> domain <num> | stack | 堆叠域 隔离多堆叠 |
| stack member <id> description <text> | stack | 描述 |
| stack timer link-delay <ms> | stack | 堆叠口 link 检测延时 |
| stack timer hello <s> | stack | hello 间隔 |

## 二 堆叠口配置

| 命令 | 视图 | 说明 |
|---|---|---|
| interface stack-port <member>/<port> | system | 进入堆叠口 |
| stack-port <member>/<port> | interface | 业务口转堆叠口 |
| undo stack-port | interface | 转回业务口 |
| stack-port mode { stack \| service } | system | 堆叠口模式 |
| display interface stack-port | - | 堆叠口状态 |

## 三 MAD 多主检测

| 命令 | 视图 | 说明 |
|---|---|---|
| mad enable | system | 启用 MAD |
| mad domain <num> | system | MAD 域 多堆叠共存需不同 |
| mad detect mode { direct \| relay \| proxy } | interface | MAD 模式 |
| mad reserve interface <if> | system | MAD 恢复期保留口（管理用） |
| mad reserve vlan <vid> | system | 保留 VLAN |
| display mad | - | MAD 总览 |
| display mad verbose | - | 详细 |

### MAD 模式选择
- **direct** 两台堆叠成员之间用直连普通线 跑 MAD 协议 简单
- **relay** 通过 Eth-Trunk 跑 MAD 协议 复用业务链路
- **proxy** 通过外部交换机做 MAD 代理 三台以上堆叠用

## 四 主备倒换 / 升级 / 重启

| 命令 | 说明 |
|---|---|
| stack master switchover | 主备倒换 |
| stack slot <id> reboot | 重启指定成员 |
| stack upgrade fast | 快速升级 |
| stack upgrade smooth | 平滑升级 |
| stack reset configuration | 重置堆叠配置 |
| reboot | 整堆叠重启 |
| reset slot <id> | 单成员重启 |

## 五 查看

| 命令 | 说明 |
|---|---|
| display stack | 堆叠总览（含主备角色 优先级） |
| display stack configuration | 配置（含成员 ID/优先级/MAC）|
| display stack peers | 堆叠口对端 |
| display stack neighbor | 邻居 |
| display stack mad | MAD 状态 |
| display stack troubleshooting | 故障诊断 |
| display device | 物理设备 |
| display version slot <id> | 某成员版本 |
| display interface stack-port | 堆叠口状态 |
| display switchover state | 主备倒换状态 |

## 六 堆叠拓扑

### 链式
A-B-C  → 头尾不闭环 任意一段断 → 分裂
### 环形（推荐）
A-B-C-A → 闭环 任一段断不分裂

```
                        ┌─────────┐
                        │ Stack-1 │ (Master)
                        └────┬────┘
                  stack-port│    │stack-port
                            ▼    ▲
                        ┌─────────┐
                        │ Stack-2 │ (Standby)
                        └────┬────┘
                  stack-port│    │stack-port
                            ▼    ▲
                        ┌─────────┐
                        │ Stack-3 │ (Slave)
                        └─────────┘
   返回 Stack-1 形成环形
```

## 七 堆叠升级 ISSU

| 命令 | 说明 |
|---|---|
| display issu state | ISSU 状态 |
| issu commit | 提交 |
| issu rollback | 回滚 |
| stack upgrade fast | 快速升级 |

## 八 跨框聚合

跨框聚合不需要单独命令 直接 `interface Eth-Trunk` + 各成员口 `eth-trunk <id>` 即可 成员口可以分散在不同堆叠成员上

| 命令 | 说明 |
|---|---|
| local-preference enable | Eth-Trunk 流量本地优先 减少跨框带宽 |
| display eth-trunk <id> local-preference | 查看本地优先状态 |
