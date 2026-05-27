<div align="center">

<img src="https://img.shields.io/badge/SoulCraft-v3.0-6366f1?style=for-the-badge" alt="SoulCraft" />

<img src="https://img.shields.io/badge/sources-140%2B-22c55e?style=flat-square" alt="sources" />
<img src="https://img.shields.io/badge/license-MIT-f97316?style=flat-square" alt="license" />
<img src="https://img.shields.io/badge/platform-HanaAgent-8b5cf6?style=flat-square" alt="platform" />
<img src="https://img.shields.io/badge/language-中文-ef4444?style=flat-square" alt="chinese" />
<img src="https://img.shields.io/badge/PRs-welcome-0ea5e9?style=flat-square" alt="prs" />

<br />
<br />

<h1>SoulCraft（人格-skill）</h1>

<p>
  <em>从聊天记录中蒸馏一个人的完整人格 —— 不只是"ta是什么样的人"，更是"ta在什么情境下、对什么人、如何感受和表达"。</em>
</p>

</div>

---

## ✨ 这是什么

**SoulCraft（人格-skill）** 是一套从全量聊天记录中蒸馏人格的系统。与其他"性格分析"不同，它不是给一个人贴上"外向""温柔"这样的静态标签，而是捕捉 **if-then 行为模式** —— ta 在什么情境下、对什么人、表现出什么样的反应。

它融合了：

- 🧠 **CAPS 理论**作为核心支柱 —— 人格是情境-行为模式，不是静态标签
- 💗 **七情六欲**作为情感引擎 —— 情感和人格不分离（学界唯一的中式框架）
- 🔬 **六维操作框架**提供量化指标 —— 语言即人格指纹
- 🛠️ **Matt Pocock 工程纪律**确保质量 —— 无假设不提炼、证据驱动

每一条人格特征都有 **L1-L4 证据等级**标注，可追溯到聊天记录的原文。

> **"你能命名的，你才能控制"** —— Lisa Feldman Barrett

---

## 📦 三个版本

<table>
  <tr>
    <td align="center" width="33%">
      <h3>⚡ Lite</h3>
      <p><em>极简执行版</em></p>
      <a href="skills/distill-lite/SKILL.md">SKILL.md</a>
      <br />
      <sub>~6KB · ≥1000 条消息</sub>
      <br />
      <sub>快速上手 · 30 分钟出 persona</sub>
    </td>
    <td align="center" width="33%">
      <h3>🔬 Standard</h3>
      <p><em>标准分析版</em></p>
      <a href="skills/distill-standard/SKILL.md">SKILL.md</a>
      <br />
      <sub>~18KB · ≥5000 条消息</sub>
      <br />
      <sub>六维分析 · 七情六欲 · 关系动力学</sub>
      <br />
      <sub>还原度 ~90%</sub>
    </td>
    <td align="center" width="33%">
      <h3>📚 Full</h3>
      <p><em>完整研究版</em></p>
      <a href="skills/distill/SKILL.md">SKILL.md</a>
      <br />
      <sub>~79KB · ≥5000 条消息</sub>
      <br />
      <sub>140+ 学术来源 · 存在主义 · 会话分析</sub>
      <br />
      <sub>学术研究 · 框架迭代</sub>
    </td>
  </tr>
</table>

### 🤔 如何选择？

- **第一次用？** → [Lite](skills/distill-lite/SKILL.md)。3KB 核心流程，专注可执行。
- **有一条深关系想好好保存？** → [Standard](skills/distill-standard/SKILL.md)。六维分析 + 七情六欲 + 关系动力学。
- **想深入理解理论地基？** → [Full](skills/distill/SKILL.md)。140+ 学术来源完整引用。

---

## 🎯 核心能力

### ✅ 它做什么

