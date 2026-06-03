# Skill Review Gate

`skill-review-gate` is a Codex skill review gate for people who create or maintain Codex skills.

It applies `skill-creator` review principles to an existing skill, then proposes a minimal change plan before editing any files. It is intended to be used after drafting, updating, or finishing a skill, and whenever you want a focused review of trigger accuracy, progressive disclosure, workflow executability, resource split, validation, and misuse risk.

## What it does

- Uses `skill-creator` as the review standard.
- Reviews the current skill before making changes.
- Reports findings as `must change`, `recommended`, and `can keep`.
- Proposes the smallest practical change plan.
- Waits for explicit confirmation before editing the target skill.
- Validates the changed skill after confirmed edits.

## Repository layout

```text
skill-review-gate/
├── SKILL.md
└── agents/
    └── openai.yaml
```

Only the `skill-review-gate/` directory is the installable Codex skill. This README is for GitHub documentation.

## Installation

Clone this repository, then copy the skill directory into your Codex skills folder:

```bash
mkdir -p ~/.codex/skills
cp -R skill-review-gate ~/.codex/skills/
```

Or, if you cloned the repository into another location:

```bash
cp -R /path/to/skill-review-gate/skill-review-gate ~/.codex/skills/
```

Restart or open a new Codex conversation so the skill list can refresh.

## Usage

Use the skill explicitly:

```text
Use $skill-review-gate to review the current skill with skill-creator and propose a minimal change plan before editing.
```

Chinese prompt example:

```text
使用 $skill-review-gate 审查当前 skill。先基于现有结构提出最小修改方案，等我确认后再修改文件。
```

## Review output

The review-only pass uses this structure:

```markdown
## 必须修改
- ...

## 建议修改
- ...

## 可保持不变
- ...

## 最小修改方案
- ...

请确认是否按以上最小修改方案修改。确认前我不会改动目标 skill 文件。
```

After confirmed edits, the skill asks the agent to summarize:

```markdown
1. 修改摘要
2. 修改文件列表
3. 验证结果
4. 影响范围
5. 风险或待确认点
```

## Notes

This skill is intentionally small. Detailed review standards come from the bundled `skill-creator` skill, and this skill focuses on enforcing the review gate behavior.
