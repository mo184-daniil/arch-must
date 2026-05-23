---
name: arch-must
description: "ARCH.md project map manager. MUST trigger in three situations: (1) starting work in any project that has no ARCH.md — create it immediately before any code changes; (2) after completing any feature, fix, or significant change — update ARCH.md to reflect current state; (3) before touching any file — check ARCH.md for restrictions. The ARCH.md is the single source of truth about project structure for agents."
---

# ARCH.md — Project Architecture Map

## When to Use This Skill

### MUST create ARCH.md when:
- Starting work in a project and ARCH.md does not exist
- User explicitly asks to create/update ARCH.md

### MUST update ARCH.md when:
- A feature is completed
- A file is added, removed, or moved
- A dependency is added or removed
- The database schema changes
- The UI structure changes significantly

### MUST read ARCH.md before:
- Touching any file marked as restricted
- Making structural changes to the project
- Adding new files (to know where they belong)

---

## How to Create ARCH.md

Scan the project first:
1. Read directory structure (2-3 levels deep)
2. Read existing package.json / manifest files
3. Read main entry point files
4. Identify UI, logic, data layers

Then write ARCH.md using this exact template:

---

## ARCH.md Template

```markdown
# ARCH — [Project Name]
> Last updated: [DATE] after: [what was just done]
> Agent: read this before touching anything.

## What This Project Is
[One paragraph: what it does, who uses it, tech stack]

## Directory Map
```
root/
├── [folder/] — [what's here]
│   ├── [subfolder/] — [purpose]
│   └── [file.ext] — [what it does]
├── [folder/] — [what's here]
└── [file.ext] — [what it does]
```

## Entry Points
| What | Path | Notes |
|------|------|-------|
| Main entry | path/to/main | |
| UI start | path/to/ui | |
| Config | path/to/config | |

## ❌ DO NOT TOUCH (without explicit user confirmation)
These files/folders must never be modified without asking the user first:
- `path/to/file` — reason (e.g. "production config, affects live system")
- `path/to/folder/` — reason (e.g. "auto-generated, changes get overwritten")
- `path/to/file` — reason (e.g. "shared across projects, breaking change risk")

Before touching any item from this list:
1. Stop
2. Tell the user which file and why you want to change it
3. Wait for explicit confirmation
4. Only then proceed

## ✅ Safe to Modify
These are the primary working areas:
- `path/to/folder/` — [what goes here]
- `path/to/file` — [what it controls]

## UI / UX
- Framework: [React / Vue / HTML+CSS / CEP panel / etc.]
- Style system: [Tailwind / CSS modules / inline / etc.]
- Component location: [path]
- Design tokens / theme: [path or "none"]
- Dark mode: [yes/no, how]
- Responsive: [yes/no, breakpoints]
- Key UI rules: [e.g. "panel max width 320px", "Adobe dark theme colors"]

## Data / State
- Data layer: [API / local storage / ExtendScript bridge / none]
- State management: [Redux / Zustand / none / etc.]
- Config files: [paths]
- Persistent data: [what's saved, where]

## Dependencies
Key ones only (not the full list):
| Package | Why |
|---------|-----|
| [name] | [what it's used for] |

## Feature Log
Most recent first:

### [DATE] — [Feature name]
- What was done: [brief]
- Files changed: [list]
- Notes for future: [gotchas, decisions made]

### [DATE] — [Feature name]
...
```

---

## Rules for Maintaining ARCH.md

1. **Always update the header** — date and what was just done
2. **Feature Log is mandatory** — every completed feature gets an entry
3. **DO NOT TOUCH list is sacred** — if you need to add something there, add it; never remove without user confirmation
4. **Keep Directory Map current** — if you add a file, update the map
5. **Be specific** — "components/" is useless, "components/ — React UI panels for AE plugin" is useful
6. **Agent-first language** — write as if briefing another AI agent cold, not a human
7. **One ARCH.md per project root** — never nested, always at root level

## On First Creation

Before writing, run these steps:
1. `Get-ChildItem` or `ls` — scan directory tree
2. Read `package.json` / `manifest.json` / main config
3. Read the main entry file
4. Ask user: "What should go in DO NOT TOUCH?" if unclear
5. Write ARCH.md
6. Confirm with user: "Here's the project map — anything to add to DO NOT TOUCH?"
