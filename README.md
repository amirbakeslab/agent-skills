# Agent skills

The skills I use with coding agents such as Claude Code and Codex. Most of them
cover getting a pull request from finished code to merged.

> [!NOTE]
> These skills are primarily made for use in [T3 Code](https://github.com/pingdotgg/t3code).
> `html` depends on its tools. The rest also work in other agents, but some lose
> T3 Code features such as built-in PR watching.

## Install

```bash
npx skills add amirbakeslab/agent-skills
```

Or copy any folder from `skills/` into `~/.claude/skills` or `~/.codex/skills`.

## Skills

| Skill | What it does |
| --- | --- |
| [html](skills/html/SKILL.md) | Builds HTML pages in two stages: one model designs, another writes the copy |
| [astra-loop](skills/astra-loop/SKILL.md) | Has a second model review your code in a short loop |
| [babysit-pr](skills/babysit-pr/SKILL.md) | Watches a PR through CI and CodeRabbit review |
| [catch-up](skills/catch-up/SKILL.md) | Gets you back into an old thread, or closes it out if it is no longer needed |
| [file-pr](skills/file-pr/SKILL.md) | Files a PR with a clear title and a short description |
| [full-send](skills/full-send/SKILL.md) | Takes a task all the way to a merged PR, unattended |
| [full-stop](skills/full-stop/SKILL.md) | Takes a task to a PR that is ready to merge, and leaves it unmerged |
| [leaving-pr-comments](skills/leaving-pr-comments/SKILL.md) | Labels agent-written GitHub comments and credits the PR author |
| [modernize](skills/modernize/SKILL.md) | Rebases an old PR and checks whether it still makes sense |
| [takeover](skills/takeover/SKILL.md) | Finishes someone else's PR, branch, or thread and keeps their credit |

## Credits

the majority of these skills were taken from Theo's [tstack](https://github.com/t3dotgg/tstack), and adapted to my own specific workflows. thanks :)

## License

[MIT](LICENSE)
