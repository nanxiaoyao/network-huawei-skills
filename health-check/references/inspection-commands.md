# 华为设备巡检命令清单

按维度组织，每条命令标注**深度等级**（Q=快速 / S=标准 / D=深度）和**设备类型**（R=路由器 / SW=交换机 / FW=防火墙 / *=通用）。

---

## 1. 系统层

| 命令 | 深度 | 设备 | 用途 |
|------|------|------|------|
| `display version` | Q | * | 型号、VRP 版本、运行时长 |
| `display device` | S | * | 单板/槽位状态 |
| `display patch-information` | S | * | 补丁状态 |
| `display clock` | Q | * | 设备时间 |
| `display ntp-service status` | S | * | NTP 同步状态 |
| `display startup` | S | * | 启动配置/系统软件 |
| `display health` | S | R/SW | 一键健康（部分型号支持） |

## 2. 硬件层

| 命令 | 深度 | 设备 | 用途 |
|------|------|------|------|
| `display cpu-usage` | Q | * | CPU 利用率（5s/1min/5min） |
| `display memory-usage` | Q | * | 内存利用率 |
| `display temperature all` | S | * | 温度传感器 |
| `display fan` | S | * | 风扇状态 |
| `display power` | S | * | 电源状态 |
| `display environment` | S | * | 环境综合 |
| `display transceiver` | S | * | 光模块状态/告警 |
| `display transceiver verbose` | D | * | 光模块详细（含收发光功率） |
| `display device pic-status` | S | R/SW | 子卡状态 |

## 3. 接口层

| 命令 | 深度 | 设备 | 用途 |
|------|------|------|------|
| `display interface brief` | Q | * | 接口状态摘要 |
| `display interface brief \| include DOWN` | Q | * | 只看 down 接口 |
| `display interface description` | S | * | 含描述的接口列表 |
| `display interface` | D | * | 全接口详情（含错包） |
| `display counters rate inbound` | S | SW | 入向速率排序 |
| `display counters rate outbound` | S | SW | 出向速率排序 |
| `display port vlan` | S | SW | 端口 VLAN 归属 |

## 4. 路由层

| 命令 | 深度 | 设备 | 用途 |
|------|------|------|------|
| `display ip routing-table statistics` | Q | * | 路由表统计 |
| `display ip routing-table protocol ospf` | S | * | OSPF 路由 |
| `display ip routing-table protocol bgp` | S | * | BGP 路由 |
| `display ip routing-table protocol static` | S | * | 静态路由 |
| `display ospf peer brief` | S | * | OSPF 邻居 |
| `display bgp peer` | S | * | BGP 邻居 |
| `display isis peer` | S | * | ISIS 邻居 |
| `display arp statistics` | S | * | ARP 表统计 |

## 5. 安全层（FW 专属）

| 命令 | 深度 | 设备 | 用途 |
|------|------|------|------|
| `display firewall session table verbose` | S | FW | 会话表（数量） |
| `display firewall statistics system` | S | FW | 系统级安全统计 |
| `display security-policy rule all` | D | FW | 安全策略详情 |
| `display security-policy count` | S | FW | 策略命中统计 |
| `display zone` | S | FW | 安全区域 |
| `display nat-policy rule all` | D | FW | NAT 策略 |
| `display attack-defense statistics` | S | FW | 攻击防范统计 |

## 6. 日志层

| 命令 | 深度 | 设备 | 用途 |
|------|------|------|------|
| `display logbuffer` | D | * | 日志缓冲（最近） |
| `display trapbuffer` | D | * | 告警缓冲 |
| `display alarm active` | S | * | 当前活动告警 |
| `display alarm history` | D | * | 历史告警 |
| `display logfile-information` | D | * | 日志文件信息 |

---

## 深度分组

### 快速巡检 (Quick, ~5 命令)
`version` + `cpu-usage` + `memory-usage` + `interface brief` + `ip routing-table statistics`

### 标准巡检 (Standard, ~20 命令)
快速巡检 + 设备/温度/风扇/电源/光模块 + 协议邻居 + 告警 + 会话(FW)

### 深度巡检 (Deep, ~40 命令)
标准巡检 + 接口详情 + 光模块详情 + 安全策略 + 日志缓冲

---

## 命令前置规则

执行前必须：
```
screen-length 0 temporary    ← 关闭分页，避免输出截断
```

错误检测关键字（同 ospf-config 规则 4）：
`Error` / `Unrecognized command` / `Incomplete command` / `%` / `Ambiguous command`

部分命令在特定型号上不存在，应优雅降级（记录"该型号不支持"，不中断巡检）。