| 能力 | 说明 |
|---|---|
| 🔤 **语言指纹** | 口头禅、标点模式、emoji 使用、方言、称呼演变、话轮转换 |
| 💗 **七情六欲** | 喜/怒/哀/惧/爱/恶/欲 × 眼/耳/鼻/舌/身/意 —— 42 个情感-感官节点 |
| 💔 **关系动力学** | Sternberg 爱情三角、Gottman 冲突四骑士、Duck 解体五阶段、Rusbult 投资模型 |
| 🛡️ **防御机制** | Vaillant 四级防御（成熟/神经症性/不成熟）+ DMRS 编码 |
| 📖 **叙事弧线** | McAdams 生命故事 —— ta 的人生是救赎型还是污染型？ |
| 🌱 **生命阶段** | Erikson 八阶段 + Arnett 成年初显 + Baltes SOC 模型 |
| 🌌 **存在性深度** | Yalom 四大关怀 + Frankl 意义意志 + SDT 自决理论 |

### ❌ 它不是

- 🔬 **临床诊断工具** —— 防御机制标注是人格特征识别，不是心理疾病判断
- 🎭 **操控工具** —— 不用于骚扰、挽回操控、情感施压、冒充
- 🪞 **完美的复刻** —— 蒸馏出的人格是"记忆中的ta"，诚实边界明确标注哪些维度证据不足
- 🤖 **替代真实关系** —— 这是一个保存记忆和研究人格的工具

---

## 🏗️ 架构

```
SoulCraft v3.0
│
├── 理论基础（六大支柱）
│   ├── CAPS 理论 · if-then 行为特征
│   ├── 七情六欲 · 情感-人格统一框架
│   ├── 三层人格模型 · 特质→适应→叙事
│   ├── 六维操作框架 · 语言即人格指纹
│   ├── 存在-积极双轴 · 欲与惧的深层动力
│   └── 工程纪律 · 无假设不提炼
│
├── Phase 0 · 入口分流
│   ├── her / bro / public / self 四通道
│   ├── 生命阶段锚定（Erikson + Arnett）
│   ├── 跨文化检测（华人本土心理学）
│   └── 蒸馏深度判定 + 目录创建
│
├── Phase 1 · 并行采集
│   ├── 聊天记录全量分析（统计→语言→情感→关系→证据）
│   ├── 防御机制 + 创伤触发词检测
│   ├── 多模态采集（语音/表情包/图片）
│   ├── 口述信息采集（七情故事 + 关系记忆）
│   └── 行为模式量化指标
│
├── Phase 2 · 提炼标注
│   ├── 语言指纹 + 七情六欲 + 关系记忆
│   ├── 防御机制 + 叙事弧线 + 心智模型
│   ├── L1-L4 证据分级标注
│   └── Matt 纪律：无假设不提炼
│
├── Phase 3 · 人格构建
│   ├── Layer 0 硬规则（immutableTraits + formalityBounds）
│   ├── Layer 1-4 完整人格分层
│   └── 矛盾记录 + 自我认知差异 + 去 AI 味
│
├── Phase 4 · 质量验证
│   ├── 反馈环路（5 条金标准测试）
│   ├── 已知/边缘/风格测试
│   └── 六维通过标准 + Matt 铁律
│
└── Phase 5 · 交付
    ├── 8 文件体系 + Handoff 文档
    ├── 一键评估报告
    └── 演化机制初始化
```

---

## 🚀 快速开始

### 安装

```bash
git clone https://github.com/Losii-L/SoulCraft.git
cp -r skills/* ~/.hanako/skills/
```

### 使用

在 HanaAgent 对话中：

```
蒸馏她 / 蒸馏他              → Lite 版（快速上手）
全量蒸馏 / 深度蒸馏          → Standard 版（深度分析）
```

然后按提示提供聊天记录导出文件和口述回忆。

### 推荐配套

