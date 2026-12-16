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

### 1.3. Đối chiếu với ước lượng sơ bộ Task 01 (`980h`) và chuẩn thực tế Đồ án Sinh viên
- Tại Task 01 (`03_wbs_phan_ra_cong_viec.md`), nhóm ước lượng đơn điểm sơ bộ theo quy mô Commercial MVP là **980 giờ công**.
- Khi đối chiếu với năng lực thực tế của sinh viên năm 3–4 (có lịch học chính khóa, trung bình `~7.13h hiệu dụng/người/tuần`) và khung tham chiếu đồ án NCKH Loại B (`280–550 giờ`), nhóm hiệu chỉnh phạm vi thực thi về mức **Prototype NCKH khả thi (`440.00 giờ công` cơ sở)**, tách riêng **Quỹ dự phòng rủi ro 15% (`66.00 giờ công`)**, đưa tổng nỗ lực kế hoạch lên **`506.00 giờ công`** (chiếm `88.69%` tổng năng lực khả dụng **`570.55 giờ công`**).
- **Tuyệt đối không** đưa các hạng mục **Out-of-Scope** (B2B HR Portal, Auto-Apply, Voice/Video Interview, OCR ảnh scan phức tạp, Payment Gateway, đa ngành ngoài CNTT) vào bảng ước lượng.

---

## 2. Bảng Ước Lượng PERT 3 Điểm Cho 100% WBS Cấp 3 (20 Gói Công Việc)

### 2.1. Hạng mục 1.1 — Khởi tạo dự án & Nghiên cứu tổng quan NCKH

| Mã WBS | `#Issue` | Tên gói công việc | `O` (h) | `M` (h) | `P` (h) | **`E` (h)** | `sigma` (h) | $\sigma^2$ | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates) |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.1.1** | `#42` | Lập Project Charter, mục tiêu SMART, Stakeholder & Họp khởi động | 9 | 11 | 13 | **11.00** | 0.67 | 0.44 | Thấp | 01 tài liệu tổng quan (~10 trang), 05 mục tiêu SMART, 09 Stakeholders + 03 buổi họp sync Tuần 1–3 (`1h/buổi`). |
| **1.1.2** | `#37` | Khảo sát nhu cầu sinh viên & Tổng quan tài liệu NCKH (Literature Review) | 16 | 21 | 29 | **21.50** | 2.17 | 4.69 | `⚠️ Cảnh báo` | Thiết kế form khảo sát + thu thập `>= 50` phản hồi (`5.5h`); đọc & tóm tắt `10` bài báo RAG/Job Matching (`1.3h/bài ≈ 13h`); lập Literature Matrix (`3h`). |
| **1.1.3** | `#43` | Xác định phạm vi, WBS 3 cấp, RACI & Quy trình kiểm soát thay đổi | 13 | 18 | 23 | **18.00** | 1.67 | 2.78 | Thấp | Soạn 04 tài liệu (`02`–`05` Task 01, 20 gói WBS + 20 dòng RACI + biểu mẫu CR) mất ~`3.5h/tài liệu` + `4h` họp rà soát chéo 5 thành viên. |
| **Cộng 1.1** | — | **Tổng giai đoạn 1.1 (3 gói)** | **38** | **50** | **65** | **50.50** | — | **7.91** | — | *Hiệu chỉnh về quy mô Prototype NCKH sinh viên.* |

### 2.2. Hạng mục 1.2 — Phân tích yêu cầu & Thiết kế kiến trúc hệ thống

