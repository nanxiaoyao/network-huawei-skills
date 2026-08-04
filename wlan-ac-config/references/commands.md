# WLAN AC 命令速查表

> 来源：华为《WLAN 典型配置案例集（V200）》CHM 案例 + 《无线接入控制器 V200R024C00 配置指南(命令行)》PDF
> 适用：AirEngine 9700S-S / 9700S / 8760 / 6760 / 5760 + AC V200R024C00+

---

## 一、视图切换速查

| 视图 | 进入命令 | 提示符 |
|---|---|---|
| 用户视图 | `<Huawei>` 启动后默认 | `<HUAWEI>` |
| 系统视图 | `system-view` | `[HUAWEI]` |
| WLAN 视图 | `wlan`（在系统视图） | `[HUAWEI-wlan-view]` |
| AP 组视图 | `ap-group name <name>`（在 WLAN 视图）| `[HUAWEI-wlan-ap-group-<name>]` |
| 单 AP 视图 | `ap-id <id> ap-mac <MAC>` | `[HUAWEI-wlan-ap-<id>]` |
| AP 组 radio 视图 | `radio <0\|1>`（在 AP 组视图）| `[HUAWEI-wlan-group-radio-<name>/<radio>]` |
| 安全模板 | `security-profile name <name>` | `[HUAWEI-wlan-sec-prof-<name>]` |
| SSID 模板 | `ssid-profile name <name>` | `[HUAWEI-wlan-ssid-prof-<name>]` |
| VAP 模板 | `vap-profile name <name>` | `[HUAWEI-wlan-vap-prof-<name>]` |
| 域管理模板 | `regulatory-domain-profile name <name>` | `[HUAWEI-wlan-regulate-domain-<name>]` |
| 2G 射频模板 | `radio-2g-profile name <name>` | `[HUAWEI-wlan-radio-2g-prof-<name>]` |
| 5G 射频模板 | `radio-5g-profile name <name>` | `[HUAWEI-wlan-radio-5g-prof-<name>` |
| 6G 射频模板 | `radio-6g-profile name <name>` | `[HUAWEI-wlan-radio-6g-prof-<name>]` |
| 空口扫描模板 | `air-scan-profile name <name>` | `[HUAWEI-wlan-air-scan-<name>]` |
| Mesh 模板 | `mesh-profile name <name>` | `[HUAWEI-wlan-mesh-prof-<name>]` |
| 漫游组 | `mobility-group name <name>` | `[HUAWEI-wlan-mobility-group-<name>]` |

---

## 二、6 大模板创建速查

### 1. 域管理模板（决定国家码 + 可用信道 + 功率上限）
```bash
regulatory-domain-profile name default
 country-code cn                   # 国家码 cn / us / eu / jp 等
 channel-set dca-channel 5g 36,40,44,48  # 5G DCA 信道集
 quit
```
> ⚠️ 修改国家码会清空 radio 信道/功率配置，可能重启 AP

### 2. SSID 模板
```bash
ssid-profile name wlan-net
 ssid wlan-net                     # 客户端看到的网络名
 ssid-hide enable                  # 可选：隐藏 SSID
 quit
```

### 3. 安全模板（4 种加密类型）
```bash
# WPA2 个人版（最常用）
security-profile name sec1
 security wpa-wpa2 psk pass-phrase <密码> aes
quit

# WPA3 个人版（推荐新网络）
security-profile name sec2
 security wpa3 psk pass-phrase <密码> aes
quit

# 开放网络（无加密，常用于 portal 认证前）
security-profile name sec-open
 security open
quit

# WPA2 企业版（需 RADIUS）
security-profile name sec-dot1x
 security wpa2 dot1x aes
quit
```

### 4. VAP 模板（绑定 SSID + 安全 + 业务 VLAN）
```bash
vap-profile name wlan-net
 forward-mode tunnel               # tunnel=集中转发 / direct=本地转发
 service-vlan vlan-id 101          # 业务 VLAN
 security-profile sec1
 ssid-profile wlan-net
quit
```

### 5. 2G/5G 射频模板（手工控制信道 + 功率）
```bash
radio-2g-profile name radio2g
 channel-set 1,6,11                # 互不干扰信道
 max-power 20                      # 最大发射功率 dBm
 air-scan-profile air-scan-default # 引用空口扫描模板
quit

radio-5g-profile name radio5g
 channel-set 149,153,157,161
 max-power 23
quit
```

### 6. 空口扫描模板（射频智能选择依据）
```bash
air-scan-profile name air-scan-default
 scan-channel-set dca-channel      # 自动选信道（DCA 信道集）
 scan-period 50                    # 扫描周期（百毫秒）
quit
```

---

## 三、AP 上线命令速查

```bash
# 1. CAPWAP 源接口（AC 上配，告诉 AP 找哪个 IP）
capwap source interface vlanif 100

# 2. AP 认证模式
wlan
 ap auth-mode mac-auth             # 或 sn-auth（推荐大型网络）

# 3. 注册 AP（按 MAC 或 SN）
ap-id 0 ap-mac 00e0-fc76-e360
 ap-name area_1                    # AP 命名（建议带位置/区域）
 ap-group ap-group1                # 加入 AP 组（继承组配置）
quit

# 4. 验证
display ap all                     # 看 State 字段（nor = 正常）
```

---

## 四、AP 引用模板（3 种引用关系）

