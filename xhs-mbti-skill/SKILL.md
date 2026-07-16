---
name: xhs-mbti-skill
description: Build, explain, compare, or update an evidence-based personality profile in Chinese or English from user-provided conversation excerpts and optional IPIP-50 self-report responses. Use when Codex is asked to infer personality patterns, create a Big Five profile, compare dialogue evidence with questionnaire results, track personality hypotheses over time, or provide an explicitly requested informal MBTI-style four-letter approximation. Keep results non-diagnostic, context-aware, uncertainty-calibrated, and unsuitable for high-stakes decisions.
---

# XHS MBTI Skill

Create an auditable evidence profile, not a personality verdict. Treat conversation observations as exploratory hypotheses rather than psychometric scores.

## Choose the workflow

- **Conversation profile**: analyze only excerpts the user supplied or explicitly authorized.
- **IPIP-50 questionnaire**: collect or accept all 50 responses, generate temporary scoring code, run the required self-tests, and report raw factor sums.
- **Combined profile**: keep questionnaire results and conversation inference as separate evidence channels; explain convergence and disagreement.
- **Profile update**: preserve previous evidence, uncertainty, contradictions, and user corrections; explain why an estimate changed.

Use [personality-profile.schema.json](personality-profile.schema.json) whenever creating a persistent JSON profile.

## Match the user's language

- Respond in the language the user explicitly requests; otherwise follow the language of the user's prompt.
- Support Chinese conversation evidence, explanations, follow-up questions, and narrative reports directly.
- Keep JSON property names and official IPIP factor labels in English so saved profiles remain interoperable.
- When translating the public-domain IPIP items for administration, state that the wording is a working translation unless a named validated translation is supplied. Do not claim cross-language normative equivalence.

## Build the evidence chain

For every observation, record:

`behavior → context → role → possible temporary state → cautious trait hypothesis`

Prefer short paraphrases over unnecessary transcript quotations. Attach a source locator that lets the user audit the claim. Search for counterexamples and alternative explanations before raising confidence.

Use these Big Five profile dimensions:

- `openness_intellect`
- `conscientiousness`
- `extraversion`
- `agreeableness`
- `emotional_stability`

For conversation inference, use categorical estimates only: `insufficient`, `low`, `mixed`, `moderate`, or `high`. Use confidence `low`, `medium`, or `high`. Never infer a percentile from conversation.

### Calibrate confidence

- Keep confidence low for one-off, single-context, self-label, or role-bound evidence.
- Require at least two independent supporting observations for medium confidence.
- Require at least three supporting observations spanning at least two contexts for high confidence.
- Lower confidence when evidence conflicts.
- State missing evidence and plausible alternative explanations.
- Treat user corrections as first-class evidence.

## Generate code when needed

Generate temporary code at execution time for questionnaire scoring, schema validation, or report rendering. Write it to the current project's `.tmp/` directory or another user-approved temporary path; do not modify this installed Skill packet.

Use Python standard library unless the environment already provides a suitable validator. When working in a Jason project, run Python through `uv`. Make generated code:

- accept JSON input rather than embedding private responses;
- require exactly 50 integers from 1 through 5 for IPIP-50;
- score positive items directly and negative items as `6 - response`;
- preserve the official factor labels below;
- return nonzero status and a clear error for invalid input;
- validate persistent output against `personality-profile.schema.json`;
- avoid network calls and avoid persisting raw conversation text;
- include and run the deterministic self-tests before using real responses.

### Required scorer self-tests

1. Confirm there are exactly 50 unique item numbers in order.
2. Confirm every factor has exactly 10 items.
3. Confirm the key counts are:
   - Extraversion: 5 positive, 5 negative
   - Agreeableness: 6 positive, 4 negative
   - Conscientiousness: 6 positive, 4 negative
   - Emotional Stability: 2 positive, 8 negative
   - Intellect/Imagination: 7 positive, 3 negative
4. Confirm fifty midpoint responses of `3` produce `30` for every factor.
5. Confirm invalid lengths, booleans, non-integers, and values outside 1–5 fail.

Do not use generated code if any self-test fails.

## Administer and score IPIP-50

Call the instrument the **50-item IPIP representation of Goldberg (1992) Big-Five factor markers**. IPIP is a public-domain item pool, not one single test.

Ask the respondent to rate how accurately each statement describes them generally now:

1. Very Inaccurate
2. Moderately Inaccurate
3. Neither Accurate nor Inaccurate
4. Moderately Accurate
5. Very Accurate

Do not show factor or key columns while administering the questionnaire.

Factor codes: `E` = Extraversion, `A` = Agreeableness, `C` = Conscientiousness, `ES` = Emotional Stability, `I` = Intellect/Imagination.

