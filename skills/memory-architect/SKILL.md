---
name: memory-architect
description: >-
  Standardizes the 5-file .memory/ Memory Bank structure, Domain Profiles
  (WEB, APP, GAME), Anti-Bloat compression rules, and /mem-review sync for
  long-running Antigravity projects.
---

# Memory Architect

Defines the standard `.memory/` structure, domain-specific templates, and anti-bloat rules used by `/mem-init`, `/mem-handoff`, `/mem-resume`, and `/mem-review`.

## 1. The 5 Standard Files in `.memory/`

1. **`project-brief.md`** *(rarely changes)*: Project goal, domain type (`WEB` / `APP` / `GAME` / `HYBRID`), tech stack, coding conventions, and run/build/test commands.
2. **`architecture.md`**: Directory layout, data flow, core modules (tailored to the active Domain Profile).
3. **`decisions.md`**: Architectural & technical decision log using the strict format:
   `[YYYY-MM-DD] Quyết định | Lý do | Đánh đổi`
   *(Prevents future sessions from accidentally reversing settled choices.)*
4. **`progress.md`**: Exactly 3 sections:
   - `## Done`
   - `## In Progress`
   - `## Next / Backlog`
5. **`handoff.md`**: Hot session handoff containing:
   - `## Trạng thái hiện tại`
   - `## File đang sửa dở`
   - `## Bug / Vướng mắc đang mở`
   - `## 1-3 bước tiếp theo chính xác`
   - `## Lệnh kiểm chứng`

*(Use `/mem-review` anytime after major refactors to audit and sync `.memory/` against actual code, and `/mem-extract` to stage/merge notes via `.memory/inbox/` from near-full or parallel chats.)*

---

## 2. Domain Profiles (Customize `project-brief.md` & `architecture.md`)

- **`WEB`**: Frontend/Backend stack, Routing/Pages, State Management, API Contract, UI/Styling system, required Env vars (`.env.example`).
- **`APP`**: Target platform (Mobile/Desktop/CLI/Backend), Layered architecture, Navigation/UI Lifecycle, Local DB/Persistence, Device/SDK constraints.
- **`GAME`**: Engine/Framework, Game Loop & State Machine (screens/states), Entities/Physics/Scaling rules, Assets/Sprites/Audio pipeline, Tuning constants table.

---

## 3. Anti-Bloat Rules
- Keep every file inside `.memory/` concise and **under ~150 lines**.
- Never paste long code snippets into `.memory/` — record only technical summaries, symbol names, and file paths.
- When `## Done` in `progress.md` exceeds **20 bullet items**, automatically compress older milestones into 2–3 summary lines or move them into `.memory/archive/log-YYYY-MM.md`.
