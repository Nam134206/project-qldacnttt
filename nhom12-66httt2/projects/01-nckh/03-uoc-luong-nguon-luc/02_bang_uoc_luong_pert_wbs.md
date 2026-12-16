# 02. BẢNG ƯỚC LƯỢNG NGUỒN LỰC BOTTOM-UP & PERT 3 ĐIỂM THEO WBS

> **Thông tin tài liệu & Phân công thực hiện**
> - **Dự án / Đề tài NCKH:** Xây dựng hệ thống AI Agent tư vấn và tìm JOB thông minh cho sinh viên mới ra trường (**SmartCareer AI Agent**)
> - **Mã nhiệm vụ:** Task 03 — Ước lượng nguồn lực và Đánh giá nguồn lực dự án NCKH
> - **Nhóm thực hiện:** `nhom12-66httt2` (Lớp `66HTTT2`)
> - **Thành viên phụ trách chính:** **Trần Công Hoan** — MSV: `2451160779` — Vai trò: **Thành viên (Tech Lead - TL)**
> - **Email:** `conghoan.142023@gmail.com`
> - **Phiên bản:** v1.1 | **Ngày lập:** 09/12/2026 | **Cập nhật chuẩn PERT:** 16/12/2026 | **Phối hợp rà soát:** Phạm Văn Nam (PM), Phạm Việt Hoàng (Dev), Vũ Hải Đường (QA)

---

## 1. Phương Pháp Luận Ước Lượng (Bottom-Up + PERT 3 Điểm)

### 1.1. Công thức và quy chuẩn áp dụng
Mỗi gói công việc ở **WBS Cấp 3** (`20` gói công việc `1.1.1`–`1.5.4` trong `03_wbs_phan_ra_cong_viec.md`, ánh xạ 1-1 với `#Issue` thực tế `#30`–`#51` trên GitHub) được ước lượng độc lập bởi thành viên trực tiếp thực hiện và rà soát kỹ thuật bởi Tech Lead theo **phương pháp 3 điểm PERT**:

- `O` *(Optimistic)*: Nỗ lực tối thiểu trong điều kiện thuận lợi nhất (tài liệu/API/dữ liệu sạch, ít lỗi).
- `M` *(Most Likely)*: Nỗ lực khả dĩ nhất trong điều kiện làm việc thực tế của sinh viên.
- `P` *(Pessimistic)*: Nỗ lực tối đa khi phát sinh rủi ro kỹ thuật (rate-limit LLM, layout CV phức tạp, xung đột môi trường).
- **Ràng buộc hợp lệ:** $O \le M \le P$.
- **Công thức tính:**
  $$E = \frac{O + 4M + P}{6} \quad (\text{giờ công kỳ vọng})$$
  $$\sigma = \frac{P - O}{6} \quad (\text{độ lệch chuẩn gói})$$
  $$\sigma_{\text{dự án}} = \sqrt{\sum_{i=1}^{20} \sigma_i^2} \quad (\text{độ lệch chuẩn tổng thể theo phương sai cộng dồn})$$

### 1.2. Ngưỡng cảnh báo rủi ro tiến độ theo độ bất định (`sigma`)
- `sigma <= 3.0h`: Độ bất định **Thấp** (công việc quen thuộc, ít phụ thuộc ngoại vi).
- `3.0h < sigma < 5.0h`: Độ bất định **Trung bình – Cao** (`⚠️ Cảnh báo` — cần theo dõi sát theo tuần).
- `sigma >= 5.0h`: Độ bất định **Cao / Rủi ro trọng yếu** (`🚨 Rủi ro tiến độ cao` — bắt buộc thiết kế phương án giảm thiểu và trích quỹ dự phòng).

