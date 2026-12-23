# Changelog

All notable commit-by-commit progressions for this project are documented in this file (most recent first).

---

## [08ed1bf] - 2026-12-23 13:08:18 IST

- **Progression**: `2853b65` --> `046e62b` --> `08ed1bf`
- **Old Commit Hash**: `2853b65` (changelog commit: `046e62b`)
- **New Commit Hash**: `08ed1bf`
- **Timestamp (IST)**: `2026-12-23 13:08:18 IST`
- **Commit Message**: `docs(readme): document repository structure and workflow`

### Progression Summary
Expanded README.md with repository overview, current setup status, folder structure, and Flutter commands.
Documented the two-commit progression workflow, OpenCode wiring, and Windows keylogger setup commands.
Kept documentation accurate to the current template state without inventing unbuilt app details.

### Keylogger Report
The newest log file in setup/keylogger/Windows/logs/ is 2026-12-21__15-02-54.log (1,572 bytes, last updated 2026-12-21 15:35:12).
No keylogger process is currently running, so no new session log was recorded for this README commit.
Unstaged the accidental Common-Template gitlink before committing only README.md.

---

## [2853b65] - 2026-12-22 10:28:02 IST

- **Progression**: `4caf478` --> `2853b65`
- **Old Commit Hash**: `4caf478`
- **New Commit Hash**: `2853b65`
- **Timestamp (IST)**: `2026-12-22 10:28:02 IST`
- **Commit Message**: `chore: add Common-Template files to main`

### Progression Summary
Copied the Common-Template scaffold (Source-Code, apk, assets, setup, .gitignore, opencode.json, and PROMPT.md) to the main branch root.
Kept the existing repository README.md from origin/main intact instead of tracking Common-Template as an embedded gitlink.
Excluded ignored keylogger binary and session log files (klog_main.exe and *.log) per .gitignore.

### Keylogger Report
The newest log file in setup/keylogger/Windows/logs/ is 2026-12-21__15-02-54.log (1,572 bytes, last updated 2026-12-21 15:35:12).
No keylogger process is currently running, so no new keylogger session log was recorded during this commit.
These files complete the template upload to the main branch without adding ignored logs or binaries.

---
