# WLAN AC 排错手册

> 来源：华为 AC 配置指南 + CHM 案例 + 实测常见问题
> 思路：**先看 AP 状态 → 再看 CAPWAP 隧道 → 再看 VAP/STA**

---

## 一、AP 上线失败（最常见）

### 排查流程（按顺序）

```
1. display ap all                  # 看 State 字段
   ↓
2. State ≠ nor（normal）→ 查下面分支
```

### 1.1 State = `fault`（故障）
**根因**：AP 已注册但运行异常

**排查命令**：
```bash
display ap run-info <ap-id>         # AP 运行时信息（看告警码）
display ap alarm active            # 当前告警
display logbuffer | include <MAC>  # AP 相关日志
```

**常见原因**：
- AP 固件与 AC 不兼容（升级 AC 后未升级 AP）
- AP 硬件故障（重启多次仍 fault → 返厂）

---

### 1.2 State = `idle`（注册但未建立 CAPWAP 隧道）
**根因**：AP 拿到 IP 但找不到 AC

**排查命令**：
```bash
display ap id <ap-id> verbose      # 看 AP 实际拿到的 IP / AC 列表
display capwap link                # 看 CAPWAP 链路状态
```

**常见原因 + 修法**：

| 症状 | 根因 | 修法 |
|---|---|---|
| AP 拿不到 IP | VLAN 不通 / DHCP 没下发 | 检查交换机 trunk allow-pass vlan、AC 上 `dhcp enable`、VLANIF `dhcp select interface` |
| AP 有 IP 但找不到 AC | `capwap source interface` 配错 | 改成 AC CAPWAP 管理 VLANIF（如 vlanif 100） |
| AP 反复 idle | CAPWAP 源 IP 与 AP 不在同一网段 | AC 上 `capwap source interface vlanif X`，X 是 CAPWAP 管理 VLAN |
| 大量 AP 同时 idle | AC 故障 / 重启 | 等 AC 恢复；查 AC CPU/内存 |

---

### 1.3 State = `unauth`（认证失败）
**根因**：AP 认证模式不匹配

**排查**：
```bash
display ap id <ap-id>              # 看 AP 的 MAC/SN
display ap auth-mode               # 看 AC 当前认证模式
```

**修法**：
```bash
# AC 用 mac-auth，AP 注册用 MAC
[AC-wlan-view] ap auth-mode mac-auth
[AC-wlan-view] ap-id 0 ap-mac <MAC>

# AC 用 sn-auth，AP 注册用 SN
[AC-wlan-view] ap auth-mode sn-auth
[AC-wlan-view] ap-id 0 ap-sn <SN>
```

---

### 1.4 State = `type-not-support`（型号不支持）
**根因**：AP 固件版本比 AC 老/新，AC 不识别

**修法**：
```bash
[AC-wlan-view] ap-type-switch <type-id> ap-model <model>
# 例：AirEngine 9700S-S → ap-type-switch id 50 ap-model AirEngine9700S-S
```

---

### 1.5 State = `commit-failed`（V200R022+ 强制 commit）
**根因**：配置改了但没 save（类似 CE 二阶段提交）

**修法**：
```bash
save
```

---

### 1.6 State = `dtls-failed`（V200R021C00+ 新增）
**根因**：CAPWAP DTLS 认证失败

**排查**：
```bash
display capwap dtls configuration
display logbuffer | include DTLS
```

**修法**：
```bash
# 用证书认证
[AC] capwap dtls authentication-mode certificate
# 加载证书
[AC] pki import-certificate <cert-name> ...

# 或用预共享密钥
[AC] capwap dtls authentication-mode psk
[AC] capwap dtls psk <password>
```

> 老胡教训 **#31**：DTLS 配置错会导致所有 AP 状态变成 `dtls-failed`，大面瘫。

---

## 二、AP 反复掉线（State 在 nor / idle 间跳）

### 排查流程

```
display ap offline-record           # 看离线历史（时间 + 原因）
  ↓
按时间规律找根因
```

### 2.1 每天固定时间掉线 → CAPWAP keepalive / 心跳超时

**根因**：网络瞬断 / AC 暂时 CPU 高

**修法**：
```bash
# 调大 CAPWAP 心跳超时（默认 30s → 60s）
[AC] capwap echo interval 60
[AC] capwap echo timeout 6
```

### 2.2 上线后几分钟掉线 → AP 上线参数错

**排查**：
```bash
display ap run-info <ap-id>         # 看 AP 的 CAPWAP 会话时间
```

