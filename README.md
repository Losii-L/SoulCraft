# distill：广域全量人格蒸馏框架

<p align="center">
  <img src="https://img.shields.io/badge/version-3.0-blue" alt="version">
  <img src="https://img.shields.io/badge/sources-140%2B-green" alt="sources">
  <img src="https://img.shields.io/badge/license-MIT-orange" alt="license">
  <img src="https://img.shields.io/badge/platform-HanaAgent-purple" alt="platform">
</p>

> 从全量聊天记录中蒸馏一个人的完整人格——不只是"ta是什么样的人"，更是"ta在什么情境下、对什么人、如何感受和表达"。

**distill** 是一套基于 CAPS 理论（if-then 行为特征）的人格蒸馏系统。它融合了七情六欲情感框架、六维语言心理学操作指标和 Matt Pocock 工程纪律，能够从微信/QQ 聊天记录中还原一个人的语言指纹、情绪模式、关系动力学和叙事弧线。

每条人格特征都有 L1-L4 证据等级标注，可追溯到聊天记录的原文。

---

## 三个版本

| 版本 | 文件 | 适用场景 | 消息量需求 |
|---|---|---|---|
| **⚡ Lite（极简执行版）** | [`skills/distill-lite/SKILL.md`](skills/distill-lite/SKILL.md) | 快速上手、日常蒸馏 | ≥1000 条 |
| **🔬 Standard（标准分析版）** | [`skills/distill-standard/SKILL.md`](skills/distill-standard/SKILL.md) | 深度蒸馏、高精度复刻 | ≥5000 条 |
| **📚 Full（完整研究版）** | [`skills/distill/SKILL.md`](skills/distill/SKILL.md) | 学术研究、框架迭代 | ≥5000 条 |

### 如何选择？

- **第一次用？** → 从 Lite 开始。3KB 核心流程，30 分钟出 persona。
- **有一条深关系想好好保存？** → 用 Standard。六维分析 + 七情六欲 + 关系动力学，还原度 ~90%。
- **想深入理解这套框架的理论地基？** → 读 Full。140+ 学术来源的完整引用，从 CAPS 理论到存在主义心理学到会话分析。

---

## 核心能力

### 它做什么

- 从微信/QQ 聊天记录中提取**语言指纹**（口头禅、标点模式、emoji 使用、方言）
- 映射**七情六欲**（喜/怒/哀/惧/爱/恶/欲 + 眼/耳/鼻/舌/身/意）
- 分析**关系动力学**（Sternberg 爱情三角、Gottman 冲突四骑士、Duck 解体五阶段）
- 识别**防御机制**（Vaillant 四级：成熟/神经症性/不成熟/精神病性）
- 提取**叙事弧线**（McAdams：ta 的人生故事是救赎型还是污染型？）
- 生成可运行的人格 Skill 文件 + Handoff 文档 + 一键评估报告

### 它不做什么

- **不是临床诊断工具**。防御机制标注的是"人格特征识别"，不是心理疾病判断。
- **不是操控工具**。不用于骚扰、挽回操控、情感施压、冒充他人。
- **不是完美的复刻**。蒸馏出的人格是"记忆中的ta"，不是真实的ta。诚实边界明确标注哪些维度证据不足。

---

## 理论基础

distill 不是凭空设计的工程方案。每一个操作维度都有对应的学术理论支撑：

| 支柱 | 核心理论 | 提供什么 |
|---|---|---|
| **CAPS 理论** | Mischel & Shoda (1995) | 人格不是静态标签，是 if-then 行为模式 |
| **七情六欲** | 《礼记》+ 佛家六根 | 情感与人格不分离的统一框架 |
| **三层人格模型** | McAdams (2001) | 特质 → 适应 → 叙事 |
| **六维操作框架** | Pennebaker + Barrett + Vaillant + Gottman + McAdams + McLean | 语言即人格指纹 |
| **存在-积极双轴** | Frankl + Yalom + Seligman + SDT | "欲"与"惧"的深层动力 |
| **工程纪律** | Matt Pocock diagnose/grill-me | 无假设不提炼、一次一个变量、证据驱动环路 |

