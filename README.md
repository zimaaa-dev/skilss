# Agent Skills

A curated collection of agent skills for Lemon Code and other assistants that support the Agent Skills format.

## Install in Lemon Code

Use `/add-skill` with a folder URL from this repository:

```text
/add-skill https://github.com/zimaaa-dev/skilss/tree/main/skills/code-review
/add-skill https://github.com/zimaaa-dev/skilss/tree/main/skills/diagnosing-bugs
/add-skill https://github.com/zimaaa-dev/skilss/tree/main/skills/tdd
/add-skill https://github.com/zimaaa-dev/skilss/tree/main/skills/perfect-docs
/add-skill https://github.com/zimaaa-dev/skilss/tree/main/skills/frontend-design
/add-skill https://github.com/zimaaa-dev/skilss/tree/main/skills/webapp-testing
/add-skill https://github.com/zimaaa-dev/skilss/tree/main/skills/copywriting
```

Start a new conversation after installing a skill so Lemon Code reloads it.

## Included skills

| Skill | Purpose | Original source |
|---|---|---|
| `code-review` | Review changes against repository standards and the originating specification | [mattpocock/skills](https://github.com/mattpocock/skills) |
| `diagnosing-bugs` | Reproduce, isolate, test hypotheses, fix, and verify difficult bugs | [mattpocock/skills](https://github.com/mattpocock/skills) |
| `tdd` | Test-driven development with behavioral tests and explicit test seams | [mattpocock/skills](https://github.com/mattpocock/skills) |
| `perfect-docs` | Audit and structure developer documentation | [mattpocock/skills](https://github.com/mattpocock/skills) |
| `frontend-design` | Create distinctive, brief-led web interfaces | [anthropics/skills](https://github.com/anthropics/skills) |
| `webapp-testing` | Browser-based testing of static and dynamic web apps with Playwright | [anthropics/skills](https://github.com/anthropics/skills) |
| `copywriting` | Russian-language website copywriting: homepages, landing pages, service and product pages, headlines and CTAs | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |

## Notes

- Skills are kept in separate folders. Install only the ones you need.
- Upstream skill instructions and supporting files are preserved. Each skill folder includes its upstream license where applicable.
- Some skills describe optional workflows or tools (for example, parallel sub-agents or a browser automation environment). The agent should use them only when the current Lemon Code setup actually supports them.
- This repository is a curated mirror, not an automatic updater. Check the upstream project before relying on a skill for critical work.