| Mã WBS | `#Issue` | Tên gói công việc | `O` (h) | `M` (h) | `P` (h) | **`E` (h)** | `sigma` (h) | $\sigma^2$ | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates) |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.2.1** | `#38` | Thu thập yêu cầu nghiệp vụ & Xây dựng tài liệu đặc tả (SRS) | 15 | 19 | 26 | **19.50** | 1.83 | 3.36 | Thấp | Đặc tả `12` Use Cases cốt lõi (`1h/UC = 12h`) + yêu cầu phi chức năng/bảo mật PII (`3.5h`) + review BA/TL/QA (`4h`). |
| **1.2.2** | `#30` | Thiết kế kiến trúc AI Agent (RAG, Tool-Calling) & chọn Tech Stack | 16 | 21 | 29 | **21.50** | 2.17 | 4.69 | `⚠️ Cảnh báo` | Thiết kế State Graph LangGraph, `04` Tool specs, Sequence diagram (`9h`) + benchmark `03` cặp LLM/Embedding (`8.5h`) + viết SAD (`4h`). |
| **1.2.3** | `#31` | Thiết kế CSDL PostgreSQL, Vector Store (`pgvector`) & Data Schema | 12 | 16 | 23 | **16.50** | 1.83 | 3.36 | Thấp | Thiết kế `08` bảng ERD + chỉ mục HNSW `pgvector` (`7.5h`), script SQL migration (`5h`), chuẩn hóa JSON Schema BE–AI (`4h`). |
| **1.2.4** | `#39` | Thiết kế giao diện UI/UX (User Flow, Wireframe & Prototype) | 12 | 15 | 21 | **15.50** | 1.50 | 2.25 | Thấp | Vẽ User Flow (`2.5h`) + `06` màn hình chính trên Figma (`1.75h/màn = 10.5h`) + rà soát usability (`2.5h`). |
| **Cộng 1.2** | — | **Tổng giai đoạn 1.2 (4 gói)** | **55** | **71** | **99** | **73.00** | — | **13.66** | — | *Tối ưu khung thiết kế gọn nhẹ cho 16 tuần sinh viên.* |

### 2.3. Hạng mục 1.3 — Chuẩn bị dữ liệu & Phát triển lõi AI Agent (Backend)

| Mã WBS | `#Issue` | Tên gói công việc | `O` (h) | `M` (h) | `P` (h) | **`E` (h)** | `sigma` (h) | $\sigma^2$ | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates) |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.3.1** | `#32` | Thu thập, làm sạch dữ liệu tuyển dụng (`>= 1.000` JD), Skill Taxonomy & Ground Truth | 21 | 28 | 41 | **29.00** | **3.33** | 11.11 | `🚨 Rủi ro cao` | Script thu thập công khai (`8h`), làm sạch & khử trùng lặp `>= 1.000` JD (`7h`), chuẩn hóa `150+` kỹ năng (`6h`), gán nhãn `20` CV x `5` JD (`8h`). |
| **1.3.2** | `#33` | Phát triển Pipeline phân tích CV (CV Parser `.pdf`/`.docx`) & Skill Gap | 18 | 24 | 33 | **24.50** | **2.50** | 6.25 | `🚨 Rủi ro cao` | Bộ đọc `PyMuPDF`/`python-docx` (`9h`), trích xuất JSON chuẩn hóa (`8h`), tính điểm khớp & thiếu hụt (`4.5h`), tinh chỉnh 20 CV mẫu (`3h`). |
| **1.3.3** | `#34` | Phát triển Engine Semantic Job Matching & Explainable Reranking | 22 | 30 | 41 | **30.50** | **3.17** | 10.03 | `🚨 Rủi ro cao` | Batch embedding `1.000+` JD (`6h`), Hybrid Search Cosine + BM25 (`10h`), lọc cứng & sinh giải thích (`8h`), tuning `P@5 >= 80%`, `MRR >= 0.75` (`6.5h`). |
| **1.3.4** | `#35` | Phát triển AI Career Advisor Agent (Multi-turn RAG & Tool-Calling) | 25 | 34 | 49 | **35.00** | **4.00** | 16.00 | `🚨 Rủi ro cao` | LangGraph State 10 lượt (`9h`), viết `04` Tools (`10h`), Grounding chống bịa đặt `<= 3%` (`9h`), test `30` kịch bản + Streaming (`7h`). |
| **1.3.5** | `#46` | Phát triển RESTful/Streaming API Backend (FastAPI) & Bảo mật | 19 | 24 | 32 | **24.50** | 2.17 | 4.69 | `⚠️ Cảnh báo` | Khung FastAPI + JWT Auth (`6h`), `10` endpoints CRUD/Upload/Search/SSE (`10h`), retry/backoff LLM + logging (`4.5h`), Swagger & fix (`4h`). |
| **Cộng 1.3** | — | **Tổng giai đoạn 1.3 (5 gói)** | **105** | **140** | **196** | **143.50** | — | **48.08** | — | *Chiếm tỷ trọng lớn nhất (`32.61%`); tập trung 4/5 gói rủi ro cao.* |

