# 05. DỰ TOÁN NGUỒN LỰC PHI NHÂN SỰ, HẠ TẦNG, DỮ LIỆU VÀ NGÂN SÁCH DỰ ÁN

> **Thông tin tài liệu & Phân công thực hiện**
> - **Dự án / Đề tài NCKH:** Xây dựng hệ thống AI Agent tư vấn và tìm JOB thông minh cho sinh viên mới ra trường (**SmartCareer AI Agent**)
> - **Mã nhiệm vụ:** Task 03 — Ước lượng nguồn lực và Đánh giá nguồn lực dự án NCKH *(Tệp tách riêng theo quy chuẩn nhóm 05 thành viên)*
> - **Nhóm thực hiện:** `nhom12-66httt2` (Lớp `66HTTT2`)
> - **Thành viên phụ trách chính:** **Phạm Việt Hoàng** — MSV: `2451160782` — Vai trò: **Thành viên (Developer - Dev)**
> - **Email:** `viethoang1062@gmail.com`
> - **Phiên bản:** v1.0 | **Ngày lập:** 09/12/2026 | **Phối hợp rà soát:** Trần Công Hoan (TL), Phạm Văn Nam (PM)

---

## 1. Mục Đích Tài Liệu Và Ràng Buộc Ngân Sách

Tài liệu này định lượng chi tiết **03 nhóm nguồn lực phi nhân sự** theo chuẩn RBS (`RBS 2.0`, `RBS 3.0`, `RBS 4.0`) phục vụ triển khai 20 gói công việc WBS của hệ thống **SmartCareer AI Agent**, bảo đảm tuân thủ các ràng buộc từ Task 01 (`02_tuyen_bo_pham_vi.md`):
- **Trần ngân sách trực tiếp tự túc:** **<= 1.000.000 VNĐ** cho toàn bộ 16 tuần (`01/12/2026` – `28/03/2027`).
- **Ràng buộc hạ tầng:** Chạy được trên laptop cá nhân và Free-tier Cloud mà không bắt buộc thuê máy chủ GPU chuyên dụng tốn kém.
- **Tỷ giá quy đổi chuẩn trong toàn tài liệu:** `1 USD = 25.400 VNĐ`.

---

## 2. Ước Lượng Hạ Tầng Tính Toán & Thiết Bị (RBS 2.0 — Hardware / Compute)

### 2.1. Phân bổ tài nguyên tính toán cục bộ (Local Development)

| Hạng mục thiết bị | Cấu hình định lượng | Gói WBS sử dụng | Nhu cầu sử dụng dự kiến | Ghi chú vận hành |
| :--- | :--- | :---: | :--- | :--- |
| **01 Laptop chính chạy AI/Docker** (TL — Hoan) | Core i7 Gen 12, **16 GB RAM**, **GPU RTX 3050 (4 GB VRAM)**, SSD 512 GB | `1.2.2`, `1.3.2`–`1.3.4`, `1.4.4`, `1.5.2` | ~`194` giờ vận hành Docker/AI nhẹ | Đủ tải mô hình Embedding `intfloat/multilingual-e5-small` (~`0.5 GB` VRAM) và PostgreSQL `pgvector`. |
| **01 Laptop Full-stack Dev** (Dev — Hoàng) | Ryzen 5 5600H, **16 GB RAM**, iGPU, SSD 512 GB | `1.2.3`, `1.3.5`, `1.4.1`–`1.4.4` | ~`187` giờ chạy FastAPI + Next.js + Docker | Tách container chạy Postgres + Backend + Frontend tốn ~`4.5 GB` RAM; còn dư ~`11.5 GB` cho IDE & trình duyệt. |
| **03 Laptop văn phòng / QA / Crawl** (Nam, Hòa, Đường) | Core i5 / Ryzen 5, **8–16 GB RAM**, SSD 256–512 GB | `1.1.x`, `1.2.1`, `1.2.4`, `1.3.1`, `1.5.x` | ~`499` giờ tổng (crawl nhẹ, QA browser, viết tài liệu) | Máy RAM 8 GB chỉ chạy trình duyệt kiểm thử & script Python nhẹ, không chạy Docker full stack cục bộ. |

### 2.2. Nhu cầu tài nguyên Cloud GPU & Hosting triển khai Demo

