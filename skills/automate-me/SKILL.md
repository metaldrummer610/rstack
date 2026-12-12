---
name: automate-me
description: "Use for \"automate me\", \"create/update/refresh my -mode skill\", \"turn/capture my preferences or working style into a skill\", or wanting agents to follow how the user works. Drafts or revises a personal -mode skill from the user's answers, memory, and recent Claude Code transcripts."
disable-model-invocation: true
---

# Automate me

A guided flow for turning the user's working conventions into a skill agents will follow. The output is one `-mode` skill tailored to them (e.g. `jay-mode`, `priya-mode`).

## Flow

### 0. Check for an existing skill

Look for `~/.claude/skills/*-mode/SKILL.md` and `.claude/skills/**/*-mode/SKILL.md` in the current project matching the user's handle. If one exists, confirm intent with `AskUserQuestion` (unless they already said "update my skill" or similar):

- Update the existing skill (default for repeat runs)
- Start fresh (rare, ask why before doing it)

Update mode changes the rest of the flow:
- Step 1 mines only history since the skill was last changed (the file's mtime, or `git log -1 --format=%cI <path>` if it is in a repo).
- Step 2 asks what's changed or missing, not what to capture from zero.
- Step 4 edits the existing file in place. Preserve sections the user hasn't contradicted. Revise ones with new evidence. Add new sections only for genuinely new rules.

### 1. Mine their history

Sources, in order of signal strength:

1. **Instructions the user already wrote:** `~/.claude/CLAUDE.md`, the project's `CLAUDE.md` / `AGENTS.md`, and the project memory directory `~/.claude/projects/<project>/memory/`. Feedback memories are corrections the user already made, which is the strongest evidence there is. Cite them; don't re-derive them.
2. **Transcripts:** `~/.claude/projects/<project>/*.jsonl`, where `<project>` is the current working directory with every non-alphanumeric character replaced by `-`. Use only this project's directory. Don't glob across `~/.claude/projects/*/`: that reads private chats from unrelated projects. Ask before widening scope.

The transcript format is internal to Claude Code and changes between versions. Filter to conversation turns first (`jq -c 'select(.type=="user" or .type=="assistant")'`) and check the shape of a few lines before trusting a parser. Claude Code keeps about 30 days of transcripts by default, so recent history is all there is.

Split the transcripts into 3 slices by date and spawn one `general-purpose` subagent per slice in a single message. Pass each its file list, not the contents. Each one reads its slice, looks for the signals below, and returns a short structured list of patterns with evidence pointers (file and a quoted user line). Default signals worth hunting:

- Response preferences (length, tone, format, "dumb it down" corrections)
- Delegation habits (subagents, models, specialized workflows, parallelism)
- Verification posture (what "done" means, unit tests vs live repro, reviewers)
- Code and prose discipline (style, principles cited, lint/format tools)
- Process conventions (worktrees, commits, PRs, review/merge tooling)
- Meta preferences (fixing skills mid-task, proposing new ones)

User turns that reject or redirect the assistant ("no", "don't", "stop", "instead") carry the most signal. Cross-check across slices before elevating a signal. Patterns seen in 2+ slices, or in a slice plus a memory or CLAUDE.md rule, are high-confidence. Lone signals are weak and usually get dropped.

### 2. Ask the user directly

Mining misses intent that hasn't come up yet. Use `AskUserQuestion` rather than asking the user to type from scratch. It takes 1-4 questions of 2-4 options each, and the user can always pick Other.

Start broad with `multiSelect: true` ("Which areas matter most?"), then follow up on the selected areas with specific options. After the structured rounds, one free-form chat question catches anything the options missed.

Don't dump 20 questions.

### 3. Cluster findings

Group the combined signals into sections. Common ones (use only what applies):

- **Response style**: length, tone, format.
- **Autonomy**: how much to do without asking, MCP tool use.
- **Understand first**: which skills to reach for when scoping or investigating a change.
- **Subagents**: default, parallelism, model-to-task, specialized workflows.
- **Prose / code discipline**: principles, lint tools, style guides.
- **Review and verify**: repro posture, verification skills, live-testing tools.
- **Process**: git worktrees, commits, PRs, review/merge tooling.
- **Skills**: skill-authoring habits, fix-the-skill-first, proposing new skills.

Drop any rule that only restates something CLAUDE.md or memory already loads every session. The mode skill adds what isn't there yet, or consolidates scattered rules the user wants in one place.

### 4. Draft the skill

- Path: preserve an existing mode skill's location. For a new one, default to `~/.claude/skills/<handle>-mode/SKILL.md` (personal, all projects). Use `.claude/skills/<handle>-mode/SKILL.md` in the project only if the user wants it checked in.
- Handle: the user's first name or chosen identifier.
- Frontmatter `name`: `<handle>-mode`, lowercase and hyphenated.
- Frontmatter `description`: one YAML scalar, quoted. Trigger on their name, `/<handle>-mode`, and "work in their style", not on generic keywords like "write code" or "review PR".
- Frontmatter `disable-model-invocation: true` by default, so it costs no context until invoked. Opt out only if the user explicitly wants Claude to pull it in on its own.

### 5. Iterate on prose

Every line is an instruction an agent can act on. Short declarative sentences, no filler, no hedging, no restating what a section heading already says.

Show the draft to the user and take feedback. Expect multiple iterations. Cut ruthlessly. A mode skill is not a manual.

### 6. Land it

A personal skill under `~/.claude/skills/` is just written in place. A project skill goes through the repo's normal flow: a branch, a commit, and a PR per the repo's conventions. Don't push to the default branch directly.

## Guardrails

- **Don't overfit to one conversation.** A preference stated once and contradicted another time is noise. Require multiple instances before codifying it.
- **Don't be clever.** Restating other skills' contents, inventing metaphors, or writing "poetic" prose for an agent reader is cost without benefit. Keep it operational.
- **Reference, don't inline.** Other skills the user relies on appear as `/skill-name` references, not pasted excerpts. Same for any principle docs they maintain elsewhere.
- **Keep sections minimal.** Only add a section if the user has a specific, non-default rule there. "Communicate clearly" is not a section. "Short paragraphs. Tables when comparing options. Bullets only when items are genuinely parallel." is.
- **Name conventions generic.** Use "the user" in imperatives, not the user's first name.
- **Don't force symmetry.** If a user has no process rules worth writing down, skip the Process section entirely.
- **Nothing secret.** Transcripts contain tokens, keys, and customer data. None of it goes into the skill.

## Evaluation

A `-mode` skill is subjective output. Vibe-check with the user: does it read like them? Did it miss anything? Then ship.

## When not to use

- User wants a task-specific skill (not working conventions): write a regular skill, no mining required.
- User wants to capture one narrow workflow (e.g. "how I write commit messages"). That's a regular skill, not a mode skill.
