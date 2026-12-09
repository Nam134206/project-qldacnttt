# 03. ĐÁNH GIÁ NGUỒN LỰC, PHÂN TÍCH RỦI RO NĂNG LỰC VÀ KẾ HOẠCH CÂN BẰNG TẢI

> **Thông tin tài liệu & Phân công thực hiện**
> - **Dự án / Đề tài NCKH:** Xây dựng hệ thống AI Agent tư vấn và tìm JOB thông minh cho sinh viên mới ra trường (**SmartCareer AI Agent**)
> - **Mã nhiệm vụ:** Task 03 — Ước lượng nguồn lực và Đánh giá nguồn lực dự án NCKH
> - **Nhóm thực hiện:** `nhom12-66httt2` (Lớp `66HTTT2`)
> - **Thành viên phụ trách chính:** **Phạm Văn Nam** — MSV: `2451160813` — Vai trò: **Nhóm trưởng (Project Manager - PM)**
> - **Email:** `namp90541@gmail.com`
> - **Phiên bản:** v1.0 | **Ngày lập:** 09/12/2026 | **Phối hợp rà soát:** Trần Công Hoan (TL), Lê Thu Hòa (BA), Vũ Hải Đường (QA), Phạm Việt Hoàng (Dev)

---

## 1. Trục 1 — Đánh Giá Cân Bằng Tải Nhân Lực Trước Điều Chỉnh (Capacity vs. Demand)

### 1.1. Công thức và ngưỡng đánh giá chuẩn
Từ quỹ giờ khả dụng (`Available Hours`) tại `01_co_cau_va_nang_luc_nguon_luc.md` và tổng giờ công kỳ vọng PERT (`E = 880.0h`) tại `02_bang_uoc_luong_pert_wbs.md`, hệ số sử dụng nguồn lực được tính cho từng thành viên theo từng Milestone và toàn dự án:

$$\text{Utilization (\%)} = \frac{\text{Tổng giờ ước lượng } E \text{ được giao}}{\text{Available Hours}} \times 100\%$$

| Ngưỡng `Utilization (%)` | Trạng thái | Hành động kỹ thuật bắt buộc |
| :---: | :--- | :--- |
| `< 60%` | **Dư tải (`Under-utilized`)** | Điều chuyển thêm đầu việc phù hợp để giảm tải cho người quá tải. |
| `60% – 85%` | **Tối ưu / An toàn (`Optimal`)** | Giữ nguyên phân công, duy trì nhịp độ Sprint. |
| `86% – 100%` | **Cận biên (`High Risk`)** | Theo dõi sát theo tuần, không giao thêm việc phát sinh. |
| `> 100%` | **Quá tải (`Over-allocated`)** | **Bắt buộc điều chỉnh** bằng Resource Leveling (giãn/dịch tiến độ) và Resource Smoothing (điều phối RACI). |

### 1.2. Hiện trạng Utilization (%) TRƯỚC điều chỉnh (Phân bổ theo RACI gốc Task 01)

Nếu giữ nguyên phân công theo ma trận RACI gốc (`04_raci_va_kiem_soat_pham_vi.md`) — nơi **Dev (Hoàng)** giữ vai trò `R` ở **13/20** gói công việc, **TL (Hoan)** giữ `A/R` ở **8** gói lõi AI, còn **PM (Nam)** chỉ trực tiếp `R` ở **2** gói (`1.1.1`, `1.5.4`) — tải công việc bị dồn lệch nghiêm trọng vào giai đoạn `M2–M3`:

