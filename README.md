# Antigravity Memory Bank & Session Handoff — Cheatsheet

Tài liệu tra cứu nhanh quy trình quản lý **trí nhớ dài hạn (`.memory/`)** và **bàn giao ngữ cảnh (Session Handoff)** cho AI Coding Agent trên Google Antigravity, hỗ trợ đầy đủ 3 hệ dự án **Web / App / Game**.

---

## 1. Kiến trúc hệ thống

### A. Cấu trúc Plugin Global (`memory-bank`)
Đặt tại `%USERPROFILE%\.gemini\config\plugins\memory-bank\` (Windows) hoặc `~/.gemini/config/plugins/memory-bank/` (macOS/Linux):

```text
memory-bank/
├── plugin.json
├── rules/
│   └── memory-autopilot.md        # Rule ngầm always_on (~9 dòng, siêu nhẹ token)
└── skills/
    ├── memory-architect/SKILL.md  # Khuôn mẫu 5 file .memory/, 3 Domain Profiles, Anti-Bloat
    ├── mem-init/SKILL.md          # /mem-init
    ├── mem-extract/SKILL.md       # /mem-extract & /mem-extract merge
    ├── mem-handoff/SKILL.md       # /mem-handoff
    ├── mem-resume/SKILL.md        # /mem-resume
    └── mem-review/SKILL.md        # /mem-review
