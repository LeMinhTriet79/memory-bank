---
name: mem-resume
description: >-
  Resume work in a fresh chat by reading .memory/ in priority order, verifying
  referenced code files on disk, and summarizing state. Triggered by /mem-resume.
---

# /mem-resume — Resume Session

When the user runs `/mem-resume` (optionally followed by an instruction to continue):

1. **Read `.memory/` in Strict Priority Order**:
   1. `.memory/handoff.md`
   2. `.memory/project-brief.md`
   3. `.memory/architecture.md`
   4. `.memory/decisions.md`
   5. `.memory/progress.md`
   *(If `.memory/` does not exist, inform the user and suggest `/mem-init`.)*
2. **Verify Against Disk**: Briefly inspect the key code files referenced in `handoff.md` so your mental state matches the actual files on disk 100%.
3. **Present Compact Summary (Max 6 Lines)**:
   - **Dự án & Giai đoạn hiện tại:** ...
   - **Vừa làm xong:** ...
   - **Đang vướng (nếu có):** ...
   - **Bước tiếp theo đề xuất:** ...
4. **Re-arm & Proceed**: Re-activate `memory-autopilot` Auto-Log mindset. Ask the user to confirm — or proceed directly into the next step if `/mem-resume` included a request to continue immediately.