| Thành viên | Vai trò | **M1** (Demand / Cap) | **M2** (Demand / Cap) | **M3** (Demand / Cap) | **M4** (Demand / Cap) | **Toàn dự án (16w)** | Trạng thái tổng thể |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Phạm Văn Nam** | PM | `28.0 / 45.0` (**62.2%**) | `4.0 / 39.0` (**10.3%**) | `0.0 / 78.0` (**0.0%**) | `29.0 / 60.0` (**48.3%**) | `61.0 / 222.0` (**27.5%**) | 🔵 **Dư tải nghiêm trọng** (`< 60%`) |
| **Lê Thu Hòa** | BA | `30.0 / 45.0` (**66.7%**) | `50.0 / 39.0` (**128.2%**) | `38.0 / 78.0` (**48.7%**) | `35.0 / 60.0` (**58.3%**) | `153.0 / 222.0` (**68.9%**) | 🟡 **Quá tải cục bộ tại M2 (`128.2%`)** |
| **Trần Công Hoan** | TL | `27.0 / 50.4` (**53.6%**) | `61.0 / 44.0` (**138.6%**) | `130.0 / 88.0` (**147.7%**) | `28.0 / 67.2` (**41.7%**) | `246.0 / 249.6` (**98.6%**) | 🔴 **Cận biên toàn dự án & Quá tải M2, M3** |
| **Vũ Hải Đường** | QA | `10.0 / 40.5` (**24.7%**) | `10.0 / 36.0` (**27.8%**) | `38.0 / 72.0` (**52.8%**) | `54.0 / 54.0` (**100.0%**) | `112.0 / 202.5` (**55.3%**) | 🔵 **Dư tải M1–M3, Cận biên tại M4** |
| **Phạm Việt Hoàng** | Dev | `6.0 / 49.5` (**12.1%**) | `41.0 / 43.5` (**94.3%**) | `244.0 / 87.0` (**280.5%**) | `17.0 / 66.0` (**25.8%**) | `308.0 / 246.0` (**125.2%**) | 🔴 **Quá tải toàn dự án (`> 100%`) & Vỡ tải M3 (`280.5%`)** |
| **Tổng / Chênh lệch** | — | `101.0 / 230.4` (`43.8%`) | `166.0 / 201.5` (`82.4%`) | `450.0 / 403.0` (`111.7%`) | `163.0 / 307.2` (`53.1%`) | `880.0 / 1142.1` (`77.1%`) | **Chênh lệch Max–Min: `97.7%` (Vỡ cân bằng)** |

> **Chẩn đoán nguyên nhân gốc (Root Cause Analysis):**
> 1. **Tắc nghẽn tại Milestone M3 (`111.7%` cả nhóm):** Tổng nhu cầu của `1.3` và `1.4` dồn vào `6` tuần M3 (trong đó có `2` tuần nghỉ Tết Nguyên đán), khiến tổng cầu (`450h`) vượt tổng cung toàn nhóm (`403h`), đặc biệt đẩy **Dev Hoàng lên `280.5%`** và **TL Hoan lên `147.7%`**.
> 2. **Bất đối xứng vai trò:** PM, BA và QA có nhiều giờ nhàn rỗi ở M2–M3 nhưng chưa được giao trực tiếp tham gia làm sạch dữ liệu (`1.3.1`), viết test API/UI (`1.3.5`, `1.4.x`) và soạn khung tài liệu NCKH sớm.

---

## 2. Trục 2 — Phân Tích Khoảng Trống Kỹ Năng (Skill Gap) & Điểm Nghẽn Đơn Điểm (SPOF)

Đối chiếu từ **Skill Matrix** (`01_co_cau_va_nang_luc_nguon_luc.md`) với yêu cầu kỹ thuật của 20 gói WBS:

### 2.1. Các Khoảng Trống Kỹ Năng (Skill Gaps) cần bù đắp

