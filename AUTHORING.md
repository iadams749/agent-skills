# Authoring a skill

Every skill lives in its own directory under `skills/` and is defined by a single
`SKILL.md` file. This follows the open [Agent Skills](https://agentskills.io)
specification, so skills stay portable across agents.

## Anatomy

```
skills/<skill-name>/
├── SKILL.md            # required
└── references/         # optional supporting material, loaded only when needed
    └── *.md
```

- **`skill-name`** — lowercase, hyphen-separated, and matches the `name` in the
  frontmatter (e.g. `git-commit-conventions`).
- **`references/`** — optional. Move long or situational detail here and link to it
  from `SKILL.md` so the agent pulls it in on demand instead of loading everything
  up front. This keeps the core skill lean.

## SKILL.md frontmatter

`SKILL.md` starts with a YAML frontmatter block. Only `name` and `description` are
required; the rest are optional.

```markdown
---
name: git-commit-conventions
description: "Write clear, conventional git commit messages. Use when committing changes, drafting commit messages, or reviewing commit history."
license: MIT
metadata:
  author: iadams749
  version: "0.1.0"
---

Instructions go here — write them as guidance addressed to the agent.
```

### Fields

| Field | Required | Purpose |
| --- | --- | --- |
| `name` | yes | Unique identifier; must match the directory name. |
| `description` | yes | What the skill does **and when to use it**. This is how the agent decides whether to load the skill, so lead with triggers and keywords. |
| `license` | no | SPDX identifier (e.g. `MIT`). |
| `allowed-tools` | no | Space-separated list restricting which tools the skill may use. |
| `metadata` | no | Free-form map — author, version, etc. |

## Writing good instructions

- **Front-load the "when."** The `description` is the only part the agent sees before
  deciding to load the skill. Make the trigger conditions explicit.
- **Be imperative.** Address the agent directly: "Do X", "Prefer Y over Z".
- **Keep the core short.** Push edge cases and deep reference material into
  `references/` and link to them.
- **Show, don't just tell.** Concrete examples and code snippets beat abstract advice.

## Checklist

- [ ] Directory name matches frontmatter `name`.
- [ ] `description` states both what it does and when to use it.
- [ ] Long/optional detail lives in `references/`, not the main file.
- [ ] Instructions are imperative and example-driven.
