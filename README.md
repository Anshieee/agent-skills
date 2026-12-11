# agent-skills

My OpenCode skills and subagent definitions, published as they are on my machine.

- `skills/` — 12 skills. Each directory holds a `SKILL.md` whose frontmatter carries the name and description OpenCode reads.
- `agents/` — 18 subagent definitions: planner, coder, reviewer, tester, security, devops and the rest.

## Install

```bash
git clone https://github.com/Anshieee/agent-skills
cp -r agent-skills/skills/* ~/.config/opencode/skills/
cp agent-skills/agents/*.md ~/.config/opencode/agents/
```

OpenCode reads `~/.config/opencode/skills/` and `~/.config/opencode/agents/`. Restart it after copying. Copy only the ones you want.

The agent definitions name the models I had available (`opencode/hy4-flash-free`, `opencode-go/muse-spark-1.3-contributor`, and so on). Change the `model:` line in a definition to whatever you use.

## Skills

| Skill | What it does |
| --- | --- |
| `app-start` | Start a new Vite or Next.js app from a local toolkit, or inspect and run an existing one without replacing its stack. |
| `atomic-orchestrator` | Compatibility entry for projects that still name this skill; defers to the project's own orchestration rules. |
| `demo-ready` | Verify the main browser journey, fictional demo data and reset path before a demo or handoff. |
| `grill-me` | Entry point for the interview below. |
| `grilling` | Interview one decision at a time using OpenCode's native question menu. |
| `handoff` | Write a portable handoff document so another session or harness can pick the work up. |
| `hill-climbing` | Iterate against fixed checks and an independent read-only council until every target passes. |
| `requesting-code-review` | Dispatch a reviewer subagent with the diff and the requirements, and act on what comes back. |
| `systematic-debugging` | Find the root cause before touching a fix, with tracing, defence-in-depth and condition-based waiting references. |
| `test-driven-development` | Write the failing test first, then the smallest change that passes. |
| `untangle-codebase` | A whole-codebase refactor pass that removes hidden links, needless links and special cases. |
| `verification-before-completion` | Run the verification command before claiming anything is done, fixed or passing. |

## Licence

The repo as a whole is MIT, copyright (c) 2026 Ansh Chauhan: see [LICENSE](LICENSE).

Seven skills are not mine and keep their own notices:

| Files | Source | Notice |
| --- | --- | --- |
| `skills/systematic-debugging`, `skills/test-driven-development`, `skills/verification-before-completion`, `skills/requesting-code-review` | [obra/superpowers](https://github.com/obra/superpowers) at commit `22f0b46` | [LICENSES/obra-superpowers-MIT.txt](LICENSES/obra-superpowers-MIT.txt), copyright Jesse Vincent |
| `skills/grilling`, `skills/grill-me` | [mattpocock/skills](https://github.com/mattpocock/skills) at commit `4ae2317` | `LICENSE` in each directory, copyright Matt Pocock |
| `skills/hill-climbing` | the `autoresearch` skill in [github/awesome-copilot](https://github.com/github/awesome-copilot) at commit `05f4d67` | `LICENSE` in that directory, copyright GitHub, Inc. |

[SOURCE.md](SOURCE.md) has the commits, the authors and what I changed in each.