**常见原因**：
- AP 静态 IP 配错（AC 上 `ap-ip` 配错）
- AP 认证信息（MAC/SN）和注册信息不一致

### 2.3 AP 频繁重启 → 电源 / 固件

**排查**：
```bash
display ap run-info <ap-id>         # 看 UpTime（启动时长）
display ap alarm active            # 看重启告警
```

**修法**：
- PoE 供电不足 → 换 PoE+（802.3at）
- AP 固件升到 AC 推荐版本（`ap firmware update`）

---

## 三、STA 关联不上（AP 在线但连不上）

### 排查流程

```
display vap ssid <SSID>             # 看 VAP 是否下发
  ↓ VAP 状态为 ON
display station ssid <SSID>         # 看 STA 是否出现
  ↓ STA 没出现
display station all                # 看全部 STA
```

### 3.1 VAP 状态 = OFF

**根因**：VAP 没下发到 AP

**排查**：
```bash
display vap ssid <SSID>            # 看 Status 字段
display ap radio <ap-id>           # 看 radio 状态
```

**修法**：
```bash
# 重新绑定 VAP 到 AP 组
[AC-wlan-view] ap-group name ap-group1
 vap-profile wlan-net wlan 1 radio 0
 vap-profile wlan-net wlan 1 radio 1
quit

# 重启 AP（强制配置生效）
[AC-wlan-view] ap-reset <ap-id>
```

### 3.2 VAP ON 但 STA 连不上

**根因**：密码错 / 信道 / 信号弱

**排查**：
```bash
display station abnormal           # 看关联失败的 STA
display logbuffer | include STA    # STA 关联日志
```

**常见原因**：

| 症状 | 根因 | 修法 |
|---|---|---|
| 密码反复错 | WPA2/WPA3 不匹配 | 检查安全模板的 `security` 命令 |
| 信号弱（RSSI < -75）| AP 功率低 / 信道干扰 | 调高 max-power / 用 SmartRadio 自动选信道 |
| 5G 连不上 | 国家码 5G 信道集无 5G 信道 | `country-code cn` + `channel-set dca-channel 5g` |
| 关联慢 | 隐藏 SSID | 隐藏 SSID 需主动搜，发射慢 |

---

## 四、漫游掉线 / 业务中断

### 4.1 intra-AC 漫游掉线（最常见）

**根因**：漫游阈值不合理 / 漫游组未配

**修法**：
```bash
[AC-wlan-view] ap-group name ap-group1
 radio 1
  roam-rssi-low-threshold -75
  roam-rssi-high-threshold -65
 quit
```

### 4.2 inter-AC 漫游失败

**根因**：漫游组成员漏配 / AC 间不通

**排查**：
```bash
display mobility-group all
display station roam-track <MAC>     # 看漫游轨迹卡在哪
```

**修法**：
```bash
[AC-wlan-view] mobility-group name mgl
 member ip 10.23.100.2               # 对端 AC IP 补全
quit
```

### 4.3 漫游后业务中断（IP 变了）

**根因**：STA 漫游到不同 AP 但业务 VLAN 不一致

**修法**：
```bash
# 确保漫游组内 AP 组的业务 VLAN 一致
display vap ssid <SSID>              # 查 service-vlan
```

---

## 五、信道冲突 / 同频干扰

### 5.1 2.4G 干扰严重

**排查**：
```bash
display radio all                    # 看每个 AP 信道
display channel all                  # 当前信道分布
```

**修法**：
```bash
[AC-wlan-view] ap-group name ap-group1
 radio 0
  calibrate auto-channel-select enable    # 自动选信道
  calibrate auto-txpower-select enable    # 自动调功率
 quit
[AC-wlan-view] calibrate enable schedule time 03:00:00   # 凌晨跑
```

### 5.2 5G DFS 信道不可用

**根因**：5G 部分信道（52-144）受雷达限制，AC 启用 DFS 检测后切换慢

**修法**：
```bash
[AC-wlan-view] radio-5g-profile name radio5g
 channel-set 149,153,157,161          # 用 UNII-3 信道，避 DFS
quit
```

---

## 六、CAPWAP 隧道异常

### 6.1 CAPWAP 隧道断开

**排查**：
```bash
display capwap link
display capwap configuration
display logbuffer | include CAPWAP
```

**常见原因**：
- AC 上 `capwap source interface` 改了
- AP 升级 / 重启
- 网络瞬断（keepalive 超时）

**修法**：
```bash
# 强制 AP 重连
[AC-wlan-view] ap-reset <ap-id>

# 调心跳参数
[AC] capwap echo interval 60
[AC] capwap echo timeout 6
```

