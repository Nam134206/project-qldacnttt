# 03. CẤU TRÚC PHÂN RÃ CÔNG VIỆC (WBS) VÀ TỪ ĐIỂN WBS

> **Thông tin tài liệu & Phân công thực hiện**
> - **Dự án / Đề tài NCKH:** Xây dựng hệ thống AI Agent tư vấn và tìm JOB thông minh cho sinh viên mới ra trường
> - **Mã nhiệm vụ:** Task 01 — Xác định phạm vi dự án từ đề tài NCKH
> - **Nhóm thực hiện:** `nhom12-66httt2` (Lớp `66HTTT2`)
> - **Thành viên phụ trách chính:** **Trần Công Hoan** — MSV: `2451160779` — Vai trò: **Thành viên (Tech Lead - TL)**
> - **Email:** `conghoan.142023@gmail.com`
> - **Phiên bản:** v1.0 | **Ngày lập:** 08/12/2026 | **Phối hợp rà soát:** Phạm Văn Nam (PM), Phạm Việt Hoàng (Dev)

---

## 1. Nguyên Tắc Thiết Kế WBS

Cấu trúc phân rã công việc (Work Breakdown Structure — WBS) của dự án **SmartCareer AI Agent** được xây dựng theo chuẩn **PMBOK** tuân thủ 3 nguyên tắc cốt lõi:
1. **Quy tắc 100% (100% Rule):** Tổng hợp toàn bộ 20 gói công việc ở Cấp 3 bao phủ 100% phạm vi In-Scope và toàn bộ 05 nhóm sản phẩm bàn giao (`DEL-01` đến `DEL-05`) đã cam kết tại `02_tuyen_bo_pham_vi.md`, không thừa hạng mục Out-of-Scope và không sót việc quản lý/kiểm thử.
2. **Định hướng theo sản phẩm bàn giao (Deliverable-Oriented):** Mỗi gói công việc (Work Package) đều gắn với đầu ra cụ thể, kiểm chứng được và có **Definition of Done (DoD)** rõ ràng.
3. **Cấu trúc tối thiểu 3 cấp & Quy tắc 8/80:**
   - **Cấp 1:** Toàn bộ Dự án NCKH (`1.0`).
   - **Cấp 2:** 05 Giai đoạn / Hạng mục chính (`1.1` đến `1.5`).
   - **Cấp 3:** 20 Gói công việc độc lập (`1.1.1` đến `1.5.4`), có ước lượng nỗ lực từ 24 đến 80 giờ công/gói để dễ theo dõi tiến độ theo Sprint 2 tuần.

---

## 2. Sơ Đồ Cây Phân Rã Công Việc (WBS 3 Cấp)

### 2.1. Sơ đồ phân cấp trực quan (Text Tree)

