<div align="center">

# xhs-mbti-skill

### Explainable, revisable personality profiles from conversation evidence

Not just four letters: show **why a pattern is plausible, what evidence is missing, and what may be context-dependent.**

[![Agent Skill](https://img.shields.io/badge/Agent-Skill-6C5CE7)](./xhs-mbti-skill/SKILL.md)
[![Language](https://img.shields.io/badge/Language-中文%20%7C%20English-0984E3)](./README.md)
[![Big Five](https://img.shields.io/badge/Core-Big%20Five-00B894)](https://ipip.ori.org/)
[![IPIP-50](https://img.shields.io/badge/Questionnaire-IPIP--50-E17055)](https://ipip.ori.org/New_IPIP-50-item-scale.htm)
[![Safety](https://img.shields.io/badge/Use-Non--diagnostic-636E72)](#safety-and-privacy)

[简体中文](./README.md) · **English**

</div>

`xhs-mbti-skill` is an Agent Skill for Codex, Claude Code, and compatible clients. It extracts behavioral evidence only from user-authorized conversation excerpts, separates context, role, temporary state, and trait hypotheses, and produces an auditable Big Five profile.

When explicitly requested, it can also provide an **informal MBTI-style four-letter approximation**. Unsupported letters remain `X`; the skill does not force a type.

> [!IMPORTANT]
> This is a self-reflection tool, not a diagnosis, an official MBTI assessment, or a high-stakes decision system.

## Chinese demo

These screenshots come from a Chinese forward test with fictional input. They contain no real user data.

![Chinese personality-profile demo](./assets/demo-zh-profile.png)

![Auditable evidence-chain and structured-output demo](./assets/demo-zh-evidence.png)

## Quick start

### Codex

```bash
git clone https://github.com/jasonshrepo/xhs-mbti-skill.git
mkdir -p ~/.codex/skills
cp -R xhs-mbti-skill/xhs-mbti-skill ~/.codex/skills/
```

Restart or reload Codex, then try:

```text
Use $xhs-mbti-skill.

Use only the conversation excerpts I provide below. Build a cautious personality profile,
separate behavior, context, role, temporary state, and trait hypotheses, and show supporting
evidence, counterevidence, missing evidence, and alternative explanations. Reply in English.
Finally, provide an informal four-letter approximation; use X for unsupported letters.
```

Chinese prompts and reports are supported directly. The complete copy-and-run Chinese demo is in the [default Chinese README](./README.md#30-秒开始).

### Claude Code and other agents

Copy the complete `xhs-mbti-skill/` installable folder into the client's Skills directory, such as `~/.claude/skills/`. Keep `SKILL.md` and `personality-profile.schema.json` together.

## What it produces

| Output | Purpose |
|---|---|
| Big Five estimates | Revisable tendencies instead of forced categories |
| Confidence | Separates weak signals from cross-context evidence |
| Evidence and counterevidence | Makes every conclusion auditable |
| Missing evidence | States what cannot yet be concluded |
| IPIP-50 raw scores | Optional public-domain self-report baseline |
| MBTI-style approximation | Only on request, informal, and allows `X` |
| JSON profile | Schema-governed output for saving, comparing, and updating |

## How it works

```text
Authorized conversation / IPIP-50 responses
                    ↓
behavior → context → role → possible temporary state → cautious trait hypothesis
                    ↓
     supporting evidence + counterevidence + missing evidence
                    ↓
          readable report + validated JSON profile
```

## Repository layout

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

## Safety and privacy

- Analyze only material supplied or explicitly authorized by the user.
- Do not silently search unrelated history or persist a profile without permission.
- Do not infer disorders, intelligence, honesty, protected attributes, employability, or relationship compatibility.
- Do not use the profile for hiring, credit, insurance, healthcare, legal, admissions, or other high-stakes decisions.
- Let users correct or remove evidence and lower confidence whenever warranted.

## Scientific basis and provenance

The underlying profile uses Big Five dimensions. The optional questionnaire is the **50-item IPIP representation of Goldberg (1992) Big-Five factor markers**:

- [IPIP 50-item scale](https://ipip.ori.org/New_IPIP-50-item-scale.htm)
- [IPIP scoring instructions](https://ipip.ori.org/newScoringInstructions.htm)
- [IPIP public-domain permission statement](https://ipip.ori.org/newPermission.htm)

This repository does not include restricted official MBTI or HEXACO-PI-R instruments and does not claim affiliation or equivalence. No blanket software license is asserted for the whole repository; the IPIP public-domain statement applies only to the identified questionnaire material.

## Why is MBTI in the name?

Four-letter types are accessible and widely understood, but they are not the skill's measurement foundation. Big Five dimensions and auditable evidence remain primary; an MBTI-style approximation is generated only when explicitly requested and is limited to low or medium confidence.