| Mã | Kỹ năng thiếu hụt | Gói WBS ảnh hưởng | Thành viên thiếu hụt / Mức hiện tại vs Yêu cầu | Biện pháp khắc phục cụ thể |
| :---: | :--- | :---: | :--- | :--- |
| **GAP-01** | **Kiến trúc RAG, `pgvector` & Hybrid Search (`S05`)** | `1.3.3` | **Dev (Hoàng):** `2/5` vs Yêu cầu `4/5`; **BA/PM/QA:** `1–2/5` | Dành `6h` trong giai đoạn M1–M2 để TL (Hoan) tổ chức 02 buổi workshop nội bộ thực hành `pgvector` + BM25 RRF; làm việc theo cặp (**Pair Programming**) TL + Dev ở `1.3.3`. |
| **GAP-02** | **LangGraph Tool-Calling & Anti-Hallucination (`S06`)** | `1.3.4` | **Dev (Hoàng):** `2/5` vs Yêu cầu `4/5` | Chuẩn hóa khung Tool schema ở `1.2.2` trước khi code; TL viết Agent core loop, Dev phụ trách các Tool wrapper (`search_jobs`, `skill_gap`) và logging. |
| **GAP-03** | **Xử lý CV Parser `.pdf` đa cột (`S07`)** | `1.3.2` | **Dev (Hoàng):** `3/5` (cần xử lý PDF phức tạp) | Sử dụng thư viện `PyMuPDF` (`fitz`) sắp xếp block theo tọa độ kết hợp LLM JSON structuring để không phụ thuộc heuristic thuần. |
| **GAP-04** | **Thiết kế thực nghiệm AI (`P@5`, `MRR`) & SSE Frontend (`S09`, `S10`)** | `1.4.2`, `1.5.2` | **QA (Đường):** mới ở mức `2–3/5` về script đo AI metric; **BA/PM** ở mức `1–2/5` về React | TL viết sẵn bộ script Python tính `Precision@5` / `MRR` để QA vận hành độc lập ở `1.5.2`; Dev tạo UI Component chuẩn để PM/BA ghép trang tĩnh. |

### 2.2. Các Điểm Nghẽn Đơn Điểm (Single Point of Failure — SPOF)

| Mã SPOF | Hạng mục trọng yếu | Người duy nhất nắm giữ | Rủi ro nếu thành viên bận/ốm | Phương án bố trí Người dự phòng (`Backup`) & Chia sẻ tri thức |
| :---: | :--- | :---: | :--- | :--- |
| **SPOF-01** | Thiết kế & triển khai lõi RAG + AI Agent (`1.2.2`, `1.3.3`, `1.3.4`) | **Trần Công Hoan (TL)** | Tắc nghẽn toàn bộ chuỗi giá trị lõi NCKH (`DEL-04.2`, `DEL-04.3`), trễ mốc M3. | Chỉ định **Phạm Việt Hoàng (Dev)** làm **Backup chính** qua Pair Work từ Tuần 05; mọi prompt, schema và pipeline phải tài liệu hóa trong `README.md` nội bộ ngay khi hoàn thiện. |
| **SPOF-02** | Backend FastAPI & Frontend Streaming (`1.3.5`, `1.4.2`) | **Phạm Việt Hoàng (Dev)** | Chậm tích hợp FE–BE và giao diện chat SSE. | Chỉ định **Trần Công Hoan (TL)** làm **Backup Backend/API** và **Lê Thu Hòa (BA)** nắm cấu trúc component UI để hỗ trợ chỉnh sửa/test giao diện. |
| **SPOF-03** | Bộ Test Cases & Điều phối UAT (`1.5.1`, `1.5.2`) | **Vũ Hải Đường (QA)** | Thiếu bằng chứng QA/UAT khi nghiệm thu M4. | Chỉ định **Phạm Văn Nam (PM)** làm **Backup điều phối UAT** và **Lê Thu Hòa (BA)** đồng sở hữu bộ Test Cases nghiệp vụ từ M2. |

---

## 3. Trục 3 — Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu Và Ngân Sách

Đối chiếu số liệu từ `05_du_toan_chi_phi_va_ha_tang.md`:

1. **Khả thi Dữ liệu NCKH (`DEL-03`):**
   - **Nguồn & Pháp lý:** Thu thập từ các cổng tin tuyển dụng IT công khai bằng script có giãn cách (`1 req/2s`), tôn trọng `robots.txt` và chỉ dùng cho nghiên cứu học thuật phi thương mại. Với `20` CV mẫu làm Ground Truth, áp dụng quy trình **ẩn danh 100% PII** (xóa tên, SĐT, email, địa chỉ) trước khi đưa vào repo/DB.
   - **Khối lượng gán nhãn:** Tổng `58.0h` cho `1.3.1` (thu thập `1.000+` JD và gán nhãn `20` CV x `5` JD). Nếu để 1 người làm sẽ quá tải, nhưng sau khi chia đều cho cả 5 thành viên (mỗi người gán nhãn chuẩn `4` CV và kiểm tra chéo `200` JD), khối lượng này hoàn toàn khả thi trong Tuần 05–07.