```text
1.0 Dự án NCKH: Hệ thống AI Agent tư vấn và tìm JOB thông minh cho sinh viên mới ra trường
│
├── 1.1 Khởi tạo dự án & Nghiên cứu tổng quan NCKH
│   ├── 1.1.1 Lập Project Charter, xác định mục tiêu SMART và phân tích Stakeholder
│   ├── 1.1.2 Khảo sát nhu cầu sinh viên & Tổng quan tài liệu NCKH (Literature Review)
│   └── 1.1.3 Xác định phạm vi dự án, xây dựng WBS, RACI và quy trình kiểm soát thay đổi
│
├── 1.2 Phân tích yêu cầu & Thiết kế kiến trúc hệ thống
│   ├── 1.2.1 Thu thập yêu cầu nghiệp vụ & Xây dựng tài liệu đặc tả hệ thống (SRS)
│   ├── 1.2.2 Thiết kế kiến trúc AI Agent (Orchestrator, RAG, Tool-Calling) & chọn Tech Stack
│   ├── 1.2.3 Thiết kế CSDL quan hệ (PostgreSQL), Vector Store & mô hình dữ liệu chuẩn hóa
│   └── 1.2.4 Thiết kế giao diện UI/UX (User Flow, Wireframe & Prototype)
│
├── 1.3 Chuẩn bị dữ liệu & Phát triển lõi AI Agent (Backend)
│   ├── 1.3.1 Thu thập, làm sạch dữ liệu tuyển dụng Fresher/Intern & xây dựng Skill Taxonomy
│   ├── 1.3.2 Phát triển Pipeline phân tích CV (CV Parser) & Phân tích Skill Gap
│   ├── 1.3.3 Phát triển Engine Semantic Job Matching & Explainable Reranking
│   ├── 1.3.4 Phát triển AI Career Advisor Agent (Hội thoại đa lượt, lộ trình học & phỏng vấn thử)
│   └── 1.3.5 Phát triển RESTful/Streaming API Backend & cơ chế xác thực người dùng
│
├── 1.4 Phát triển giao diện người dùng (Frontend) & Tích hợp hệ thống
│   ├── 1.4.1 Xây dựng giao diện Hồ sơ cá nhân, Tải lên CV & Báo cáo Skill Gap
│   ├── 1.4.2 Xây dựng giao diện Chat AI Agent tư vấn nghề nghiệp thời gian thực (Streaming)
│   ├── 1.4.3 Xây dựng giao diện Tìm kiếm, Lọc & Xem giải thích chi tiết Job Matching
│   └── 1.4.4 Tích hợp toàn trình (FE-BE-AI), đóng gói Docker & triển khai môi trường Demo
│
└── 1.5 Kiểm thử, Thực nghiệm khoa học & Nghiệm thu bàn giao
    ├── 1.5.1 Lập Test Plan, Test Cases và thực hiện kiểm thử chức năng/tích hợp (QA)
    ├── 1.5.2 Thực nghiệm đánh giá chất lượng mô hình AI (Precision@K, MRR, Hallucination) & UAT
    ├── 1.5.3 Biên soạn Báo cáo tổng kết NCKH, Tài liệu hướng dẫn sử dụng & Slide bảo vệ
    └── 1.5.4 Nghiệm thu nội bộ, kiểm tra chuẩn GitHub & Bàn giao dự án
```

### 2.2. Sơ đồ khối WBS (Mermaid Diagram)

```mermaid
flowchart TD
    P["1.0 Dự án SmartCareer AI Agent (NCKH)"]
    P --> G1["1.1 Khởi tạo & Nghiên cứu NCKH"]
    P --> G2["1.2 Phân tích & Thiết kế kiến trúc"]
    P --> G3["1.3 Dữ liệu & Lõi AI Agent (BE)"]
    P --> G4["1.4 Giao diện (FE) & Tích hợp"]
    P --> G5["1.5 Kiểm thử, Thực nghiệm & Bàn giao"]

    G1 --> W111["1.1.1 Project Charter & SMART"]
    G1 --> W112["1.1.2 Khảo sát & Literature Review"]
    G1 --> W113["1.1.3 Phạm vi, WBS, RACI & CR"]

    G2 --> W121["1.2.1 Đặc tả yêu cầu (SRS)"]
    G2 --> W122["1.2.2 Kiến trúc AI Agent & Tech Stack"]
    G2 --> W123["1.2.3 Thiết kế DB & Vector Store"]
    G2 --> W124["1.2.4 Thiết kế UI/UX Wireframe"]

    G3 --> W131["1.3.1 Job Corpus & Skill Taxonomy"]
    G3 --> W132["1.3.2 CV Parser & Skill Gap"]
    G3 --> W133["1.3.3 Semantic Job Matching"]
    G3 --> W134["1.3.4 AI Career Advisor Agent"]
    G3 --> W135["1.3.5 Backend API & Auth"]

    G4 --> W141["1.4.1 UI Hồ sơ, CV & Skill Gap"]
    G4 --> W142["1.4.2 UI Chat AI Agent Streaming"]
    G4 --> W143["1.4.3 UI Tìm kiếm & Giải thích Job"]
    G4 --> W144["1.4.4 Tích hợp E2E & Deploy Demo"]

    G5 --> W151["1.5.1 Test Plan & QA Testing"]
    G5 --> W152["1.5.2 Thực nghiệm AI & UAT"]
    G5 --> W153["1.5.3 Báo cáo NCKH & Slide"]
    G5 --> W154["1.5.4 Nghiệm thu & Bàn giao"]
```