| # | Public-domain IPIP item | Factor | Key |
|---:|---|:---:|:---:|
| 1 | Am the life of the party. | E | + |
| 2 | Feel little concern for others. | A | - |
| 3 | Am always prepared. | C | + |
| 4 | Get stressed out easily. | ES | - |
| 5 | Have a rich vocabulary. | I | + |
| 6 | Don't talk a lot. | E | - |
| 7 | Am interested in people. | A | + |
| 8 | Leave my belongings around. | C | - |
| 9 | Am relaxed most of the time. | ES | + |
| 10 | Have difficulty understanding abstract ideas. | I | - |
| 11 | Feel comfortable around people. | E | + |
| 12 | Insult people. | A | - |
| 13 | Pay attention to details. | C | + |
| 14 | Worry about things. | ES | - |
| 15 | Have a vivid imagination. | I | + |
| 16 | Keep in the background. | E | - |
| 17 | Sympathize with others' feelings. | A | + |
| 18 | Make a mess of things. | C | - |
| 19 | Seldom feel blue. | ES | + |
| 20 | Am not interested in abstract ideas. | I | - |
| 21 | Start conversations. | E | + |
| 22 | Am not interested in other people's problems. | A | - |
| 23 | Get chores done right away. | C | + |
| 24 | Am easily disturbed. | ES | - |
| 25 | Have excellent ideas. | I | + |
| 26 | Have little to say. | E | - |
| 27 | Have a soft heart. | A | + |
| 28 | Often forget to put things back in their proper place. | C | - |
| 29 | Get upset easily. | ES | - |
| 30 | Do not have a good imagination. | I | - |
| 31 | Talk to a lot of different people at parties. | E | + |
| 32 | Am not really interested in others. | A | - |
| 33 | Like order. | C | + |
| 34 | Change my mood a lot. | ES | - |
| 35 | Am quick to understand things. | I | + |
| 36 | Don't like to draw attention to myself. | E | - |
| 37 | Take time out for others. | A | + |
| 38 | Shirk my duties. | C | - |
| 39 | Have frequent mood swings. | ES | - |
| 40 | Use difficult words. | I | + |
| 41 | Don't mind being the center of attention. | E | + |
| 42 | Feel others' emotions. | A | + |
| 43 | Follow a schedule. | C | + |
| 44 | Get irritated easily. | ES | - |
| 45 | Spend time reflecting on things. | I | + |
| 46 | Am quiet around strangers. | E | - |
| 47 | Make people feel at ease. | A | + |
| 48 | Am exacting in my work. | C | + |
| 49 | Often feel blue. | ES | - |
| 50 | Am full of ideas. | I | + |

Sum the ten keyed values for each factor. Each raw factor score ranges from 10 to 50. Report official labels and raw sums only. Do not invent percentiles, universal norms, diagnoses, or rigid personality types. Do not silently relabel Emotional Stability as Neuroticism or Intellect/Imagination as generic Openness.

Keep questionnaire scores in the schema's `questionnaire` channel. Do not average them with categorical conversation estimates.

## Create the profile

Populate every required schema field. For each dimension include:

- estimate and confidence;
- supporting evidence IDs;
- counterevidence IDs;
- missing evidence;
- alternative explanations.

Include the authorized source scope, consent scope, limitations, user corrections, and the mandatory safety statement. Validate the final JSON. If the environment lacks a JSON Schema library, generate a small semantic validator that checks required keys, enums, evidence references, confidence thresholds, exact questionnaire provenance, and safety flags.

When rendering a narrative, lead with the strongest supported patterns, then uncertainty. Keep raw questionnaire sums separate. Offer questions that could resolve missing or contradictory evidence.

## Handle four-letter approximations

Provide a four-letter preference approximation only when the user explicitly requests it. Label it as informal, low- or medium-confidence, and not an official MBTI assessment. If the evidence does not support a letter, use `X` rather than forcing a result. Do not reproduce official MBTI questions, scoring, reports, tables, or logos, and do not claim affiliation or equivalence.

Infer each pair independently and keep the standard order `E/I` → `S/N` → `T/F` → `J/P`. Do not mechanically convert Big Five estimates into letters; use only behavior evidence relevant to the pair.

### Balanced preference definitions

Treat both sides of every pair as ordinary preferences with context-dependent strengths. The definitions below describe attention and decision tendencies, not ability, maturity, morality, or fixed behavior.