| Tài nguyên Cloud / Hosting | Thông số định lượng | Thời gian / Sản lượng ước tính | Gói WBS gắn kết | Phương án sử dụng & Hạn mức |
| :--- | :--- | :---: | :---: | :--- |
| **Google Colab / Kaggle GPU** | GPU NVIDIA **T4 (16 GB VRAM)**, 12.7 GB RAM | **20 giờ GPU** (Batch embedding `>= 1.000` JD, thử nghiệm Cross-Encoder Reranker & chạy benchmark `1.5.2`) | `1.3.1`, `1.3.3`, `1.5.2` | **Miễn phí (0đ):** Hạn mức Kaggle 30h GPU/tuần & Colab Free hoàn toàn vượt nhu cầu `20h GPU` toàn dự án. |
| **Managed PostgreSQL + `pgvector`** (Supabase / Neon) | `0.5 GB` RAM shared, **500 MB** Storage (Free Tier) | **4 tháng** (`12/2026 – 03/2027`) | `1.2.3`, `1.3.1`–`1.4.4`, `1.5.2` | **Miễn phí (0đ):** Lưu `1.000–1.500` JD + Vector 768-dim chỉ chiếm ~`65 MB` (13% hạn mức `500 MB`). |
| **Backend Hosting (FastAPI)** (Render / Railway) | `512 MB` RAM (Free) -> nâng cấp **Starter `512 MB–1 GB` RAM (không sleep)** trong 1 tháng UAT | **3 tháng** Free Dev + **1 tháng** Starter cho giai đoạn UAT/Bảo vệ (`M4`) | `1.3.5`, `1.4.4`, `1.5.1`–`1.5.2` | Tháng 1–3 dùng Free Tier (`0đ`); Tháng 4 (`03/2027`) dự trù **7 USD (`~180.000 VNĐ`)** để tránh cold-start 50s khi >= 30 SV UAT và bảo vệ hội đồng. |
| **Frontend Hosting (React/Next.js)** (Vercel) | Hobby Plan (`100 GB` Bandwidth/tháng) | **4 tháng** (`12/2026 – 03/2027`) | `1.4.1`–`1.4.4` | **Miễn phí (0đ):** Lượng truy cập thử nghiệm 30–50 SV tiêu tốn `< 2 GB/tháng`. |

---

## 3. Ước Lượng Phần Mềm, Công Cụ, APIs & Dữ Liệu NCKH (RBS 3.0)

### 3.1. Phần mềm, thư viện và công cụ cộng tác

| Nhóm công cụ | Tên công cụ / Thư viện cụ thể | Số lượng tài khoản / Giấy phép | Chi phí | Ghi chú tuân thủ |
| :--- | :--- | :---: | :---: | :--- |
| **Quản lý mã nguồn & QLDA** | Git, GitHub, GitHub Projects (`nhom12-66httt2`) | **05** tài khoản cá nhân | `0 VNĐ` | Tuân thủ quy trình Fork & nhánh nhóm; không commit `.env`. |
| **IDE & Thiết kế** | VS Code, Draw.io, Figma Starter, Mermaid | **05** bộ cài / tài khoản | `0 VNĐ` | Đủ tính năng cho đặc tả ERD, Flowchart và 06 màn hình Wireframe. |
| **Backend & AI Stack** | Python 3.11, FastAPI, LangGraph, PyMuPDF (`fitz`), `python-docx`, `rank_bm25`, `sentence-transformers` | Mã nguồn mở (MIT / Apache 2.0) | `0 VNĐ` | Trích dẫn đầy đủ giấy phép trong Chương 3 Báo cáo NCKH. |
| **Frontend Stack** | Node.js 20 LTS, React / Next.js, TypeScript, Tailwind CSS | Mã nguồn mở (MIT) | `0 VNĐ` | Nhẹ, hỗ trợ tốt Server-Sent Events (SSE) Streaming. |

### 3.2. Định lượng mức tiêu thụ LLM API & Token Budget

Để kiểm soát chi phí API theo đúng mục tiêu kỹ thuật, nhóm tính toán sản lượng Token dựa trên khối lượng thực tế của 03 giai đoạn sử dụng LLM (`1.3.1`, `1.3.2`–`1.3.4`, `1.5.2`):

