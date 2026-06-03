---
name: skill-review-gate
description: Use when creating, updating, finishing, or reviewing a Codex skill, especially after an agent has drafted or modified a skill and before finalizing it. This skill applies skill-creator based review for trigger accuracy, progressive disclosure, executable workflow, resource split, validation, and misuse risk; it must propose a minimal change plan first and wait for user confirmation before editing the target skill.
---

# Skill Review Gate

Use this skill as a review gate for Codex skills. It turns the prompt "use skill-creator to review the current skill and suggest improvements" into a repeatable workflow.

Run this after drafting or updating a skill, and also when the user explicitly asks for a skill review.

## Required behavior

- Load and apply `skill-creator` before reviewing the target skill.
- Review the existing structure first; do not rewrite the whole skill by default.
- Before editing the target skill, output a minimal change plan and wait for explicit user confirmation.
- Preserve the target skill's current intent, file layout, and naming unless there is a clear correctness issue.
- Keep recommendations practical and sorted by impact.

## Review workflow

1. Locate the target skill.
   - If the user names a path, use that path.
   - If the current workspace contains one skill directory, use it.
   - If there are multiple candidates and no clear target, ask one concise question.

2. Read only the files needed for the first pass.
   - Always read the target `SKILL.md`.
   - Read `agents/openai.yaml` if present.
   - Read directly linked reference files only when needed to evaluate a specific issue.

3. Audit the target skill against these checks:
   - Trigger accuracy: `name` and `description` cover intended requests without becoming too broad.
   - False positives and false negatives: identify likely misuse and missed trigger cases.
   - Progressive disclosure: `SKILL.md` keeps core workflow lean and moves details to `references/`, `scripts/`, or `assets/` when appropriate.
   - Executability: steps tell the agent what to do, what to read, when to ask, when to edit, and how to validate.
   - Minimality: remove repeated, obvious, or non-operational prose.
   - Resource design: deterministic or repeated operations belong in `scripts/`; large domain details belong in `references/`; output materials belong in `assets/`.
   - Validation: the skill defines an appropriate verification path for its risk level.
   - Packaging: avoid unrelated docs such as README, changelog, installation guide, or process notes.

4. Report findings before editing.
   - Use three sections: `必须修改`, `建议修改`, `可保持不变`.
   - For each finding, include the affected file and the reason.
   - Then provide a `最小修改方案` listing the smallest edits needed.
   - End by asking for confirmation before applying changes.

5. Apply changes only after confirmation.
   - Use targeted edits.
   - Do not rename or restructure files unless the confirmed plan includes it.
   - Re-read changed sections after editing.

6. Validate after editing.
   - Check frontmatter has `name` and `description`.
   - Check `agents/openai.yaml` still matches the skill if it exists.
   - If available, run the skill-creator validation script or an equivalent lightweight structural check.
   - Summarize changed files, why they changed, impact, validation, and remaining risks.

## Output format for review-only pass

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

## Output format after confirmed edits

```markdown
1. 修改摘要
2. 修改文件列表
3. 验证结果
4. 影响范围
5. 风险或待确认点
```