2. **Khả thi Phần cứng & Cloud GPU:**
   - Embedding `1.200` JD bằng mô hình nhẹ `intfloat/multilingual-e5-small` hoặc `bge-m3` trên **Google Colab / Kaggle GPU T4 (16 GB VRAM)** chỉ tốn `~1.5 giờ GPU` (tổng nhu cầu thực nghiệm toàn dự án `20 giờ GPU`, nhỏ hơn rất nhiều so với hạn mức miễn phí `30 giờ/tuần` của Kaggle).
   - Laptop của TL (`16 GB RAM`, `RTX 3050 4GB`) và Dev (`16 GB RAM`) đủ chạy Docker Compose toàn stack (`PostgreSQL + pgvector + FastAPI + Next.js` tiêu tốn ~`4.5 GB` RAM).
3. **Khả thi Ngân sách & Phương án thay thế:**
   - Tổng ngân sách trực tiếp dự kiến (đã gồm **15% dự phòng**): **`782.000 VNĐ`**, thấp hơn trần **`1.000.000 VNĐ`** (`78.2%` trần ngân sách, bình quân chỉ `~156.400 VNĐ/sinh viên`).
   - Nếu vượt hạn mức token hoặc gặp sự cố thanh toán thẻ quốc tế cho API/Hosting, nhóm kích hoạt ngay **Zero-Cost Fallback** (`Gemini 2.5 Flash Free` + `Groq Free` + `Docker local qua Cloudflare Tunnel`), giữ chi phí thực chi ở mức `200.000 VNĐ` (chỉ in ấn báo cáo).

---

## 4. Trục 4 — Kế Hoạch Cân Bằng Nguồn Lực (Resource Leveling & Smoothing) Và Đồng Bộ GitHub Projects

### 4.1. Các biện pháp kỹ thuật đã áp dụng

Nhằm triệt tiêu toàn bộ điểm quá tải (`> 100%`) và kéo mức sử dụng của 5 thành viên vào vùng **Tối ưu (`60%–85%`)**, PM thực hiện đồng thời **02 kỹ thuật**:

1. **Resource Leveling (Điều chỉnh lịch trình / giãn tiến độ trong biên độ phụ thuộc):**
   - **Đẩy sớm các tác vụ không phụ thuộc vào M1–M2:** Bắt đầu phân tích `1.2.1` (`16h`) và nghiên cứu PoC Tech Stack `1.2.2` (`14h`) ngay từ **Tuần 03** (nối tiếp khảo sát); khởi tạo khung FastAPI/Auth `1.3.5` (`14h`) và shell UI Đăng nhập/Profile `1.4.1` (`12h`) ngay ở **Tuần 06** sau khi chốt Schema/Wireframe (`1.2.3`, `1.2.4`).
   - **Dịch chuyển phần hoàn thiện & triển khai `1.4.2`, `1.4.3`, `1.4.4` (`36h`) sang đầu Tuần 13 (`23/02–27/02/2027`):** Giữ nguyên mốc lõi chức năng Alpha ở `22/02/2027`, nhưng giãn `5` ngày cho việc tinh chỉnh Streaming/Responsive và đóng gói Staging Docker trước khi mở UAT diện rộng (`Tuần 13–14`), giúp giảm áp lực cực đại tại M3.
   - **Khởi động sớm QA & Báo cáo (`1.5.1`, `1.5.3`):** Viết Test Plan/Test Cases (`1.5.1`: `18h`) và soạn Chương 1–2 Báo cáo NCKH (`1.5.3`: `10h`) song song trong **Tuần 10–12** thay vì dồn toàn bộ sang M4.