### 2.4. Hạng mục 1.4 — Phát triển giao diện người dùng (Frontend) & Tích hợp hệ thống

| Mã WBS | `#Issue` | Tên gói công việc | `O` (h) | `M` (h) | `P` (h) | **`E` (h)** | `sigma` (h) | $\sigma^2$ | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates) |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.4.1** | `#48` | Xây dựng UI Hồ sơ cá nhân, Tải lên CV & Báo cáo Skill Gap | 16 | 21 | 29 | **21.50** | 2.17 | 4.69 | `⚠️ Cảnh báo` | Login/Register (`4h`), Upload PDF/DOCX `<= 5MB` (`5h`), form xác nhận CV (`5.5h`), biểu đồ Skill Gap (`5h`), responsive & fix bug (`2h`). |
| **1.4.2** | `#50` | Xây dựng UI Chat AI Agent tư vấn thời gian thực (Streaming) | 16 | 22 | 34 | **23.00** | **3.00** | 9.00 | `🚨 Rủi ro cao` | Khung chat SSE Streaming + markdown (`8h`), trạng thái Tool-calling (`5h`), thẻ Job tương tác (`5h`), lịch sử & reconnect (`5h`). |
| **1.4.3** | `#51` | Xây dựng UI Tìm kiếm, Lọc & Xem giải thích chi tiết Job Matching | 15 | 19 | 26 | **19.50** | 1.83 | 3.36 | Thấp | Trang tìm kiếm + bộ lọc (`7h`), thẻ Job `%` khớp + badge xanh/đỏ (`7.5h`), modal chi tiết JD & nguồn (`5h`). |
| **1.4.4** | `#36` | Tích hợp toàn trình (FE–BE–AI), Docker & Triển khai Demo | 13 | 18 | 26 | **18.50** | 2.17 | 4.69 | `⚠️ Cảnh báo` | Tích hợp end-to-end & CORS/SSE (`7h`), `Dockerfile`/`docker-compose.yml` (`5h`), deploy Staging & fix bug (`6.5h`). |
| **Cộng 1.4** | — | **Tổng giai đoạn 1.4 (4 gói)** | **60** | **80** | **115** | **82.50** | — | **21.74** | — | *Bao gồm công việc ẩn tích hợp E2E và sửa lỗi FE–BE–AI.* |

### 2.5. Hạng mục 1.5 — Kiểm thử, Thực nghiệm khoa học & Nghiệm thu bàn giao

| Mã WBS | `#Issue` | Tên gói công việc | `O` (h) | `M` (h) | `P` (h) | **`E` (h)** | `sigma` (h) | $\sigma^2$ | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates) |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.5.1** | `#47` | Lập Test Plan, `>= 50` Test Cases, Kiểm thử QA & Quản lý sửa lỗi | 21 | 27 | 33 | **27.00** | 2.00 | 4.00 | `⚠️ Cảnh báo` | Test Plan (`3h`), viết `55` Test Cases (`9h`), chạy test vòng 1 & log bug (`6h`), fix bug + test hồi quy vòng 2 (`9h`). |
| **1.5.2** | `#49` | Thực nghiệm đánh giá mô hình AI (Baseline vs Agent) & UAT (`>= 30` SV) | 16 | 22 | 34 | **23.00** | **3.00** | 9.00 | `🚨 Rủi ro cao` | Script đo `P@5`, `MRR`, `Latency`, `Hallucination` (`9h`), điều phối `>= 30` SV UAT (`8h`), thống kê CSAT & phân tích lỗi (`6h`). |
| **1.5.3** | `#44` | Biên soạn Báo cáo tổng kết NCKH, Hướng dẫn sử dụng & Slide bảo vệ | 22 | 28 | 37 | **28.50** | 2.50 | 6.25 | `🚨 Rủi ro cao` | Viết `05` chương Báo cáo NCKH (`16h`), viết `User Guide` & `Deployment Guide` (`5.5h`), thiết kế Slide bảo vệ (`7h`). |
| **1.5.4** | `#45` | Nghiệm thu nội bộ, Họp tổng kết định kỳ & Kiểm tra chuẩn GitHub | 9 | 12 | 15 | **12.00** | 1.00 | 1.00 | Thấp | Tổng hợp họp định kỳ (`5h`), kiểm tra chéo `DEL-01..05`, commit 5/5 thành viên (`4h`), diễn tập & bàn giao (`3h`). |
| **Cộng 1.5** | — | **Tổng giai đoạn 1.5 (4 gói)** | **68** | **89** | **119** | **90.50** | — | **20.25** | — | *Đảm bảo đầy đủ kiểm thử, sửa lỗi, thực nghiệm khoa học và tài liệu.* |