### 6.2 CAPWAP DTLS 协商失败（V200R021C00+）

**修法**：
```bash
# 关闭 DTLS（不推荐，生产别用）
[AC] capwap dtls disable

# 或配置 PSK
[AC] capwap dtls authentication-mode psk
[AC] capwap dtls psk <password>

# AP 侧也要同步 PSK（一般自动同步）
```

---

## 七、Mesh 组网问题

### 7.1 Mesh 链路建立失败

**排查**：
```bash
display mesh-link all
display ap <ap-id> mesh neighbors    # 看 Mesh 邻居
```

**修法**：
- 确认 root AP 和 leaf AP 同 `mesh-id`
- 确认 `mesh-pass-phrase` 一致
- leaf AP 与 root AP 距离不能太远（RSSI > -75）

### 7.2 Mesh 链路抖动

**修法**：
```bash
[AC-wlan-view] mesh-profile name mesh-1
 mesh-backhaul rssi-threshold -70    # Mesh 后退阈值
 mesh-retry 3
quit
```

---

## 八、性能 / 容量问题

### 8.1 AP 上线数量达到上限

**排查**：
```bash
display ap license                  # 看 AP 授权数量
display ap all | count              # 在线 AP 数
```

**修法**：
- 购买 AP License
- 调整 AP 分布（加 AC）

### 8.2 单 AP 下 STA 太多

**修法**：
```bash
# 限制单 AP 最大 STA 数
[AC-wlan-view] ap-group name ap-group1
 sta-load-balance enable
 sta-load-balance threshold 30
quit

# 限制单 STA 带宽
[AC-wlan-view] traffic-profile name t1
 rate-limit client-up 5120
 rate-limit client-down 10240
quit
```

### 8.3 AC CPU / 内存高

**排查**：
```bash
display cpu-usage
display memory-usage
```

**修法**：
- 减少 AP 数（加 AC）
- 关闭不用的功能（如 SmartRadio）
- 升级 AC 硬件

---

## 九、升级 / 维护类

### 9.1 AP 固件升级

```bash
# 上传固件到 AC
<AC> ftp 10.23.100.50
ftp> get AirEngine9700S-S-V200R024C00SPC100.bin

# 升级 AP
[AC-wlan-view] ap firmware update ap-id 0 filename AirEngine9700S-S-V200R024C00SPC100.bin
```

### 9.2 AC 软件升级

```bash
# 上传 AC 系统软件
<AC> ftp 10.23.100.50
ftp> get AC-V200R024C00SPC100.cc

# 指定下次启动软件
<AC> startup system-software AC-V200R024C00SPC100.cc
<AC> reboot
```

### 9.3 备份 / 恢复

```bash
save                                # 保存当前配置

# 备份配置
<AC> ftp 10.23.100.50
ftp> put vrpcfg.zip

# 恢复配置
<AC> ftp 10.23.100.50
ftp> get vrpcfg.zip
<AC> startup saved-configuration vrpcfg.zip
<AC> reboot
```

---

## 十、运维必看（健康检查清单）

### 每日巡检
```bash
display ap all | include fault       # 看 fault AP 数
display station abnormal | count    # 异常 STA 数
display ap alarm active | count     # 当前告警数
display cpu-usage                    # AC CPU
display memory-usage                 # AC 内存
```

### 每周巡检
```bash
display ap offline-record            # AP 离线历史（一周）
display ap firmware version | include NOT   # 固件不一致 AP
display capwap link | include DOWN         # CAPWAP 链路 down 数
```

### 每月巡检
```bash
save                                # 保存当前配置
ftp 上传 vrpcfg.zip 到备份服务器       # 配置归档
display ap all | include nor | count # 在线 AP 比例（应 > 95%）
```

---

## 十一、命令汇总（排错一图流）

```
# 1. 看 AP 全状态
display ap all
display ap run-info <ap-id>
display ap alarm active

# 2. 看 CAPWAP 链路
display capwap link
display capwap configuration
display capwap tunnel

# 3. 看 VAP / STA
display vap ssid <SSID>
display vap all
display station ssid <SSID>
display station all
display station abnormal

# 4. 看射频
display radio all
display ap radio <ap-id>
display channel all

# 5. 看 Mesh
display mesh-link all

# 6. 看系统
display cpu-usage
display memory-usage
display version
display logbuffer
display alarm active
```

---

> **老胡注意**：以上命令**全部可在 hw_exec.py + Paramiko** 直接跑，**不需要进 console**——自动化巡检脚本直接接。