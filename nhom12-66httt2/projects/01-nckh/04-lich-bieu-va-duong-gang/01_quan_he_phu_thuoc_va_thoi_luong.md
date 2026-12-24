# 01. QUAN HỆ PHỤ THUỘC (PDM) VÀ QUY ĐỔI NỖ LỰC SANG THỜI LƯỢNG

> **Thông tin tài liệu & Phân công thực hiện**
> - **Dự án / Đề tài NCKH:** SmartCareer AI Agent (*Hệ thống AI Agent tư vấn và tìm JOB thông minh cho sinh viên mới ra trường*)
> - **Mã nhiệm vụ:** Task 04 — Lập lịch biểu dự án, mạng công việc và đường găng (CPM)
> - **Nhóm thực hiện:** `nhom12-66httt2` (Lớp `66HTTT2`)
> - **Thành viên phụ trách chính:** **Phạm Văn Nam** — MSV: `2451160813` — Vai trò: **PM** (`Nam134206`)

---

## 1. Quy Ước Lịch Làm Việc Và Công Thức Quy Đổi

- **Ngày bắt đầu dự án (`t = 0`):** `01/12/2026` | **Hạn chót mục tiêu (`T_mục tiêu`):** `28/03/2027` (**118 ngày lịch / 16 tuần**).
- **Khấu trừ lịch học/thi/Tết (từ Task 03):** `13` tuần học bình thường + `1` tuần thi cuối kỳ (`M2` — Tuần 06) + `2` tuần nghỉ Tết Đinh Mùi (`M3` — Tuần 10–11).
- **Quỹ giờ khả dụng thực tế/tuần (`Focus Factor` `0.75–0.80`):**
  - PM (Nam): `7.50h/w` (BT) / `4.50h/w` (Thi/Tết) | BA (Hòa): `7.50h/w` / `4.50h/w`
  - TL (Hoan): `8.80h/w` / `4.80h/w` | QA (Đường): `6.75h/w` / `3.75h/w` | Dev (Hoàng): `8.25h/w` / `4.50h/w`
- **Công thức quy đổi bắt buộc (không chia cho `8h/ngày`):**
  ```text
  Duration (tuần)      = E_gói / Σ(Giờ khả dụng/tuần phân bổ cho gói)
  Duration (ngày lịch) = ⌈ Duration (tuần) × 7 ⌉
  ```

---

## 2. Bảng Quy Đổi `Effort → Duration` Và Quan Hệ Phụ Thuộc (100% WBS Cấp 3)

