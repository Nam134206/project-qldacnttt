# 01. TỔNG QUAN VÀ MỤC TIÊU DỰ ÁN NCKH

> **Thông tin tài liệu & Phân công thực hiện**
> - **Dự án / Đề tài NCKH:** Xây dựng hệ thống AI Agent tư vấn và tìm JOB thông minh cho sinh viên mới ra trường
> - **Mã nhiệm vụ:** Task 01 — Xác định phạm vi dự án từ đề tài NCKH
> - **Nhóm thực hiện:** `nhom12-66httt2` (Lớp `66HTTT2`)
> - **Thành viên phụ trách chính:** **Phạm Văn Nam** — MSV: `2451160813` — Vai trò: **Nhóm trưởng (Project Manager - PM)**
> - **Email:** `namp90541@gmail.com`
> - **Phiên bản:** v1.0 | **Ngày lập:** 08/12/2026 | **Trạng thái:** Phê duyệt nội bộ nhóm

---

## 1. Thông Tin Định Danh Dự Án (Project Charter Summary)

| Thuộc tính | Nội dung chi tiết |
| :--- | :--- |
| **Tên đề tài NCKH** | Xây dựng hệ thống AI Agent tư vấn và tìm JOB thông minh cho sinh viên mới ra trường |
| **Tên viết tắt / Hệ thống** | **SmartCareer AI Agent** |
| **Học phần** | Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT) |
| **Giảng viên hướng dẫn** | Đỗ Oanh Cường |
| **Đơn vị thực hiện** | Nhóm 12 — Lớp `66HTTT2` (05 thành viên: PM, BA, TL, QA, Dev) |
| **Thời gian thực hiện dự kiến** | 16 tuần (từ `01/12/2026` đến `28/03/2027`) |
| **Mô hình quản lý** | Kết hợp **Predictive (Waterfall)** cho hồ sơ phạm vi/NCKH và **Iterative Agile (Sprint 2 tuần)** cho phát triển sản phẩm MVP |

---

## 2. Bối Cảnh Và Bài Toán Thực Tiễn Cần Giải Quyết

### 2.1. Bối cảnh thị trường lao động đối với sinh viên mới ra trường
Trong bối cảnh thị trường tuyển dụng ngành Công nghệ Thông tin và các khối ngành kinh tế - kỹ thuật có tính cạnh tranh ngày càng cao, sinh viên năm cuối và sinh viên mới tốt nghiệp (Fresher/Intern) thường gặp rào cản lớn khi chuyển tiếp từ môi trường học thuật sang thị trường lao động thực tế. Dù số lượng tin tuyển dụng trên các nền tảng trực tuyến rất lớn, tỷ lệ ứng tuyển thành công của sinh viên mới ra trường vẫn thấp do thiếu định hướng nghề nghiệp rõ ràng và không nắm bắt kịp yêu cầu kỹ năng thực tế của doanh nghiệp.

### 2.2. Các vấn đề cốt lõi (Pain Points) cần giải quyết
1. **Hạn chế của tìm kiếm theo từ khóa (Keyword-based Search):** Các cổng việc làm truyền thống chủ yếu khớp từ khóa cứng (ví dụ: tìm đúng cụm từ "ReactJS", "SQL") mà không hiểu ngữ nghĩa tương đồng, mức độ thành thạo hoặc bối cảnh dự án đồ án của sinh viên, dẫn đến kết quả gợi ý bị nhiễu (đề xuất cả vị trí Senior yêu cầu 3–5 năm kinh nghiệm cho sinh viên mới ra trường).
2. **Thiếu đánh giá khoảng trống kỹ năng (Skill Gap Analysis):** Sinh viên nộp CV hàng loạt nhưng không biết CV của mình thiếu kỹ năng cốt lõi nào so với mô tả công việc (Job Description - JD) mục tiêu, cũng như không biết cách chỉnh sửa cách diễn đạt thành tích học tập/đồ án trong CV.
3. **Thiếu công cụ tư vấn nghề nghiệp cá nhân hóa 24/7:** Dịch vụ tư vấn hướng nghiệp tại trường đại học thường bị giới hạn về nhân sự và thời gian, không thể giải đáp chi tiết theo từng hồ sơ cá nhân (chỉ ra lộ trình học bù kỹ năng cụ thể hoặc mô phỏng hỏi đáp phỏng vấn theo từng JD).
4. **Rủi ro "ảo giác" (Hallucination) của Chatbot LLM thông thường:** Nếu chỉ dùng các mô hình ngôn ngữ lớn (LLM) tổng quát mà không kết nối dữ liệu việc làm thực tế, chatbot dễ bịa đặt tên công ty, mức lương hoặc yêu cầu tuyển dụng không có thật.

