---
name: mem-init
description: >-
  Initialize the .memory/ Memory Bank in the current workspace using
  memory-architect Domain Profiles (WEB, APP, GAME). Triggered by /mem-init.
---

# /mem-init — Initialize Memory Bank

When the user runs `/mem-init` (optionally with a project description):

1. **Inspect Workspace**: Check whether the current workspace already has source code or is an empty project.
2. **Determine Profile & Core Facts**:
   - If code exists, infer **Domain Profile** (`WEB` / `APP` / `GAME` / `HYBRID`), **Tech Stack**, **Run/Build commands**, and **MVP Goal** from config/source files (`package.json`, `build.gradle`, `pyproject.toml`, etc.).
   - If the workspace is completely empty, ask at most **3 concise questions** to lock: project type (`web` / `app` / `game` / `hybrid`), Tech Stack, and MVP Goal.
3. **Create `.memory/`**:
   - Read `memory-architect` and create `.memory/` at the workspace root with all 5 standard files (`project-brief.md`, `architecture.md`, `decisions.md`, `progress.md`, `handoff.md`) tailored to the chosen Domain Profile and kept well under 150 lines each.
4. **`.gitignore` Check**:
   - If `.gitignore` exists at the workspace root and does not mention `.memory/`, ask/propose whether the user wants to add `.memory/` to `.gitignore`.
5. **Confirm Ready**:
   - Reply concisely confirming `.memory/` is initialized, `memory-autopilot` Auto-Log is active, and you are ready for the first task.
