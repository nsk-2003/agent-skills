# Changelog

All notable changes to this repository are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and each skill follows
[Semantic Versioning](https://semver.org/). Each skill's current version lives in
the `metadata.version` field of its `SKILL.md`. Git tags use `<skill>-v<version>`,
for example `handoff-v1.0.0`.

## handoff

### [1.0.0] - 2026-12-11

#### Added

- Initial public release.
- Write mode: capture a session as a handoff document in `.handoffs/<task-slug>/`.
- Resume mode: load a handoff, check for drift, and continue from the exact next step.
- Follow-up handoffs linked to a parent, with size compaction and expiry handling.
