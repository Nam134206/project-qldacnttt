# 01. CƠ CẤU PHÂN RÃ NGUỒN LỰC (RBS), MA TRẬN KỸ NĂNG VÀ NĂNG LỰC KHẢ DỤNG

> **Thông tin tài liệu & Phân công thực hiện**
> - **Dự án / Đề tài NCKH:** Xây dựng hệ thống AI Agent tư vấn và tìm JOB thông minh cho sinh viên mới ra trường (**SmartCareer AI Agent**)
> - **Mã nhiệm vụ:** Task 03 — Ước lượng nguồn lực và Đánh giá nguồn lực dự án NCKH
> - **Nhóm thực hiện:** `nhom12-66httt2` (Lớp `66HTTT2`)
> - **Thành viên phụ trách chính:** **Lê Thu Hòa** — MSV: `2451160777` — Vai trò: **Thành viên (Business Analyst - BA)**
> - **Email:** `hoathu2309@gmail.com`
> - **Phiên bản:** v1.0 | **Ngày lập:** 09/12/2026 | **Phối hợp rà soát:** Phạm Văn Nam (PM), Trần Công Hoan (TL)

---

## 1. Cấu Trúc Phân Rã Nguồn Lực (Resource Breakdown Structure — RBS)

Nhằm bảo đảm bao phủ toàn diện nguồn lực cho đề tài NCKH kéo dài **16 tuần** (`01/12/2026` – `28/03/2027`), dự án phân rã nguồn lực thành **04 nhóm chuẩn RBS** theo quy định của học phần:

```text
RBS 0.0 Nguồn lực Dự án SmartCareer AI Agent (16 tuần)
├── RBS 1.0 Nhân lực (Human Resources)
│   ├── 1.1 Quản lý dự án & Điều phối (PM — Phạm Văn Nam)
│   ├── 1.2 Phân tích nghiệp vụ & Dữ liệu (BA — Lê Thu Hòa)
│   ├── 1.3 Kiến trúc hệ thống & AI/RAG (TL — Trần Công Hoan)
│   ├── 1.4 Đảm bảo chất lượng & Thực nghiệm UAT (QA — Vũ Hải Đường)
│   └── 1.5 Lập trình Full-stack & CSDL (Dev — Phạm Việt Hoàng)
│
├── RBS 2.0 Hạ tầng tính toán & Thiết bị (Hardware / Compute)
│   ├── 2.1 Máy tính cá nhân (05 Laptop phát triển cục bộ của thành viên)
│   ├── 2.2 Tài nguyên Cloud Compute / GPU miễn phí (Google Colab, Kaggle)
│   └── 2.3 Dịch vụ Hosting & Database (Supabase/Neon PostgreSQL + pgvector, Render, Vercel)
│
├── RBS 3.0 Phần mềm, Công cụ & Dữ liệu (Software, APIs & Data)
│   ├── 3.1 Công cụ quản trị, thiết kế & IDE (Git/GitHub Projects, VS Code, Figma, Draw.io)
│   ├── 3.2 Thư viện mã nguồn mở (FastAPI, LangGraph, PyMuPDF, Sentence-Transformers, React/Next.js)
│   ├── 3.3 Dịch vụ API bên thứ ba (Gemini API, OpenAI/Groq API dự phòng)
│   └── 3.4 Bộ dữ liệu NCKH (Kho >= 1.000 JD IT Fresher/Intern, Skill Taxonomy >= 150 kỹ năng, 20 CV mẫu ẩn danh)
│
└── RBS 4.0 Ngân sách & Dự phòng (Budget & Contingency)
    ├── 4.1 Chi phí trực tiếp thực chi (LLM API, Hosting dự phòng giai đoạn UAT/Bảo vệ, In ấn/Khảo sát)
    ├── 4.2 Chi phí nhân công quy đổi giả định theo vai trò (Thực hành dự toán CNTT)
    └── 4.3 Quỹ dự phòng rủi ro (Contingency Reserve: 15% tổng giờ công và 15% tổng chi phí)
```

### Bảng tóm tắt định danh 04 nhóm nguồn lực RBS