2. **Resource Smoothing & Tái phân bổ RACI (Chia tải cho PM, BA, QA):**
   - **Phạm Văn Nam (PM):** Trực tiếp tham gia làm sạch & gán nhãn `1.3.1` (`18h`), viết Swagger/test API & log monitoring `1.3.5` (`12h`), ghép giao diện tĩnh/tài liệu `1.4.1–1.4.3` (`26h`) và điều phối UAT `1.5.2` (`8h`).
   - **Lê Thu Hòa (BA):** Tham gia chuẩn hóa Skill Taxonomy `1.3.1` (`12h`), kiểm định trích xuất CV/Skill Gap `1.3.2` (`8h`), viết kịch bản hội thoại & đánh giá nghiệp vụ Agent `1.3.4` (`8h`), hỗ trợ nội dung/UX cho `1.4.x` (`27h`).
   - **Vũ Hải Đường (QA):** Tham gia kiểm định dữ liệu sạch `1.3.1` (`16h`), kiểm thử đơn vị/biên cho Pipeline AI `1.3.2–1.3.5` (`34h`) ngay trong M3 thay vì đợi tới M4 mới test.

### 4.2. Bảng phân bổ giờ công chi tiết SAU điều chỉnh theo từng Gói WBS & Milestone

| Mã WBS | `#Issue` | `E` (h) | Giai đoạn thực hiện sau Leveling | Nam (PM) | Hòa (BA) | Hoan (TL) | Đường (QA) | Hoàng (Dev) | Ghi chú phân bổ & Backup |
| :---: | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.1.1** | `#01` | 22.0 | M1 (`W01`) | 14.0 | 4.0 | 4.0 | 0.0 | 0.0 | PM chủ trì, BA/TL rà soát |
| **1.1.2** | `#02` | 43.0 | M1 (`W01–W03`) | 11.0 | 14.0 | 12.0 | 6.0 | 0.0 | PM hỗ trợ xử lý khảo sát SV |
| **1.1.3** | `#03` | 36.0 | M1 (`W01–W02`) | 10.0 | 8.0 | 7.0 | 6.0 | 5.0 | Đồng thuận 5/5 thành viên |
| **1.2.1** | `#04` | 39.0 | M1–M2 (`W03–W05`) | 7.0 | 20.0 | 6.0 | 6.0 | 0.0 | Khởi động sớm `16h` ở W03 (M1) |
| **1.2.2** | `#05` | 43.0 | M1–M2 (`W03–W05`) | 4.0 | 4.0 | 23.0 | 2.0 | 10.0 | Khởi động PoC `14h` ở W03 (M1) |
| **1.2.3** | `#06` | 33.0 | M2 (`W04–W06`) | 2.0 | 3.0 | 14.0 | 2.0 | 12.0 | Pair TL + Dev viết migration SQL |
| **1.2.4** | `#07` | 31.0 | M2 (`W04–W06`) | 6.0 | 10.0 | 4.0 | 6.0 | 5.0 | PM/QA tham gia review Wireframe |
| **1.3.1** | `#08` | 58.0 | M2–M3 (`W05–W07`) | 18.0 | 12.0 | 4.0 | 16.0 | 8.0 | PM/BA/QA gánh làm sạch & gán nhãn (`26h` ở M2) |
| **1.3.2** | `#09` | 49.0 | M3 (`W07–W09`) | 6.0 | 8.0 | 15.0 | 8.0 | 12.0 | Pair TL + Dev; BA/QA kiểm CV mẫu |
| **1.3.3** | `#10` | 61.0 | M3 (`W08–W10`) | 6.0 | 6.0 | 24.0 | 7.0 | 18.0 | TL + Dev Pair Work (tránh SPOF-01) |
| **1.3.4** | `#11` | 70.0 | M3 (`W09–W12`) | 6.0 | 8.0 | 26.0 | 8.0 | 22.0 | BA viết kịch bản tư vấn; QA test ảo giác |
| **1.3.5** | `#12` | 49.0 | M2–M3 (`W06–W11`) | 12.0 | 6.0 | 4.0 | 11.0 | 16.0 | Khởi tạo FastAPI/JWT ở W06 (`14h` ở M2) |
| **1.4.1** | `#13` | 43.0 | M2–M3 (`W06–W10`) | 10.0 | 10.0 | 4.0 | 7.0 | 12.0 | Khởi tạo Shell UI ở W06 (`12h` ở M2) |
| **1.4.2** | `#14` | 46.0 | M3–M4 (`W10–W13`) | 8.0 | 10.0 | 6.0 | 6.0 | 16.0 | Dịch `12h` polish/reconnect sang đầu W13 (M4) |
| **1.4.3** | `#15` | 39.0 | M3–M4 (`W09–W13`) | 8.0 | 9.0 | 4.0 | 4.0 | 14.0 | Dịch `12h` filter/responsive sang đầu W13 (M4) |
| **1.4.4** | `#16` | 37.0 | M3–M4 (`W11–W13`) | 4.0 | 5.0 | 10.0 | 6.0 | 12.0 | Dịch `31h` Staging deploy/fix sang W13 (M4) |
| **1.5.1** | `#17` | 54.0 | M3–M4 (`W10–W14`) | 8.0 | 8.0 | 6.0 | 22.0 | 10.0 | QA viết Test Cases ở M3 (`18h`), test hồi quy ở M4 (`36h`) |
| **1.5.2** | `#18` | 46.0 | M4 (`W13–W15`) | 8.0 | 12.0 | 8.0 | 14.0 | 4.0 | PM/BA điều phối UAT `>= 30` SV |
| **1.5.3** | `#19` | 57.0 | M3–M4 (`W11–W16`) | 15.0 | 14.0 | 10.0 | 10.0 | 8.0 | Viết trước Chương 1–2 ở W11–W12 (`10h` ở M3) |
| **1.5.4** | `#20` | 24.0 | M4 (`W16`) | 10.0 | 4.0 | 3.0 | 4.0 | 3.0 | PM chủ trì tổng kết & bàn giao |
| **TỔNG** | **20** | **880.0** | **16 tuần** | **173.0** | **175.0** | **194.0** | **151.0** | **187.0** | **100% khớp $\sum E = 880.0\text{h}$** |