---

## 3. Kiểm Chứng Công Việc Ẩn (Hidden Work Verification — Checklist C02)

Để tránh lỗi phổ biến là chỉ ước lượng giờ viết code mà bỏ sót công việc vận hành/chất lượng, bảng sau kiểm chứng toàn bộ **07 nhóm công việc ẩn** đã được phân bổ tường minh trong `440.00h` PERT:

| STT | Loại công việc ẩn bắt buộc | Gói WBS chứa công việc | Khối lượng giờ công ước lượng nằm trong `E` |
| :-: | :--- | :---: | :---: |
| 1 | **Họp nhóm định kỳ (Weekly Sync / Sprint Review 16 tuần)** | `1.1.1`, `1.1.3`, `1.5.4` | **12.0h** (`16 tuần × ~0.75h/tuần` điều phối & sync chính) |
| 2 | **Thu thập, làm sạch, khử trùng lặp & gán nhãn dữ liệu** | `1.3.1` | **29.0h** (100% gói `1.3.1` gồm `1.000+` JD & `20` CV Ground Truth) |
| 3 | **Tích hợp hệ thống FE – BE – AI & cấu hình Docker/Deploy** | `1.4.4` | **18.5h** (100% gói `1.4.4`) |
| 4 | **Kiểm thử chức năng, biên AI & kiểm thử hồi quy (QA)** | `1.5.1`, `1.5.2` | **27.0h** (`1.5.1`) + **9.0h** thực nghiệm kỹ thuật (`1.5.2`) |
| 5 | **Sửa lỗi (Bug Fixing) nội bộ & sau kiểm thử QA** | `1.3.2`, `1.3.5`, `1.4.1`, `1.4.4`, `1.5.1` | **17.5h** (tách rõ trong Basis of Estimates của từng gói kỹ thuật) |
| 6 | **Viết Báo cáo tổng kết NCKH & Tài liệu cài đặt/hướng dẫn** | `1.5.3` | **21.5h** (`16h` Báo cáo NCKH + `5.5h` Deployment/User Guide) |
| 7 | **Chuẩn bị Slide bảo vệ & Diễn tập thuyết trình** | `1.5.3`, `1.5.4` | **10.0h** (`7h` Slide + `3h` diễn tập bảo vệ) |

---

## 4. Tổng Hợp Nỗ Lực Từ Dưới Lên (Bottom-Up Rollup) & Quỹ Dự Phòng Rủi Ro