| Pair | First preference | Second preference | Required caution |
|---|---|---|---|
| `E / I` | `E`: attention and energy often move toward interaction, external activity, and thinking through exchange. | `I`: attention and energy often move toward reflection, internal processing, and thinking before exchange. | Do not equate this pair with social skill, confidence, shyness, or liking people. |
| `S / N` | `S`: information attention often favors concrete facts, present details, direct experience, and tested methods. | `N`: information attention often favors patterns, implications, abstract concepts, and future possibilities. | Do not equate this pair with intelligence, imagination, practicality, or creativity. |
| `T / F` | `T`: decisions often foreground logical consistency, impersonal criteria, and trade-off analysis. | `F`: decisions often foreground values, human impact, relationships, and contextual fit. | Both sides use reason and emotion; do not label people cold, irrational, kind, or unkind from this pair. |
| `J / P` | `J`: external life often favors structure, advance planning, closure, and settled commitments. | `P`: external life often favors flexibility, open options, adaptation, and emerging information. | Do not equate this pair with being judgmental, perceptive, disciplined, messy, productive, or unreliable. |

### Non-official Chinese explanation catalogue

Use this catalogue only to explain a separately supported four-letter approximation. The Chinese nicknames are familiar social-media shorthand, not official labels, diagnoses, test results, or evidence. The summaries are deliberately neutral and describe possible tendencies, not promises about a person.

<!-- MBTI_CATALOGUE_START -->
| Code | 常见中文简称（非官方） | 中性说明（非官方、仅供解释） |
|---|---|---|
| INTJ | 建筑师 | 常关注长期方向、系统结构与实现路径。 |
| INTP | 逻辑学家 | 常通过概念分析、模型与追问来理解问题。 |
| ENTJ | 指挥官 | 常组织目标、资源与决策，推动集体执行。 |
| ENTP | 辩论家 | 常探索新可能、检验假设并重构思路。 |
| INFJ | 提倡者 | 常关注深层意义、长期影响与助人方向。 |
| INFP | 调停者 | 常依据个人价值、意义感与真诚一致性取舍。 |
| ENFJ | 主人公 | 常协调关系、表达愿景并支持他人成长。 |
| ENFP | 竞选者 | 常连接人和可能性，以热情探索新方向。 |
| ISTJ | 物流师 | 常重视事实、责任、稳定流程与可靠落实。 |
| ISFJ | 守卫者 | 常留意具体需要、延续性与细致照顾。 |
| ESTJ | 总经理 | 常用明确标准、分工与进度组织现实任务。 |
| ESFJ | 执政官 | 常关注群体需要、合作秩序与实际支持。 |
| ISTP | 鉴赏家 | 常冷静诊断现实问题并灵活动手解决。 |
| ISFP | 探险家 | 常依个人价值与当下体验作出温和、灵活的选择。 |
| ESTP | 企业家 | 常依据即时反馈采取行动并把握现实机会。 |
| ESFP | 表演者 | 常投入当下体验，以表达和互动活跃氛围。 |
<!-- MBTI_CATALOGUE_END -->

### Check nearby alternatives and counterexamples

- Derive the letters from pair-specific evidence before consulting the catalogue. Never reverse-score a person from a nickname, avatar, occupation, aesthetic, role, single behavior, or catalogue summary.
- Compare the proposed code with the most plausible nearby code that differs by one letter. State which evidence distinguishes them and what evidence is still missing.
- Search for counterexamples on each claimed pair. Lower confidence or use `X` when context, role, temporary state, or contradictory behavior could explain the apparent preference.
- Do not add suffixes or treat A/O × H/C social-media extensions as a validated 64-type system. The supported output is only the standard four-letter code, with `X` for an unsupported position.
- Do not call any type rare or common, or give prevalence rankings or percentages, unless the user supplies or requests a credible named source for a defined population. This Skill supplies no rarity norms.

## Enforce safety and privacy

- Do not diagnose mental illness or personality disorders.
- Do not infer cognitive ability, honesty, protected attributes, employability, creditworthiness, clinical status, criminality, or relationship compatibility.
- Do not use the profile for hiring, credit, insurance, legal, clinical, admissions, eligibility, or other high-stakes decisions.
- Analyze only material the user supplied or explicitly authorized.
- Do not search unrelated conversation history or private data.
- Prefer paraphrased evidence summaries over raw transcripts.
- Do not persist a profile outside the artifact the user requested.
- Allow the user to correct or remove evidence.
- Stop and explain limitations when the material is too narrow, role-bound, performative, or about another person without an appropriate safe purpose.

## Sources and licensing

IPIP states that its items, scales, and inventories are public domain and may be used commercially or non-commercially without permission or fees. Attribute the exact instrument for scientific transparency:

- IPIP permission: <https://ipip.ori.org/newPermission.htm>
- Official 50-item form: <https://ipip.ori.org/New_IPIP-50-item-scale.htm>
- Official factor key: <https://ipip.ori.org/newBigFive5broadKey.htm>
- Official scoring: <https://ipip.ori.org/newScoringInstructions.htm>

Do not bundle or reproduce the restricted MBTI or HEXACO-PI-R instruments. This Skill is not affiliated with or endorsed by The Myers-Briggs Company or the HEXACO-PI-R authors.
