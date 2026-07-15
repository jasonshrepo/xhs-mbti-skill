# Build Personality Profile Skill

Build an evidence-based, revisable personality profile from user-authorized conversation excerpts, with an optional public-domain IPIP-50 questionnaire baseline.

The skill separates observed behavior from context, role, temporary state, and cautious trait hypotheses. It records supporting evidence, counterevidence, missing evidence, alternative explanations, confidence, and user corrections instead of presenting personality labels as facts.

## Repository layout

```text
build-personality-profile-skill/
├── README.md
└── build-personality-profile/
    ├── SKILL.md
    └── personality-profile.schema.json
```

`build-personality-profile/` is the installable skill folder. `SKILL.md` contains the workflow, questionnaire key, scoring rules, and safety requirements. `personality-profile.schema.json` defines the machine-readable profile contract.

## Install

Copy the entire `build-personality-profile/` folder into the skills directory used by your AI coding agent. For Codex, that is commonly:

```text
~/.codex/skills/build-personality-profile/
```

Keep `SKILL.md` and `personality-profile.schema.json` together in that folder. Restart or reload the agent if it does not discover newly installed skills automatically.

## Example requests

- "Build a cautious Big Five profile from these conversation excerpts."
- "Compare my questionnaire result with the behavioral evidence in this chat."
- "Update my existing personality profile using this new evidence and my corrections."
- "Give me an informal four-letter approximation, but mark unsupported letters as X."

The AI may write temporary scoring or validation code when needed. Generated code is not part of this repository and must run the self-checks specified in `SKILL.md`.

## Boundaries

This skill is non-diagnostic and must not be used for employment, education admissions, credit, insurance, healthcare, legal decisions, or other high-stakes judgments. It must not infer mental disorders, intelligence, honesty, protected attributes, employability, clinical status, or relationship compatibility.

Only analyze material the user has authorized for the current task. Do not silently search unrelated conversation history or persist a profile without permission.

## Questionnaire provenance

The optional questionnaire is the public-domain 50-item IPIP representation of Goldberg's Big-Five factor markers. See the [IPIP scale page](https://ipip.ori.org/New_IPIP-50-item-scale.htm) and [IPIP permission statement](https://ipip.ori.org/newPermission.htm).

The repository does not include or reproduce proprietary MBTI or HEXACO instruments. No blanket software license is asserted for the repository; the IPIP provenance above applies to the identified questionnaire material.