### 1.3. Đối chiếu với ước lượng sơ bộ Task 01 (`980h`)
- Tại Task 01 (`03_wbs_phan_ra_cong_viec.md`), nhóm ước lượng đơn điểm sơ bộ là **980 giờ công** (đã ngầm gộp đệm an toàn vào từng gói).
- Tại Task 03, nhóm loại bỏ phần đệm ngầm để tính giá trị kỳ vọng PERT thuần túy là **`880.00 giờ công`**, sau đó tách riêng thành dòng **Quỹ dự phòng rủi ro 15% (`132.00 giờ công`)** theo đúng chuẩn PMBOK (Checklist `C08`), đưa tổng ngân sách nỗ lực có dự phòng lên **`1.012,00 giờ công`** (chênh `+32h` / `+3.3%` so với sơ bộ, hoàn toàn nằm trong tổng năng lực khả dụng **`1.142,10 giờ công`**).
- **Tuyệt đối không** đưa các hạng mục **Out-of-Scope** (B2B HR Portal, Auto-Apply, Voice/Video Interview, OCR ảnh scan phức tạp, Payment Gateway, đa ngành ngoài CNTT) vào bảng ước lượng.

---

## 2. Bảng Ước Lượng PERT 3 Điểm Cho 100% WBS Cấp 3 (20 Gói Công Việc)

### 2.1. Hạng mục 1.1 — Khởi tạo dự án & Nghiên cứu tổng quan NCKH

| Mã WBS | `#Issue` | Tên gói công việc | `O` (h) | `M` (h) | `P` (h) | **`E` (h)** | `sigma` (h) | $\sigma^2$ | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates) |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.1.1** | `#42` | Lập Project Charter, mục tiêu SMART, Stakeholder & Họp khởi động | 18 | 21 | 30 | **22.0** | 2.0 | 4 | Thấp | 01 tài liệu tổng quan (~10 trang), 05 mục tiêu SMART, 09 Stakeholders (`01_tong_quan_va_muc_tieu.md`) + 03 buổi họp sync Tuần 1–3 (`1.5h/buổi`). |
| **1.1.2** | `#37` | Khảo sát nhu cầu sinh viên & Tổng quan tài liệu NCKH (Literature Review) | 33 | 42 | 57 | **43.0** | 4.0 | 16 | `⚠️ Cảnh báo` | Thiết kế form khảo sát + thu thập `>= 50` phản hồi (`11h`); đọc, tóm tắt `12` bài báo khoa học về RAG/Job Matching (`2.2h/bài ≈ 26h`); lập Literature Matrix (`6h`). |
| **1.1.3** | `#43` | Xác định phạm vi, WBS 3 cấp, RACI & Quy trình kiểm soát thay đổi | 27 | 36 | 45 | **36.0** | 3.0 | 9 | Thấp | Soạn 04 tài liệu (`02`–`05` Task 01, ~550 dòng Markdown, 20 gói WBS + 20 dòng RACI + biểu mẫu CR) mất ~`7h/tài liệu` + `8h` họp rà soát chéo 5 thành viên. |
| **Cộng 1.1** | — | **Tổng giai đoạn 1.1 (3 gói)** | **78** | **99** | **132** | **101.0** | — | **29** | — | *Thấp hơn sơ bộ 112h (-11h) do tách phần đệm ngầm ra quỹ dự phòng chung.* |

### 2.2. Hạng mục 1.2 — Phân tích yêu cầu & Thiết kế kiến trúc hệ thống

