# Sources and attribution

The repo as a whole is MIT, copyright (c) 2026 Ansh Chauhan, in [LICENSE](LICENSE). The files below are the exception: each keeps the notice named for it.

## obra/superpowers (MIT)

Four skills come from [obra/superpowers](https://github.com/obra/superpowers) at commit `22f0b463e7a5e579904dd6211a520321035526f7` and are covered by [LICENSES/obra-superpowers-MIT.txt](LICENSES/obra-superpowers-MIT.txt), copyright Jesse Vincent:

- `skills/systematic-debugging`
- `skills/test-driven-development`
- `skills/verification-before-completion`
- `skills/requesting-code-review`

Local edits: cross-references use the skill names as installed here, and `requesting-code-review` and its template dispatch a read-only `dev-reviewer` subagent instead of the upstream reviewer. The workflow logic is upstream's.

## mattpocock/skills (MIT)

`skills/grilling` and `skills/grill-me` come from [mattpocock/skills](https://github.com/mattpocock/skills) at commit `4ae2317ddb22b046e26455e4f9c9b3aaaf62212d`, `skills/productivity/`. MIT notice, copyright Matt Pocock, in each directory.

`grilling` is adapted for OpenCode: one native question-menu call per decision, recommended option first, custom answers and dismissal handled by the host, instead of the upstream batch questionnaire.

## github/awesome-copilot (MIT)

`skills/hill-climbing` derives from the `autoresearch` skill in [github/awesome-copilot](https://github.com/github/awesome-copilot) at commit `05f4d6757e4765d88a52506fadf747c869368250` (author luiscantero, inspired by [karpathy/autoresearch](https://github.com/karpathy/autoresearch)). MIT notice, copyright GitHub, Inc., in the directory.

Substantially adapted: fixed checks and a scoring rubric bound to an independent read-only council, a passing-certificate completion gate, round logs, explicit round and time budgets, and no unlimited default loop.

## Everything else

The remaining skills and all 18 agent definitions are my own, under the MIT licence in [LICENSE](LICENSE).
