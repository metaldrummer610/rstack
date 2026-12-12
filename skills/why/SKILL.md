---
name: why
description: "Use when the user asks why code is the way it is: \"why does X work this way\", \"why did we pick Y\", design rationale, when or how a regression got in, postmortems, or where a threshold came from. Answers from commits, PRs and tickets, with inferences marked. Use how for runtime behavior."
---

# Why

Answer from the record, not the code: read the commits and PR discussions that introduced the target and each later change, and other sources if the trail is thin. Cite what the authors wrote, mark your own inferences as inferences, and say what the record does not answer.

Tools that find the record: `git log -L <start>,<end>:<file>` or `git log -S '<symbol>'` for the commits that touched it, `git blame -w -C` past moves and reformatting, and `gh pr list --search <sha>` then `gh pr view <n> --comments` for the PR discussion. Linked issues or tickets named in commits and PRs are part of the record.