| Nhóm RBS | Thành phần cốt lõi | Đơn vị đo chuẩn | Hiện trạng sẵn có của nhóm |
| :--- | :--- | :---: | :--- |
| **1. Nhân lực** | 05 thành viên (`PM`, `BA`, `TL`, `QA`, `Dev`), đánh giá kỹ năng thang `1–5`, quỹ giờ thực tế áp dụng `Focus Factor` (`0.75–0.80`). | `person-hours` (giờ công) | Đủ 05/05 thành viên cam kết xuyên suốt 16 tuần; tổng năng lực khả dụng **1.142,10 giờ công**. |
| **2. Hạ tầng tính toán & Thiết bị** | 05 laptop cá nhân (`8–16 GB RAM`, 01 máy có GPU rời `RTX 3050 4GB`), Google Colab/Kaggle T4 GPU miễn phí, Cloud Free-tier (`Render`, `Vercel`, `Neon/Supabase`). | `Giờ GPU` / `GB RAM` / `Tháng thuê` | Đáp ứng đủ lập trình, embedding và chạy thử nghiệm mà không cần đầu tư phần cứng mới. |
| **3. Phần mềm, Công cụ & Dữ liệu** | VS Code, Git/GitHub Projects, Docker Desktop, Python 3.11, Node.js 20, FastAPI, LangGraph, Gemini Flash API, bộ dữ liệu tự thu thập >= `1.000` tin tuyển dụng & `20` CV ẩn danh. | `Tài khoản` / `Token` / `GB` | 100% công cụ mã nguồn mở/miễn phí; dữ liệu sẽ được thu thập hợp lệ ở gói WBS `1.3.1`. |
| **4. Ngân sách & Dự phòng** | Chi phí trực tiếp thực chi (`680.000 VNĐ` cơ sở + `15%` dự phòng = `782.000 VNĐ`), chi phí nhân công quy đổi giả định (`98.395.000 VNĐ` cơ sở) và dự phòng `15%`. | `VNĐ` (tỷ giá `25.400 VNĐ/USD`) | Nằm gọn trong trần ngân sách tự túc **<= 1.000.000 VNĐ** của Task 01 (`02_tuyen_bo_pham_vi.md`). |

---

## 2. Hồ Sơ Năng Lực Nhân Sự Và Ma Trận Kỹ Năng (Skill Matrix)

### 2.1. Thang đánh giá mức độ thành thạo kỹ năng (Thang 1–5)

| Điểm | Mức độ | Mô tả năng lực thực tế |
| :---: | :--- | :--- |
| **1** | Nhận biết (Awareness) | Mới tìm hiểu lý thuyết, chưa từng áp dụng vào bài tập/dự án thực tế; cần hướng dẫn chi tiết. |
| **2** | Cơ bản (Beginner) | Đã thực hành ở mức cơ bản trên lớp, làm được tác vụ đơn giản khi có mẫu/tài liệu hướng dẫn. |
| **3** | Khá / Độc lập (Intermediate) | Tự triển khai độc lập các chức năng tiêu chuẩn, biết tự tìm lỗi và tối ưu ở mức khá. |
| **4** | Thành thạo (Advanced) | Có kinh nghiệm làm đồ án thực tế, giải quyết tốt các vấn đề phức tạp và hỗ trợ được thành viên khác. |
| **5** | Chuyên sâu / Dẫn dắt (Expert/Lead) | Làm chủ công nghệ/nghiệp vụ, thiết kế kiến trúc chuẩn và kiểm soát được rủi ro kỹ thuật. |

### 2.2. Ma trận kỹ năng nhóm `nhom12-66httt2` (Skill Matrix)

Bảng dưới đây chấm điểm trung thực năng lực hiện tại của 05 thành viên trên **10 năng lực cốt lõi** phục vụ đề tài **SmartCareer AI Agent**:

| STT | Nhóm kỹ năng cốt lõi | Phạm Văn Nam<br>(PM) | Lê Thu Hòa<br>(BA) | Trần Công Hoan<br>(TL) | Vũ Hải Đường<br>(QA) | Phạm Việt Hoàng<br>(Dev) | Mức yêu cầu tối thiểu của WBS |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **S01** | Quản lý dự án (WBS, PERT, GitHub Projects, Risk) | **4** | 3 | 3 | 3 | 2 | **4** |
| **S02** | Phân tích nghiệp vụ (SRS, User Flow, UI/UX Wireframe) | 3 | **4** | 3 | 3 | 2 | **4** |
| **S03** | Thu thập, làm sạch dữ liệu & Gán nhãn Skill Taxonomy | 2 | **4** | 3 | 3 | 3 | **3** |
| **S04** | Python Backend (FastAPI, Async, JWT, Streaming SSE) | 2 | 1 | **4** | 2 | **4** | **4** |
| **S05** | Kiến trúc RAG, Embedding & Hybrid Search (`pgvector`/BM25) | 1 | 2 | **4** | 1 | 2 | **4** |
| **S06** | AI Agent Tool-Calling (LangGraph, Prompting, Anti-Hallucination) | 1 | 2 | **4** | 1 | 2 | **4** |
| **S07** | Xử lý tài liệu CV (`.pdf`/`.docx` Parsing, NLP chuẩn hóa) | 1 | 2 | 3 | 2 | **3** | **3** |
| **S08** | Cơ sở dữ liệu (PostgreSQL, Indexing, Migration, Schema) | 2 | 2 | **4** | 2 | **4** | **4** |
| **S09** | Frontend Web (React/Next.js, TypeScript, Streaming Chat UI) | 1 | 2 | 3 | 2 | **4** | **4** |
| **S10** | Kiểm thử QA, Thiết kế thực nghiệm AI (`P@5`, `MRR`) & Viết báo cáo NCKH | 3 | 3 | 3 | **4** | 2 | **4** |
| | **Điểm trung bình năng lực cá nhân** | **2.0** | **2.5** | **3.4** | **2.3** | **2.8** | — |