---

## 3. Từ Điển WBS Chi Tiết (WBS Dictionary)

### 3.1. Hạng mục 1.1 — Khởi tạo dự án & Nghiên cứu tổng quan NCKH

| Mã WBS | Tên gói công việc | Mô tả chi tiết công việc & kỹ thuật | Phụ thuộc | Thời lượng (Tuần) | Ước lượng (Giờ công) | Đầu ra dự kiến & Tiêu chuẩn hoàn thành (DoD) |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| **1.1.1** | Lập Project Charter, xác định mục tiêu SMART và Stakeholder | Xây dựng hồ sơ khởi tạo dự án, làm rõ bài toán thực tiễn của sinh viên mới ra trường, định lượng 05 mục tiêu SMART (`OBJ-01`..`OBJ-05`) và phân tích các bên liên quan. | — | Tuần 01 | 24h | Tệp `01_tong_quan_va_muc_tieu.md` và `danhsachnhom.md` hoàn chỉnh, không còn nội dung giữ chỗ. |
| **1.1.2** | Khảo sát nhu cầu sinh viên & Tổng quan tài liệu NCKH | Thiết kế phiếu khảo sát hành vi tìm việc của sinh viên năm cuối (tối thiểu 50 phản hồi); tổng hợp tối thiểu 10 công trình/bài báo khoa học liên quan đến Job Recommendation, RAG và LLM Agent để xác định khoảng trống nghiên cứu. | 1.1.1 | Tuần 01–03 | 48h | Báo cáo tóm tắt kết quả khảo sát nhu cầu & Bảng tổng quan nghiên cứu liên quan (Literature Matrix) cho chương 1–2 Báo cáo NCKH. |
| **1.1.3** | Xác định phạm vi, WBS, RACI và quy trình kiểm soát thay đổi | Xác lập In-Scope/Out-of-Scope, tiêu chí nghiệm thu Deliverables, phân rã WBS 3 cấp, lập ma trận RACI ánh xạ WBS và thiết lập quy trình Change Request. | 1.1.1 | Tuần 01–02 | 40h | Bộ 04 tệp `02`, `03`, `04`, `05` trong `01-pham-vi-du-an/` được 100% thành viên commit hợp lệ lên nhánh nhóm. |

### 3.2. Hạng mục 1.2 — Phân tích yêu cầu & Thiết kế kiến trúc hệ thống

| Mã WBS | Tên gói công việc | Mô tả chi tiết công việc & kỹ thuật | Phụ thuộc | Thời lượng (Tuần) | Ước lượng (Giờ công) | Đầu ra dự kiến & Tiêu chuẩn hoàn thành (DoD) |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| **1.2.1** | Thu thập yêu cầu & Xây dựng tài liệu đặc tả (SRS) | Chi tiết hóa Use Case, User Story, luồng nghiệp vụ cho 4 phân hệ phần mềm (`DEL-04.1`..`04.4`) và yêu cầu phi chức năng (độ trễ, bảo mật PII, khả năng mở rộng). | 1.1.2, 1.1.3 | Tuần 03–05 | 44h | Tài liệu SRS (`DEL-02`) hoàn chỉnh, được PM, TL và QA rà soát đạt 0 lỗi mâu thuẫn nghiệp vụ. |
| **1.2.2** | Thiết kế kiến trúc AI Agent & lựa chọn Tech Stack | Thiết kế luồng điều phối Agent (Orchestrator State Graph, Tool definitions: `search_jobs`, `analyze_cv_gap`, `suggest_roadmap`, `mock_interview`), chiến lược RAG chống ảo giác và chốt mô hình LLM + Embedding. | 1.1.2, 1.2.1 | Tuần 04–05 | 48h | Tài liệu Thiết kế kiến trúc hệ thống (SAD) kèm sơ đồ Sequence luồng gọi Tool và tiêu chí chọn mô hình AI. |
| **1.2.3** | Thiết kế CSDL quan hệ (PostgreSQL), Vector Store & Data Schema | Thiết kế ERD cho người dùng, CV đã trích xuất, tin tuyển dụng chuẩn hóa, lịch sử hội thoại Agent, bảng nhật ký thực nghiệm; thiết kế cấu trúc Index cho Vector Embedding (`pgvector`/Qdrant). | 1.2.1, 1.2.2 | Tuần 05–06 | 36h | Sơ đồ ERD, kịch bản migration SQL khởi tạo bảng và đặc tả JSON Schema thống nhất giữa BE và AI Pipeline. |
| **1.2.4** | Thiết kế giao diện UI/UX (Wireframe & Prototype) | Thiết kế luồng trải nghiệm người dùng (User Flow) và Wireframe cho màn hình Đăng nhập, Tải CV & Skill Gap, Trang Tìm việc có giải thích và Khung Chat AI Agent. | 1.2.1 | Tuần 05–06 | 36h | Bộ Wireframe hoàn chỉnh (Figma/Draw.io) đạt mốc **M2 (Design Freeze)** trước Tuần 06. |