### 2.3. Hướng tiếp cận giải pháp của đề tài NCKH
Đề tài đề xuất kiến trúc **AI Agent tích hợp RAG (Retrieval-Augmented Generation) và Tool-Calling**:
- Thay vì chỉ trả lời hội thoại đơn thuần, AI Agent đóng vai trò một **trợ lý hướng nghiệp chủ động**: tự động phân tích CV đầu vào, gọi công cụ truy xuất ngữ nghĩa (Hybrid Vector + Keyword Search) trên kho dữ liệu tin tuyển dụng Fresher/Intern đã chuẩn hóa, xếp hạng mức độ phù hợp kèm **giải thích minh bạch (Explainable Matching)**, chỉ ra **Skill Gap**, và đề xuất lộ trình nâng cấp năng lực sát với từng vị trí.

---

## 3. Mục Tiêu Dự Án Theo Tiêu Chí SMART

Mục tiêu của dự án được xác định cân bằng trên 3 trụ cột: **(1) Kết quả Nghiên cứu khoa học**, **(2) Chất lượng Sản phẩm phần mềm MVP**, và **(3) Kỷ luật Quản lý dự án**.

### 3.1. Bảng tổng hợp mục tiêu SMART

| Mã mục tiêu | Nội dung mục tiêu | Specific (Cụ thể) | Measurable (Đo lường được) | Achievable (Khả thi) | Relevant (Liên quan) | Time-bound (Thời hạn) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **OBJ-01** | Xây dựng kho dữ liệu việc làm & bộ phân loại kỹ năng cho Freshers | Thu thập, làm sạch, gắn nhãn cấp bậc Intern/Fresher và chuẩn hóa Skill Taxonomy | Tối thiểu **1.000 tin tuyển dụng** sạch, **>= 150 kỹ năng** chuẩn hóa, **0%** trùng lặp bản ghi | Dùng script crawl dữ liệu công khai kết hợp LLM chuẩn hóa schema | Làm nền tảng dữ liệu thực tế cho RAG & Semantic Matching | Hoàn thành trước **Tuần 07** (`18/01/2027`) |
| **OBJ-02** | Phát triển Engine phân tích CV & gợi ý việc làm chính xác | Trích xuất cấu trúc CV (PDF/DOCX), tính điểm khớp ngữ nghĩa và giải thích lý do phù hợp | Độ chính xác gợi ý **Precision@5 >= 80%**, **MRR >= 0.75** trên tập kiểm thử chuẩn; độ phủ trích xuất CV **>= 90%** | Áp dụng Hybrid Search (Dense Embedding + BM25) và LLM Reranking | Giải quyết trực tiếp bài toán tìm job không đúng cấp độ | Hoàn thành lõi ở **Tuần 11** (`15/02/2027`) |
| **OBJ-03** | Xây dựng AI Career Advisor Agent đa lượt có kiểm soát ảo giác | AI Agent ghi nhớ ngữ cảnh, gọi Tool tìm job, phân tích Skill Gap, tư vấn lộ trình học & phỏng vấn thử | Độ trễ bắt đầu phản hồi (TTFT) **<= 3 giây**; tỷ lệ ảo giác tin tuyển dụng **<= 3%**; độ chính xác gọi Tool **>= 90%** | Sử dụng kiến trúc Agent (LangGraph/Tool-calling) gắn RAG grounding | Khẳng định tính mới "AI Agent thông minh" của đề tài NCKH | Hoàn thành & tích hợp ở **Tuần 12** (`22/02/2027`) |
| **OBJ-04** | Kiểm chứng thực nghiệm & đánh giá mức độ hài lòng người dùng | Triển khai phiên bản MVP Web App cho nhóm sinh viên năm cuối/mới ra trường trải nghiệm (UAT) | Tối thiểu **30 sinh viên** tham gia thử nghiệm; **>= 85%** kịch bản kiểm thử đạt Pass; điểm hài lòng (CSAT) **>= 4.0/5.0** | Thực hiện ngay trên sinh viên lớp `66HTTT2` và sinh viên năm cuối trong khoa | Cung cấp bằng chứng khoa học thực nghiệm cho báo cáo NCKH | Hoàn thành trước **Tuần 15** (`15/03/2027`) |
| **OBJ-05** | Hoàn thiện hồ sơ QLDA & Báo cáo tổng kết NCKH đúng chuẩn | Nộp đầy đủ hồ sơ QLDA trên GitHub (`nhom12-66httt2`) và Báo cáo NCKH/Slide bảo vệ | **100% thành viên (5/5)** tham gia commit hợp lệ; **100%** tài liệu nghiệm thu đạt tiêu chí giảng viên | Phân công rõ ràng theo WBS & RACI, họp tiến độ hàng tuần | Đáp ứng chuẩn đầu ra học phần QLDACNTT và hội đồng NCKH | Hoàn thành trước **Tuần 16** (`28/03/2027`) |