> **Nhận xét sơ bộ từ Skill Matrix:**
> - Các kỹ năng lõi AI (`S05`: RAG/Hybrid Search, `S06`: AI Agent Tool-Calling) hiện tập trung quá cao ở **Trần Công Hoan (TL, mức 4)**, trong khi các thành viên còn lại chỉ ở mức `1–2` (dấu hiệu **Single Point of Failure — SPOF**).
> - Kỹ năng lập trình Frontend/Backend (`S04`, `S08`, `S09`) tập trung mạnh vào **Phạm Việt Hoàng (Dev, mức 4)** và **Trần Công Hoan (TL, mức 3–4)**.
> - Toàn bộ phân tích chi tiết về **Skill Gap**, **SPOF** và giải pháp **Pair Work / Backup / Giờ tự học** được trình bày tại tệp `03_danh_gia_va_can_bang_nguon_luc.md`.

---

## 3. Quỹ Thời Gian Khả Dụng Thực Tế (Available Hours) Theo Lịch Học & Focus Factor

### 3.1. Thông số lịch học tập và hệ số hiệu suất thực tế (Focus Factor)

Dự án diễn ra trong **16 tuần** (`01/12/2026` – `28/03/2027`), trùng với giai đoạn học tập bình thường, lịch ôn thi/thi học kỳ (Tháng 01/2027) và kỳ nghỉ Tết Nguyên đán Đinh Mùi (Tháng 02/2027). Do đó, quỹ giờ rảnh của sinh viên được phân chia theo **04 giai đoạn Milestone**:

- **M1 (Tuần 01–03 | `01/12/2026 – 20/12/2026`):** `3` tuần học bình thường (chưa vào đợt thi).
- **M2 (Tuần 04–06 | `21/12/2026 – 10/01/2027`):** `2` tuần bình thường + **`1` tuần cao điểm ôn/thi kết thúc học phần** (giảm ~35%–40% quỹ giờ rảnh).
- **M3 (Tuần 07–12 | `11/01/2027 – 22/02/2027`):** `4` tuần bình thường + **`2` tuần nghỉ Tết Nguyên đán & lịch thi bổ sung** (giảm ~35%–40% quỹ giờ rảnh).
- **M4 (Tuần 13–16 | `23/02/2027 – 28/03/2027`):** `4` tuần học kỳ mới ổn định (giai đoạn chạy thực nghiệm UAT & hoàn thiện báo cáo NCKH).

**Quy tắc quy đổi giờ khả dụng thực tế:**
```text
Giờ khả dụng thô (Gross Hours)      = (Số tuần bình thường × Giờ rảnh/tuần BT) + (Số tuần thi/Tết × Giờ rảnh/tuần Thi-Tết)
Quỹ giờ khả dụng thực tế (Avail.)   = Gross Hours × Focus_Factor
```
Trong đó `Focus_Factor` được chọn từ **`0.75` đến `0.80`** (loại trừ 20%–25% thời gian chuyển đổi ngữ cảnh, gián đoạn cá nhân, cập nhật công cụ và trao đổi lặt vặt):
- **PM, BA, QA, Dev (`0.75`):** Làm việc kiêm nhiệm nhiều đầu mối giao tiếp, chuyển đổi giữa họp/tài liệu/code/test.
- **Tech Lead (`0.80`):** Làm việc chuyên sâu theo khối thời gian tập trung (Deep Work) vào kiến trúc và lõi AI.

### 3.2. Bảng quỹ giờ khả dụng chi tiết theo thành viên và từng Milestone

