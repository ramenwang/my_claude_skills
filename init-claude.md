# Create a global /init-claude skill:

1. Create the skill directory:
```
mkdir -p ~/.claude/skills/init-claude
```

2. Create the skill file at ~/.claude/skills/init-claude/SKILL.md:

```
---
name: init-claude
description: Initialize .claude folder structure in current project
disable-model-invocation: true
allowed-tools: Bash
---

Create the .claude folder structure in the current project:

1. Create directories:
    - .claude/
    - .claude/skills/

2. Create a default settings.json with empty object: {}

3. Create a .claude/settings.local.json and add it to .gitignore if one exists

4. Report what was created
```
Now you can run /init-claude in any project to set up the structure.

3. Alternative: Shell alias

Add to your shell profile (~/.bashrc, ~/.zshrc, or PowerShell profile):

* Bash/Zsh 
```
alias claude-init='mkdir -p .claude/skills && echo "{}" > .claude/settings.json && echo ".claude/settings.local.json"
>> .gitignore 2>/dev/null; echo "Created .claude structure"'
```
* PowerShell
```
function claude-init {
    New-Item -ItemType Directory -Force -Path .claude/skills
    '{}' | Out-File -FilePath .claude/settings.json -Encoding utf8
    Write-Host "Created .claude structure"
}
```

Then just run claude-init from any terminal.