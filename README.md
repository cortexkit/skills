# CortexKit skills

Skills for CortexKit's Alfonsos, in the [Agent Skills](https://agentskills.io) format: one folder per skill with a `SKILL.md`.

| Skill | What it covers |
| --- | --- |
| [`work-tool`](skills/work-tool/SKILL.md) | The `work` tool's detailed rules: retries, continuation, settling, restamps and checkout options. |
| [`spec-campaigns`](skills/spec-campaigns/SKILL.md) | Turning a structured draft into reviewed, sliced, background-built code with spec campaigns. |

Install one with the skills CLI:

```sh
npx skills add cortexkit/skills --skill work-tool
```

CortexKit's catalog refers to these skills by repository and commit, so an Alfonso always gets the exact version its persona names.

MIT licensed.
