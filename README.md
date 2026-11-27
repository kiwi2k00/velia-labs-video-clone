# VĖLIA LABS Video Clone Skill (`velia-labs-video-clone`)

Agent Skill đóng gói toàn bộ quy trình sản xuất và bộ quy tắc **VĖLIA LABS / FlowBoard** để clone hoặc tạo mới video drama ngắn `9:16` (`1080p`, `24fps`) phong cách Parisian Old Money trên **Google Flow (Omni 1.2 Flash)** và master bằng **FFmpeg**.

## Cấu trúc thư mục

```text
velia-labs-video-clone/
├── SKILL.md                          # File skill chính (Guardrails + Prompt Locks + 7-Step Runbook)
├── GEMINI.md                         # Bản mẫu project rule (copy vào root workspace nếu cần)
├── README.md                         # Tài liệu hướng dẫn cài đặt & sử dụng
└── references/
    └── character-prompts.md          # Bộ prompt tạo nhân vật phụ (90s Glamour / Old Money)
```

## Nội dung đóng gói

1. **Core Characters Lock:** Danh sách 4 nhân vật gốc trên Google Flow (`Elena`, `Luca`, `Lucas`, `Clara`) cùng filename chuẩn.
2. **Visual, Skin Realism & Audio Invariants:** Prompt lock chuẩn ARRI Alexa Mini LF (chống da sáp/CGI, full-bleed `9:16`, zero watermark/subtitle/logo, chỉ thoại tiếng Anh + ambient foley, không nhạc nền).
3. **Google Flow Operational Guardrails:** Quy tắc vận hành trình duyệt chống bot (`type_text`, 1 clip/lần, kiểm tra số lượng chip `Thành phần`, Single-Setup Rule, dọn file raw Veo3 an toàn).
4. **7-Step Production Runbook:** Từ phân tích video mẫu → kịch bản Single-Setup → Storyboard `9:16` → Render `Omni 1.2 Flash` → QA Gate → Upscale `1080p` → FFmpeg Master (`-crf 16`, `24fps`).
5. **Supporting Character Prompt Reference:** Bảng biến thể modular để tạo nhân vật phụ mới.

## Cài đặt

### Dùng làm Global Skill (Antigravity / Gemini)
Copy toàn bộ thư mục repo này vào:
- **Windows:** `%USERPROFILE%\.gemini\config\skills\velia-labs-video-clone\`
- **macOS / Linux:** `~/.gemini/config/skills/velia-labs-video-clone/`

### Dùng làm Workspace Skill + Rule
1. Copy thư mục này vào `<your-workspace>/.agent/skills/velia-labs-video-clone/`.
2. *(Tùy chọn)* Copy file `GEMINI.md` ra thư mục gốc `<your-workspace>/GEMINI.md` để áp dụng guardrail cố định cho mọi phiên làm việc.

## Skill / Công cụ đi kèm khuyến nghị
- **`ffmpeg-skill`** (yêu cầu FFmpeg 6.1+ & Python 3.10+)
- **`chrome-devtools`** MCP server (để tự động hóa Google Flow trên Chrome)