### 3.3. Hạng mục 1.3 — Chuẩn bị dữ liệu & Phát triển lõi AI Agent (Backend)

| Mã WBS | Tên gói công việc | Mô tả chi tiết công việc & kỹ thuật | Phụ thuộc | Thời lượng (Tuần) | Ước lượng (Giờ công) | Đầu ra dự kiến & Tiêu chuẩn hoàn thành (DoD) |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| **1.3.1** | Thu thập, làm sạch dữ liệu tuyển dụng & Xây dựng Skill Taxonomy | Viết pipeline thu thập & làm sạch tin tuyển dụng Fresher/Intern công khai; lọc bỏ bản ghi rác/trùng lặp; chuẩn hóa bộ `Skill Taxonomy >= 150` kỹ năng và tạo bộ 20 CV ẩn danh + Ground Truth cặp CV–JD. | 1.2.3 | Tuần 05–07 | 64h | Tập dữ liệu `>= 1.000` tin tuyển dụng sạch (`DEL-03`), `0%` trùng lặp, bộ Ground Truth được QA kiểm định. |
| **1.3.2** | Phát triển Pipeline phân tích CV (CV Parser) & Skill Gap | Xây dựng bộ đọc tệp `.pdf`/`.docx`, chuẩn hóa dữ liệu thành JSON có cấu trúc (học vấn, kỹ năng, dự án, kinh nghiệm) và tính toán khoảng trống kỹ năng so với JD/nhóm ngành mục tiêu. | 1.2.2, 1.3.1 | Tuần 07–09 | 56h | Module `DEL-04.1` hoạt động qua API; trích xuất đúng `>= 90%` thông tin trên 20 CV mẫu trong `<= 8 giây/CV`. |
| **1.3.3** | Phát triển Engine Semantic Job Matching & Explainable Reranking | Triển khai tạo Vector Embedding cho JD & CV; xây dựng cơ chế Hybrid Search (Dense Vector + BM25) kết hợp Reranking có ràng buộc cấp bậc Fresher/Intern và sinh giải thích khớp kỹ năng. | 1.2.2, 1.3.1 | Tuần 08–10 | 68h | Module `DEL-04.2` đạt `Precision@5 >= 80%`, `MRR >= 0.75` trên tập Ground Truth, thời gian truy vấn `<= 3 giây`. |
| **1.3.4** | Phát triển AI Career Advisor Agent (Multi-turn RAG & Tools) | Cài đặt Agent với bộ nhớ hội thoại đa lượt (`>= 10` lượt), cơ chế tự quyết định gọi Tool (`search_jobs`, `skill_gap`, `learning_roadmap`, `mock_interview`), kiểm soát Citation/Grounding chống bịa đặt tin tuyển dụng. | 1.3.2, 1.3.3 | Tuần 09–12 | 76h | Module `DEL-04.3` đạt Tool Accuracy `>= 90%`, tỷ lệ ảo giác `<= 3%`, hỗ trợ Streaming phản hồi TTFT `<= 3 giây`. |
| **1.3.5** | Phát triển RESTful/Streaming API Backend & Bảo mật | Xây dựng hệ thống API (FastAPI), xác thực JWT, phân quyền truy cập, giới hạn kích thước tệp CV, ghi log truy vết Agent (Token usage, Latency) và xử lý ngoại lệ API LLM. | 1.2.3, 1.3.2 | Tuần 07–11 | 56h | Bộ API có tài liệu Swagger/OpenAPI đầy đủ, xử lý được lỗi rate-limit/timeout của LLM mà không sập dịch vụ. |

