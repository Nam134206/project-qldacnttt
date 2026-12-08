# 04. MA TRẬN TRÁCH NHIỆM RACI VÀ KIỂM SOÁT PHẠM VI DỰ ÁN

> **Thông tin tài liệu & Phân công thực hiện**
> - **Dự án / Đề tài NCKH:** Xây dựng hệ thống AI Agent tư vấn và tìm JOB thông minh cho sinh viên mới ra trường
> - **Mã nhiệm vụ:** Task 01 — Xác định phạm vi dự án từ đề tài NCKH
> - **Nhóm thực hiện:** `nhom12-66httt2` (Lớp `66HTTT2`)
> - **Thành viên phụ trách chính:** **Vũ Hải Đường** — MSV: `2451160766` — Vai trò: **Thành viên (Quality Assurance - QA)**
> - **Email:** `vuhaiduong1411006@gmail.com`
> - **Phiên bản:** v1.0 | **Ngày lập:** 08/12/2026 | **Phối hợp rà soát:** Phạm Văn Nam (PM), Phạm Việt Hoàng (Dev)

---

## 1. Quy Ước Ma Trận Trách Nhiệm (RACI)

Ma trận RACI ánh xạ toàn bộ **20 gói công việc WBS Cấp 3** (tại tệp `03_wbs_phan_ra_cong_viec.md`) với **05 thành viên** của nhóm `nhom12-66httt2` nhằm đảm bảo không bỏ sót đầu việc và không chồng chéo quyền phê duyệt.

### Ý nghĩa ký hiệu RACI
- **R (Responsible — Người thực hiện):** Thành viên trực tiếp triển khai công việc để tạo ra đầu ra (có thể có nhiều `R` trong một gói công việc).
- **A (Accountable — Người chịu trách nhiệm cuối cùng / Phê duyệt):** Thành viên duy nhất chịu trách nhiệm giải trình và phê duyệt kết quả của gói công việc trước nhóm và giảng viên. **Nguyên tắc bắt buộc:** Mỗi dòng chỉ có **duy nhất 01 `A`** (hoặc `A/R` nếu kiêm nhiệm thực thi).
- **C (Consulted — Người được tham vấn):** Thành viên đóng góp chuyên môn nghiệp vụ, kỹ thuật hoặc kiểm định trước khi chốt đầu ra (giao tiếp hai chiều).
- **I (Informed — Người được thông báo):** Thành viên được cập nhật tiến độ và kết quả hoàn thành để phối hợp đồng bộ (giao tiếp một chiều).

*(Ghi chú: Giảng viên hướng dẫn **Đỗ Oanh Cường** đóng vai trò **External Sponsor / Approver** ở các mốc nghiệm thu chính thức `M1`–`M4` ngoài bảng vận hành nội bộ nhóm.)*

---

## 2. Ma Trận RACI Ánh Xạ Theo WBS

| Mã WBS | Gói công việc (Work Package) | Phạm Văn Nam<br>(PM) | Lê Thu Hòa<br>(BA) | Trần Công Hoan<br>(TL) | Vũ Hải Đường<br>(QA) | Phạm Việt Hoàng<br>(Dev) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| **1.1.1** | Lập Project Charter, mục tiêu SMART & Stakeholder | **A/R** | C | C | I | I |
| **1.1.2** | Khảo sát nhu cầu sinh viên & Literature Review NCKH | **A** | R | R | C | I |
| **1.1.3** | Xác định phạm vi, WBS, RACI & Kiểm soát thay đổi | **A** | R | R | R | R |
| **1.2.1** | Thu thập yêu cầu & Xây dựng đặc tả (SRS) | C | **A/R** | C | C | I |
| **1.2.2** | Thiết kế kiến trúc AI Agent & lựa chọn Tech Stack | I | C | **A/R** | I | C |
| **1.2.3** | Thiết kế CSDL PostgreSQL, Vector Store & Data Schema | I | I | **A/R** | I | R |
| **1.2.4** | Thiết kế giao diện UI/UX (Wireframe & Prototype) | I | **A/R** | C | C | R |
| **1.3.1** | Thu thập, làm sạch dữ liệu Job & Skill Taxonomy | I | R | **A** | C | R |
| **1.3.2** | Phát triển Pipeline CV Parser & Skill Gap | I | C | **A** | C | R |
| **1.3.3** | Phát triển Semantic Job Matching & Reranking | I | C | **A/R** | C | R |
| **1.3.4** | Phát triển AI Career Advisor Agent (RAG & Tools) | I | C | **A/R** | C | R |
| **1.3.5** | Phát triển RESTful/Streaming API Backend & Auth | I | I | C | C | **A/R** |
| **1.4.1** | Xây dựng UI Hồ sơ, Tải lên CV & Báo cáo Skill Gap | I | C | C | I | **A/R** |
| **1.4.2** | Xây dựng UI Chat AI Agent tư vấn thời gian thực | I | C | C | I | **A/R** |
| **1.4.3** | Xây dựng UI Tìm kiếm, Lọc & Giải thích Job Matching | I | C | C | I | **A/R** |
| **1.4.4** | Tích hợp toàn trình (FE-BE-AI) & Triển khai Demo | I | I | **A** | C | R |
| **1.5.1** | Lập Test Plan, Test Cases & Thực hiện kiểm thử QA | I | C | C | **A/R** | C |
| **1.5.2** | Thực nghiệm đánh giá mô hình AI & Khảo sát UAT | C | R | R | **A/R** | C |
| **1.5.3** | Biên soạn Báo cáo NCKH, Hướng dẫn & Slide bảo vệ | **A** | R | R | R | R |
| **1.5.4** | Nghiệm thu nội bộ, kiểm tra chuẩn GitHub & Bàn giao | **A/R** | R | R | R | R |