### 4.3. Bảng so sánh Utilization (%) TRƯỚC và SAU cân bằng tải

| Thành viên | Available Hours | **Trước: Giờ giao (h)** | **Trước: Utilization (%)** | **Sau: Giờ giao (h)** | **Sau: M1 (%)** | **Sau: M2 (%)** | **Sau: M3 (%)** | **Sau: M4 (%)** | **Sau: Utilization (%)** | Trạng thái sau điều chỉnh |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Phạm Văn Nam (PM)** | 222.0 | 61.0 | **27.5%** *(Dư tải)* | **173.0** | 86.7% | 79.5% | 87.2% | 58.3% | **77.9%** | ✅ **Tối ưu (`60%–85%`)** |
| **Lê Thu Hòa (BA)** | 222.0 | 153.0 | **68.9%** *(Quá tải M2)* | **175.0** | 75.6% | 89.7% | 88.5% | 61.7% | **78.8%** | ✅ **Tối ưu (`60%–85%`)** |
| **Trần Công Hoan (TL)** | 249.6 | 246.0 | **98.6%** *(Quá tải M2–M3)* | **194.0** | 65.5% | 84.1% | 92.0% | 64.0% | **77.7%** | ✅ **Tối ưu (`60%–85%`)** |
| **Vũ Hải Đường (QA)** | 202.5 | 112.0 | **55.3%** *(Dư tải)* | **151.0** | 34.6% | 77.8% | 93.1% | 77.8% | **74.6%** | ✅ **Tối ưu (`60%–85%`)** |
| **Phạm Việt Hoàng (Dev)** | 246.0 | 308.0 | **125.2%** *(Quá tải nặng)* | **187.0** | 22.2% | 85.1% | 94.3% | 86.4% | **76.0%** | ✅ **Tối ưu (`60%–85%`)** |
| **Toàn nhóm / Chênh lệch** | **1.142.1** | **880.0** | **Spread: `97.7%`** | **880.0** | `57.3%` | `83.4%` | `91.1%` | `69.7%` | **TB: `77.1%` \| Spread: `4.2%`** | ✅ **0/5 thành viên & 0/20 ô Milestone > 100%** |