### 3.4. Hạng mục 1.4 — Phát triển giao diện người dùng (Frontend) & Tích hợp hệ thống

| Mã WBS | Tên gói công việc | Mô tả chi tiết công việc & kỹ thuật | Phụ thuộc | Thời lượng (Tuần) | Ước lượng (Giờ công) | Đầu ra dự kiến & Tiêu chuẩn hoàn thành (DoD) |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| **1.4.1** | Xây dựng giao diện Hồ sơ, Tải lên CV & Báo cáo Skill Gap | Hiện thực hóa màn hình Đăng ký/Đăng nhập, kéo-thả tệp CV, xem trước thông tin trích xuất có thể chỉnh sửa và biểu đồ/danh sách Skill Gap trực quan. | 1.2.4, 1.3.5 | Tuần 08–10 | 48h | Màn hình hoạt động mượt mà với API Parser, kiểm tra hợp lệ định dạng `.pdf`/`.docx` và dung lượng `<= 5MB`. |
| **1.4.2** | Xây dựng giao diện Chat AI Agent tư vấn thời gian thực | Xây dựng khung chat hỗ trợ nhận luồng chữ Streaming (SSE/WebSocket), hiển thị trạng thái Agent đang gọi công cụ (Thinking/Tool indicator), thẻ Job đính kèm ngay trong chat và lịch sử phiên tư vấn. | 1.2.4, 1.3.4 | Tuần 10–12 | 52h | Người dùng chat liên tục `>= 10` lượt không giật lag, thẻ Job trong câu trả lời bấm vào xem được chi tiết thật. |
| **1.4.3** | Xây dựng giao diện Tìm kiếm, Lọc & Giải thích Job Matching | Xây dựng trang tìm kiếm ngữ nghĩa kết hợp bộ lọc (địa điểm, hình thức, cấp bậc), thẻ việc làm hiển thị % phù hợp, kỹ năng đáp ứng (xanh) và kỹ năng còn thiếu (cảnh báo). | 1.2.4, 1.3.3 | Tuần 09–11 | 44h | Trang kết quả hiển thị đầy đủ Top-K Job với tối thiểu 02 lý do giải thích cho mỗi Job và liên kết nguồn tham khảo. |
| **1.4.4** | Tích hợp toàn trình (FE-BE-AI) & Triển khai môi trường Demo | Kết nối đồng bộ toàn bộ phân hệ, viết `Dockerfile`/`docker-compose.yml`, thiết lập biến môi trường mẫu `.env.example` và triển khai bản Alpha MVP lên môi trường thử nghiệm cho UAT. | 1.4.1, 1.4.2, 1.4.3 | Tuần 11–12 | 40h | Hệ thống `DEL-04.4` chạy thông suốt end-to-end, đạt mốc **M3 (Alpha MVP Code Complete)**. |

### 3.5. Hạng mục 1.5 — Kiểm thử, Thực nghiệm khoa học & Nghiệm thu bàn giao

