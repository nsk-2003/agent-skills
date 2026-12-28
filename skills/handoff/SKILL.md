---
name: handoff
description: Write or update a handoff document in a per-task folder under the project's `.handoffs/` directory so a fresh session can continue the work without repeating it, or resume from one.
argument-hint: "[resume [handoff]] [optional notes or task]"
disable-model-invocation: true
license: MIT
metadata:
  version: "1.1.1"
---

# Handoff

This skill has two modes:

- **Write** (default): `/handoff` or `/handoff <notes>`. Capture this session in a handoff file.
- **Resume**: `/handoff resume`, `/handoff resume <handoff>`, either one optionally followed by a prompt. Load a handoff and continue from it.

Do the work in either mode on your own. Never ask the user what to include. The only questions you ask are which file to write or resume, when that isn't clear, and whether to move a finished or old handoff into `deleted/`.

## Where handoffs live

- **Directory:** `.handoffs/` in the root of the current project (the git root if there is one, otherwise the working directory).
- **Ignore rule:** when you create the directory, also create `.handoffs/.gitignore` containing `*`. That keeps every handoff out of version control without touching the project's own `.gitignore`. Don't edit the project's `.gitignore`.
- **Task folders:** every handoff lives in a folder for its task, `.handoffs/<task-slug>/`, with one folder per individual task. `<task-slug>` is 2–5 lowercase, hyphenated words naming the task, for example `checkout-retry-fix/` or `search-index-migration/`. A new task or topic gets a new folder. Inside each task folder:
  - `artifacts/` holds the task's other files: drafts, trackers, patches, scratch scripts.
  - `deleted/` holds expired handoffs (see **Expired handoffs**).