| Thành viên | Vai trò | Giờ rảnh/tuần<br>(13 tuần BT) | Giờ rảnh/tuần<br>(3 tuần Thi/Tết) | Tổng giờ thô<br>(16 tuần) | Focus Factor | **M1**<br>(3w BT) | **M2**<br>(2w BT + 1w Thi) | **M3**<br>(4w BT + 2w Tết) | **M4**<br>(4w BT) | **Tổng Available Hours (16 tuần)** | Trung bình hiệu dụng/tuần |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Phạm Văn Nam** | PM | 10h | 6h | 148h | `0.75` | 22.50h | 19.50h | 39.00h | 30.00h | **111.00h** | 6.94h |
| **Lê Thu Hòa** | BA | 10h | 6h | 148h | `0.75` | 22.50h | 19.50h | 39.00h | 30.00h | **111.00h** | 6.94h |
| **Trần Công Hoan** | TL | 11h | 6h | 161h | `0.80` | 26.40h | 22.40h | 44.80h | 35.20h | **128.80h** | 8.05h |
| **Vũ Hải Đường** | QA | 9h | 5h | 132h | `0.75` | 20.25h | 17.25h | 34.50h | 27.00h | **99.00h** | 6.19h |
| **Phạm Việt Hoàng** | Dev | 11h | 6h | 161h | `0.75` | 24.75h | 21.00h | 42.00h | 33.00h | **120.75h** | 7.55h |
| **TỔNG CỘNG NHÓM** | **5 TV** | **51h/tuần** | **29h/tuần** | **750h** | — | **116.40h** | **99.65h** | **199.30h** | **155.20h** | **570.55h** | **7.13h/người** |

*Kiểm chứng thực tế sinh viên:* Quỹ giờ rảnh thô bình quân `~9.4 giờ/tuần` (`7.13 giờ hiệu dụng/người/tuần`) phản ánh đúng thực tế sinh viên năm 3–4 còn lịch học chính khóa và đồ án các môn khác trong 16 tuần, tránh tình trạng khai vống quỹ giờ.

---

## 4. Kiểm Kê Hạ Tầng Phần Cứng, Phần Mềm & Công Cụ Hiện Có Của Nhóm

| Hạng mục | Thành viên / Nguồn cung cấp | Cấu hình / Gói sử dụng hiện có | Mức độ đáp ứng cho đề tài |
| :--- | :--- | :--- | :--- |
| **Laptop Dev chính** | Trần Công Hoan (TL) | CPU Core i7 Gen 12, **16GB RAM**, SSD 512GB, **GPU RTX 3050 4GB VRAM** | Chạy tốt Docker, PostgreSQL + pgvector, Python, thử nghiệm embedding nhẹ cục bộ. |
| **Laptop Full-stack** | Phạm Việt Hoàng (Dev) | CPU Ryzen 5 5600H, **16GB RAM**, SSD 512GB, iGPU | Đáp ứng chạy song song FastAPI + Next.js + Docker Compose. |
| **Laptop PM / BA / QA** | Nam, Hòa, Đường (03 máy) | CPU Core i5/Ryzen 5, **8GB–16GB RAM**, SSD 256–512GB | Đủ chạy trình duyệt kiểm thử, Python script làm sạch dữ liệu, viết báo cáo & Git. |
| **Cloud GPU miễn phí** | Google Colab / Kaggle | GPU T4 16GB VRAM (Colab ~12–15h/tuần; Kaggle 30h/tuần) | Đủ chạy batch vector embedding >= `1.000` tin tuyển dụng & benchmark mô hình Reranker. |
| **Quản lý dự án & Mã nguồn** | GitHub (`Nam134206/project-qldacnttt`) | GitHub Free Plan (Branch `nhom12-66httt2`, GitHub Projects) | Đủ cho 5 thành viên cộng tác; lưu ý cần bật `Issues` trên repo Fork để đồng bộ Task 02–03. |
| **Thiết kế & Tài liệu** | Figma Starter / Draw.io / VS Code | Miễn phí (Education / Open Source) | Hoàn toàn đáp ứng thiết kế Wireframe, ERD, Mermaid và Markdown. |

---

*Tài liệu này là đầu vào **Supply / Capacity Baseline** phục vụ cho việc lập bảng ước lượng 3 điểm PERT tại [`02_bang_uoc_luong_pert_wbs.md`](./02_bang_uoc_luong_pert_wbs.md) và đánh giá cân bằng nguồn lực tại [`03_danh_gia_va_can_bang_nguon_luc.md`](./03_danh_gia_va_can_bang_nguon_luc.md).*