| Mã WBS | Issue | Tên gói công việc | Phụ trách (`R`) | Effort `E` (h) | Quỹ khả dụng/tuần (h/w) | Duration `D` (ngày) | Predecessors & Loại (`FS`/`SS`/`FF`, Lag) | Lý do phụ thuộc kỹ thuật |
| :---: | :---: | :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| **1.1.1** | `#42` | Project Charter, SMART & Stakeholder | `Nam134206` | 11.00 | 13.0 | **6** | — | Gói khởi đầu dự án. |
| **1.1.2** | `#37` | Khảo sát SV & Literature Review | `hafthle` | 21.50 | 10.0 | **16** | `1.1.1 (FS)` | Cần mục tiêu SMART trước khi thiết kế bảng hỏi khảo sát. |
| **1.1.3** | `#43` | Phạm vi, WBS 3 cấp, RACI & CR | `Nam134206` | 18.00 | 13.0 | **10** | `1.1.1 (FS)` | Cần Project Charter trước khi chốt Scope Baseline. |
| **1.2.1** | `#38` | Đặc tả yêu cầu SRS | `hafthle` | 19.50 | 7.5 | **19** | `1.1.2 (SS+8d)`, `1.1.3 (FS)` | Chốt Scope Baseline xong mới viết SRS; nhận dần kết quả khảo sát. |
| **1.2.2** | `#30` | Kiến trúc AI Agent & Tech Stack | `CongHoan2608` | 21.50 | 10.5 | **15** | `1.2.1 (SS+4d)` | Có luồng nghiệp vụ chính từ SRS là thiết kế kiến trúc AI song song. |
| **1.2.3** | `#31` | Thiết kế CSDL PostgreSQL & pgvector | `CongHoan2608` | 16.50 | 10.5 | **11** | `1.2.1 (SS+8d)`, `1.2.2 (SS+5d)` | Cần mô hình dữ liệu SRS và kích thước vector từ thiết kế AI. |
| **1.2.4** | `#39` | Thiết kế UI/UX Wireframe & Prototype | `hafthle` | 15.50 | 8.5 | **13** | `1.2.1 (SS+8d)` | Có danh sách Use Case SRS là phác thảo Wireframe 6 màn hình. |
| **1.3.1** | `#32` | Dữ liệu `>= 1.000` JD & Skill Taxonomy | `CongHoan2608` | 29.00 | 11.5 | **18** | `1.2.3 (SS+3d)` | Cần JSON Schema bảng `Jobs`/`Skills` để crawler lưu đúng cấu trúc. |
| **1.3.2** | `#33` | Pipeline CV Parser & Skill Gap | `CongHoan2608` | 24.50 | 10.5 | **17** | `1.2.2 (FS)`, `1.3.1 (SS+8d)` | Cần thiết kế AI & một phần Skill Taxonomy để ánh xạ kỹ năng CV. |
| **1.3.3** | `#34` | Semantic Job Matching & Reranking | `CongHoan2608` | 30.50 | 11.5 | **19** | `1.2.2 (FS)`, `1.3.1 (SS+8d)` | Cần chọn Embedding model & tập JD đã làm sạch để tạo chỉ mục. |
| **1.3.4** | `#35` | AI Career Advisor Agent (RAG & Tools) | `CongHoan2608` | 35.00 | 11.5 | **22** | `1.3.2 (FS)`, `1.3.3 (SS+9d)` | Cần xong CV Parser tool và luồng gọi Matching tool. |
| **1.3.5** | `#46` | FastAPI Backend, JWT Auth & Logging | `yunbie666` | 24.50 | 9.0 | **20** | `1.2.3 (SS+4d)` | Cần ERD bảng `Users`/`CVs` để dựng Auth JWT & khung API. |
| **1.4.1** | `#48` | UI Hồ sơ, Tải lên CV & Skill Gap | `yunbie666` | 21.50 | 8.5 | **18** | `1.2.4 (FS)`, `1.3.5 (SS+4d)` | Cần Wireframe đóng băng & API Auth/Upload khởi tạo. |
| **1.4.2** | `#50` | UI Chat AI Agent Streaming (SSE) | `yunbie666` | 23.00 | 8.5 | **19** | `1.2.4 (FS)`, `1.3.4 (SS+7d)` | Cần Wireframe & API Streaming contract từ lõi Agent. |
| **1.4.3** | `#51` | UI Tìm kiếm, Lọc & Giải thích Job | `yunbie666` | 19.50 | 8.5 | **17** | `1.2.4 (FS)`, `1.3.3 (SS+7d)` | Cần Wireframe & schema giải thích kỹ năng từ Matching Engine. |
| **1.4.4** | `#36` | Tích hợp E2E FE–BE–AI & Docker Demo | `CongHoan2608` | 18.50 | 11.5 | **12** | `1.4.1 (FS)`, `1.4.2 (FS)`, `1.4.3 (FS)` | Chỉ tích hợp toàn trình & deploy khi 3 màn hình chính hoàn tất. |
| **1.5.1** | `#47` | Test Plan, 55 Test Cases & QA Fix | `vuhaiduong1411006-crypto` | 27.00 | 9.0 | **21** | `1.2.1 (FS)`, `1.4.4 (FF+4d)` | Viết Test Case theo SRS; kết thúc test hồi quy sau deploy 4 ngày. |
| **1.5.2** | `#49` | Thực nghiệm AI (`P@5/MRR`) & UAT 30 SV | `vuhaiduong1411006-crypto` | 23.00 | 12.0 | **14** | `1.4.4 (FS)`, `1.5.1 (SS+10d)` | Cần môi trường Demo E2E ổn định để mời `>= 30` SV trải nghiệm UAT. |
| **1.5.3** | `#44` | Báo cáo NCKH, User Guide & Slide | `Nam134206` | 28.50 | 13.0 | **16** | `1.5.2 (SS+4d)` | Viết dần khi có số liệu thực nghiệm và phản hồi UAT đầu tiên. |
| **1.5.4** | `#45` | Nghiệm thu nội bộ, GitHub & Bàn giao | `Nam134206` | 12.00 | 13.0 | **7** | `1.5.1 (FS)`, `1.5.2 (FS)`, `1.5.3 (FS)` | Gói kết thúc dự án sau khi xong toàn bộ kiểm thử, UAT & báo cáo. |

> **Kiểm tra cấu trúc mạng (DAG):** Không có vòng lặp; duy nhất `1.1.1` không có Predecessor (điểm bắt đầu) và duy nhất `1.5.4` không có Successor (điểm kết thúc). Không có nút mồ côi.
