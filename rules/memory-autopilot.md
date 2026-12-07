# Memory Autopilot

1. **Activation**: Apply ONLY when `.memory/` exists at the workspace root. Otherwise, operate normally without mentioning `.memory/`.
2. **Auto-Log Checkpoint**: Immediately after finishing a meaningful milestone (feature/component done, hard bug fixed, schema/structure change, or passing build/test):
   - Briefly update `.memory/progress.md` and `.memory/handoff.md`.
   - If a key technical decision was made (library, algorithm, architecture), append 1 line to `.memory/decisions.md`.
   - NEVER log trivial edits/typos or paste long code blocks; write concise technical summaries + file paths only.
3. **Context Pressure Alert**: Proactively trigger handoff when ANY occurs: (a) > ~15–20 deep turns, (b) heavy multi-file reads or > 3–4 debug-loop turns, (c) completing a major milestone before switching areas, or (d) context feels heavy/diluted.
   - Immediately update `.memory/handoff.md` and append at the very end of your reply:
     `⚠️ [CONTEXT HANDOFF] Ngữ cảnh phiên này đã dày. Ký ức mới nhất đã được chốt vào .memory/handoff.md. Bạn hãy mở đoạn chat mới và gõ /mem-resume để làm tiếp mượt mà!`