| Tác vụ gọi LLM API | Khối lượng ước tính | Token TB / lần (Input + Output) | Tổng Token dự kiến | Nhà cung cấp & Đơn giá tham khảo | Chi phí dự kiến |
| :--- | :--- | :---: | :---: | :--- | :---: |
| **1. Chuẩn hóa & trích xuất Skill từ JD (`1.3.1`)** | `1.200` JD thô -> lọc >= `1.000` sạch | `1.200` in + `300` out | `1.80M` tokens | Gemini 2.5 Flash (Free Tier 15 RPM / 1M TPD) | `0 VNĐ` (chạy batch phân bổ 4 ngày) |
| **2. Kiểm thử & Tinh chỉnh Prompt/Agent (`1.3.2`–`1.3.4`)** | `800` lượt test dev + `30` kịch bản Tool Eval | `2.000` in + `600` out | `2.08M` tokens | Gemini Flash Free + OpenAI `gpt-4o-mini` / Groq dự phòng | `~120.000 VNĐ` (`~$4.7`) |
| **3. Chạy Thực nghiệm NCKH & UAT `>= 30` SV (`1.5.2`)** | `35` SV x `15` lượt chat + `100` lần parse/match | `2.500` in + `700` out | `2.00M` tokens | OpenAI `gpt-4o-mini` / Gemini Paid Tier (tránh giới hạn RPM khi UAT đồng thời) | `~180.000 VNĐ` (`~$7.1`) |
| **TỔNG TOKEN BUDGET** | — | — | **~5.88M tokens** | Kết hợp Free Tier + Paid Backup (~`$11.8`) | **`300.000 VNĐ`** |

### 3.3. Định lượng bộ dữ liệu NCKH (Data Resources)

| Tập dữ liệu | Quy mô định lượng | Dung lượng ước tính | Nguồn & Phương thức thu thập |
| :--- | :--- | :---: | :--- |
| **Kho tin tuyển dụng Fresher/Intern (Raw -> Clean)** | Thu thập `1.300–1.500` tin -> Làm sạch còn **>= `1.000` tin** hợp lệ | `~15 MB` JSON/Text + `~50 MB` Vector Index (`pgvector`) | Script crawl tuân thủ `robots.txt` và `rate-limit` (`1 req/2s`) từ các cổng tuyển dụng IT công khai phục vụ nghiên cứu phi thương mại. |
| **Từ điển kỹ năng chuẩn hóa (Skill Taxonomy)** | **>= `150` kỹ năng** CNTT/HTTT kèm danh sách từ đồng nghĩa | `< 1 MB` JSON | Tổng hợp từ JD thực tế + chuẩn O\*NET/ESCO, do BA và TL chuẩn hóa chéo. |
| **Tập kiểm thử Ground Truth (CV – JD)** | **20 hồ sơ CV** mẫu + **100+ cặp nhãn** mức độ phù hợp | `~25 MB` (PDF/DOCX) | Sinh viên tình nguyện cung cấp và được **ẩn danh toàn bộ PII** (tên, SĐT, email, địa chỉ) trước khi lưu trữ. |

---

## 4. Dự Toán Ngân Sách & Quỹ Dự Phòng Rủi Ro (RBS 4.0 — Budget & Contingency)

Theo yêu cầu Phần 1.1 (Mục 4) của Task 03, dự toán được lập tách bạch làm **02 lớp**:
1. **Lớp A — Chi phí trực tiếp thực chi (Out-of-Pocket Budget):** Tiền mặt nhóm sinh viên thực sự chi trả trong 16 tuần (bắt buộc `<= 1.000.000 VNĐ`).
2. **Lớp B — Chi phí nhân công quy đổi giả định (Shadow Labor Cost):** Quy đổi `880.00` giờ công PERT cơ sở theo đơn giá tham khảo **Fresher IT Việt Nam (`55.000 – 75.000 VNĐ/giờ`)** để thực hành lập dự toán TCO (Total Cost of Ownership) chuẩn CNTT.

### 4.1. Lớp A: Dự toán Chi phí trực tiếp thực chi (VNĐ)