| Mã WBS | Giai đoạn (WBS Cấp 2) | Số gói Cấp 3 | Sơ bộ Task 01 (h) | `O` (h) | `M` (h) | `P` (h) | **PERT `E` (h)** | Phương sai $\sum \sigma^2$ | Tỷ trọng trên `E` |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.1** | Khởi tạo dự án & Nghiên cứu NCKH | 3 | 112.0 | 38 | 50 | 65 | **50.50** | 7.91 | 11.48% |
| **1.2** | Phân tích yêu cầu & Thiết kế kiến trúc | 4 | 164.0 | 55 | 71 | 99 | **73.00** | 13.66 | 16.59% |
| **1.3** | Chuẩn bị dữ liệu & Lõi AI Agent (BE) | 5 | 320.0 | 105 | 140 | 196 | **143.50** | 48.08 | 32.61% |
| **1.4** | Giao diện người dùng (FE) & Tích hợp | 4 | 184.0 | 60 | 80 | 115 | **82.50** | 21.74 | 18.75% |
| **1.5** | Kiểm thử, Thực nghiệm & Bàn giao | 4 | 200.0 | 68 | 89 | 119 | **90.50** | 20.25 | 20.57% |
| — | **TỔNG NỖ LỰC KỲ VỌNG CƠ SỞ ($\sum E$)** | **20** | **980.0** | **326** | **430** | **594** | **440.00** | **111.67** | **100.00%** |
| — | **Độ lệch chuẩn tổng dự án ($\sigma_{\text{dự án}} = \sqrt{111.67}$)** | — | — | — | — | — | **± 10.57 giờ** | — | *Khoảng tin cậy ~95%: [418.87h – 461.13h]* |
| — | **Quỹ dự phòng rủi ro tách riêng (Contingency Reserve = 15%)** | — | — | — | — | — | **66.00** | — | *Bù rủi ro cho các gói `sigma >= 2.50h` & lỗi tích hợp* |
| — | **TỔNG NỖ LỰC DỰ KIẾN CÓ DỰ PHÒNG** | **20** | — | — | — | — | **506.00** | — | *Thấp hơn tổng năng lực `570.55h` (`88.69%`)* |

---

## 5. Phân Tích Khoảng Tin Cậy Thống Kê (Confidence Intervals)

Từ tổng nỗ lực kỳ vọng cơ sở $E_{\text{tổng}} = 440.00\text{ giờ}$ và độ lệch chuẩn hợp nhất $\sigma_{\text{tổng}} = \sqrt{111.67} = 10.57\text{ giờ}$, đối chiếu với tổng quỹ giờ khả dụng thực tế của cả nhóm (`Available Hours = 570.55 giờ`):

| Mức tin cậy | Công thức | Khoảng nỗ lực (giờ) | Đối chiếu `Available Hours` (`570.55h`) | Kết luận khả thi |
| :---: | :---: | :---: | :---: | :--- |
| **`68.26%`** | $E_{\text{tổng}} \pm 1\sigma_{\text{tổng}}$ | **`[429.43, 450.57]`** | Dư `119.98h` (`79.0%` capacity) | **Đạt — An toàn cao** |
| **`95.45%`** | $E_{\text{tổng}} \pm 2\sigma_{\text{tổng}}$ | **`[418.87, 461.13]`** | Dư `109.42h` (`80.8%` capacity) | **Đạt — An toàn cao** |
| **`99.73%`** | $E_{\text{tổng}} \pm 3\sigma_{\text{tổng}}$ | **`[408.30, 471.70]`** | Dư `98.85h` (`82.7%` capacity) | **Đạt** *(kể cả cộng thêm 15% dự phòng `66.00h` = `537.70h` vẫn `< 570.55h`)* |

### 5.2. Phân tích đường găng (Critical Path) và chỉ số $Z$-score
- **Chuỗi đường găng (14 gói phụ thuộc nối tiếp):** `1.1.1 → 1.1.2 → 1.2.1 → 1.2.2 → 1.2.3 → 1.3.1 → 1.3.3 → 1.3.4 → 1.4.2 → 1.4.4 → 1.5.1 → 1.5.2 → 1.5.3 → 1.5.4`.
- **Tổng nỗ lực kỳ vọng đường găng:** $E_{CP} = 316.50\text{ giờ}$ | **Độ lệch chuẩn đường găng:** $\sigma_{CP} = \sqrt{87.64} = 9.36\text{ giờ}$.
- **Chỉ số chuẩn hóa $Z$-score:**
  - Trên đường găng (với ngưỡng kế hoạch gồm 15% dự phòng $T_{CP} = 363.98\text{ giờ}$): $Z_{CP} = \dfrac{363.98 - 316.50}{9.36} = 5.07 \Rightarrow P(X \le T_{CP}) > 99.9\%$.
  - Toàn dự án (với quỹ giờ kế hoạch $T = 506.00\text{ giờ}$): $Z = \dfrac{506.00 - 440.00}{10.57} = 6.25 \Rightarrow P(X \le T) > 99.9\%$.

---

## 6. Danh Sách Các Gói Rủi Ro Cao (`sigma >= 2.50h`) Và Biện Pháp Giảm Thiểu

