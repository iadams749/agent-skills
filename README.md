# agent-skills

A personal collection of [Agent Skills](https://agentskills.io) for software development.

Agent Skills are reusable, model-agnostic instruction sets that extend an AI coding
agent with domain-specific expertise. Each skill is a plain directory containing a
`SKILL.md` file — no proprietary format — so the same skill works across any
[Agent Skills](https://agentskills.io)-compatible tool.

## Repository layout

```
agent-skills/
├── skills/                 # one directory per skill
│   └── <skill-name>/
│       ├── SKILL.md        # required: frontmatter + instructions
│       └── references/     # optional: supporting docs loaded on demand
├── AUTHORING.md            # how to write a skill in this repo
└── README.md
```

## Available skills

| Skill | What it does |
| --- | --- |
| [`golang-code-review`](./skills/golang-code-review/) | Reviews Go code, either a pull request diff or a whole codebase, across correctness, safety, security, style, tests, and performance. Standalone, with a checklist reference per review area. |

## Installing skills

Using the universal [`skills`](https://skills.sh) CLI (works with any compatible agent):

```bash
# install every skill in this repo
npx skills add https://github.com/iadams749/agent-skills --all

# or a single skill
npx skills add https://github.com/iadams749/agent-skills --skill <skill-name>
```

## Adding a skill

See [AUTHORING.md](./AUTHORING.md) for the `SKILL.md` format and conventions used
here. In short: create `skills/<skill-name>/SKILL.md` with a `name` and
`description` in the frontmatter, then write the instructions below it.

## License

MIT — see [LICENSE](./LICENSE).