| Mã WBS | `#Issue` | Tên gói công việc | `O` (h) | `M` (h) | `P` (h) | **`E` (h)** | `sigma` (h) | $\sigma^2$ | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates) |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.2.1** | `#38` | Thu thập yêu cầu nghiệp vụ & Xây dựng tài liệu đặc tả (SRS) | 30 | 39 | 48 | **39.0** | 3.0 | 9 | Thấp | Đặc tả `12` Use Cases (Auth, Upload CV, Skill Gap, Search, Chat Agent, Mock Interview...) x `2h/UC` (`24h`) + yêu cầu phi chức năng/bảo mật PII (`7h`) + review BA/TL/QA (`8h`). |
| **1.2.2** | `#30` | Thiết kế kiến trúc AI Agent (RAG, Tool-Calling) & chọn Tech Stack | 33 | 42 | 57 | **43.0** | 4.0 | 16 | `⚠️ Cảnh báo` | Thiết kế State Graph LangGraph, `04` Tool specs (`search_jobs`, `analyze_cv_gap`, `suggest_roadmap`, `mock_interview`), Sequence diagram (`18h`) + benchmark `03` cặp LLM/Embedding (`17h`) + viết SAD (`8h`). |
| **1.2.3** | `#31` | Thiết kế CSDL PostgreSQL, Vector Store (`pgvector`) & Data Schema | 24 | 33 | 42 | **33.0** | 3.0 | 9 | Thấp | Thiết kế `08` bảng ERD (Users, CVs, Jobs, Skills, Conversations, Messages, Logs, Eval) + chỉ mục HNSW `pgvector` (`15h`), script SQL migration (`10h`), chuẩn hóa JSON Schema BE–AI (`8h`). |
| **1.2.4** | `#39` | Thiết kế giao diện UI/UX (User Flow, Wireframe & Prototype) | 24 | 30 | 42 | **31.0** | 3.0 | 9 | Thấp | Vẽ User Flow tổng thể (`5h`) + `06` màn hình chính Desktop/Mobile trên Figma (`3.5h/màn = 21h`) + rà soát usability với BA/QA (`5h`). |
| **Cộng 1.2** | — | **Tổng giai đoạn 1.2 (4 gói)** | **111** | **144** | **189** | **146.0** | — | **43** | — | *Thấp hơn sơ bộ 164h (-18h) sau khi chuẩn hóa PERT.* |

### 2.3. Hạng mục 1.3 — Chuẩn bị dữ liệu & Phát triển lõi AI Agent (Backend)

| Mã WBS | `#Issue` | Tên gói công việc | `O` (h) | `M` (h) | `P` (h) | **`E` (h)** | `sigma` (h) | $\sigma^2$ | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates) |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.3.1** | `#32` | Thu thập, làm sạch dữ liệu tuyển dụng (`>= 1.000` JD), Skill Taxonomy & Ground Truth | 42 | 57 | 78 | **58.0** | **6.0** | 36 | `🚨 Rủi ro cao` | Code crawler/thu thập dữ liệu công khai (`16h`), script làm sạch & khử trùng lặp `>= 1.000` JD (`14h`), chuẩn hóa `150+` kỹ năng (`12h`), gán nhãn thủ công `20` CV x `5` JD Ground Truth (`16h`). Rủi ro nguồn web đổi DOM/rate-limit. |
| **1.3.2** | `#33` | Phát triển Pipeline phân tích CV (CV Parser `.pdf`/`.docx`) & Skill Gap | 36 | 48 | 66 | **49.0** | **5.0** | 25 | `🚨 Rủi ro cao` | Bộ đọc `PyMuPDF`/`python-docx` xử lý bố cục 1–2 cột (`18h`), trích xuất JSON chuẩn hóa theo Taxonomy (`16h`), tính điểm khớp & thiếu hụt (`9h`), tinh chỉnh 20 CV mẫu + bug-fix (`6h`). |
| **1.3.3** | `#34` | Phát triển Engine Semantic Job Matching & Explainable Reranking | 45 | 60 | 81 | **61.0** | **6.0** | 36 | `🚨 Rủi ro cao` | Batch embedding `1.000+` JD lên `pgvector` (`12h`), cài đặt Hybrid Search (Cosine + BM25 RRF) (`20h`), lọc cứng cấp bậc Intern/Fresher + bộ sinh giải thích (`16h`), tuning đạt `P@5 >= 80%`, `MRR >= 0.75` (`13h`). |
| **1.3.4** | `#35` | Phát triển AI Career Advisor Agent (Multi-turn RAG & Tool-Calling) | 51 | 69 | 93 | **70.0** | **7.0** | 49 | `🚨 Rủi ro cao` | Cài đặt LangGraph State & bộ nhớ 10 lượt (`18h`), viết `04` Tools (`20h`), cơ chế Grounding/Citation chống bịa đặt `<= 3%` (`18h`), test & tinh chỉnh `30` kịch bản Tool Selection + Streaming TTFT (`14h`). |
| **1.3.5** | `#46` | Phát triển RESTful/Streaming API Backend (FastAPI) & Bảo mật | 39 | 48 | 63 | **49.0** | 4.0 | 16 | `⚠️ Cảnh báo` | Khung FastAPI + JWT Auth (`12h`), `10` endpoints CRUD/Upload/Search/SSE (`20h`), xử lý ngoại lệ rate-limit/timeout LLM + ghi log token (`9h`), viết Swagger & unit/integration fix (`8h`). |
| **Cộng 1.3** | — | **Tổng giai đoạn 1.3 (5 gói)** | **213** | **282** | **381** | **287.0** | — | **162** | — | *Chiếm tỷ trọng lớn nhất (`32.6%`); tập trung 4/5 gói có `sigma >= 5.0h`.* |

