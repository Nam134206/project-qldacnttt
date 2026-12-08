# 05. QUY TRÌNH KIỂM SOÁT THAY ĐỔI PHẠM VI DỰ ÁN (SCOPE CHANGE CONTROL)

> **Thông tin tài liệu & Phân công thực hiện**
> - **Dự án / Đề tài NCKH:** Xây dựng hệ thống AI Agent tư vấn và tìm JOB thông minh cho sinh viên mới ra trường
> - **Mã nhiệm vụ:** Task 01 — Xác định phạm vi dự án từ đề tài NCKH *(Tệp tách riêng theo quy chuẩn nhóm 05 thành viên)*
> - **Nhóm thực hiện:** `nhom12-66httt2` (Lớp `66HTTT2`)
> - **Thành viên phụ trách chính:** **Phạm Việt Hoàng** — MSV: `2451160782` — Vai trò: **Thành viên (Developer - Dev)**
> - **Email:** `viethoang1062@gmail.com`
> - **Phiên bản:** v1.0 | **Ngày lập:** 08/12/2026 | **Phối hợp rà soát:** Phạm Văn Nam (PM), Trần Công Hoan (TL), Vũ Hải Đường (QA)

---

## 1. Mục Đích Và Nguyên Tắc Kiểm Soát Thay Đổi Phạm Vi

Trong quá trình phát triển hệ thống **SmartCareer AI Agent** (16 tuần), các phát sinh về công nghệ AI (thay đổi LLM API, độ chính xác Parser, nhu cầu bổ sung tính năng từ khảo sát sinh viên hoặc phản hồi của Giảng viên hướng dẫn) có thể làm thay đổi **Đường cơ sở phạm vi (Scope Baseline)** gồm: `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md` và `04_raci_va_kiem_soat_pham_vi.md`.

Quy trình này thiết lập cơ chế kiểm soát chặt chẽ nhằm:
1. **Bảo vệ tiến độ & ngân sách:** Ngăn chặn tình trạng phình to phạm vi (**Scope Creep**) vượt quá quỹ **980 giờ công** và trần ngân sách **<= 1.000.000 VNĐ**.
2. **Định lượng tác động kỹ thuật & chi phí:** Mọi thay đổi đều phải được phân tích chi tiết về ảnh hưởng tới Backend/Frontend, thiết lập CSDL (PostgreSQL + Vector Store), chi phí token LLM/Cloud và số giờ công lập trình trước khi quyết định.
3. **Minh bạch trách nhiệm:** Mọi thay đổi đều được ghi vết bằng mã phiếu **Change Request (`CR-xxx`)** và lưu trong Nhật ký thay đổi.

---

## 2. Hội Đồng Kiểm Soát Thay Đổi (CCB) Và Phân Cấp Phê Duyệt

| Cấp độ thay đổi | Tiêu chí nhận diện | Tác động đến Baseline | Thẩm quyền phê duyệt (CCB) | Thời hạn xử lý (SLA) |
| :---: | :--- | :--- | :--- | :---: |
| **Cấp 1 — Thay đổi nhỏ (Minor)** | Điều chỉnh chi tiết giao diện UI, đổi thư viện phụ trợ tương đương, tinh chỉnh prompt nội bộ không làm đổi đầu ra cam kết | Không đổi In/Out-of-Scope; chênh lệch nỗ lực **<= 8 giờ công**; **0 ngày** trễ mốc; chi phí phát sinh **0 VNĐ** | **Tech Lead (TL)** + **PM** thống nhất phê duyệt | **24 giờ** |
| **Cấp 2 — Thay đổi trung bình (Moderate)** | Thêm/bớt trường dữ liệu nhỏ trong schema CSDL, điều chỉnh một tiêu chí nghiệm thu phụ, hoán đổi thứ tự Sprint hoặc bổ sung gói việc nhỏ | Ảnh hưởng nhẹ tới SRS/WBS; chênh lệch nỗ lực **9–24 giờ công**; không trễ mốc cứng `M1`–`M4`; chi phí **<= 200.000 VNĐ** | **Hội đồng CCB nội bộ đầy đủ** (PM + BA + TL + QA + Dev đánh giá tác động) | **48 giờ** |
| **Cấp 3 — Thay đổi lớn (Major)** | Đưa một hạng mục **Out-of-Scope** vào làm, thay đổi mục tiêu SMART (`OBJ-01`..`05`), đổi kiến trúc lõi hoặc làm trễ mốc nghiệm thu `M1`–`M4` | Thay đổi Scope Baseline/Tiến độ/Chi phí lớn (`> 24 giờ công` hoặc ảnh hưởng đề cương NCKH) | **CCB nội bộ** đề xuất + **Giảng viên hướng dẫn (Đỗ Oanh Cường)** phê duyệt | **3–5 ngày** |