---

## 4. Sản Phẩm Cốt Lõi Dự Kiến (Core Products & Deliverables)

Dự án bàn giao tổng cộng **05 nhóm sản phẩm chính** (`DEL-01` đến `DEL-05`), trong đó sản phẩm phần mềm cốt lõi là hệ thống Web Application **SmartCareer AI Agent** gồm 04 phân hệ chức năng:

| Mã nhóm | Tên sản phẩm cốt lõi | Mô tả giá trị mang lại |
| :---: | :--- | :--- |
| **DEL-01** | **Hồ sơ Quản lý dự án & Báo cáo NCKH** | Bộ tài liệu quản lý dự án chuẩn hóa (Scope, WBS, RACI, Change Control, Risk Register) và Báo cáo khoa học trình bày phương pháp luận, kiến trúc AI Agent và kết quả thực nghiệm. |
| **DEL-02** | **Tài liệu Đặc tả & Thiết kế kiến trúc (SRS & SAD)** | Đặc tả yêu cầu chức năng/phi chức năng, sơ đồ kiến trúc Multi-Agent/RAG, thiết kế CSDL PostgreSQL + Vector Store và bộ UI/UX Wireframe. |
| **DEL-03** | **Kho dữ liệu việc làm Fresher & Skill Taxonomy** | Tập dữ liệu tin tuyển dụng sạch (đã loại bỏ trùng lặp, lọc đúng cấp bậc thực tập/mới ra trường) và từ điển kỹ năng chuẩn hóa phục vụ truy xuất ngữ nghĩa. |
| **DEL-04** | **Hệ thống MVP Web App SmartCareer AI Agent** | Ứng dụng web hoàn chỉnh gồm 4 phân hệ:<br>1. **CV Parser & Skill Gap Analyzer:** Đọc CV PDF/DOCX, trích xuất kỹ năng/kinh nghiệm và đối chiếu thiếu hụt so với vị trí mục tiêu.<br>2. **Semantic Job Matching Engine:** Tìm kiếm & xếp hạng việc làm theo ngữ nghĩa kèm giải thích điểm mạnh/điểm yếu từng cặp CV–JD.<br>3. **AI Career Advisor Agent:** Hội thoại đa lượt hỗ trợ định hướng nghề nghiệp, đề xuất lộ trình học bổ sung và mô phỏng câu hỏi phỏng vấn theo JD.<br>4. **Web UI Dashboard:** Giao diện thân thiện cho sinh viên thao tác và quản lý kết quả tư vấn. |
| **DEL-05** | **Hồ sơ Kiểm thử, Thực nghiệm & Hướng dẫn vận hành** | Test Plan, Test Cases, báo cáo đánh giá thực nghiệm độ chính xác mô hình (`Precision@K`, `MRR`, `Hallucination Rate`), kết quả khảo sát UAT và tài liệu hướng dẫn cài đặt/sử dụng. |

---

## 5. Danh Sách Các Bên Liên Quan Chính (Stakeholders)

### 5.1. Bảng phân tích các bên liên quan (Stakeholder Register)