### 2.4. Hạng mục 1.4 — Phát triển giao diện người dùng (Frontend) & Tích hợp hệ thống

| Mã WBS | `#Issue` | Tên gói công việc | `O` (h) | `M` (h) | `P` (h) | **`E` (h)** | `sigma` (h) | $\sigma^2$ | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates) |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.4.1** | `#48` | Xây dựng UI Hồ sơ cá nhân, Tải lên CV & Báo cáo Skill Gap | 33 | 42 | 57 | **43.0** | 4.0 | 16 | `⚠️ Cảnh báo` | Trang Login/Register (`8h`), Upload PDF/DOCX kéo-thả + validate `<= 5MB` (`10h`), form xác nhận thông tin CV trích xuất (`11h`), biểu đồ/thẻ Skill Gap (`10h`), responsive & fix bug UI (`4h`). |
| **1.4.2** | `#50` | Xây dựng UI Chat AI Agent tư vấn thời gian thực (Streaming) | 33 | 45 | 63 | **46.0** | **5.0** | 25 | `🚨 Rủi ro cao` | Khung hội thoại SSE Streaming + markdown render (`16h`), hiển thị trạng thái Tool-calling (`Thinking/Searching...`) (`10h`), thẻ Job tương tác nhúng trong chat (`10h`), lịch sử phiên & reconnect lỗi mạng (`10h`). |
| **1.4.3** | `#51` | Xây dựng UI Tìm kiếm, Lọc & Xem giải thích chi tiết Job Matching | 30 | 39 | 48 | **39.0** | 3.0 | 9 | Thấp | Trang tìm kiếm ngữ nghĩa + bộ lọc địa điểm/hình thức/cấp bậc (`14h`), thẻ Job hiển thị `%` khớp + badge kỹ năng xanh/đỏ (`15h`), modal chi tiết JD & liên kết nguồn (`10h`). |
| **1.4.4** | `#36` | Tích hợp toàn trình (FE–BE–AI), Docker & Triển khai Demo | 27 | 36 | 51 | **37.0** | 4.0 | 16 | `⚠️ Cảnh báo` | Tích hợp end-to-end 4 phân hệ & xử lý CORS/SSE proxy (`14h`), viết `Dockerfile`/`docker-compose.yml`/`.env.example` (`10h`), deploy Staging (`Vercel`/`Render`/`Supabase`) & fix bug tích hợp (`13h`). |
| **Cộng 1.4** | — | **Tổng giai đoạn 1.4 (4 gói)** | **123** | **162** | **219** | **165.0** | — | **66** | — | *Bao gồm công việc ẩn tích hợp E2E và sửa lỗi giao tiếp FE–BE–AI.* |

### 2.5. Hạng mục 1.5 — Kiểm thử, Thực nghiệm khoa học & Nghiệm thu bàn giao

