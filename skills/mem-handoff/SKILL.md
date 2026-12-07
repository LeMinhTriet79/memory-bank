---
name: mem-handoff
description: >-
  Flush current session progress, decisions, and a crisp hot handoff into
  .memory/handoff.md before closing the IDE or switching chats. Triggered by
  /mem-handoff.
---

# /mem-handoff — Session Handoff

When the user runs `/mem-handoff`:

1. **Review Session Work**: Inspect what was completed in the current session, which files were modified, any remaining bugs, and verification commands run.
2. **Sync Memory Files**:
   - Update `.memory/progress.md` (`Done`, `In Progress`, `Next / Backlog`).
   - Append any newly settled architectural/technical choices to `.memory/decisions.md` (`[YYYY-MM-DD] Quyết định | Lý do | Đánh đổi`).
   - Apply `memory-architect` Anti-Bloat compression if `## Done` exceeds 20 items (archive to `.memory/archive/log-YYYY-MM.md`).
3. **Rewrite `.memory/handoff.md`**:
   - Write a crisp, self-contained handoff covering: `Trạng thái hiện tại`, `File đang sửa dở`, `Bug / Vướng mắc đang mở`, `1-3 bước tiếp theo chính xác`, and `Lệnh kiểm chứng` so a brand-new AI session can resume immediately.
4. **Report**:
   - Confirm handoff is saved and remind the user to open a new chat and type `/mem-resume`.