- **Filename:** `handoff-<NNN>.md`, numbered from `handoff-001.md` within each task folder. The highest number is the current handoff. Updating a handoff keeps its filename; a follow-up on the same task gets the next number. The sessions that touched a file are recorded inside it.
- **Session IDs:** a session's `<session8>` is the first 8 characters of its ID. In Claude Code the session ID is `${CLAUDE_SESSION_ID}`. In Cursor it's the current chat's transcript ID: the newest entry in `~/.cursor/projects/<project-slug>/agent-transcripts/`. Only if neither is available, generate one (a UTC timestamp plus a short random suffix, such as `20261028T091500Z-a3f9`) and reuse it for the rest of the session. Don't add notes to the file explaining where the ID came from.
- **Only task folders count.** Files directly in `.handoffs/` or anywhere else aren't handoffs; ignore them.
- **Links** between handoffs (`Parent:`, `Related:`, `Follow-ups:`, `Scope:`) use paths relative to `.handoffs/`, such as `search-index-migration/handoff-002.md`, or absolute paths for another repo.
- **Expired handoffs:** when a handoff's work is finished, or a newer handoff has replaced it, ask the user for permission to move it to its task folder's `deleted/`. If they agree, move it yourself, then update every link to it: search `.handoffs/` (and any other repo's handoffs that link to it) for its path and fix `Parent:`, `Related:`, `Follow-ups:`, `Scope:`, and other mentions. Skip `deleted/` when listing handoffs unless the user asks for it.

## Write mode

### 1. Gather everything from the session

A plain `/handoff` means a complete record of the session. Detail always wins over brevity, and the user should never have to ask for "everything" or "don't miss anything".

Build the record in one pass. Go through the conversation message by message, from the first to the last, and put what each message contains into its section as you go: every request, answer, pasted output or screenshot, decision, question, correction, and every explanation you gave. Working this way is the completeness check, so don't add a separate review pass afterwards.

If part of the session was summarized (the conversation opens with a summary of an earlier context), read the session's transcript file first and recover the details the summary dropped. Claude Code keeps it at `~/.claude/projects/<project-slug>/<session-id>.jsonl`, and Cursor at `~/.cursor/projects/<project-slug>/agent-transcripts/<id>/<id>.jsonl` (the most recently modified one is usually the current session).

What to look for:

- The task, what was done, and where it stands now.
- Every question you asked and the user's answer, plus every decision, confirmation, preference, or correction they gave.
- Every question the user asked and the answer you gave, so the next session doesn't explain it again or contradict it.
- Answers and decisions from other people that the user relayed (teammates, SRE, reviewers, support): who, where, when, and what they said.
- Evidence you gathered (command output, queries, docs, screenshots, MCP results) with its source, so the next session doesn't run it again.
- Evidence the user pasted or showed (console output, config, plans, logs, screenshots): its key lines or values and where it came from.
- Drafts you gave the user (replies, PR descriptions, messages) and whether they were used or posted.
- State outside the conversation: git details go in the **Git** table; also worktrees, background jobs, and scratch files (with a note on whether they'll survive).
- What's pending, what's waiting on the user or someone else, and what's unverified. When the user says they're waiting on something (often in the `/handoff` message itself), record it under **Waiting on**, with any steps they listed for afterwards.
- Dead ends, and anything earlier in the session (or in a previous handoff) that turned out to be wrong.
- Topics discussed and the understanding built (how things connect, why choices were made), so the next session doesn't study it again.

Fill the **Git** table from live state, not from memory. Skip this if the project isn't a git repo. Record working branches only: branches this session created or worked on, and branches the handoff names. Never add a row for the default branch (`main`, `master`, `develop`). For each working branch:

- Run `git status --porcelain`, `git branch --show-current`, and `git log` for the commits made on the branch this session. Run `git fetch origin`, then compare the branch with `origin/<branch>`: record ahead or behind. For remote commits that aren't local, record the count (`git rev-list --count HEAD..origin/<branch>`) and the latest 5 as `hash · author · message` (`git log -5 --format='%h · %an · %s' HEAD..origin/<branch>`), then "and N more". Teammates often push review fixes to the user's branch.
- Record the base branch each branch was created from, and why it was created.
- If `gh` works, record each PR's link, status (open, approved, changes requested, merged), and the date checked. If it doesn't, mark the PR status as not verified.
- If the fetch fails (no VPN, no access), write "couldn't fetch, remote not checked" and carry on.
- Set the `Resume on:` line (see the template). Use `none` when no branch is needed, for example when the branch is merged and deleted.

If the user passed notes, use them to shape **Objective** and **Exact next step**. Fill in every other section anyway.

### 2. Pick the file

List the handoffs in the task folders of `.handoffs/` (skipping `artifacts/` and `deleted/`). A new task or topic gets a new task folder with `handoff-001.md`; a follow-up that continues the same task gets the next number in that folder. Then:

- **None exist:** create a new handoff. Don't ask.
- **This session already wrote or updated a handoff:** update that same file. Don't ask.
- **The user's notes ask for a separate, new, or follow-up file** (or one in another repo): create a follow-up handoff linked to the handoff they name, or to the one this session resumed from. Don't ask.
- **Otherwise:** ask one multiple-choice question (AskUserQuestion in Claude Code, a numbered list elsewhere) and wait for the answer. Offer:
  - **Update `<file>`**: the handoff this session resumed from (read through resume mode, an attached file, or one the user pointed to). Mark it as recommended when the session stayed on that file's topic.
  - **Create a follow-up handoff linked to `<file>`**: mark it as recommended when the session resumed from a handoff and then moved to a new topic or phase.
  - **Update** one of up to 3 other recently modified handoffs whose topic matches this session's work. Show each one's title.
  - **Create a new handoff**: mark it as recommended when this session didn't resume from a handoff.

### 3. Write or update

- **Any file:** work from this session that falls outside the file's `Scope:` goes in the handoff that owns it, updated the same way. If no handoff owns it, offer a follow-up in a new task folder. Don't add side-topic sections.
- **New:** write the file from the template below.
- **Follow-up:** write a new file from the template, plus:
  - Set `Parent:` to the parent handoff, and `Related:` to any others. Use an absolute path when the handoff is in another repo.
  - Fill **Background from parent** with 3–5 lines: what the parent was about and where it stood at the split.
  - Start a new session lineage. Don't copy the parent's.
  - Re-read the parent, then add this file to its `Follow-ups:` line. If work moved out of the parent, add one line to its **Exact next step**, such as "Phase 2 work continues in `<file>`." Change nothing else in the parent.
  - When the user asks for the handoff in another repo, write it to a task folder in that repo's `.handoffs/` (create it with its ignore rule if needed) and link both files the same way.
- **Update:** re-read the file right before writing, because another session may have changed it. Then rewrite it as one current document. Don't append a session log, and don't stack "Update <date>" or "Previous update" blocks: the current status goes in the plain summary at the top of **Objective**, and older status is folded into the body or dropped.
  - Carry forward the Q&A, decisions, and evidence that are still valid.
  - Update state that changed, and move finished items into the outcomes.
  - When this session proved something in the file wrong, fix it and say so in one line (`The previous handoff said X; it's actually Y because Z.`) so nobody reintroduces it.
  - Drop what's obsolete and no longer useful as background.
  - Add this session to the `Sessions:` line, and update the title's latest session and count.
- **Size:** if the file is over about 50 KB after writing, compact it:
  - First save the full current version as `artifacts/handoff-<NNN>-full-<YYYY-MM-DD>.md` in the task folder.
  - Shorten finished items to one outcome line each, with the commit, PR, or ticket.
  - Replace evidence that later evidence overrode with one line: "superseded by …".
  - Keep every Q&A, decision, and piece of evidence that is still valid. Compacting only removes what's out of date.
  - If it's still over about 50 KB, suggest a follow-up handoff for the next phase.

### 4. Report

Tell the user the path, whether it was created or updated, and how to resume: attach the file in a new session, or run `/handoff resume`. If this session finished a handoff's work or replaced it, ask for permission to move it to `deleted/`, and if the user agrees, move it and fix its links (see **Expired handoffs**).

## Handoff template

Use these sections in this order. Keep every section and subsection; if one has nothing, write `None` so it's clear it was considered.

```markdown
# Handoff: <task title> (sessions <first session8> → … → <latest session8>, <N> sessions)

> **For the agent reading this:** This is a handoff from an earlier session. Read all of it before doing anything. If the user gave no other instruction, start at **Exact next step**. If they gave a prompt, read this file first, then work on their prompt using this context. Don't re-ask anything under **Q&A, clarifications and decisions** or re-run anything under **Evidence** unless something contradicts it. If you're asked for a handoff later in this session, update this file: `.handoffs/<task-slug>/handoff-<NNN>.md`.

Repo: <name> · Branch: <branch> · Created <YYYY-MM-DD> by session <session8> · Updated <YYYY-MM-DD> by session <session8>
Sessions: <every session8 that touched this file, oldest first>
Scope: Covers <what this handoff owns>. Not here: <related work> (see <path>).
Parent: <path to parent handoff, or none> · Related: <paths, or none> · Follow-ups: <paths, or none>

## Background from parent

For follow-up handoffs: 3–5 lines on what the parent was about and where it stood at the split, and when the parent needs to be read. Otherwise `None`.

## Objective

Start with 3–5 plain sentences someone new to the work can follow: what it is, why it matters, and where it stands. Then the details. For multi-item work, add a table of items and outcomes.

## Exact next step

The very first action, specific enough to start without searching: files, commands, IDs, and line or tile numbers. If anything is under **Waiting on**, the first action is to ask the user about every row in one message, then follow each row's **Then do** steps.

### Waiting on

One row per blocker: a person's reply, a deploy, a freeze, an access request, an approval.

| Who or what | Where | Since | What was asked | How to check | Then do |
|---|---|---|---|---|---|
| <person or event> | <Slack channel or link, PR, ticket> | <YYYY-MM-DD HH:MM TZ> | <the exact ask> | <ask the user, or check X> | 1. … 2. … 3. … |

## Discussion and understanding

Keep specific questions and answers in Q&A; this section holds the bigger picture.

### Topics discussed
Each topic, the conclusion reached, and what was left open.

### How it works
The picture built during the session, so the next session doesn't study it again: how repos or modules connect, what's shared between environments, how a flow runs. Plain words, with file pointers instead of pasted code.

### Why
The reasons behind the main choices, and the options that were rejected.

## Q&A, clarifications and decisions (don't re-ask)

### Agent asked, user answered
- **Q:** <question you asked> **A:** <the user's answer>

### User asked, agent answered
- **Q:** <the user's question> **A:** <your answer, detailed enough that nobody re-explains or contradicts it>

### From others
- <who> (<Slack channel, PR, or ticket>, <date>): <what they said or decided>

### Decisions and constraints
- Decisions, confirmations, preferences, and constraints, such as "The user opens PRs themselves."

## Active context

### Git
One row per repo and branch. Write `None` if the project isn't a git repo or no branch was involved.

| Repo | Branch | Created from, and why | Commits (hash · message) | Pushed? (ahead/behind) | PR | PR status (date checked) | Notes |
|---|---|---|---|---|---|---|---|
| <repo path> | <branch> | <base branch>: <reason for the branch> | `abc1234` <message> | <yes/no, +N/−N vs origin> | <link or none> | <open/approved/merged/not verified> (<YYYY-MM-DD>) | <remote commits not yet local: count, latest 5 with author; anything else> |

- **Uncommitted changes:** <files, or none>
- **Resume on:** <repo path> @ <branch>, or `none`. The next session switches to this branch (see **Git setup**).

### State
Worktrees, background jobs, and other state outside git.

### Evidence (don't re-run)
Findings with their source (command, query, doc, or screenshot) and date. Include what the user pasted or showed, with its key lines or values and a source such as "pasted by user from the cloud console, <date>". Don't copy whole pastes.

### Drafts and outputs
Text given to the user, and whether it was posted or confirmed.

### Tools and gotchas
Scripts (path, and whether they'll survive), environment quirks, and commands that worked.

### Open questions and unverified items

## File references

Relative paths, grouped by purpose (for example, changed on branch X, or reference only). Don't paste file contents.
```

Writing rules:

- **Complete beats short.** The next session must not repeat work or re-ask questions. Still, don't copy whole files. Quote only the lines that matter.
- **Be concrete:** IDs, commit hashes, paths, numbers, and exact names.
- **Format for scanning:** subsections, bullets, and tables.
- **Use absolute dates,** not "yesterday" or "today".
- **Redact** API keys, passwords, tokens, and PII.

## Git setup

Get the repo onto the right branch before any work starts. Used by resume mode and by new tasks (see **Resume mode**). These are the only git actions this skill runs at the start of work; run no others.

Skip it silently if the folder isn't a git repo or has no `origin`. Do it for each repo in the handoff's **Git** table; for a new task, for the current repo.

1. **Check for changes.** Run `git status --porcelain`. If anything is listed, stop, show it to the user, and ask what to do. Never stash, discard, or switch branches over uncommitted changes.
2. **Fetch.** Run `git fetch origin`. If it fails, write "couldn't fetch, remote not checked", stay on the current branch, and continue.
3. **Pick the branch.**
   - A handoff: the branch on its `Resume on:` line.
   - No handoff, or its **Git** table is `None`, or `Resume on:` is `none`: the default branch. Find it with `git symbolic-ref --short refs/remotes/origin/HEAD` (drop the `origin/` prefix). If that fails, use whichever of `main`, `master`, `develop` exists on `origin`.
   - If the handoff's branch is gone from both local and `origin` (for example deleted after a merge), say so and use the default branch.
   - If the handoff's branch is gone from `origin` but still exists locally, use the default branch, then do step 5.
4. **Switch and pull.** Run `git checkout <branch>`. If the branch exists only on `origin`, run `git checkout -b <branch> --track origin/<branch>`. Then run `git pull --ff-only origin <branch>`. If the pull can't fast-forward, report the divergence and don't merge or rebase.
5. **Clean up a merged branch.** Only when the handoff's branch is gone from `origin` but still exists locally. Never touch the default branch or a branch whose PR is open.
   - Run `gh pr view <branch> --json state,headRefOid` (add `--repo <owner>/<name>` if `gh` can't tell the repo from the remote).
   - If `state` is `MERGED` and `git rev-parse <branch>` equals `headRefOid`, nothing local was left unpushed: run `git branch -D <branch>`. `-D` is needed because a squash merge leaves the branch looking unmerged.
   - Otherwise (not merged, tips differ, or `gh` isn't available), keep the branch and say one line, for example `kept <branch>: has local commits not in the merged PR`. Never force-delete on a guess.
   - When you next write the handoff, record the PR as `merged` and the branch as deleted locally, and set `Resume on:` to `none`.
6. **Report, working branches only.** If you switched to the default branch, say nothing when it succeeds (problems from steps 1, 2 and 4, and a kept branch from step 5, are still reported). For a working branch, say one line: `<branch> @ <short hash>, ahead/behind origin by N`.

## Resume mode

1. **Pick the handoff.**
   - If the user named one (a path, task folder, or session8), use it. A task folder means its highest-numbered handoff.
   - Otherwise, if only one task folder exists, use its highest-numbered handoff.
   - Otherwise, ask one multiple-choice question listing up to 4 handoffs, most recently updated first (recommended), each with its task folder, title, and updated date. Skip `deleted/`.
   - **No handoff exists, or the user says this is a new task:** run **Git setup** for the current repo (default branch), then work on the user's prompt. Skip the rest of this list.
2. **Read the whole file.**
3. **Set up git.** Run **Git setup** for each repo in the handoff's **Git** table. Then compare each working branch with its table row and, in one line, point out only what drifted: commits or remote commits that aren't in the table (count, and who pushed the latest) and PR status changes. If `gh` works, refresh each PR's status. Say nothing when nothing changed. If the handoff has no git details, this step is the same as a new task: default branch, fetch, pull, and no report.
4. **Remember the path.** A later `/handoff` in this session updates this file.
   - Read a `Parent:` or `Related:` handoff only when this file says it depends on it, or the user's prompt asks about it.
5. **Continue.**
   - **No prompt:** do the **Exact next step**. If it says to ask the user something, ask it.
   - **Prompt:** work on the prompt using the handoff as context. Do the **Exact next step** only if the prompt calls for it. If the prompt falls outside the file's `Scope:`, say in one line which handoff owns it, then do what the user asked.
   - **The prompt unblocks something** (for example "got edit access" or "approved and merged"): match it to its **Waiting on** row and start that row's **Then do** steps without asking again.
6. **Don't redo settled work.** Don't re-ask answered questions or re-run evidence unless something contradicts it.

A handoff attached to a new session without `/handoff resume` works the same way: the note at the top of each file tells the agent to follow these steps.
