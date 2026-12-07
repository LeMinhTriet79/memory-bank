---
name: mem-extract
description: >-
  Extract tacit knowledge from near-full or parallel chats into .memory/inbox/
  (/mem-extract [subsystem]) without scanning code, or merge and deduplicate
  inbox notes into the 5 standard .memory/ files (/mem-extract merge).
---

# /mem-extract — Extract & Merge Session Memories

Supports **2 modes**:

---

## Mode 1: Extract in Place — `/mem-extract [tên-phân-hệ]` *(Default)*

Run inside an old or nearly full conversation (70–95% context):

1. **ZERO-SCAN RULE (Mandatory)**:
   - **NEVER** scan the directory tree, read source code files, or run build/test commands.
   - Extract **strictly from the existing conversation history** in this chat so minimal remaining context is preserved.
2. **Extract Tacit Knowledge (Max ~120 Lines)**:
   Distill only high-value knowledge that raw code alone cannot easily show:
   - **Phạm vi / Phân hệ**: Which module/area this chat worked on (e.g., `mainmenu-winch`, `level-studio`, `backend-auth`).
   - **Thông số & Quy ước đã chốt**: Constants, formulas, ratios, API contracts, schemas, special run/test commands.
   - **Quyết định & Lý do (Decisions)**: Why this approach was chosen and what alternatives were rejected.
   - **Bẫy & Bug đã giải quyết**: Tricky bugs encountered and their root causes so future chats avoid repeating them.
   - **Tiến độ & Việc dở dang**: Completed milestones (with test results if any), files/functions currently half-edited, and exact next step.
3. **Write to Safe Staging Buffer**:
   - Create `.memory/inbox/` if missing (**NEVER** overwrite the 5 main `.memory/` files).
   - Save to `.memory/inbox/<YYYYMMDD>-<slug-phan-he>.md` (if no subsystem name was passed, infer a short kebab-case slug from the chat).
4. **Compact Confirmation (Max 4 Lines)**:
   - Confirm the exported file path.
   - Remind the user: if other old chats exist for this project, run `/mem-extract` there too; once done, open a brand-new chat and run `/mem-extract merge`.

---

## Mode 2: Merge & Standardize — `/mem-extract merge`

Run inside a **brand-new chat (empty context)** after extracting from 1 or more old chats:

1. **Read Staging & Current Memory**:
   - Read all files in `.memory/inbox/*.md` (and existing `.memory/` files if already present).
   - Read `memory-architect/SKILL.md` for the 5-file standard, Domain Profiles (`WEB` / `APP` / `GAME`), and Anti-Bloat rules.
2. **Light Codebase Cross-Check**:
   - Quickly inspect the workspace directory tree and core config/dependency files to verify file paths, stack versions, and drop outdated details.
3. **Synthesize & Deduplicate into the 5 Standard Files**:
   - Merge all `inbox/` knowledge into `project-brief.md`, `architecture.md`, `decisions.md`, `progress.md`, and `handoff.md`.
   - If multiple subsystems exist, organize `architecture.md` and `progress.md` cleanly by subsystem instead of mixing them.
   - If two old chats contradict each other: keep the version matching current code on disk and list the conflict in the final report for user confirmation.
   - Enforce Anti-Bloat (**< 150 lines per file**).
4. **Archive & Clean Buffer**:
   - Move merged files from `.memory/inbox/` to `.memory/archive/extracted/` (preserving originals for reference) and remove the empty `.memory/inbox/` directory.
5. **Compact Report**:
   - List merged `inbox/` files, status of the 5 updated `.memory/` files, any conflicts needing confirmation, and confirm the workspace is ready to continue coding immediately in this session.
