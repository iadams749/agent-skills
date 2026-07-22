# AGENTS.md

This file provides guidance to Claude Code (claude.ai/code) and other coding agents when working with code in this repository. `CLAUDE.md` is a symlink to this file, so edit `AGENTS.md` only.

## What this repository is

A personal collection of [Agent Skills](https://agentskills.io): reusable, model-agnostic instruction sets for AI coding agents. There is no application, build step, or test suite. The deliverables are Markdown files. "Working in this repo" means authoring and editing skills, not compiling code.

## Repository shape

- `skills/<skill-name>/SKILL.md` is one skill. Optional `references/*.md` files under the same directory hold detail the `SKILL.md` links to and loads on demand.
- `AUTHORING.md` is the authoritative spec for the `SKILL.md` format and conventions. Read it before creating or restructuring a skill.
- `README.md` carries the "Available skills" table. Add a row when you add a skill.

## Conventions that are easy to get wrong

**The `description` frontmatter decides when a skill loads.** It is the only text the agent sees before choosing to load the skill, so it must lead with what the skill does and the concrete triggers for using it (keywords, "use when ..." phrasing). A vague description means the skill loads at the wrong time or not at all. Treat it as the most important line in the file.

**Skills are standalone.** A skill must not depend on another skill being installed. Everything it needs lives in its own `SKILL.md` and `references/`. Do not add "load the X skill" instructions that point outside this skill. When a skill needs depth from a topic, distill that material into its own `references/` file.

**Directory name matches the frontmatter `name`.** Both use lowercase, hyphen-separated words.

**Keep the core `SKILL.md` lean.** Push long or situational detail into `references/` and link to it, so the agent pulls it in only when needed.

## Writing style

Skill prose is instruction for an agent. Write it accordingly, and hold this bar:

- Do not use dashes as punctuation. No em dashes, no en dashes, no spaced hyphens standing in for a dash. Use commas, colons, parentheses, or separate sentences instead.
- Do not write text that reads as AI-generated. Be direct and concrete. Skip filler, hedging, and praise.
- Address the agent imperatively, and prefer concrete examples over abstract advice.

When editing an existing skill, match the voice already there.

## Verifying a change

There are no automated tests. To sanity-check a skill:

- Confirm the frontmatter parses and `name` matches the directory.
- Confirm every relative link (for example `./references/foo.md`) resolves to a file that exists.
- Grep the skill for stray dash punctuation and for references to other skills before considering it done.

## Installing skills (for reference)

Skills install with the universal [`skills`](https://skills.sh) CLI, for example `npx skills add https://github.com/iadams749/agent-skills --skill <skill-name>`. This is how consumers pull a skill; it is not part of the authoring loop here.
