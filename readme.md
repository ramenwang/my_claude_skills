# Claude Skill Guide

Basic Structure
```
~/.claude/skills/my-skill/
└── SKILL.md    # Required
```
SKILL.md Format

```
---
name: my-skill
description: What this skill does
disable-model-invocation: true   # Only user can invoke
allowed-tools: Read, Grep, Bash
argument-hint: [arg1]
---

Your instructions here. Use $ARGUMENTS for passed arguments.
```

## Example: Fix GitHub Issue

Create ~/.claude/skills/fix-issue/SKILL.md:

```
---
name: fix-issue
description: Fix a GitHub issue
disable-model-invocation: true
argument-hint: [issue-number]
allowed-tools: Read, Grep, Bash
---

Fix GitHub issue #$ARGUMENTS:

1. Fetch issue: gh issue view $ARGUMENTS
2. Find relevant code
3. Implement the fix
4. Create commit: git commit -m "Fix #$ARGUMENTS"

Then invoke with: /fix-issue 123

Key Frontmatter Options
┌──────────────────────────┬───────────────────────────┐
│          Field           │          Purpose          │
├──────────────────────────┼───────────────────────────┤
│ name                     │ The /command name         │
├──────────────────────────┼───────────────────────────┤
│ description              │ When Claude should use it │
├──────────────────────────┼───────────────────────────┤
│ disable-model-invocation │ Only you can invoke       │
├──────────────────────────┼───────────────────────────┤
│ allowed-tools            │ Tools Claude can use      │
├──────────────────────────┼───────────────────────────┤
│ argument-hint            │ Shows in autocomplete     │
├──────────────────────────┼───────────────────────────┤
│ context: fork            │ Run in isolated subagent  │
└──────────────────────────┴───────────────────────────┘
Dynamic Content

Use !command`` to execute shell commands and insert output:

---
name: pr-summary
---

PR diff: !`gh pr diff`

Summarize these changes.
```