```bash
wlan

# 1. AP 组 → 域管理模板（一个国家码）
ap-group name ap-group1
 regulatory-domain-profile default
quit

# 2. AP 组 → VAP 模板（按 radio 0=2.4G / 1=5G）
ap-group name ap-group1
 vap-profile wlan-net wlan 1 radio 0    # 5G 不发，2.4G 发
 vap-profile wlan-net wlan 1 radio 1    # 5G 发
quit

# 3. AP 组 → 射频模板（精细控制）
ap-group name ap-group1
 radio-5g-profile radio5g radio 1
 radio-2g-profile radio2g radio 0
quit
```

---

## 五、漫游关键命令

```bash
# intra-AC 漫游：默认支持，无需配置

# inter-AC 漫游（通过漫游组）
wlan
 mobility-group name mgl
  member ip 10.23.100.2          # 对端 AC IP（CAPWAP 管理 IP）
  member ip 10.23.100.3
 quit

# 漫游优化（推荐）
ap-group name ap-group1
 radio 1
  roam-rssi-low-threshold -75     # 漫游低 RSSI 阈值
  roam-rssi-high-threshold -65    # 漫游高 RSSI 阈值
 quit
```

---

## 六、Mesh 组网命令

```bash
wlan
 mesh-profile name mesh-1
  mesh-id 1                       # 同 mesh 内必须一致
  mesh-pass-phrase <密码>
 quit

# root AP（连 AC）
ap-id 0 ap-mac <MAC>
 radio 1
  mesh-role root
  mesh-profile mesh-1
 quit

# leaf AP（无线连 root）
ap-id 1 ap-mac <MAC>
 radio 1
  mesh-role leaf
  mesh-profile mesh-1
 quit
```

---

## 七、IoT 扩展命令

```bash
# 电子价签（ESL）
esl-profile name esl-1
 esl-server ip 10.23.100.50
quit

# 客流分析（Hotspot2 / Wi-Fi 探针）
hotspot2-profile name hs-1
 detect enable
quit

# IoT profile（医疗 / 资产 / 工业）
iot-profile name iot-1
 iot-server ip 10.23.100.60
quit

# AP 组引用
ap-group name ap-group1
 esl-profile esl-1
 hotspot2-profile hs-1
 iot-profile iot-1
quit
```

---

## 八、监控 / 巡检命令

### AP 状态类
```bash
display ap all                           # 全部 AP（含 ID/MAC/Name/Group/IP/Type/State）
display ap offline-record                # AP 离线历史
display ap run-info <ap-id>              # AP 运行时信息
display ap firmware version              # 全部 AP 固件版本
display ap type all                      # 全部 AP 型号
display ap alarm active                  # AP 当前告警
```

### 业务 / STA 类
```bash
display vap ssid <SSID>                  # VAP 下发情况
display vap all                          # 全部 VAP
display station ssid <SSID>              # 指定 SSID 的 STA
display station all                      # 全部 STA
display station abnormal                 # 异常 STA（RSSI 低/掉线频繁）
display station roam-track <MAC>         # 单 STA 漫游轨迹
```

### 射频 / 信道类
```bash
display radio all                        # 全部 radio 状态
display ap radio <ap-id>                 # 单 AP radio 详情
display channel all                      # 当前信道分配
```

### CAPWAP / 隧道类
```bash
display capwap configuration             # CAPWAP 配置
display capwap link                      # CAPWAP 链路
display capwap tunnel                    # CAPWAP 隧道
```

### 日志 / 排错
```bash
display logbuffer | include AP           # AP 相关日志
display trapbuffer                       # Trap 历史
display alarm active                     # 当前告警
```

---

## 九、常用配置命令速记

| 类别 | 命令 |
|---|---|
| 国家码 | `country-code cn` |
| CAPWAP 源接口 | `capwap source interface vlanif 100` |
| CAPWAP DTLS 模式 | `capwap dtls authentication-mode {certificate \| psk}` |
| AP 认证模式 | `ap auth-mode {mac-auth \| sn-auth \| no-auth}` |
| AP 静态 IP | `ap-ip <ap-id> ip-address X.X.X.X 24 gateway X.X.X.X` |
| VAP 转发模式 | `forward-mode {tunnel \| direct}` |
| 业务 VLAN | `service-vlan vlan-id <id>` |
| 信道集 | `channel-set <ch1>,<ch2>,...` |
| 最大功率 | `max-power <dBm>` |
| 自动信道 | `calibrate auto-channel-select enable` |
| 自动功率 | `calibrate auto-txpower-select enable` |
| 定时校准 | `calibrate enable schedule time 03:00:00` |
| 保存配置 | `save` |

---

## 十、典型参数取值范围

### 国家码
- `cn`（中国）/ `us`（美国）/ `eu`（欧洲）/ `jp`（日本）/ `gb`（英国）/ `au`（澳大利亚）等

### 2.4G 信道（1-13，部分国家仅 1-11）
- 互不干扰：1、6、11
- 推荐：1, 6, 11

### 5G 信道（5G 频段）
- UNII-1：36, 40, 44, 48
- UNII-2：52, 56, 60, 64
- UNII-2 Extended：100-144
- UNII-3：149, 153, 157, 161, 165
- DFS 信道（52-144）：部分地区受雷达限制

### 6G 信道（Wi-Fi 6E，AirEngine 9700S-S 支持）
- UNII-5：36-48（5G 复用）
- UNII-6：96-144
- UNII-7：152-176
- UNII-8：192-232

### 功率范围
- 2.4G：1-20 dBm
- 5G：1-23 dBm
- 6G：1-23 dBm

### WPA2/WPA3 密码
- 长度：8-63 字符
- 字符：ASCII 可见字符

---

## 十一、保存 / 提交

```bash
save                                    # 必须！不保存重启丢失
# CE 系列教训同源：V200R022+ 必须 commit 才生效
# AC V200R024C00 必须 save（不需 commit）
```