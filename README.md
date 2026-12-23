# 25BCS099

Student repository — **Saran R** (`25BCS099`).

This repository is set up for building a cross-platform **Flutter** mobile application (Android & Web) using the `Common-Template` project structure, progression changelog workflow, and Windows development utilities.

> **Status:** Project template and repository workflow are configured on `main`. The Flutter application itself has not yet been scaffolded inside `Source-Code/`. Once the app is created, update this README with the app name, problem statement, features, and screenshots.

---

## Repository Structure

| Path | Purpose |
|---|---|
| `Source-Code/` | Flutter application root. Run all `flutter` commands from this folder. |
| `apk/` | Output location for built release artifacts (`.apk` / `.aab`). Generated, never hand-edited. |
| `assets/screenshots/` | App screenshots saved in display order (e.g., `01-dashboard.png`, `02-list.png`) for documentation and changelogs. |
| `setup/` | Project scaffolding: `.agents/` commit skill, `keylogger/`, `AGENTS.md`, `COMMIT_COMMAND.md`, and `README.md`. |
| `opencode.json` | Wires OpenCode to `./setup/.agents/skills`, `setup/AGENTS.md`, and the `/commit` command (`setup/COMMIT_COMMAND.md`). |
| `PROMPT.md` | Five-step Flutter build prompt template (audit, plan, skeleton, milestones M1–M6, release report). |
| `CHANGELOG.md` | Commit-by-commit progression log (most recent first), maintained by the commit workflow. |
| `.gitignore` | Excludes Flutter build outputs, `android/local.properties`, session logs (`*.log`), and compiled keylogger binaries. |

---

## Getting Started

### 1. Scaffold the Flutter App (when starting)

```powershell
cd Source-Code
flutter create . --project-name <your_app> --org com.example --platforms=android,web
```

### 2. Run the App

```powershell
cd Source-Code
flutter pub get
flutter run -d chrome --web-port=8080   # Web preview in Chrome
flutter run                             # Connected Android device / emulator
```

### 3. Build Release Artifacts

```powershell
cd Source-Code
flutter build apk --release
flutter build appbundle --release
```

Copy built artifacts into `apk/` (e.g., `apk/<app_name>-1.0.0.apk` and `apk/<app_name>-1.0.0.aab`). Large build artifacts should stay out of Git unless explicitly needed.

---

## Commit Progression Workflow

Every checkpoint uses the `commit-progression-changelog-builder` skill in `setup/.agents/skills/commit-progression-changelog-builder/`:

1. Stage your intended changes (do not commit secrets, `android/local.properties`, logs, or generated binaries).
2. Create the primary commit with your commit message.
3. Prepend a progression entry (Progression Summary + Keylogger Report) to `CHANGELOG.md` using `scripts/update_changelog.py`.
4. Commit `CHANGELOG.md` separately as `docs(changelog): record progression for <hash>`.
5. Push both commits to `origin`.

Helper command (from the repository root):

```powershell
python setup/.agents/skills/commit-progression-changelog-builder/scripts/update_changelog.py `
  --changelog CHANGELOG.md --from-git `
  --keylog-dir setup/keylogger/Windows/logs `
  --summary "<3-4 line summary>" `
  --keylog-comparison "<3-4 line keylogger report>" `
  --auto-commit --auto-push
```

---

## Windows Keylogger Utility

`setup/keylogger/Windows/klog_main.cpp` tracks local session activity for the changelog **Keylogger Report** (Windows only):

```powershell
cd setup\keylogger\Windows
.\build.ps1   # Compiles klog_main.exe (requires Visual Studio Build Tools C++ workload)
.\run.ps1     # Starts logging to logs\YYYY-MM-DD__HH-MM-SS.log
.\check.ps1   # Reports BUILT / RUNNING / LOGGING status
```

All `*.log` files and compiled binaries (`klog.exe`, `klog_main.exe`, `*.obj`, `*.pdb`) are ignored by `.gitignore` and kept local.

---

## Repository Details

- **Remote:** `https://github.com/SOCS-Elite-WR-2027/25BCS099.git`
- **Default Branch:** `main`
- **Author:** Saran R (`25BCS099`)