```

### B. Cấu trúc bộ nhớ trong từng dự án (`.memory/`)
```text
.memory/
├── project-brief.md   # Mục tiêu, Domain Profile, Tech Stack, lệnh build/run/test (ít đổi)
├── architecture.md    # Cây thư mục, phân hệ, luồng dữ liệu, hằng số/contract cốt lõi
├── decisions.md       # Nhật ký chốt kiến trúc: [YYYY-MM-DD] Quyết định | Lý do | Đánh đổi
├── progress.md        # Done / In Progress / Next (tự nén sang archive khi Done > 20 mục)
├── handoff.md         # Bản bàn giao nóng: file sửa dở, bug mở, 1–3 bước tiếp theo
├── inbox/             # (Tạm) Vùng đệm hứng tri thức từ /mem-extract trước khi merge
└── archive/           # (Tạm/Lưu trữ) Log cũ sau khi nén Anti-Bloat & bản gốc đã extract
```

> **Luật Anti-Bloat:** Mỗi file trong `.memory/` luôn giữ gọn **dưới 150 dòng** để mỗi lần nạp lại ngữ cảnh ở phiên chat mới chỉ tốn vài nghìn token.

---

## 2. Bảng tra nhanh 5 lệnh Slash (`/`)

| Lệnh | Mục đích | Khi nào dùng | Model gợi ý |
| :--- | :--- | :--- | :--- |
| `/mem-init [web\|app\|game] ...` | Khởi tạo `.memory/` theo đúng Domain Profile | Bắt đầu dự án mới tinh (hoặc repo chưa có chat cũ) | `Gemini 4 Carbon Medium` |
| `/mem-extract [tên-phân-hệ]` | Vắt "tri thức ẩn" ra `.memory/inbox/` (chế độ **Zero-Scan**, không quét ổ đĩa) | Trong từng đoạn chat cũ dài hoặc chat lỡ tràn `80–95%` | `Gemini 4 Hydrogen Medium` |
| `/mem-extract merge` | Đọc toàn bộ `inbox/`, đối chiếu code thật, khử trùng lặp và đúc thành 5 file `.memory/` | Mở **1 đoạn chat mới tinh (0%)** sau khi đã extract xong | `Gemini 4 Carbon Medium` |
| `/mem-handoff` | Chốt tiến độ hiện tại và viết mới `handoff.md` | Khi Context chạm `60–70%`, xong 1 pha lớn, hoặc sắp nghỉ tay | `Gemini 4 Hydrogen Medium` |
| `/mem-resume [yêu cầu thêm]` | Nạp `.memory/`, đối chiếu file sửa dở, tóm tắt `<= 6 dòng` và làm tiếp | Câu đầu tiên ngay khi mở đoạn chat mới tinh | `Carbon Medium` / `Claude Sonnet 5.5` |
| `/mem-review [phạm vi \| chỉ báo cáo]` | Chỉ đọc code thật để vá chỗ lệch trong `.memory/` (tuyệt đối không sửa source code) | Sau refactor lớn, tự code tay nhiều, hoặc sau `3–4` lần handoff | `Gemini 4 Carbon Medium` |

---

## 3. Quy trình thực chiến từ đầu tới cuối

### Giai đoạn 1 — Đưa dự án vào hệ thống (Làm 1 lần đầu)
* **Dự án mới tinh:** Mở chat mới → chọn `Gemini 4 Carbon Medium` → gõ `/mem-init [web/app/game] + tech stack & mục tiêu`.
* **Dự án đang làm dở có nhiều đoạn chat cũ:**
  1. Vào từng đoạn chat cũ → hạ xuống `Gemini 4 Hydrogen Medium` → gõ `/mem-extract [tên-phân-hệ]`.
  2. Mở 1 đoạn chat mới tinh (`0%`) → chọn `Gemini 4 Carbon Medium` → gõ `/mem-extract merge`.
  3. Xác nhận các điểm xung đột (nếu có) theo code thực tế trên đĩa, sau đó đóng hẳn các đoạn chat cũ.

### Giai đoạn 2 — Code hằng ngày (Autopilot tự chạy)
* Khi thư mục `.memory/` tồn tại ở root workspace, rule `memory-autopilot.md` tự động bật.
* Sau mỗi mốc có ý nghĩa (xong feature, fix bug khó, đổi schema, pass test), AI tự ghi log vào `progress.md`, `handoff.md` và `decisions.md`.
* Bạn chỉ việc code bình thường, không cần nhắc ghi chép.

### Giai đoạn 3 — Giao ca khi gần tràn Context

#### A. Luồng chuẩn (Ngưỡng vàng `60% – 70%` Context hoặc khi AI báo `⚠️ [CONTEXT HANDOFF]`)
1. Hạ model về **`Gemini 4 Hydrogen Medium`** để chốt sổ nhẹ và tiết kiệm hạn mức.
2. Nếu AI **chưa** tự cảnh báo `⚠️ [CONTEXT HANDOFF]`, gõ `/mem-handoff`. *(Nếu AI vừa hiện cảnh báo và đã lưu `handoff.md` rồi thì bỏ qua bước này).*
3. **Kiểm tra 15 giây:** Mở `.memory/handoff.md` đọc lướt mục việc đang dở & bước kế tiếp. Thấy sai ý nào thì sửa tay trực tiếp trong file Markdown.
4. Đóng hẳn đoạn chat cũ, bấm `+` tạo đoạn chat mới tinh (`0%`).
5. Chọn model code chính (`Gemini 4 Carbon Medium` hoặc `Claude Sonnet 5.5 Medium`) rồi gõ:
   * `/mem-resume` *(tóm tắt gọn rồi chờ lệnh)*
   * hoặc `/mem-resume làm tiếp bước 1 ngay luôn` *(nạp xong chạy thẳng vào code)*.

#### B. Luồng "cứu hỏa" (Khi lỡ để Context vọt lên `80% – 95%`)
1. Tuyệt đối **không** chạy build/test hay quét lại thư mục trong phiên này.
2. Hạ ngay về **`Gemini 4 Hydrogen Medium`** → gõ `/mem-extract [tên-việc-đang-làm]` (Zero-Scan).
3. Mở chat mới (`0%`) → chọn **`Gemini 4 Carbon Medium`** → gõ `/mem-extract merge` rồi code tiếp.

### Giai đoạn 4 — Bảo trì bộ nhớ (Chống "trôi ký ức")
* Chạy `/mem-review` sau mỗi đợt **refactor lớn**, **merge nhánh Git**, hoặc khi bạn **tự sửa code tay nhiều** ngoài khung chat.
* Dùng `/mem-review chỉ báo cáo` nếu muốn xem danh sách điểm lệch trước khi cho phép sửa `.memory/`.
* Nếu code thực tế đi ngược lại một dòng trong `decisions.md`, AI sẽ dừng lại hỏi để bạn chốt giữ luật cũ hay đổi sang quyết định mới.

---

## 4. Chiến lược chọn Model tiết kiệm Quota

| Nhóm công việc | Model ưu tiên | Ghi chú |
| :--- | :--- | :--- |
| `/mem-extract`, `/mem-handoff`, sửa lặt vặt, viết log/docs | `Gemini 4 Hydrogen Medium` | Nhanh, nhẹ, ít tốn hạn mức nhất |
| `/mem-init`, `/mem-extract merge`, `/mem-review`, code feature hằng ngày | `Gemini 4 Carbon Medium` hoặc `Claude Sonnet 5.5 Medium` | Cân bằng tốc độ và độ chính xác |
| Debug lỗi dị, thiết kế kiến trúc, cân chỉnh vật lý/thuật toán | `Gemini 4 Neon Medium` hoặc `Claude Opus 5.5 Medium` | Suy luận sâu, hạn chế sót edge-case |
| Refactor diện rộng, điều phối nhiều bước phức tạp | `Orchestrator Gemini 4 Neon High` | Chỉ bật ở chat mới nhẹ ngữ cảnh; tránh dùng khi Context `> 60%` |

> **Mẹo xoay vòng Quota:** Khi rổ hạn mức `Gemini Models` (khung 5h) xuống thấp, cứ chuyển ngang sang `Claude Sonnet 5.5 Medium` / `Claude Opus 5.5 Medium` để code tiếp — toàn bộ ngữ cảnh đã nằm sẵn trong `.memory/` nên đổi model giữa chừng không bị đứt mạch.

---

## 5. Trọng tâm lưu trữ theo từng Domain Profile

| Domain | Bắt buộc giữ trong `.memory/` | Tuyệt đối tránh nhồi vào `.memory/` |
| :--- | :--- | :--- |
| **WEB** | Routes/Pages, API Contract (JSON schema), State Management, quy ước UI/Styling, biến `.env` mẫu | File CSS dài, mock JSON hàng trăm dòng |
| **APP** | Kiến trúc phân lớp, Navigation/Lifecycle, Schema DB cục bộ, phiên bản SDK/JDK/Runtime đang khóa | Stacktrace lỗi dài (chỉ lưu nguyên nhân gốc & cách fix) |
| **GAME** | Game Loop, State Machine, hệ tọa độ/Viewport, tỉ lệ Sprite & Filter, bảng hằng số vật lý/hitbox | Tọa độ từng frame lẻ hoặc toàn bộ data map |

---

## 6. Kết hợp `.memory/` với Git (`.gitignore`)

Chọn **1 trong 2** cách tùy phong cách làm việc của dự án:

**Cách 1 — Giữ lịch sử Git sạch (Dự án cá nhân trên 1 máy):**
```gitignore
# Ignore toàn bộ bộ nhớ AI cục bộ
.memory/
```

**Cách 2 — Đồng bộ trí nhớ AI theo từng nhánh Git / nhiều máy:**
```gitignore
# Chỉ bỏ vùng đệm và bản nén cũ, giữ lại 5 file .md cốt lõi
.memory/inbox/
.memory/archive/
```

---

## 7. Cài đặt lại Plugin từ GitHub sang máy mới

Clone repo chứa plugin này và copy vào thư mục plugins của Antigravity:

**Windows (PowerShell):**
```powershell
git clone https://github.com/<your-username>/<your-repo>.git "$env:USERPROFILE\.gemini\config\plugins\memory-bank"
```

**macOS / Linux:**
```bash
git clone https://github.com/<your-username>/<your-repo>.git ~/.gemini/config/plugins/memory-bank
```

Sau khi copy xong, mở Antigravity → bấm `Ctrl + Shift + P` → chạy **Reload Window** là toàn bộ 5 lệnh `/mem-*` sẵn sàng ở phạm vi Global.