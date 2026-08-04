# network-huawei-skills

> 华为网络设备（防火墙 / 交换机）运维命令速查与配置范式合集

面向一线网络运维工程师，覆盖华为 USG6000E 防火墙、S 系列接入/汇聚交换机、CloudEngine 数据中心交换机的常用命令、典型配置场景与故障排查思路。

## 📦 涵盖技能（16 个）

### 防火墙专属（USG6000E V500/V600）
| 目录 | 主题 |
| :--- | :--- |
| `ipsec-vpn/` | IPSec VPN（站点到站点） |
| `nat-config/` | NAT 配置（源/目的/双向） |
| `security-policy/` | 安全策略（包过滤 + 应用识别） |
| `attack-defense/` | 攻击防范（DDoS / 单包攻击 / 扫描防范） |
| `ha-hrp/` | 双机热备（HRP） |
| `ssl-vpn/` | SSL VPN（Web 代理 / 网络扩展） |

### 交换机专属
| 目录 | 主题 |
| :--- | :--- |
| `stack-istack/` | 堆叠（S 系列 iStack / CE 系列 Stack） |
| `mirror/` | 端口镜像 |
| `wlan-ac-config/` | 无线 AC 配置（AirEngine 9700S-S / 9700S / 8760 / 6760 / 5760，AC V200R024C00+） |

### 防火墙 + 交换机 通用
| 目录 | 主题 |
| :--- | :--- |
| `vlan-config/` | VLAN 配置（含防火墙透明模式差异） |
| `static-route/` | 静态路由 |
| `interface-config/` | 接口配置（含 Eth-Trunk 链路聚合） |
| `ospf-config/` | OSPF 动态路由 |
| `bgp-config/` | BGP 动态路由（EBGP/IBGP / 反射器 / 双 ISP / EVPN 底层） |
| `vrrp/` | VRRP 网关冗余 |
| `aaa-auth-config/` | AAA 认证（802.1X / RADIUS / HWTACACS / 认证模板） |

### 跨平台工具
| 目录 | 主题 |
| :--- | :--- |
| `health-check/` | 设备巡检（CPU / 内存 / 风扇 / 端口 / 日志） |

### 公共模块
- `_common/` —— 设备登录、命令输出解析

### 预留待补
- `backup-restore/` —— 配置备份与恢复（规划中）

## 📂 目录结构

每个技能目录遵循统一范式：

```
<skill-name>/
├── SKILL.md                  # 技能说明（触发场景 + 配置步骤 + 命令体系 + 陶坋）
└── references/
    ├── commands.md           # 命令速查表
    └── troubleshooting.md    # 故障排查手册
```

## 🚀 使用方式

### 方式 1：人工查阅
直接在 GitHub 网页上浏览，每个 `SKILL.md` 顶部说明该技能适用场景与命令清单。

### 方式 2：本地搜索
```bash
git clone https://github.com/<your-account>/network-huawei-skills.git
cd network-huawei-skills
grep -r "display ospf" .          # 查 OSPF 相关命令
grep -rl "system-view" .          # 找含完整配置块的文档
```

### 方式 3：作为 OpenClaw 技能
本仓库原生兼容 [OpenClaw](https://github.com/openclaw/openclaw) 技能格式，可直接 clone 到 OpenClaw 技能目录使用。

## 🌐 平台差异提示

不同华为平台命令有差异，本仓库已在以下技能中明确标注：

- **ssl-vpn**：V500 与 V600 命令完全不同（netpool 语法、路由下发方式）
- **vlan-config**：防火墙仅透明模式/策略过滤用，无 VLANIF
- **interface-config**：CE 系列需 `commit` 二阶段提交；USG 接口需加安全区域
- **vrrp**：CE 系列支持负载分担管理组；USG 一般用 HRP 而非 VRRP
- **stack-istack**：S iStack 与 CE Stack 视图/语法不同
- **mirror**：S（用 `to`）/ CE（无 `to`）/ USG（无 observe-port）三平台语法不同

## ⚠️ 重要提示

所有命令请先在测试环境验证，再应用于生产环境。详见 [DISCLAIMER.md](./DISCLAIMER.md)。

## 📄 License

[MIT License](./LICENSE)

## 🙏 致谢

整理过程中参考了华为官方公开发布的产品文档（CHM）与一线运维经验，详见 [DISCLAIMER.md](./DISCLAIMER.md) 的版权与商标声明。