| Skill | 作用 | 安装 |
|---|---|---|
| [qiqing-liuyu](https://github.com/Lniosy/qiqing-liuyu) | 七情六欲情感引擎 | `clawhub install qiqing-liuyu` |
| [nuwa-skill](https://github.com/alchaincyf/nuwa-skill) | 心智模型 + 决策启发式 | `clawhub install nuwa-skill` |

---

## 📂 产出物

一次完整蒸馏生成：

```
personas/{代号}/
│
├── SKILL.md              可独立运行的人格 Skill
├── persona.md            五层人格定义（七情六欲 + 防御 + 叙事弧线 + L1-L4）
├── memory.md             关系记忆（时间线 + 事件 + 冲突模式）
├── meta.json             元信息 + 证据统计 + 不可变边界
│
├── _handoff.md           60 秒速览（多 persona 互动交接）
├── _contradictions.md    人格内在矛盾记录
├── _evidence.md          证据溯源（每条特征 → 原文 → 置信度）
├── _changelog.md         完整迭代历史
│
└── sources/              原始素材
    ├── chats/
    └── photos/
```

---

## 🛡️ 安全与隐私

> ⚠️ 本框架处理极度敏感的个人数据。以下规则**不可妥协**。

1. 仅处理用户有权提供的素材
2. 生成文件中不出现真实姓名、地址、手机号等可识别信息
3. 所有产出物本地存储，不上传任何外部服务
4. 不用于操控、骚扰、挽回操控、情感施压、冒充
5. 创伤触发词仅标注关联，不推测原因
6. 所有推断（L3-L4）标注为推断

---

## 📖 理论基础

SoulCraft 的每一个操作维度都有对应的学术理论支撑：

| 支柱 | 核心理论 | 提供什么 |
|---|---|---|
| 🧠 **CAPS 理论** | Mischel & Shoda (1995) | 人格是 if-then 行为模式，不是静态标签 |
| 💗 **七情六欲** | 《礼记》+ 佛家六根 | 情感与人格不分离（学界唯一中式框架） |
| 🏛️ **三层人格模型** | McAdams (2001) | 特质 → 适应 → 叙事 |
| 🔬 **六维操作框架** | Pennebaker + Barrett + Vaillant + Gottman | 语言即人格指纹 |
| 🌌 **存在-积极双轴** | Frankl + Yalom + Seligman + SDT | 欲与惧的深层动力 |
| 🛠️ **工程纪律** | Matt Pocock diagnose/grill-me | 无假设不提炼 · 一次一个变量 · 证据环路 |

---

## 🙏 致谢

140+ 学术来源，横跨 AI、人格心理学、语言心理学、情绪研究、防御机制、关系科学、存在主义心理学、积极心理学、会话分析、跨文化心理学。

**AI 与计算** · PersonalityChat (EMNLP) · PersonaGym (EMNLP) · Synthius-Mem · EDGE-OPD · DPRF · APC Score (NeurIPS) · PDD (ICLR) · RPLA Survey

**人格心理** · CAPS (Mischel & Shoda) · Big Five · McAdams · Erikson · Arnett · Baltes

**语言心理** · Pennebaker LIWC · Sacks/Schegloff/Jefferson CA · Herring CMC · Ireland LSM

**情绪与防御** · Barrett · Gross · Kuppens · Vaillant 四级 · Perry DMRS

**关系科学** · Sternberg · Hazan-Shaver · Rusbult · Gottman · Duck · Altman-Taylor · McCullough

**存在与积极** · Frankl · Yalom · TMT · Seligman PERMA · VIA · PTG · SDT · Duckworth

**跨文化** · Markus & Kitayama · 黄光国 · 杨国枢

**工具** · [qiqing-liuyu](https://github.com/Lniosy/qiqing-liuyu) · [nuwa-skill](https://github.com/alchaincyf/nuwa-skill) · [mattpocock/skills](https://github.com/mattpocock/skills)

---

<div align="center">

**[⬆ 回到顶部](#-这是什么)**

<br />

<sub>MIT License · SoulCraft（人格-skill）· 用记忆搭建桥梁，但不替代真实的人</sub>

</div>
