<div align="center">

# xhs-mbti-skill

### 从对话证据出发，生成可解释、可修正的人格画像

不是急着给你贴四个字母，而是告诉你：**为什么这样判断、哪里证据不足、什么可能只是情境影响。**

[![Agent Skill](https://img.shields.io/badge/Agent-Skill-6C5CE7)](./xhs-mbti-skill/SKILL.md)
[![Language](https://img.shields.io/badge/Language-中文%20%7C%20English-0984E3)](./README_EN.md)
[![Big Five](https://img.shields.io/badge/Core-Big%20Five-00B894)](https://ipip.ori.org/)
[![IPIP-50](https://img.shields.io/badge/Questionnaire-IPIP--50-E17055)](https://ipip.ori.org/New_IPIP-50-item-scale.htm)
[![Safety](https://img.shields.io/badge/Use-Non--diagnostic-636E72)](#安全与隐私)

**简体中文** · [English](./README_EN.md)

</div>

`xhs-mbti-skill` 是一个面向 Codex、Claude Code 及其他 Agent 客户端的人格画像 Skill。它从用户授权的对话片段中提取行为证据，区分情境、角色、短期状态与长期特质，生成可审计、可更新的 Big Five 画像。

当用户明确要求时，它也可以给出一个**非官方的 MBTI 风格四字母近似**；证据不足的字母会用 `X` 保留，不强行定型。

> [!IMPORTANT]
> 这是自我理解与反思工具，不是心理诊断、官方 MBTI 测评或高风险决策工具。

## 真实运行效果

下面的演示来自一次中文前向测试，输入为虚构样例，不包含真实用户隐私。

![中文对话人格画像演示](./assets/demo-zh-profile.png)

![可审计证据链与结构化输出演示](./assets/demo-zh-evidence.png)

## 30 秒开始

### Codex

```bash
git clone https://github.com/jasonshrepo/xhs-mbti-skill.git
mkdir -p ~/.codex/skills
cp -R xhs-mbti-skill/xhs-mbti-skill ~/.codex/skills/
```

重启或重新加载 Codex 后，直接用中文说：

```text
Use $xhs-mbti-skill.

请根据下面这些我授权使用的对话片段，用中文生成谨慎的人格画像。
请区分行为、情境、角色、短期状态和长期特质；
列出支持证据、反证、缺失证据和其他可能解释。
最后给出一个非官方四字母近似；无法判断的字母请使用 X。

对话片段：
1. 面对新项目时，我会先自己研究，建立框架后再找人讨论。
2. 看到一个具体功能时，我常会继续想它背后的趋势和产品机会。
3. 我做决策时会优先看可行性、成本、风险和是否能被验证。
4. 我习惯把事情拆成阶段、优先级和验收标准。
```

### Claude Code 或其他 Agent

将完整的 `xhs-mbti-skill/` 安装目录复制到对应的 Skills 目录，例如 `~/.claude/skills/`。不要只复制 `SKILL.md`；JSON Schema 是持久化人格画像的输出契约。

## 它会输出什么

| 输出 | 用途 |
|---|---|
| Big Five 维度估计 | 连续、可修正的人格倾向，不强行分类 |
| 置信度 | 区分“有迹象”和“已有跨情境证据” |
| 证据与反证 | 让每个结论可回溯、可质疑 |
| 缺失证据 | 明确哪些问题还不能判断 |
| IPIP-50 原始分 | 可选的公有领域 Big Five 自评基线 |
| MBTI 风格近似 | 仅在明确请求时提供，非官方且允许 `X` |
| JSON 画像 | 依据 Schema 生成，方便保存、更新与对比 |

## 工作原理

```text
用户授权的对话 / IPIP-50 回答
                 ↓
行为 → 情境 → 角色 → 可能的短期状态 → 谨慎的特质假设
                 ↓
       支持证据 + 反证 + 缺失证据
                 ↓
      可读报告 + 可验证 JSON 画像
```

## 仓库结构

```text
xhs-mbti-skill/
├── README.md
├── README_EN.md
├── assets/
│   ├── demo-zh-profile.png
│   └── demo-zh-evidence.png
└── xhs-mbti-skill/
    ├── SKILL.md
    └── personality-profile.schema.json
```

## 安全与隐私

- 只分析用户当前提供或明确授权的材料。
- 不默认搜索无关历史对话，不未经许可持久化画像。
- 不推断精神疾病、智力、诚信度、受保护属性、可雇佣性或关系匹配度。
- 不用于招聘、信贷、保险、医疗、法律、录取或其他高风险决策。
- 允许用户更正或移除证据，并随时降低置信度。

## 科学基础与来源

底层人格骨架采用 Big Five。可选问卷为 **Goldberg (1992) Big-Five factor markers 的 50 题 IPIP 表达**：

- [IPIP 50 题量表](https://ipip.ori.org/New_IPIP-50-item-scale.htm)
- [IPIP 评分说明](https://ipip.ori.org/newScoringInstructions.htm)
- [IPIP 公有领域授权说明](https://ipip.ori.org/newPermission.htm)

本仓库不包含或复制受限制的 MBTI 或 HEXACO-PI-R 官方问卷，不声称与相关机构关联或等价。本仓库暂未对整体代码和文档声明统一软件许可；IPIP 公有领域说明仅适用于明确标识的问卷材料。

## 为什么名字里有 MBTI？

MBTI 四字母易于理解和传播，但这个 Skill 不把四字母当作底层测量模型。它使用 Big Five 和可审计证据作为核心，仅在用户明确要求时才生成低或中置信度的 MBTI 风格近似。