---

## 3. Quy Trình 06 Bước Xử Lý Yêu Cầu Thay Đổi (Change Request Workflow)

### 3.1. Sơ đồ luồng quy trình

```mermaid
flowchart TD
    S1["1. Đề xuất CR (Bất kỳ thành viên / Stakeholder)"] --> S2["2. Tiếp nhận & Ghi nhận mã CR-xxx (PM)"]
    S2 --> S3["3. Phân tích tác động đa chiều<br/>(BA: Nghiệp vụ | TL & Dev: Kỹ thuật, DB, Chi phí | QA: Rủi ro & Test)"]
    S3 --> S4{"4. Phân cấp & Họp CCB<br/>xem xét phê duyệt"}
    S4 -- "Từ chối (Rejected)" --> S5A["Lưu lý do vào Change Log<br/>& Thông báo người đề xuất"]
    S4 -- "Hoãn (Deferred)" --> S5B["Đưa vào Backlog giai đoạn sau<br/>NCKH mở rộng"]
    S4 -- "Phê duyệt (Approved)" --> S5C["5. Cập nhật Scope Baseline<br/>(Tài liệu 02, 03, 04) & Nhánh Git"]
    S5C --> S6["6. Triển khai code/tài liệu &<br/>QA kiểm thử nghiệm thu lại"]
```

### 3.2. Mô tả trách nhiệm từng bước
1. **Bước 1 — Đề xuất thay đổi (Initiate CR):** Người đề xuất điền Biểu mẫu `CR-xxx` (Mục 5), nêu rõ lý do kỹ thuật/nghiệp vụ, lợi ích và các hạng mục dự kiến bị ảnh hưởng.
2. **Bước 2 — Tiếp nhận & Phân loại (Log & Screen):** PM (Phạm Văn Nam) kiểm tra tính hợp lệ của phiếu CR, cấp mã định danh (`CR-001`, `CR-002`...) và phân loại sơ bộ Cấp 1/2/3.
3. **Bước 3 — Đánh giá tác động kỹ thuật, chi phí & chất lượng (Impact Analysis):**
   - **BA (Lê Thu Hòa):** Đánh giá sự phù hợp với mục tiêu bài toán và các Use Case trong SRS.
   - **TL (Trần Công Hoan) & Dev (Phạm Việt Hoàng):** Đánh giá tác động đến kiến trúc AI Agent, Backend/Frontend, cấu trúc bảng PostgreSQL/Vector Store (có phải re-embed toàn bộ `>= 1.000` tin tuyển dụng không?), số giờ công lập trình phát sinh và **ước lượng chi phí API LLM/Cloud tăng thêm**.
   - **QA (Vũ Hải Đường):** Đánh giá tác động đến số lượng Test Case, tập Ground Truth và rủi ro gây hồi quy (Regression).
4. **Bước 4 — Phê duyệt (CCB Decision):** Hội đồng CCB họp (hoặc biểu quyết trực tuyến trên nhóm) để ra một trong ba quyết định: `Approved` (Chấp thuận), `Rejected` (Từ chối), hoặc `Deferred` (Hoãn sang giai đoạn sau của đồ án/nghiên cứu tiếp theo). Với thay đổi Cấp 3, PM gửi báo cáo xin ý kiến GVHD trước khi chốt.
5. **Bước 5 — Cập nhật Đường cơ sở (Update Baseline):** BA/TL/QA cập nhật tương ứng các tệp `02`, `03`, `04` (tăng số phiên bản tài liệu, ví dụ `v1.0` -> `v1.1`), ghi nhận vào Change Log và commit lên nhánh `nhom12-66httt2`.
6. **Bước 6 — Thực thi & Nghiệm thu (Implement & Verify):** Dev triển khai code/CSDL theo WBS đã điều chỉnh; QA kiểm thử xác nhận lại theo tiêu chí nghiệm thu mới.

---

## 4. Ma Trận Định Lượng Đánh Giá Tác Động (Impact Assessment Matrix)

Khi đánh giá một phiếu CR, Dev và TL sử dụng bảng khung định lượng sau để quy đổi rủi ro kỹ thuật và chi phí trước khi trình CCB:

| Trục đánh giá | Mức Thấp (1 điểm) | Mức Trung bình (2 điểm) | Mức Cao (3 điểm) |
| :--- | :--- | :--- | :--- |
| **Kiến trúc & CSDL (Tech)** | Chỉ sửa logic hàm đơn lẻ hoặc UI Component; không đổi DB Schema | Thêm cột/bảng mới, cần viết migration; cần chỉnh sửa API Contract | Thay đổi kiến trúc AI Agent/RAG, phải **re-index toàn bộ Vector Store** |
| **Nỗ lực lập trình (Effort)** | <= 8 giờ công (~1 ngày công nhóm) | 9 – 24 giờ công | > 24 giờ công (đe dọa trễ Sprint) |
| **Chi phí API / Hạ tầng (Cost)** | 0 VNĐ | <= 200.000 VNĐ (vẫn nằm trong trần 1.000.000 VNĐ) | > 200.000 VNĐ hoặc vượt trần ngân sách dự án |
| **Tiến độ (Schedule)** | Không ảnh hưởng đường găng (Critical Path) | Dịch chuyển nội bộ trong Sprint, không trễ mốc `M1`–`M4` | Trễ mốc cứng `M1`–`M4` của học phần/NCKH |
| **Kiểm thử & Khoa học (QA)** | Thêm/sửa <= 5 Test Cases; không ảnh hưởng Ground Truth | Thêm 6–15 Test Cases; cần kiểm thử hồi quy phân hệ liên quan | Phải gán nhãn lại tập Ground Truth hoặc chạy lại toàn bộ thực nghiệm AI |

**Quy tắc quyết định nhanh:** Nếu tổng điểm tác động `>= 11/15` hoặc có bất kỳ trục nào ở mức Cao mà không có hạng mục tương đương được cắt giảm để bù trừ (Trade-off), CCB ưu tiên **Từ chối** hoặc **Hoãn** để bảo vệ thành công của phiên bản MVP.

---

## 5. Biểu Mẫu Yêu Cầu Thay Đổi Phạm Vi Chuẩn (Change Request Template)

```markdown
### PHIẾU YÊU CẦU THAY ĐỔI PHẠM VI (CHANGE REQUEST)
- **Mã CR:** CR-00X
- **Ngày đề xuất:** DD/MM/YYYY
- **Người đề xuất:** [Họ tên - Vai trò]
- **Phân loại dự kiến:** [Cấp 1 / Cấp 2 / Cấp 3]
- **Tài liệu / Gói WBS liên quan:** [VD: DEL-04.1, WBS 1.3.2]

#### 1. Mô tả thay đổi đề xuất
- **Hiện trạng (As-Is):** ...
- **Đề xuất mới (To-Be):** ...
- **Lý do & Giá trị mang lại:** ...

#### 2. Đánh giá tác động (Impact Analysis)
- **Tác động kỹ thuật & CSDL (TL/Dev):** ...
- **Ước lượng giờ công & Chi phí phát sinh (Dev):** + [X] giờ công | + [Y] VNĐ
- **Tác động tiến độ & Mốc bàn giao (PM):** ...
- **Tác động kiểm thử & Chất lượng (QA):** ...
- **Phương án đánh đổi (Trade-off - nếu có):** [Cắt giảm/giản lược phần nào để giữ nguyên mốc thời gian]

#### 3. Quyết định của Hội đồng CCB
- **Trạng thái:** [ ] Approved   [ ] Rejected   [ ] Deferred
- **Ý kiến phê duyệt (PM / BA / TL / QA / GVHD nếu Cấp 3):** ...
- **Ngày chốt quyết định:** DD/MM/YYYY
```

---

## 6. Nhật Ký Theo Dõi Thay Đổi Phạm Vi (Scope Change Log)

| Mã CR | Ngày đề xuất | Người đề xuất | Mô tả ngắn gọn thay đổi | Cấp độ | Tác động ước tính (Effort / Cost / Schedule) | Quyết định CCB | Ngày quyết định | Phiên bản tài liệu sau cập nhật |
| :---: | :---: | :--- | :--- | :---: | :--- | :---: | :---: | :---: |
| **CR-000** | 08/12/2026 | Phạm Văn Nam (PM) | Khởi tạo Đường cơ sở phạm vi (Scope Baseline v1.0) cho đề tài NCKH SmartCareer AI Agent | — | Đường cơ sở chuẩn: 980h / <= 1.000.000đ / 16 tuần | **Baseline Approved** | 08/12/2026 | `v1.0` (Tệp `01`–`05`) |
| *CR-001 (Mẫu tham chiếu)* | *Dự kiến* | *Đề xuất từ khảo sát* | *Ví dụ: Hỗ trợ đọc CV ảnh scan bằng mô hình OCR nặng ngoài phạm vi `.pdf`/`.docx` text* | *Cấp 3* | *+45 giờ công / +300.000đ GPU / Trễ M3 +1 tuần* | *Deferred (Giữ Out-of-Scope cho MVP)* | *—* | *Giữ nguyên `v1.0`* |

---

*Tài liệu này phối hợp trực tiếp với Ma trận RACI & Kiểm soát chất lượng phạm vi tại tệp [`04_raci_va_kiem_soat_pham_vi.md`](./04_raci_va_kiem_soat_pham_vi.md) để giữ vững tính khả thi của sản phẩm MVP trong suốt 16 tuần thực hiện đề tài NCKH.*