| Mã WBS | Tên gói công việc | Mô tả chi tiết công việc & kỹ thuật | Phụ thuộc | Thời lượng (Tuần) | Ước lượng (Giờ công) | Đầu ra dự kiến & Tiêu chuẩn hoàn thành (DoD) |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| **1.5.1** | Lập Test Plan, Test Cases & Thực hiện kiểm thử QA | Xây dựng kế hoạch kiểm thử, viết `>= 50` Test Cases cho cả chức năng UI/API và tình huống biên của AI Agent (CV lỗi, câu hỏi ngoài lề, prompt injection cơ bản); thực hiện test hồi quy và quản lý sửa lỗi (Bug Tracking). | 1.2.1, 1.4.4 | Tuần 10–14 | 56h | Hồ sơ Test Plan/Report; tỷ lệ Test Case Pass `>= 90%`, `0` lỗi mức Critical/High còn tồn đọng. |
| **1.5.2** | Thực nghiệm đánh giá mô hình AI & Khảo sát UAT với sinh viên | Chạy thực nghiệm so sánh Baseline (Keyword/BM25) vs hệ thống AI Agent đề xuất trên tập Ground Truth (đo `Precision@5`, `MRR`, `Latency`, `Hallucination Rate`); tổ chức cho `>= 30` sinh viên dùng thử và thu thập điểm CSAT. | 1.4.4, 1.5.1 | Tuần 13–14 | 52h | Bộ số liệu thực nghiệm khoa học có độ tin cậy cao và Biên bản tổng hợp kết quả UAT (`CSAT >= 4.0/5.0`). |
| **1.5.3** | Biên soạn Báo cáo NCKH, Tài liệu hướng dẫn & Slide bảo vệ | Viết Báo cáo tổng kết NCKH đầy đủ các chương (Đặt vấn đề, Cơ sở lý thuyết, Kiến trúc đề xuất, Thực nghiệm & Thảo luận, Kết luận), viết `User Guide`/`Deployment Guide` và thiết kế Slide trình bày. | 1.5.2 | Tuần 14–16 | 64h | Báo cáo NCKH hoàn chỉnh (`baocao_doan.pdf`), Slide thuyết trình và Tài liệu hướng dẫn cài đặt chạy lại được trong `<= 30` phút. |
| **1.5.4** | Nghiệm thu nội bộ, kiểm tra chuẩn GitHub & Bàn giao dự án | Rà soát chéo toàn bộ deliverables (`DEL-01`..`DEL-05`), kiểm tra lịch sử commit của 5/5 thành viên trên nhánh `nhom12-66httt2`, kiểm tra `.gitignore` không lọt tệp rác/API key và họp tổng kết bàn giao. | 1.5.1, 1.5.2, 1.5.3 | Tuần 16 | 28h | Đạt mốc **M4**, hoàn tất bàn giao 100% hồ sơ & mã nguồn đúng chuẩn học phần QLDACNTT. |

---

## 4. Tổng Hợp Phân Bổ Nỗ Lực Kỹ Thuật Theo Giai Đoạn

| Giai đoạn (WBS Cấp 2) | Số gói công việc | Khoảng thời gian | Tổng giờ công ước lượng | Tỷ trọng (%) |
| :--- | :---: | :---: | :---: | :---: |
| **1.1 Khởi tạo dự án & Nghiên cứu tổng quan NCKH** | 3 | Tuần 01 – Tuần 03 | 112 giờ | 11.4% |
| **1.2 Phân tích yêu cầu & Thiết kế kiến trúc hệ thống** | 4 | Tuần 03 – Tuần 06 | 164 giờ | 16.7% |
| **1.3 Chuẩn bị dữ liệu & Phát triển lõi AI Agent (BE)** | 5 | Tuần 05 – Tuần 12 | 320 giờ | 32.7% |
| **1.4 Phát triển giao diện (FE) & Tích hợp hệ thống** | 4 | Tuần 08 – Tuần 12 | 184 giờ | 18.8% |
| **1.5 Kiểm thử, Thực nghiệm khoa học & Bàn giao** | 4 | Tuần 10 – Tuần 16 | 200 giờ | 20.4% |
| **TỔNG CỘNG TOÀN DỰ ÁN** | **20** | **16 tuần** | **980 giờ** | **100.0%** |

*Nhận xét cân đối nguồn lực:* Với 05 thành viên làm việc trung bình 12–15 giờ/tuần trong 16 tuần (tổng năng lực khả dụng ~960–1.200 giờ), tổng mức ước lượng **980 giờ công** (trung bình ~196 giờ/thành viên) nằm hoàn toàn trong ngưỡng khả thi và có dự phòng hợp lý cho giai đoạn thực nghiệm AI (`1.5.2`).
