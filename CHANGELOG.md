# Changelog

All notable changes to this repository are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and each skill follows
[Semantic Versioning](https://semver.org/). Each skill's current version lives in
the `metadata.version` field of its `SKILL.md`. Git tags use `<skill>-v<version>`,
for example `handoff-v1.0.0`.

## handoff

### [1.1.2] - 2026-12-28

#### Changed

- Fewer tokens: removed duplicated and wordy text in write mode, session IDs, file picking, writing rules and `Resume on:`.
- Handoffs leave out empty sections instead of writing `None`. **Objective** and **Exact next step** are always kept.

### [1.1.1] - 2026-12-28

#### Added

- Git setup deletes the local copy of a branch once its PR is merged and the branch is gone from `origin`. It deletes only when the local tip equals the PR's final commit, so no unpushed work is lost. Otherwise it keeps the branch and says why.

### [1.1.0] - 2026-12-28

#### Added

- **Git** table in the handoff template: branch, why it was created, commits, pushed state, PR, PR status with date checked, and a `Resume on:` line.
- **Git setup** section: fetch `origin`, switch to the right branch, and `pull --ff-only` before work starts. It stops and asks if the working tree has uncommitted changes.
- Resume mode now switches to the branch in the handoff. With no handoff, no git details, or a new task, it uses the default branch (`origin/HEAD`, else `main`, `master` or `develop`).

#### Changed

- Write mode fills the **Git** table from live git state instead of running generic checks.
- Git output stays small: only working branches are recorded or reported, never the default branch. Remote commits are a count plus the latest 5, and a clean default-branch pull is silent.

### [1.0.0] - 2026-12-11

#### Added

- Initial public release.
- Write mode: capture a session as a handoff document in `.handoffs/<task-slug>/`.
- Resume mode: load a handoff, check for drift, and continue from the exact next step.
- Follow-up handoffs linked to a parent, with size compaction and expiry handling.
