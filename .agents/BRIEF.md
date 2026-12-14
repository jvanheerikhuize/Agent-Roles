# Brief: Agent-Roles

Library of 16 LLM role prompts (C.R.A., S.E.N.T.R.Y., P.R.O.B.E., Q.A.V.E., T.A.G., ...). Each role is authored once
and compiled to a paste-ready prompt and an Agent Skill. The workspace mounts the engineering roles as shared skills.

## Map
```text
Agent-Roles/
├── roles/                    sources: roles/<category>/<slug>/role.md (frontmatter + prompt body)
├── catalog.yaml              modules and workflows, hand-edited
├── schemas/role.schema.json  frontmatter contract for role.md
├── tools/build.py            compiles roles into dist/ and index.yaml (needs PyYAML)
├── dist/prompts/             generated deliverable prompts, one per role
├── dist/skills/              generated Agent Skills, linked into ~/.agents/skills
├── index.yaml                generated manifest; consumers start here
├── resolve.sh                look up a role by id, category or tag
├── scripts/                  validate-index.sh, test-roles.sh
└── archive/                  retired roles, never built or indexed
```

## Check
`python3 tools/build.py && scripts/validate-index.sh && scripts/test-roles.sh`

## Do not edit
1. `index.yaml`, `dist/prompts/`, `dist/skills/`: regenerate with `python3 tools/build.py` and commit them with the source.
2. `archive/`: provenance only.

## Rules
1. Change a role only in its `role.md`; CI fails when the generated files are stale.
2. Keep prompts LLM-agnostic: no vendor-specific tags or tool names.
