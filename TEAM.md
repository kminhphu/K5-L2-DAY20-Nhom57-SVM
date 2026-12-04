# Nhóm Day 20

- Level học: L2
- Hình thức: nhóm
- Mã nhóm hoặc mã cá nhân Coach cấp: N37
- Làm cá nhân: nhóm đối chiếu trên overlap clip (mã + tài khoản GitHub): không áp dụng (làm nhóm)

| Tài khoản GitHub | Vai vòng 1 → vòng 2 | Phần việc hoặc tệp phụ trách |
|---|---|---|
| `kminhphu` | Data Lead và Annotator 1 (bí danh CVAT: `minhphu`) → Kiểm chéo clip của Annotator 2 (`clip_164`, `clip_289`) & quản lý nộp bài | Kiểm `session.md`, tạo Project & 9 task CVAT, `clip_metadata.csv`; gán độc lập `clip_086` (`v0`/`v1`, thử `f00`), gán riêng `clip_023` & `clip_089`; Slide 2; commit & push repo |
| `bayvai20kg` | Annotator 2 (bí danh CVAT: `bayvai`) → Kiểm chéo clip của Annotator 3 (`clip_126`, `clip_406`) | Gán độc lập `clip_086` (`v0`/`v1`, thử `f25`), gán riêng `clip_164` & `clip_289`; review pre-label Task 2 trên `clip_289` (`prelabel/`) |
| `giappd-ai` | Annotator 3 (bí danh CVAT: `giappd`) → Kiểm chéo clip của Annotator 1 (`clip_023`, `clip_089`) | Gán độc lập `clip_086` (`v0`/`v1`, thử `f49`), gán riêng `clip_126` & `clip_406`; Slide 5 |
| `kieubac2006-sudo` | Reviewer / QA → Guideline Owner | Chạy `selftest.py`, `prelabel_acceptance` (`prelabel_report.md`), `check_tracks`, `iaa_video` (`iaa_report.md`), phân xử `N37_clip_086_team-gold.xml`, lập `qc2_sheet.csv` (63 nhãn: 9 × 7 clip), `gold_compare` (`gold_report.md`), `scrub` & `session verify`; Slide 3 |
| `Russia-phanng` | Guideline Owner → Reviewer / QA | Soạn & cập nhật `guideline_v0.pdf` / `guideline_v1.pdf`, tổng hợp `edge_cases.csv` (≥ 5 ca), gửi ≥ 3 CR (`cr_ids.txt` / `cr_form.csv`), `changelog.md`, hỗ trợ kiểm mẫu QC & viết `decision.md`, `exit_ticket_retro.md`; Slide 1 & 4 (`present.pdf`) |

Nếu lớp yêu cầu đối chiếu MSSV, điền thông tin đó qua kênh nộp của lớp.