| Mã WBS | `#Issue` | Tên gói công việc | `O` (h) | `M` (h) | `P` (h) | **`E` (h)** | `sigma` (h) | $\sigma^2$ | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates) |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.5.1** | `#47` | Lập Test Plan, `>= 50` Test Cases, Kiểm thử QA & Quản lý sửa lỗi | 42 | 54 | 66 | **54.0** | 4.0 | 16 | `⚠️ Cảnh báo` | Test Plan (`6h`), viết `55` Test Cases chức năng + edge-case AI (`18h`), chạy test vòng 1 & log bug (`12h`), Dev fix bug + QA test hồi quy vòng 2 (`18h`). |
| **1.5.2** | `#49` | Thực nghiệm đánh giá mô hình AI (Baseline vs Agent) & UAT (`>= 30` SV) | 33 | 45 | 63 | **46.0** | **5.0** | 25 | `🚨 Rủi ro cao` | Chạy script thực nghiệm đo `Precision@5`, `MRR`, `Latency`, `Hallucination Rate` so sánh BM25 vs Hybrid+Agent (`18h`), điều phối `>= 30` SV trải nghiệm UAT (`16h`), thống kê CSAT & phân tích lỗi (`12h`). |
| **1.5.3** | `#44` | Biên soạn Báo cáo tổng kết NCKH, Hướng dẫn sử dụng & Slide bảo vệ | 45 | 57 | 69 | **57.0** | 4.0 | 16 | `⚠️ Cảnh báo` | Viết `05` chương Báo cáo NCKH (`baocao_doan.pdf`, ~50 trang: `32h`), viết `User Guide` & `Deployment Guide` chạy trong `<= 30 phút` (`11h`), thiết kế Slide bảo vệ (`14h`). |
| **1.5.4** | `#45` | Nghiệm thu nội bộ, Họp tổng kết định kỳ & Kiểm tra chuẩn GitHub | 18 | 24 | 30 | **24.0** | 2.0 | 4 | Thấp | Tổng hợp họp định kỳ giai đoạn triển khai (`10h`), kiểm tra chéo `DEL-01..05`, `.gitignore`, commit 5/5 thành viên (`8h`), diễn tập thuyết trình & bàn giao (`6h`). |
| **Cộng 1.5** | — | **Tổng giai đoạn 1.5 (4 gói)** | **138** | **180** | **228** | **181.0** | — | **61** | — | *Đảm bảo đầy đủ kiểm thử, sửa lỗi, thực nghiệm khoa học và tài liệu bảo vệ.* |

---

## 3. Kiểm Chứng Công Việc Ẩn (Hidden Work Verification — Checklist C02)

Để tránh lỗi phổ biến là chỉ ước lượng giờ viết code mà bỏ sót công việc vận hành/chất lượng, bảng sau kiểm chứng toàn bộ **07 nhóm công việc ẩn** đã được phân bổ tường minh trong `880.0h` PERT:

| STT | Loại công việc ẩn bắt buộc | Gói WBS chứa công việc | Khối lượng giờ công ước lượng nằm trong `E` |
| :-: | :--- | :---: | :---: |
| 1 | **Họp nhóm định kỳ (Weekly Sync / Sprint Review 16 tuần)** | `1.1.1`, `1.1.3`, `1.5.4` | **24.0h** (`16 tuần × 1.5h/tuần` điều phối & sync chính) |
| 2 | **Thu thập, làm sạch, khử trùng lặp & gán nhãn dữ liệu** | `1.3.1` | **58.0h** (100% gói `1.3.1` gồm `1.000+` JD & `20` CV Ground Truth) |
| 3 | **Tích hợp hệ thống FE – BE – AI & cấu hình Docker/Deploy** | `1.4.4` | **37.0h** (100% gói `1.4.4`) |
| 4 | **Kiểm thử chức năng, biên AI & kiểm thử hồi quy (QA)** | `1.5.1`, `1.5.2` | **54.0h** (`1.5.1`) + **18.0h** thực nghiệm kỹ thuật (`1.5.2`) |
| 5 | **Sửa lỗi (Bug Fixing) nội bộ & sau kiểm thử QA** | `1.3.2`, `1.3.5`, `1.4.1`, `1.4.4`, `1.5.1` | **35.0h** (tách rõ trong Basis of Estimates của từng gói kỹ thuật) |
| 6 | **Viết Báo cáo tổng kết NCKH & Tài liệu cài đặt/hướng dẫn** | `1.5.3` | **43.0h** (`32h` Báo cáo NCKH + `11h` Deployment/User Guide) |
| 7 | **Chuẩn bị Slide bảo vệ & Diễn tập thuyết trình** | `1.5.3`, `1.5.4` | **20.0h** (`14h` Slide + `6h` diễn tập bảo vệ) |

