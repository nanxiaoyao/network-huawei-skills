# USG 安全策略巡检与排错指南

**适用版本**: USG6000E V600R007C20+

---

## 一、巡检命令清单

### 1.1 基础巡检（必做）

| 序号 | 命令 | 检查点 |
|------|------|--------|
| 1 | `display security-policy rule all` | 规则总数、enable 状态、动作分布 |
| 2 | `display policy default-action` | 默认动作必须为 deny（生产环境） |
| 3 | `display security-policy statistic` | 命中分布，发现"零命中"和"过热"规则 |
| 4 | `display zone` | 安全区域配置完整 |

### 1.2 详细巡检（推荐）

| 命令 | 关注点 |
|------|--------|
| `display security-policy rule all verbose` | 每条规则的完整配置 |
| `display security-policy group` | 策略组结构 |
| `display security-policy rule \| include disable` | 找出禁用的规则 |
| `display security-policy rule \| include any` | 找出过于宽泛的规则（含 any） |

### 1.3 安全审计（深度）

| 命令 | 用途 |
|------|------|
| `display security-policy rule source any destination any` | 极宽规则（高风险） |
| `display security-policy rule action permit` | 所有放通规则 |
| `display logbuffer \| include POLICY` | 策略相关日志 |
| `display firewall session table verbose` | 当前会话与策略关联 |

---

## 二、健康判定标准

### 2.1 规则数量

| 平台 | 健康 | 警告 | 异常 |
|------|------|------|------|
| USG6300E | <500 | 500-1000 | >1000 |
| USG6500E/6600E | <2000 | 2000-5000 | >5000 |
| USG6680E+ | <10000 | 10000-20000 | >20000 |

### 2.2 默认动作

| 状态 | 评级 |
|------|------|
| `default action deny` | ✓ 健康 |
| `default action permit` | ✗ 异常（生产环境严禁） |

### 2.3 规则命中分布

| 命中状态 | 评级 | 处理建议 |
|----------|------|----------|
| 全部规则有合理命中 | ✓ 健康 | — |
| 5-20% 规则零命中 | ⚠ 警告 | 评估是否冗余，考虑删除 |
| >20% 规则零命中 | ✗ 异常 | 大量冗余，必须梳理 |
| 单条规则命中占比 >80% | ⚠ 警告 | 可能过于宽泛，需细化 |

### 2.4 规则风险等级

| 风险特征 | 评级 |
|---------|------|
| `source any` + `destination any` + `service any` + `action permit` | ✗ 高危 |
| `service any` + `action permit`（限定区域和地址） | ⚠ 中危 |
| 明确五元组 + `action permit` | ✓ 低危 |
| 任意 `action deny` 规则 | ✓ 安全 |

---

## 三、典型排错场景

### 场景 1：流量被意外拦截

**症状**: 业务报"连不通"，确认对端正常。

**排错步骤**:

```
# 1. 找出实际命中的规则（按五元组查询）
display security-policy rule source 192.168.1.10 destination 10.1.1.100 protocol tcp destination-port 80

# 2. 如果命中 deny 规则 → 检查规则顺序
display security-policy rule all

# 3. 如果未命中任何规则，检查默认动作
display policy default-action

# 4. 查看实际会话
display firewall session table source 192.168.1.10

# 5. 查看策略日志（需先开启 policy logging）
display logbuffer | include POLICY
```

**常见原因**:
- 规则顺序错误，上方 deny 优先命中
- 默认动作是 deny，缺少对应放通规则
- zone 配置错误，流量未进入预期区域

### 场景 2：策略配置后仍不通

**症状**: 已新增 permit 规则，但流量仍不通。

**排错步骤**:

```
# 1. 确认规则已 enable
display security-policy rule name <rule-name>
# 检查输出中的 "Status: enable"

# 2. 确认规则在 deny 规则上方
display security-policy rule all
# 按顺序检查

# 3. 查看命中计数
display security-policy statistic | include <rule-name>
# Hit count = 0 说明流量没匹配上
```

**常见原因**:
- 规则创建后没敲 `enable`
- 规则顺序在 deny 后面
- zone 名拼错，匹配条件不对

### 场景 3：策略命中但流量仍异常

**症状**: 规则命中数正常，但应用层不通。

**排错步骤**:

```
# 1. 查看会话状态
display firewall session table verbose | include <ip>

# 2. 检查会话是否引用了 profile
display security-policy rule name <name>
# 看是否有 profile（IPS/AV 可能 reset 连接）

# 3. 查看 IPS/AV 阻断日志
display logbuffer | include IPS
display logbuffer | include AV

# 4. 检查 NAT 是否正确转换
display nat-policy rule all
display firewall session table verbose
```

**常见原因**:
- 引用的 IPS/AV profile 把流量阻断了
- NAT 未配置或地址转换异常
- 双向流量回程没匹配（路由问题）

---

## 四、策略优化建议

### 4.1 定期清理

| 周期 | 动作 |
|------|------|
| 每周 | 查看零命中规则，确认是否可删除 |
| 每月 | 检查重复规则、合并相似规则 |
| 每季度 | 全量梳理策略组结构 |
| 每年 | 安全审计，确认所有 permit 仍合理 |

### 4.2 命名规范建议

```
<方向>_<目的>_<动作>
trust_to_dmz_web_allow
untrust_to_dmz_block_attack
internal_to_internet_office_allow
```

### 4.3 策略组使用建议

按业务/部门分组：
```
group name finance_dept
group name rd_dept
group name guest_network
group name production_servers
group name web_dmz
```

---

## 五、生成巡检报告模板

```markdown
# {{FW名称}} 安全策略巡检报告

**巡检时间**: YYYY-MM-DD HH:MM
**设备**: {{hostname}} ({{model}})
**版本**: V600R007C20

## 1. 概览
- 总规则数: X
- enable 规则: X / disable 规则: X
- permit 规则: X / deny 规则: X
- 策略组数: X
- 默认动作: deny/permit ✓/✗

## 2. 规则命中分析
- Top 10 命中规则: [表格]
- 零命中规则数: X（X%）
- 零命中规则列表: [表格]

## 3. 风险规则
- "any source + any dest + permit" 规则: [列表]
- "service any + permit" 规则: [列表]

## 4. 配置缺陷
- 未开启 logging 的 permit 规则: [列表]
- 未配置描述的规则: [数量]
- 命名不规范的规则: [列表]

## 5. 建议
- [优先级] [建议项]
```

---

## 六、相关参考

- **命令完整速查**: `references/security-policy-commands.md`
- **主 SKILL**: `SKILL.md`
- **关联巡检**: `health-check/` 综合体检会调用本巡检
- **产品文档**: `refs/usg6000e-v600r007/cli/display_security-policy.html`