### Thống kê cân bằng tải trách nhiệm (RACI Workload Check)

| Thành viên | Vai trò | Số gói giữ quyền `A` / `A/R` | Số gói trực tiếp `R` (gồm `A/R`) | Trọng tâm phụ trách chính |
| :--- | :---: | :---: | :---: | :--- |
| **Phạm Văn Nam** | PM | 5 | 2 | Khởi tạo, điều phối phạm vi, báo cáo & nghiệm thu tổng thể |
| **Lê Thu Hòa** | BA | 2 | 7 | Đặc tả SRS, thiết kế UI flow, chuẩn hóa dữ liệu/Taxonomy, UAT & báo cáo NCKH |
| **Trần Công Hoan** | TL | 7 | 8 | Kiến trúc AI Agent/RAG, CSDL, lõi Matching, tích hợp & thực nghiệm AI |
| **Vũ Hải Đường** | QA | 2 | 5 | RACI, kiểm soát chất lượng tài liệu/phạm vi, Test Plan/QA & thực nghiệm UAT |
| **Phạm Việt Hoàng** | Dev | 4 | 13 | Lập trình Backend/Frontend, thiết lập CSDL, tích hợp E2E & kiểm soát tác động kỹ thuật/chi phí |

---

## 3. Cơ Chế Xác Minh Và Kiểm Soát Phạm Vi (Validate & Control Scope)

### 3.1. Xác minh phạm vi (Validate Scope — Nghiệm thu đầu ra)
Từ góc độ **QA**, mọi sản phẩm bàn giao (`DEL-01`..`DEL-05`) chỉ được xác nhận hoàn thành khi vượt qua **Cổng kiểm định chất lượng (Quality Gate)**:

1. **Đối chiếu Đường cơ sở phạm vi (Scope Baseline):** Kiểm tra đầu ra có nằm đúng trong phần **In-Scope** (`02_tuyen_bo_pham_vi.md`) và đáp ứng đầy đủ **Definition of Done** trong Từ điển WBS (`03_wbs_phan_ra_cong_viec.md`).
2. **Kiểm định bằng chứng (Evidence-based Verification):**
   - **Tài liệu (`DEL-01`, `DEL-02`):** Rà soát tính nhất quán chéo, không còn nội dung giữ chỗ, đúng cấu trúc thư mục và quy tắc commit trên nhánh `nhom12-66httt2`.
   - **Dữ liệu (`DEL-03`):** Chạy script kiểm tra tự động tỷ lệ trùng lặp (`0%`), tỷ lệ thiếu trường (`< 2%`), số lượng bản ghi (`>= 1.000`) và kiểm tra tập Ground Truth 20 CV mẫu.
   - **Phần mềm & AI (`DEL-04`, `DEL-05`):** Thực thi bộ Test Cases (`>= 50` cases, Pass `>= 90%`, `0` lỗi Critical/High), đo chỉ số thực nghiệm (`Precision@5 >= 80%`, `MRR >= 0.75`, `Hallucination <= 3%`) và biên bản UAT (`>= 30` sinh viên, `CSAT >= 4.0/5.0`).

### 3.2. Kiểm soát phạm vi (Control Scope) và Phòng chống Scope Creep
Nhóm áp dụng nguyên tắc **"Không thay đổi âm thầm (No Silent Scope Changes)"**:
- **Ngăn chặn Gold Plating:** Thành viên Dev/TL không tự ý bổ sung tính năng thuộc danh sách **Out-of-Scope** (như Voice Interview, OCR ảnh scan phức tạp, Auto-Apply, B2B HR Portal) khi chưa có Change Request được duyệt.
- **Tóm tắt quy trình xử lý thay đổi phạm vi (Change Request):**
  1. **Đề xuất (Initiate):** Lập phiếu **Yêu cầu thay đổi (`CR-xxx`)** nêu rõ lý do và phạm vi ảnh hưởng.
  2. **Đánh giá tác động (Impact Analysis):** BA đánh giá nghiệp vụ; TL/Dev đánh giá kỹ thuật, CSDL, giờ công & chi phí; QA đánh giá rủi ro kiểm thử; PM đánh giá tiến độ 16 tuần.
  3. **Phê duyệt (CCB Approval):** Hội đồng CCB nội bộ xem xét phê duyệt (các thay đổi Cấp 3 làm đổi mục tiêu hoặc mốc `M1`–`M4` cần **GVHD Đỗ Oanh Cường** phê duyệt).
  4. **Cập nhật & Kiểm định lại (Update & Verify):** Cập nhật phiên bản tài liệu `02`, `03`, `04`, triển khai và nghiệm thu lại.

> *Chi tiết đầy đủ về phân cấp thẩm quyền phê duyệt (CCB), ma trận định lượng tác động kỹ thuật/chi phí, biểu mẫu `CR-xxx` chuẩn và Nhật ký theo dõi thay đổi phạm vi được tách riêng và trình bày chuyên sâu tại tệp [`05_kiem_soat_thay_doi_pham_vi.md`](./05_kiem_soat_thay_doi_pham_vi.md) theo đúng hướng dẫn Task 01 cho nhóm 05 thành viên.*