*Đánh giá kết quả cân bằng tải:* Chênh lệch `Utilization %` giữa thành viên cao nhất (`78.8%`) và thấp nhất (`74.6%`) chỉ còn **`4.2%`** (giảm mạnh từ `97.7%`, đạt xuất sắc khuyến nghị `<= 20%` của Checklist `C10`). Toàn bộ 5 thành viên đều nằm ở trạng thái **Tối ưu (`74.6%–78.8%`)**, còn dư bình quân `22.9%` (`262.1h` toàn nhóm) để sẵn sàng hấp thụ Quỹ dự phòng `132.0h` nếu rủi ro xảy ra.

---

### 4.4. Bảng Dữ Liệu Đồng Bộ `Estimate` & `Start/Target Date` Lên GitHub Projects

> **Lưu ý kiểm định hiện trạng kho lưu trữ (`09/12/2026`):** Qua kiểm tra API kho Fork `Nam134206/project-qldacnttt`, thuộc tính `has_issues` hiện đang tắt (`false`) và thư mục `02-github-projects/` chưa có tệp cấu hình cục bộ. Nhóm trưởng (PM) có trách nhiệm bật tính năng **Issues** trong *Settings -> Features* của kho Fork, khởi tạo/cập nhật đúng **20 Issues** và **04 Milestones** trên **GitHub Projects** theo bảng thông số chuẩn hóa dưới đây để hoàn tất đồng bộ `C13`:

| `#Issue` | Mã WBS | Tiêu đề Issue trên GitHub Projects | Milestone | `Assignees` (Chính + Backup) | `Start Date` | `Target Date` | `Estimate` (`E` PERT) |
| :---: | :---: | :--- | :---: | :--- | :---: | :---: | :---: |
| `#01` | `1.1.1` | `[WBS 1.1.1] Lập Project Charter, mục tiêu SMART & Stakeholder` | `M1` | Nam (PM), Hòa (BA) | `01/12/2026` | `06/12/2026` | **22h** |
| `#02` | `1.1.2` | `[WBS 1.1.2] Khảo sát nhu cầu sinh viên & Literature Review` | `M1` | Hòa (BA), Hoan (TL), Nam (PM) | `02/12/2026` | `19/12/2026` | **43h** |
| `#03` | `1.1.3` | `[WBS 1.1.3] Xác định phạm vi, WBS 3 cấp, RACI & Change Control` | `M1` | Nam (PM), Hòa (BA), Hoan (TL), Đường (QA), Hoàng (Dev) | `05/12/2026` | `14/12/2026` | **36h** |
| `#04` | `1.2.1` | `[WBS 1.2.1] Thu thập yêu cầu & Xây dựng đặc tả SRS` | `M2` | Hòa (BA), Nam (PM), Đường (QA) | `15/12/2026` | `03/01/2027` | **39h** |
| `#05` | `1.2.2` | `[WBS 1.2.2] Thiết kế kiến trúc AI Agent/RAG & Tech Stack` | `M2` | Hoan (TL), Hoàng (Dev) | `16/12/2026` | `05/01/2027` | **43h** |
| `#06` | `1.2.3` | `[WBS 1.2.3] Thiết kế CSDL PostgreSQL, pgvector & JSON Schema` | `M2` | Hoan (TL), Hoàng (Dev) | `28/12/2026` | `09/01/2027` | **33h** |
| `#07` | `1.2.4` | `[WBS 1.2.4] Thiết kế giao diện UI/UX Wireframe & Prototype` | `M2` | Hòa (BA), Nam (PM), Đường (QA) | `28/12/2026` | `10/01/2027` | **31h** |
| `#08` | `1.3.1` | `[WBS 1.3.1] Thu thập, làm sạch >= 1.000 JD & Skill Taxonomy` | `M3` | Nam (PM), Đường (QA), Hòa (BA), Hoàng (Dev) | `29/12/2026` | `18/01/2027` | **58h** |
| `#09` | `1.3.2` | `[WBS 1.3.2] Phát triển Pipeline CV Parser & Skill Gap Analyzer` | `M3` | Hoan (TL), Hoàng (Dev), Hòa (BA) | `11/01/2027` | `31/01/2027` | **49h** |
| `#10` | `1.3.3` | `[WBS 1.3.3] Phát triển Engine Semantic Job Matching & Reranking` | `M3` | Hoan (TL), Hoàng (Dev), Đường (QA) | `19/01/2027` | `08/02/2027` | **61h** |
| `#11` | `1.3.4` | `[WBS 1.3.4] Phát triển AI Career Advisor Agent (RAG & Tools)` | `M3` | Hoan (TL), Hoàng (Dev), Hòa (BA) | `25/01/2027` | `20/02/2027` | **70h** |
| `#12` | `1.3.5` | `[WBS 1.3.5] Phát triển FastAPI Backend, JWT Auth & Logging` | `M2–M3` | Hoàng (Dev), Nam (PM), Đường (QA) | `05/01/2027` | `14/02/2027` | **49h** |
| `#13` | `1.4.1` | `[WBS 1.4.1] Xây dựng UI Hồ sơ, Tải lên CV & Báo cáo Skill Gap` | `M2–M3` | Hoàng (Dev), Nam (PM), Hòa (BA) | `06/01/2027` | `14/02/2027` | **43h** |
| `#14` | `1.4.2` | `[WBS 1.4.2] Xây dựng UI Chat AI Agent Streaming (SSE)` | `M3–M4` | Hoàng (Dev), Hòa (BA), Nam (PM) | `01/02/2027` | `25/02/2027` | **46h** |
| `#15` | `1.4.3` | `[WBS 1.4.3] Xây dựng UI Tìm kiếm, Lọc & Giải thích Job` | `M3–M4` | Hoàng (Dev), Hòa (BA), Nam (PM) | `26/01/2027` | `25/02/2027` | **39h** |
| `#16` | `1.4.4` | `[WBS 1.4.4] Tích hợp toàn trình FE-BE-AI, Docker & Deploy Demo` | `M3–M4` | Hoan (TL), Hoàng (Dev), Đường (QA) | `15/02/2027` | `27/02/2027` | **37h** |
| `#17` | `1.5.1` | `[WBS 1.5.1] Lập Test Plan, >= 50 Test Cases & Kiểm thử/Fix bug` | `M3–M4` | Đường (QA), Hoàng (Dev), Nam (PM) | `02/02/2027` | `10/03/2027` | **54h** |
| `#18` | `1.5.2` | `[WBS 1.5.2] Thực nghiệm đánh giá AI (P@5, MRR) & Khảo sát UAT` | `M4` | Đường (QA), Hòa (BA), Hoan (TL), Nam (PM) | `28/02/2027` | `15/03/2027` | **46h** |
| `#19` | `1.5.3` | `[WBS 1.5.3] Biên soạn Báo cáo NCKH, User Guide & Slide bảo vệ` | `M3–M4` | Nam (PM), Hòa (BA), Hoan (TL), Đường (QA), Hoàng (Dev) | `10/02/2027` | `24/03/2027` | **57h** |
| `#20` | `1.5.4` | `[WBS 1.5.4] Nghiệm thu nội bộ, Rà soát GitHub & Bàn giao` | `M4` | Nam (PM), Đường (QA), Hòa (BA), Hoan (TL), Hoàng (Dev) | `22/03/2027` | `28/03/2027` | **24h** |

---

*Toàn bộ kế hoạch đánh giá và cân bằng tải trên được kiểm định đối chiếu theo 15 tiêu chí tại tệp [`04_checklist_kiem_tra_uoc_luong.md`](./04_checklist_kiem_tra_uoc_luong.md).*