| Mã SH | Bên liên quan | Vai trò / Nhóm | Mối quan tâm & Kỳ vọng chính | Mức độ Ảnh hưởng | Mức độ Quan tâm | Chiến lược quản lý & Giao tiếp |
| :---: | :--- | :--- | :--- | :---: | :---: | :--- |
| **SH-01** | **Đỗ Oanh Cường** | Giảng viên hướng dẫn / Chủ trì nghiệm thu học phần | Đề tài có hàm lượng NCKH rõ ràng, tài liệu QLDA bài bản, 100% thành viên tham gia thực chất trên GitHub, sản phẩm demo chạy ổn định | **Cao** | **Cao** | Báo cáo tiến độ định kỳ theo từng mốc nhiệm vụ (`task01`, `task02`...), xin phê duyệt phạm vi và nghiệm thu qua GitHub/buổi hướng dẫn |
| **SH-02** | **Phạm Văn Nam** (PM) | Nhóm trưởng / Điều phối dự án | Dự án đúng tiến độ 16 tuần, không trượt phạm vi (Scope Creep), các thành viên phối hợp nhịp nhàng và hoàn thành đúng vai trò | **Cao** | **Cao** | Họp đứng (Sync) nhóm hàng tuần, theo dõi bảng công việc và kiểm soát thay đổi phạm vi |
| **SH-03** | **Lê Thu Hòa** (BA) | Thành viên phân tích nghiệp vụ & phạm vi | Yêu cầu người dùng rõ ràng, tiêu chí nghiệm thu đo lường được, In-Scope và Out-of-Scope minh bạch | **Trung bình - Cao** | **Cao** | Phối hợp chặt chẽ với PM và TL trong giai đoạn phân tích đặc tả và rà soát Change Request |
| **SH-04** | **Trần Công Hoan** (TL) | Thành viên Tech Lead / Kiến trúc sư hệ thống | Kiến trúc AI Agent khả thi, độ chính xác RAG cao, tối ưu chi phí token LLM, code sạch và dễ bảo trì | **Cao** | **Cao** | Chủ trì Review thiết kế kỹ thuật, chốt tech stack và ước lượng nỗ lực kỹ thuật |
| **SH-05** | **Vũ Hải Đường** (QA) | Thành viên Đảm bảo chất lượng & Nghiệm thu | Có đủ Test Case bao phủ chức năng & AI quality, tài liệu hồ sơ nhất quán, không có lỗi nghiêm trọng khi bàn giao | **Trung bình - Cao** | **Cao** | Tham gia rà soát ngay từ giai đoạn viết Scope/SRS để xây dựng tiêu chí nghiệm thu chuẩn xác |
| **SH-06** | **Phạm Việt Hoàng** (Dev) | Thành viên Lập trình Full-stack & CSDL | Đặc tả kỹ thuật rõ ràng, API/Schema ổn định, tích hợp trơn tru giữa Frontend, Backend và AI Agent | **Trung bình - Cao** | **Cao** | Nhận backlog từ TL/PM theo từng Sprint, cập nhật tiến độ code và hỗ trợ đánh giá tác động kỹ thuật khi có thay đổi |
| **SH-07** | **Sinh viên năm cuối / mới ra trường** | Người dùng cuối (End-Users) & Đối tượng UAT | Dễ sử dụng, gợi ý việc làm sát thực tế (không đòi hỏi nhiều năm kinh nghiệm), nhận xét CV hữu ích, phản hồi nhanh | **Trung bình** | **Cao** | Khảo sát nhu cầu đầu vào (Tuần 2–3) và mời tham gia kiểm thử trải nghiệm UAT (Tuần 13–14) |
| **SH-08** | **Hội đồng đánh giá NCKH / Bộ môn HTTT** | Đơn vị thẩm định học thuật | Tính mới khoa học, phương pháp đánh giá định lượng minh bạch, trích dẫn và đạo đức dữ liệu (ẩn danh dữ liệu cá nhân) | **Cao** | **Trung bình** | Chuẩn hóa phương pháp thực nghiệm, bảng số liệu so sánh Baseline vs AI Agent và tuân thủ ẩn danh dữ liệu CV |
| **SH-09** | **Nguồn dữ liệu tuyển dụng & Nhà cung cấp LLM API** | Hệ thống/Tác nhân bên ngoài | Tuân thủ giới hạn truy cập dữ liệu công khai (robots.txt / rate limit), kiểm soát chi phí và quota API | **Trung bình** | **Thấp** | Thiết kế cơ chế thu thập dữ liệu tuân thủ chuẩn mực, có cache dữ liệu và cơ chế fallback mô hình |

---

## 6. Lộ Trình Mốc Thời Gian Tổng Quan (High-Level Milestones)

| Mốc | Tên cột mốc (Milestone) | Thời điểm dự kiến | Đầu ra xác nhận hoàn thành |
| :---: | :--- | :---: | :--- |
| **M1** | **Chốt Phạm vi & Kế hoạch dự án** | Tuần 03 (`20/12/2026`) | Hoàn tất bộ hồ sơ Task 01 (`01`–`05`), `danhsachnhom.md` và khảo sát nhu cầu sinh viên |
| **M2** | **Đóng băng Đặc tả & Kiến trúc (Design Freeze)** | Tuần 06 (`10/01/2027`) | Phê duyệt nội bộ tài liệu SRS, Kiến trúc AI Agent/RAG, Schema CSDL và Wireframe UI |
| **M3** | **Hoàn thiện Alpha MVP (Code Complete)** | Tuần 12 (`22/02/2027`) | Tích hợp hoàn chỉnh 4 phân hệ phần mềm trên môi trường thử nghiệm nội bộ |
| **M4** | **Hoàn tất Thực nghiệm NCKH & Nghiệm thu** | Tuần 16 (`28/03/2027`) | Có bộ số liệu thực nghiệm AI (`Precision@5`, `MRR`, `UAT`), Báo cáo NCKH và bàn giao trên GitHub |

---

*Tài liệu này là cơ sở khởi đầu để các thành viên triển khai chi tiết Tuyên bố phạm vi (`02_tuyen_bo_pham_vi.md`), Cấu trúc phân rã công việc (`03_wbs_phan_ra_cong_viec.md`), Ma trận RACI (`04_raci_va_kiem_soat_pham_vi.md`) và Quy trình kiểm soát thay đổi phạm vi (`05_kiem_soat_thay_doi_pham_vi.md`).*