---

## 快速开始

### 安装

```bash
# 克隆仓库
git clone https://github.com/你的用户名/distill.git

# 复制到 HanaAgent skills 目录
cp -r skills/* ~/.hanako/skills/
```

### 使用

在 HanaAgent 对话中直接说：

```
"蒸馏她" 或 "蒸馏他" → 自动触发 Lite 版
"全量蒸馏" 或 "深度蒸馏" → 自动触发 Standard 版
```

然后按提示提供聊天记录导出文件和口述信息。

### 前置依赖（推荐）

- **[qiqing-liuyu](https://github.com/Lniosy/qiqing-liuyu)**：七情六欲情感引擎，增强蒸馏人格的情感表达真实性
- **[nuwa-skill](https://github.com/alchaincyf/nuwa-skill)**：女娲造人，提炼公众人物/思想家的心智模型和决策启发式

---

## 产出物

一次完整的蒸馏会生成以下文件：

```
personas/{代号}/
├── SKILL.md              # 可独立运行的人格 Skill
├── persona.md            # 五层人格定义（含七情六欲 + L1-L4标注）
├── memory.md             # 关系记忆（时间线 + 关键事件 + 冲突模式）
├── meta.json             # 元信息 + 证据统计 + 不可变边界
├── _handoff.md           # 60秒速览（多 persona 互动交接用）
├── _contradictions.md    # 人格内在矛盾记录
├── _evidence.md          # 每条特征的证据溯源
└── _changelog.md         # 完整迭代记录
```

---

## 安全与隐私

本框架处理的是极度敏感的个人数据。以下规则**不可妥协**：

1. 仅处理用户有权提供的素材
2. 生成文件中不出现真实姓名、地址、手机号等可识别信息
3. 所有产出物本地存储，不上传任何外部服务
4. 不用于操控、骚扰、挽回操控、情感施压、冒充
5. 创伤触发词仅标注关联，不推测原因
6. 所有推断（L3-L4）明确标注为推断

---

## 许可证

MIT License © 2025

本框架是开放的研究工具。欢迎贡献、修改和分发。请在衍生作品中保留出处和本安全声明。

---

## 致谢

本框架的构建过程中参考了 140+ 学术来源，包括但不限于：

**AI 与计算**：PersonalityChat (EMNLP 2023), PersonaGym (EMNLP 2025), Synthius-Mem, EDGE-OPD, DPRF, PDD (ICLR 2026), RPLA Survey, OpenCharacter, Orca

**人格心理学**：CAPS (Mischel & Shoda), Big Five, McAdams 三层模型, Erikson 八阶段, Arnett 成年初显, Baltes SOC

**语言心理学**：Pennebaker LIWC, Sacks/Schegloff/Jefferson CA, Herring CMC, Ireland LSM

**情绪与防御**：Barrett 情绪颗粒度, Gross 情绪调节, Kuppens 情绪动力学, Vaillant 四级防御, Perry DMRS

**关系科学**：Sternberg 爱情三角, Hazan-Shaver 成人依恋, Rusbult 投资模型, Gottman 四骑士, Duck 关系解体, Altman-Taylor 社会渗透, McCullough 宽恕

**存在与积极**：Frankl 意义治疗, Yalom 四大关怀, TMT 恐惧管理, Seligman PERMA, VIA 品格优势, PTG 创伤后成长, SDT 自决理论

**跨文化**：Markus & Kitayama 独立我/互依我, 黄光国 面子-关系-人情, 杨国枢 华人本土心理学

**工具与工程**：[qiqing-liuyu](https://github.com/Lniosy/qiqing-liuyu), [nuwa-skill](https://github.com/alchaincyf/nuwa-skill), [mattpocock/skills](https://github.com/mattpocock/skills)