---

## 4. Tổng Hợp Nỗ Lực Từ Dưới Lên (Bottom-Up Rollup) & Quỹ Dự Phòng Rủi Ro

| Mã WBS | Giai đoạn (WBS Cấp 2) | Số gói Cấp 3 | Sơ bộ Task 01 (h) | `O` (h) | `M` (h) | `P` (h) | **PERT `E` (h)** | Phương sai $\sum \sigma^2$ | Tỷ trọng trên `E` |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.1** | Khởi tạo dự án & Nghiên cứu NCKH | 3 | 112.0 | 78 | 99 | 132 | **101.0** | 29 | 11.48% |
| **1.2** | Phân tích yêu cầu & Thiết kế kiến trúc | 4 | 164.0 | 111 | 144 | 189 | **146.0** | 43 | 16.59% |
| **1.3** | Chuẩn bị dữ liệu & Lõi AI Agent (BE) | 5 | 320.0 | 213 | 282 | 381 | **287.0** | 162 | 32.61% |
| **1.4** | Giao diện người dùng (FE) & Tích hợp | 4 | 184.0 | 123 | 162 | 219 | **165.0** | 66 | 18.75% |
| **1.5** | Kiểm thử, Thực nghiệm & Bàn giao | 4 | 200.0 | 138 | 180 | 228 | **181.0** | 61 | 20.57% |
| — | **TỔNG NỖ LỰC KỲ VỌNG CƠ SỞ ($\sum E$)** | **20** | **980.0** | **663** | **867** | **1.149** | **880.0** | **361** | **100.00%** |
| — | **Độ lệch chuẩn tổng dự án ($\sigma_{\text{dự án}} = \sqrt{361}$)** | — | — | — | — | — | **± 19.0 giờ** | — | *Khoảng tin cậy ~95%: [842h – 918h]* |
| — | **Quỹ dự phòng rủi ro tách riêng (Contingency Reserve = 15%)** | — | — | — | — | — | **132.0** | — | *Bù rủi ro cho 6 gói `sigma >= 5.0h` & lỗi tích hợp* |
| — | **TỔNG NỖ LỰC DỰ KIẾN CÓ DỰ PHÒNG** | **20** | **980.0** | — | — | — | **1.012.0** | — | *Thấp hơn tổng năng lực `1.142.10h` (`88.6%`)* |

---

## 5. Phân Tích Khoảng Tin Cậy Thống Kê (Confidence Intervals)

Từ tổng nỗ lực kỳ vọng cơ sở $E_{\text{tổng}} = 880.00\text{ giờ}$ và độ lệch chuẩn hợp nhất $\sigma_{\text{tổng}} = \sqrt{361} = 19.00\text{ giờ}$, đối chiếu với tổng quỹ giờ khả dụng thực tế của cả nhóm (`Available Hours = 1.142,10 giờ`):

| Mức tin cậy | Công thức | Khoảng nỗ lực (giờ) | Đối chiếu `Available Hours` (`1.142,10h`) | Kết luận khả thi |
| :---: | :---: | :---: | :---: | :--- |
| **`68.26%`** | $E_{\text{tổng}} \pm 1\sigma_{\text{tổng}}$ | **`[861.00, 899.00]`** | Dư `243.10h` (`78.7%` capacity) | **Đạt — An toàn cao** |
| **`95.45%`** | $E_{\text{tổng}} \pm 2\sigma_{\text{tổng}}$ | **`[842.00, 918.00]`** | Dư `224.10h` (`80.4%` capacity) | **Đạt — An toàn cao** |
| **`99.73%`** | $E_{\text{tổng}} \pm 3\sigma_{\text{tổng}}$ | **`[823.00, 937.00]`** | Dư `205.10h` (`82.0%` capacity) | **Đạt** *(kể cả cộng thêm 15% dự phòng `132.0h` = `1.069,00h` vẫn `< 1.142,10h`)* |