| Mã WBS | `#Issue` | `P - O` (h) | `sigma` (h) | Nguyên nhân bất định chính | Biện pháp kiểm soát / Giảm thiểu |
| :---: | :---: | :---: | :---: | :--- | :--- |
| **1.3.4** | `#35` | `24` | **`4.00`** | Độ phức tạp Multi-turn LangGraph, kiểm soát Hallucination `<= 3%` & TTFT `<= 3s` | Làm Spike sớm kiến trúc Tool-calling ở Tuần 05 (`#30`), giới hạn sliding window 10 lượt, Pair Work TL + Dev |
| **1.3.1** | `#32` | `20` | **`3.33`** | Nguồn tin tuyển dụng thay đổi DOM/rate-limit và công sức gán nhãn Ground Truth | Khởi động thu thập sớm từ cuối Tuần 05, chia nhỏ gán nhãn chéo cho BA + PM + QA hỗ trợ |
| **1.3.3** | `#34` | `19` | **`3.17`** | Tinh chỉnh Hybrid Search + Reranking để đạt `Precision@5 >= 80%`, `MRR >= 0.75` | Tận dụng Colab Free T4 chạy batch thử nghiệm embedding, viết script benchmark tự động sớm |
| **1.4.2** | `#50` | `18` | **`3.00`** | Đồng bộ SSE Streaming, hiển thị Tool indicator & reconnect lỗi mạng | Chốt contract SSE giữa BE–FE từ Tuần 08, TL review tích hợp client streaming cùng Dev |
| **1.5.2** | `#49` | `18` | **`3.00`** | Phụ thuộc tiến độ huy động `>= 30` SV tham gia UAT và thời gian chạy thực nghiệm AI | Lên lịch mời SV lớp `66HTTT2` trước 2 tuần, chuẩn bị sẵn form CSAT & bộ script đo `P@5`/`MRR` |
| **1.3.2** | `#33` | `15` | **`2.50`** | Bố cục CV PDF 2 cột/bảng biểu phức tạp dễ trích xuất sai JSON | Giới hạn đúng In-Scope PDF text layer + DOCX, chuẩn hóa fallback parser & test sớm trên 20 CV mẫu |
| **1.5.3** | `#44` | `15` | **`2.50`** | Khối lượng tổng hợp số liệu thực nghiệm & chỉnh sửa Báo cáo NCKH cuối kỳ | Viết gối đầu Chương 1–2 ngay từ M3, chia đều các chương cho cả 5 thành viên |

---

## 7. Checklist Tự Kiểm Tra Chuẩn Hóa PERT (`P01`–`P10`)

- [x] `P01`. Bao phủ `100%` (`20/20`) gói WBS Cấp 3 In-Scope, khớp 1-1 với GitHub Issues (`#30`–`#51`); không đưa Out-of-Scope vào bảng.
- [x] `P02`. Đã bao gồm đủ các nhóm công việc ẩn (họp & rủi ro, dữ liệu, tích hợp, kiểm thử/bug fixing, báo cáo NCKH, slide & kịch bản bảo vệ) tại Mục 3.
- [x] `P03`. `100%` dòng thỏa mãn $0 < O \le M \le P$; không gán máy móc `±20%` đối xứng cho toàn bảng.
- [x] `P04`. `100%` dòng tính đúng công thức $E = (O + 4M + P)/6$, $\sigma = (P - O)/6$ và $\sigma^2$.
- [x] `P05`. `100%` dòng có `Basis of Estimates` định lượng, kiểm chứng được.
- [x] `P06`. Có bảng tổng hợp Bottom-Up theo từng Milestone (WBS Cấp 2) và cấp toàn dự án khớp số học (`440.00h`) tại Mục 4.
- [x] `P07`. Tính đúng độ lệch chuẩn hợp nhất $\sigma_{\text{tổng}} = \sqrt{\sum \sigma_i^2} = \sqrt{111.67} = 10.57\text{h}$ (không cộng tuyến tính).
- [x] `P08`. Tách riêng dòng `Contingency Reserve` `15%` (`66.00h`) và giải thích căn cứ chọn tỷ lệ.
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