| Mã hạng mục | Khoản mục chi phí trực tiếp | Cơ sở tính toán | Chi phí cơ sở (VNĐ) | Tỷ trọng |
| :---: | :--- | :--- | :---: | :---: |
| **DC-01** | **Tín dụng LLM API (OpenAI / Gemini Paid Backup)** | Dự phòng ~`4.08M` tokens tốc độ cao phục vụ dev tích hợp & phiên UAT đồng thời (~`$11.8 × 25.400đ`) | **300.000** | 44.1% |
| **DC-02** | **Nâng cấp Hosting Backend không sleep (Tháng 4)** | 01 tháng Render/Railway Starter (~`$7 × 25.400đ`) phục vụ `>= 30` SV UAT & Demo hội đồng | **180.000** | 26.5% |
| **DC-03** | **Tên miền học thuật / Chứng chỉ SSL** | Dùng tên miền miễn phí `.id.vn` cho sinh viên / subdomain `vercel.app` & `onrender.com` | **0** | 0.0% |
| **DC-04** | **In ấn Báo cáo NCKH, Phiếu UAT & Văn phòng phẩm** | In 03 quyển báo cáo NCKH (~50 trang/quyển) + đóng bìa + bảng câu hỏi khảo sát dự phòng | **200.000** | 29.4% |
| — | **Tổng chi phí trực tiếp cơ sở (Base Direct Cost)** | `DC-01 + DC-02 + DC-03 + DC-04` | **680.000** | **100.0%** |
| **DC-RES** | **Quỹ dự phòng rủi ro chi phí trực tiếp (15% Contingency)** | `680.000 × 15%` (phòng trường hợp phát sinh token test hồi quy hoặc gia hạn hosting thêm 2 tuần) | **102.000** | — |
| — | **TỔNG NGÂN SÁCH THỰC CHI DỰ KIẾN (CÓ DỰ PHÒNG)** | `680.000 + 102.000` (Trung bình ~`156.400 VNĐ/thành viên`) | **782.000** | *Đạt chuẩn `<= 1.000.000 VNĐ`* |

### 4.2. Lớp B: Dự toán Chi phí nhân công quy đổi giả định & Tổng dự toán TCO

Đơn giá giả định được tham chiếu theo mức lương Gross **Fresher IT tại thị trường Việt Nam (`45.000 – 80.000 VNĐ/giờ`, nguồn ITviec/TopDev)** phù hợp với năng lực sinh viên năm 3–4 (chỉ dùng cho mục đích học thuật dự toán QLDA, không phát sinh chi trả tiền mặt):

| Thành viên | Vai trò | Số giờ phân bổ sau cân bằng tải (h) | Đơn giá quy đổi Fresher (VNĐ/giờ) | Thành tiền cơ sở (VNĐ) |
| :--- | :---: | :---: | :---: | :---: |
| **Phạm Văn Nam** | PM | 173.0 | 65.000 | 11.245.000 |
| **Lê Thu Hòa** | BA | 175.0 | 60.000 | 10.500.000 |
| **Trần Công Hoan** | TL | 194.0 | 75.000 | 14.550.000 |
| **Vũ Hải Đường** | QA | 151.0 | 55.000 | 8.305.000 |
| **Phạm Việt Hoàng** | Dev | 187.0 | 65.000 | 12.155.000 |
| **Cộng chi phí nhân công cơ sở** | **5 TV** | **880.0** | *Bình quân ~64.494đ/h* | **56.755.000** |
| **Cộng chi phí trực tiếp cơ sở (Lớp A)** | — | — | — | **680.000** |
| **Tổng chi phí cơ sở toàn dự án (Base Cost)** | — | — | — | **57.435.000** |
| **Quỹ dự phòng rủi ro toàn dự án (15% Contingency Reserve)** | — | *Tương đương `132.0h` dự phòng* | `57.435.000 × 15%` | **8.615.250** |
| **TỔNG DỰ TOÁN QUY ĐỔI TOÀN DỰ ÁN (TCO)** | — | **1.012.0 giờ** | — | **66.050.250 VNĐ** |

### 4.3. Phương án thay thế tối ưu chi phí (Zero-Cost Tech Fallback Plan)

Trong trường hợp nhóm muốn tiết kiệm tối đa ngân sách thực chi xuống mức **<= 200.000 VNĐ** (chỉ chi phí in ấn bảo vệ), phương án kỹ thuật dự phòng sẵn sàng kích hoạt như sau:
1. **Thay thế LLM API trả phí:** Kết hợp **Gemini 2.5 Flash Free Tier** + **Groq Cloud Free Tier** (Llama 3.3 70B tốc độ cao) qua cơ chế fallback xoay vòng API key, hoặc chạy **Qwen2.5-7B-Instruct** / **Llama-3.1-8B** lượng tử hóa trên **Google Colab T4** trong các phiên demo trực tiếp (`0 VNĐ`).
2. **Thay thế Hosting Backend trả phí:** Dùng **Hugging Face Spaces (16 GB RAM Free)** hoặc chạy **Docker Compose cục bộ + Cloudflare Tunnel (`cloudflared`)** trong đúng khung giờ UAT & bảo vệ hội đồng (`0 VNĐ`, không bị cold-start).

---

*Số liệu hạ tầng, dữ liệu và ngân sách trên được sử dụng để đánh giá tính khả thi phi nhân sự tại [`03_danh_gia_va_can_bang_nguon_luc.md`](./03_danh_gia_va_can_bang_nguon_luc.md).*