### 5.2. Phân tích đường găng (Critical Path) và chỉ số $Z$-score
- **Chuỗi đường găng (14 gói phụ thuộc nối tiếp):** `1.1.1 → 1.1.2 → 1.2.1 → 1.2.2 → 1.2.3 → 1.3.1 → 1.3.3 → 1.3.4 → 1.4.2 → 1.4.4 → 1.5.1 → 1.5.2 → 1.5.3 → 1.5.4`.
- **Tổng nỗ lực kỳ vọng đường găng:** $E_{CP} = 633.00\text{ giờ}$ | **Độ lệch chuẩn đường găng:** $\sigma_{CP} = \sqrt{277} = 16.64\text{ giờ}$.
- **Chỉ số chuẩn hóa $Z$-score:**
  - Trên đường găng (với ngưỡng kế hoạch gồm 15% dự phòng $T_{CP} = 727.95\text{ giờ}$): $Z_{CP} = \dfrac{727.95 - 633.00}{16.64} = 5.70 \Rightarrow P(X \le T_{CP}) > 99.9\%$.
  - Toàn dự án (với quỹ giờ kế hoạch $T = 1.012,00\text{ giờ}$): $Z = \dfrac{1.012,00 - 880,00}{19.00} = 6.95 \Rightarrow P(X \le T) > 99.9\%$.

---

## 6. Danh Sách Các Gói Rủi Ro Cao (`sigma >= 5.0h`) Và Biện Pháp Giảm Thiểu

| Mã WBS | `#Issue` | `P - O` (h) | `sigma` (h) | Nguyên nhân bất định chính | Biện pháp kiểm soát / Giảm thiểu |
| :---: | :---: | :---: | :---: | :--- | :--- |
| **1.3.4** | `#35` | `42` | **`7.0`** | Độ phức tạp Multi-turn LangGraph, kiểm soát Hallucination `<= 3%` & TTFT `<= 3s` | Làm Spike sớm kiến trúc Tool-calling ở Tuần 05 (`#30`), giới hạn sliding window 10 lượt, Pair Work TL + Dev |
| **1.3.1** | `#32` | `36` | **`6.0`** | Nguồn tin tuyển dụng thay đổi DOM/rate-limit và công sức gán nhãn Ground Truth | Khởi động thu thập sớm từ cuối Tuần 05, chia nhỏ gán nhãn chéo cho BA + PM + QA hỗ trợ |
| **1.3.3** | `#34` | `36` | **`6.0`** | Tinh chỉnh Hybrid Search + Reranking để đạt `Precision@5 >= 80%`, `MRR >= 0.75` | Tận dụng Colab Free T4 chạy batch thử nghiệm embedding, viết script benchmark tự động sớm |
| **1.3.2** | `#33` | `30` | **`5.0`** | Bố cục CV PDF 2 cột/bảng biểu phức tạp dễ trích xuất sai JSON | Giới hạn đúng In-Scope PDF text layer + DOCX, chuẩn hóa fallback parser & test sớm trên 20 CV mẫu |
| **1.4.2** | `#50` | `30` | **`5.0`** | Đồng bộ SSE Streaming, hiển thị Tool indicator & reconnect lỗi mạng | Chốt contract SSE giữa BE–FE từ Tuần 08, TL review tích hợp client streaming cùng Dev |
| **1.5.2** | `#49` | `30` | **`5.0`** | Phụ thuộc tiến độ huy động `>= 30` SV tham gia UAT và thời gian chạy thực nghiệm AI | Lên lịch mời SV lớp `66HTTT2` trước 2 tuần, chuẩn bị sẵn form CSAT & bộ script đo `P@5`/`MRR` |

*(Nhóm 7 gói mức `⚠️ Cảnh báo` có `sigma = 4.0h` gồm `#37`, `#30`, `#46`, `#48`, `#36`, `#47`, `#44` được theo dõi hàng tuần trong buổi họp sync thứ Hai.)*

