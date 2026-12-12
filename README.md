# rstack

Personal Claude Code skills: understand a change before making it, and prove it after.

`how`, `why`, `blast-radius` and `benchmark-checklist` trigger on their own when a request matches their description, and each costs one description line of context. The rest set `disable-model-invocation: true`: they cost no context and run only when you type their slash command, because they are expensive (`arena`), would collide with other planning skills (`architect`), or are deliberate one-offs.

## Install

```
/plugin marketplace add metaldrummer610/rstack
/plugin install rstack@rstack
```

Skills are namespaced: `/rstack:<skill>`.

## Skills

| Skill | Use it for |
|---|---|
| `/rstack:how` | How a subsystem works, or where something should live. One read-only subagent writes a walkthrough with `file:line` citations. |
| `/rstack:why` | Why code is shaped the way it is, answered from commits, PRs and tickets, with inferences marked. |
| `/rstack:blast-radius` | What a change breaks beyond its diff. Finds the one fact it is safe because of and proves it by running code. |
| `/rstack:architect` | Sketch two shapes (types, signatures, module boundaries) before coding and pick one. |
| `/rstack:arena` | N parallel attempts on Fable, Opus and Sonnet, a blind cross-judge, then graft the best parts onto one base. |
| `/rstack:benchmark-checklist` | Vet a performance number before you report or act on it. |
| `/rstack:automate-me` | Draft or update a personal `<handle>-mode` skill from your CLAUDE.md, memory and recent transcripts. |
| `/rstack:create-verification-skill` | Generate a project-local `verify-<app>` skill that drives the real app and captures evidence. |
| `/rstack:maintain-verification-skill` | Keep that verification skill's feature map honest as the app changes. |

## Credits

The skills above are adapted from [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan (MIT), at upstream commit `c6a1d76`. Changes: Cursor tool names, model slugs and paths replaced with Claude Code equivalents; references to pstack's router, principle skills and the `unslop` skill folded inline or dropped.
