---
name: mem-review
description: >-
  Audit and sync .memory/ against actual codebase state (with dry-run or scoped
  path support) without modifying any source code files. Triggered by /mem-review.
---

# /mem-review — Audit & Sync Memory Bank

When the user runs `/mem-review` (optionally with a scope like `/mem-review src/api` or dry-run `/mem-review chỉ báo cáo`):

## Step 1: Pre-check & Safety Rule
- If `.memory/` does not exist at the workspace root, inform the user and suggest `/mem-init`.
- **Immutable Safety Rule**: `/mem-review` may **ONLY** edit files inside `.memory/`. **NEVER** modify, delete, or format any source code file in the project.

## Step 2: Smart Audit Scan (Token-Efficient)
Read all 5 files in `.memory/`, then compare against the real codebase while **ignoring** `node_modules`, `.git`, `dist`, `build`, `target`, `bin`, `obj`, `__pycache__`, `.venv`, and heavy binary media:
1. Check current directory tree and verify every file path mentioned in `architecture.md`, `progress.md`, and `handoff.md`.
2. If Git is present, run `git status` and `git log -n 10 --stat` to spot recent major refactors.
3. Read core dependency/config files (`package.json`, `pom.xml`, `build.gradle`, `*.csproj`, `requirements.txt`, `Cargo.toml`, or game engine config) to detect Tech Stack changes.
4. Deep-scan Domain Profile essentials declared in `project-brief.md`:
   - `WEB`: Routes/Pages, API endpoints/contracts, State store, `.env.example`.
   - `APP`: Entry points, layers/Navigation, DB/Model schemas, SDK/Runtime versions.
   - `GAME`: Game loop, State Machine (screens/states), Entities/Physics/Constants, Assets directory paths.

## Step 3: Drift Analysis (4 Categories)
1. **Đường dẫn chết / Cấu trúc mới**: Deleted/renamed files or new modules missing from `architecture.md`.
2. **Lệch Stack & Contract**: Changed libraries, APIs, schemas, or constants vs. `project-brief.md` / `architecture.md`.
3. **Tiến độ lỗi thời & Phình file**: `In Progress` items actually finished, `handoff.md` bugs already resolved, or any `.memory/` file > ~150 lines (Anti-Bloat violation).
4. **Xung đột với `decisions.md` (Needs Confirmation)**: Code contradicts a logged architectural decision. **NEVER** overwrite old decisions silently — flag them to ask the user.

## Step 4: Sync & Compress
- If the user requested `"chỉ báo cáo"` / `"dry-run"`, stop here and output the report.
- Otherwise:
  - Update `project-brief.md`, `architecture.md`, `progress.md`, and `handoff.md` to match actual code 100%.
  - Compress excess `## Done` items (>20 bullets) into `.memory/archive/log-YYYY-MM.md`.
  - Keep conflicted entries in `decisions.md` untouched until confirmed.

## Step 5: Compact Comparison Report
Output a concise report:
- **Tổng quan độ khớp:** (Sạch / Lệch nhẹ / Lệch nặng sau refactor)
- **Đã tự động cập nhật:** (Modified `.memory/` files + key synced items)
- **Đã nén Anti-Bloat:** (Có / Không)
- **Cần bạn xác nhận (Xung đột `decisions.md`):** (If any, ask clearly whether to keep the old rule or update to the new decision)