---

## 7. Checklist Tự Kiểm Tra Chuẩn Hóa PERT (`P01`–`P10`)

- [x] `P01`. Bao phủ `100%` (`20/20`) gói WBS Cấp 3 In-Scope, khớp 1-1 với GitHub Issues (`#30`–`#51`); không đưa Out-of-Scope vào bảng.
- [x] `P02`. Đã bao gồm đủ các nhóm công việc ẩn (họp & rủi ro, dữ liệu, tích hợp, kiểm thử/bug fixing, báo cáo NCKH, slide & kịch bản bảo vệ) tại Mục 3.
- [x] `P03`. `100%` dòng thỏa mãn $0 < O \le M \le P$; không gán máy móc `±20%` đối xứng cho toàn bảng.
- [x] `P04`. `100%` dòng tính đúng công thức $E = (O + 4M + P)/6$, $\sigma = (P - O)/6$ và $\sigma^2$.
- [x] `P05`. `100%` dòng có `Basis of Estimates` định lượng, kiểm chứng được.
- [x] `P06`. Có bảng tổng hợp Bottom-Up theo từng Milestone (WBS Cấp 2) và cấp toàn dự án khớp số học (`880.0h`) tại Mục 4.
- [x] `P07`. Tính đúng độ lệch chuẩn hợp nhất $\sigma_{\text{tổng}} = \sqrt{\sum \sigma_i^2} = \sqrt{361} = 19.00\text{h}$ (không cộng tuyến tính).
- [x] `P08`. Tách riêng dòng `Contingency Reserve` `15%` (`132.0h`) và giải thích căn cứ chọn tỷ lệ.
- [x] `P09`. Đánh dấu cảnh báo và lập bảng riêng biện pháp giảm thiểu cho các gói có $\sigma \ge 5.0\text{h}$ tại Mục 6.
- [x] `P10`. Giá trị `E` khớp với trường `Estimate` trên GitHub Projects và bảng tải tại `03_danh_gia_va_can_bang_nguon_luc.md`.

---

## 8. Tóm Tắt Tài Nguyên Phi Nhân Sự Gắn Với WBS

Toàn bộ tài nguyên phi nhân sự (Hạ tầng GPU/Cloud, Phần mềm/APIs, Dữ liệu và Dự toán Ngân sách) được **Phạm Việt Hoàng (Dev)** định lượng chi tiết tại tệp [`05_du_toan_chi_phi_va_ha_tang.md`](./05_du_toan_chi_phi_va_ha_tang.md), tóm tắt liên kết theo các giai đoạn WBS như sau:

- **Giai đoạn 1.1–1.2:** Figma Starter (`0đ`), Draw.io (`0đ`), GitHub Projects (`0đ`), Google Forms khảo sát (`0đ`).
- **Giai đoạn 1.3:** Colab/Kaggle GPU T4 miễn phí (`~20 giờ GPU` cho batch embedding & reranker benchmark), Gemini 2.5 Flash API + OpenAI/Groq backup (`~300.000 VNĐ` token budget), kho `>= 1.000` JD (`~45 MB` text + vector index).
- **Giai đoạn 1.4–1.5:** Vercel Frontend (`0đ`), Supabase/Neon PostgreSQL + `pgvector` (`0đ`), Render/Railway Backend (`0đ` dev + dự phòng `180.000 VNĐ` gói Starter tháng UAT/bảo vệ), in ấn báo cáo NCKH & UAT (`200.000 VNĐ`), cộng **15% dự phòng chi phí (`102.000 VNĐ`)** -> Tổng chi phí trực tiếp **`782.000 VNĐ`** (`<= 1.000.000 VNĐ`).

---

*Kết quả `E` của 20 gói công việc trên được sử dụng làm đầu vào **Demand** để đối chiếu với **Capacity** và cân bằng tải tại [`03_danh_gia_va_can_bang_nguon_luc.md`](./03_danh_gia_va_can_bang_nguon_luc.md).*
