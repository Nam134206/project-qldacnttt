# 04. CHECKLIST KIỂM TRA ƯỚC LƯỢNG NGUỒN LỰC (15 TIÊU CHÍ — SELF-AUDIT)

> **Thông tin tài liệu & Phân công thực hiện**
> - **Dự án / Đề tài NCKH:** Xây dựng hệ thống AI Agent tư vấn và tìm JOB thông minh cho sinh viên mới ra trường (**SmartCareer AI Agent**)
> - **Mã nhiệm vụ:** Task 03 — Ước lượng nguồn lực và Đánh giá nguồn lực dự án NCKH
> - **Nhóm thực hiện:** `nhom12-66httt2` (Lớp `66HTTT2`)
> - **Thành viên phụ trách chính:** **Vũ Hải Đường** — MSV: `2451160766` — Vai trò: **Thành viên (Quality Assurance - QA)**
> - **Email:** `vuhaiduong1411006@gmail.com`
> - **Phiên bản:** v1.0 | **Ngày lập:** 09/12/2026 | **Phối hợp rà soát:** Phạm Văn Nam (PM)

---

## 1. Hướng Dẫn Tự Rà Soát (Self-Audit Protocol)

Bảng dưới đây ghi nhận kết quả kiểm định chéo độc lập của **QA** đối với toàn bộ bộ hồ sơ `03-uoc-luong-nguon-luc/` (`01`, `02`, `03`, `05`) và hiện trạng kho GitHub nhóm `nhom12-66httt2`.
- Các mục đã có đủ bằng chứng trong tài liệu được đánh dấu `[x]`.
- Các mục phụ thuộc thao tác thực thi trực tiếp trên giao diện GitHub / terminal cá nhân của từng thành viên (`C13`, `C14`) được ghi nhận trung thực trạng thái `[ ]` *(Chờ hoàn tất thao tác đồng bộ & push)* kèm điều kiện đóng tiêu chí để PM/QA đánh dấu `[x]` ngay sau khi 5/5 thành viên đẩy commit cuối.

---

## 2. Bảng Checklist Kiểm Tra 15 Tiêu Chí (`C01` – `C15`)

### Nhóm A — Kiểm tra phạm vi và độ bao phủ ước lượng

- [x] **C01.** 100% gói công việc WBS Cấp 3 (In-Scope) và GitHub Issues tương ứng đều có dòng ước lượng nguồn lực (không bỏ sót gói nào).
  - **Minh chứng / Vị trí đối chiếu:** Đủ `20/20` gói WBS (`1.1.1`–`1.5.4`) ánh xạ `#01`–`#20` tại `02_bang_uoc_luong_pert_wbs.md` (Mục 2.1–2.5) và bảng phân bổ giờ sau cân bằng tại `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 4.2).
- [x] **C02.** Đã tính đủ các **công việc ẩn thường bị bỏ quên**: họp nhóm định kỳ, thu thập/làm sạch dữ liệu, tích hợp hệ thống, kiểm thử, sửa lỗi (bug fixing), viết báo cáo NCKH và chuẩn bị slide bảo vệ.
  - **Minh chứng / Vị trí đối chiếu:** Bảng kiểm chứng riêng 07 loại công việc ẩn tại `02_bang_uoc_luong_pert_wbs.md` (Mục 3): họp nhóm (`24.0h` trong `1.1.1`, `1.1.3`, `1.5.4`), thu thập/làm sạch dữ liệu (`58.0h` trong `1.3.1`), tích hợp (`37.0h` trong `1.4.4`), kiểm thử QA/AI (`72.0h` trong `1.5.1`–`1.5.2`), sửa lỗi (`35.0h` trong `1.3.2`, `1.3.5`, `1.4.1`, `1.4.4`, `1.5.1`), báo cáo/hướng dẫn (`43.0h`) và slide/diễn tập (`20.0h`).
- [x] **C03.** Tuyệt đối không đưa hạng mục thuộc danh sách **Out-of-Scope** (Task 01) vào bảng ước lượng.
  - **Minh chứng / Vị trí đối chiếu:** Đối chiếu `02_tuyen_bo_pham_vi.md` (Mục 3.2) với `02_bang_uoc_luong_pert_wbs.md` (Mục 1.3 & Mục 2): không có bất kỳ dòng ước lượng nào cho B2B HR Portal, Auto-Apply, Voice/Video Interview, OCR ảnh scan phức tạp, Payment Gateway hoặc mở rộng ngoài ngành CNTT.
- [x] **C04.** Đã tách bạch và ước lượng đủ cả nguồn lực nhân sự (Human) lẫn phi nhân sự (Hạ tầng/GPU, Phần mềm/API, Dữ liệu, Ngân sách); sử dụng đơn vị đo thống nhất toàn bảng.
  - **Minh chứng / Vị trí đối chiếu:** Cây RBS 4 nhóm tại `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 1); Nhân lực tính bằng `person-hours` tại `02_bang_uoc_luong_pert_wbs.md`; Hạ tầng GPU/RAM (`Giờ GPU`, `GB RAM`, `Tháng`), API/Data (`Token`, `MB`, `Tài khoản`) và Ngân sách (`VNĐ`, tỷ giá `25.400 VNĐ/USD`) tại `05_du_toan_chi_phi_va_ha_tang.md` (Mục 2–4).

### Nhóm B — Kiểm tra phương pháp và độ tin cậy số liệu

- [x] **C05.** Mọi gói công việc WBS Cấp 3 đều áp dụng ước lượng 3 điểm PERT thỏa mãn `O <= M <= P` và tính chính xác `E = (O + 4M + P) / 6`, `sigma = (P - O) / 6`.
  - **Minh chứng / Vị trí đối chiếu:** Đã kiểm toán công thức cho 100% (`20/20`) dòng tại `02_bang_uoc_luong_pert_wbs.md` (Mục 2 & Mục 4): tổng `O = 663h`, `M = 867h`, `P = 1.149h`, tổng `E = 880.0h`, $\sum \sigma^2 = 361 \Rightarrow \sigma_{\text{dự án}} = 19.0\text{h}$.
- [x] **C06.** Các gói công việc có độ bất định cao (`sigma` lớn hoặc chênh lệch `P - O` lớn) đã được đánh dấu cảnh báo rủi ro tiến độ.
  - **Minh chứng / Vị trí đối chiếu:** Cột *Cảnh báo rủi ro* tại `02_bang_uoc_luong_pert_wbs.md` (Mục 2) đánh dấu `🚨 Rủi ro cao` cho `06` gói có $\sigma \ge 5.0\text{h}$ (`1.3.1`, `1.3.2`, `1.3.3`, `1.3.4`, `1.4.2`, `1.5.2`) và `⚠️ Cảnh báo` cho `06` gói có $\sigma = 4.0\text{h}$.
- [x] **C07.** Có cột hoặc mục giải trình **Cơ sở ước lượng (Basis of Estimates)** rõ ràng (không điền số tròn cảm tính thiếu căn cứ).
  - **Minh chứng / Vị trí đối chiếu:** Cột *Cơ sở ước lượng (Basis of Estimates)* cho từng gói WBS (`#01`–`#20`) tại `02_bang_uoc_luong_pert_wbs.md` (Mục 2.1–2.5) gắn định lượng cụ thể theo số Use Cases, số màn hình Figma, số JD/CV, số Test Cases và số chương báo cáo.
- [x] **C08.** Quỹ giờ làm việc áp dụng hệ số hiệu suất thực tế (`Focus Factor` 0.70–0.80), không giả định năng suất 100%; khoản **dự phòng rủi ro (10%–20%)** được tách thành dòng riêng, không giấu đệm tùy tiện.
  - **Minh chứng / Vị trí đối chiếu:** `Focus Factor = 0.75` (PM, BA, QA, Dev) và `0.80` (TL) tại `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 3.2); dòng riêng **Quỹ dự phòng rủi ro 15%** (`132.0h` trên `880.0h`) tại `02_bang_uoc_luong_pert_wbs.md` (Mục 4) và `15%` (`102.000 VNĐ` trực tiếp / `14.861.250 VNĐ` TCO) tại `05_du_toan_chi_phi_va_ha_tang.md` (Mục 4).

### Nhóm C — Kiểm tra đánh giá năng lực thực tế và cân bằng nguồn lực

- [x] **C09.** Quỹ giờ khả dụng (`Available Hours`) của từng thành viên đã trừ lịch học chính khóa, lịch thi giữa kỳ/cuối kỳ và lịch bận cá nhân.
  - **Minh chứng / Vị trí đối chiếu:** Phân tách rõ `13` tuần học bình thường và `3` tuần ôn thi/nghỉ Tết (`Tuần 06` và `Tuần 10–11`) cho từng thành viên tại `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 3.1–3.2), tổng `Available Hours = 1.142,10h`.
- [x] **C10.** Sau khi cân bằng tải, **không có thành viên nào bị quá tải (`Utilization > 100%`)** và chênh lệch `Utilization %` giữa thành viên cao nhất và thấp nhất ở mức hợp lý (khuyến nghị `<= 20%`).
  - **Minh chứng / Vị trí đối chiếu:** Bảng so sánh Trước – Sau tại `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 4.3): `0/5` thành viên và `0/20` ô Milestone `> 100%`; tất cả thành viên đạt ngưỡng tối ưu (`74.6%` – `78.8%`); chênh lệch Max–Min giảm từ `97.7%` xuống **`4.2%`**.
- [x] **C11.** Đã hoàn thành **Skill Matrix**, chỉ rõ các **Skill Gap** và **Single Point of Failure**, kèm phương án đào tạo/dự phòng cụ thể.
  - **Minh chứng / Vị trí đối chiếu:** Bảng `Skill Matrix` 10 kỹ năng (`S01`–`S10`) tại `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 2.2); phân tích `GAP-01..04` và `SPOF-01..03` kèm Pair Work & Backup tại `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 2.1–2.2).
- [x] **C12.** Đã đánh giá tính khả thi của dữ liệu, cấu hình phần cứng/Cloud và chi phí; có phương án dự phòng miễn phí/khả thi nếu vượt hạn mức.
  - **Minh chứng / Vị trí đối chiếu:** Phân tích khả thi dữ liệu/GPU/ngân sách tại `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 3) và **Zero-Cost Tech Fallback Plan** (`200.000 VNĐ` với Gemini/Groq Free + Colab/Cloudflare Tunnel) tại `05_du_toan_chi_phi_va_ha_tang.md` (Mục 4.3).

### Nhóm D — Kiểm tra tính đồng bộ với GitHub Projects và kỷ luật Git

- [ ] **C13.** Trường `Estimate` và `Start Date`/`Target Date` trên **GitHub Projects** (Task 02) đã được cập nhật khớp với kết quả PERT sau cân bằng tải.
  - **Minh chứng / Hành động cần đóng:** Tại thời điểm rà soát (`09/12/2026`), kho Fork `Nam134206/project-qldacnttt` đang tắt `has_issues` (`false`) và thư mục `02-github-projects/` chưa có tệp đồng bộ. Bảng thông số chuẩn 20 Issues (`#01`–`#20`) đã sẵn sàng tại `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 4.4); PM cần bật **Issues**, đồng bộ đủ 20 Issues/Dates/Estimates lên GitHub Projects và lưu minh chứng vào `02-github-projects/` trước khi đánh dấu `[x]`.
- [ ] **C14.** 100% thành viên có tên trong `danhsachnhom.md` tự tham gia ước lượng phần việc của mình và có ít nhất **01 commit** mang mã `[task03]` từ tài khoản GitHub cá nhân.
  - **Minh chứng / Hành động cần đóng:** Đã phân công rõ 05 tệp độc lập cho 05 thành viên (`danhsachnhom.md`). Tiêu chí này sẽ chuyển sang `[x]` ngay sau khi đủ 05 thành viên (`Nam`, `Hòa`, `Hoan`, `Đường`, `Hoàng`) thực hiện `git commit` chứa `[task03]` bằng email cá nhân và `git push origin nhom12-66httt2`.
- [x] **C15.** Không commit vào nhánh `main`, không sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác (`~$*`, `*.zip`, `node_modules/`...).
  - **Minh chứng / Vị trí đối chiếu:** Toàn bộ tệp mới nằm gọn trong `nhom12-66httt2/projects/01-nckh/03-uoc-luong-nguon-luc/` trên nhánh `nhom12-66httt2`; không có thay đổi nào ở tệp gốc kho lưu trữ (`git status` sạch ngoài phạm vi thư mục nhóm). *(Lưu ý cho PM: kiểm tra/xử lý tệp `Bao_Cao_Task01_Pham_Vi_Du_An.pptx` đang untracked ở `01-pham-vi-du-an/` trước khi push tổng.)*

---

## 3. Kết Luận Nghiệm Thu Nội Bộ (QA Sign-Off)

- **Đạt chuẩn nội dung chuyên môn (13/15 tiêu chí hoàn tất ngay trên hồ sơ):** Bộ tài liệu Task 03 đạt mức độ nhất quán toán học 100% ($\sum E = 880.0\text{h}$, Quỹ dự phòng $15\% = 132.0\text{h}$, Capacity $= 1.142,10\text{h}$, Utilization sau cân bằng $74.6\% - 78.8\%$, Spread $4.2\%$, Ngân sách trực tiếp $782.000\text{ VNĐ} \le 1.000.000\text{ VNĐ}$).
- **Điều kiện hoàn tất 15/15 tiêu chí trước khi nộp GVHD:**
  1. Đủ **05/05 thành viên** hoàn tất `commit [task03]` và `push` lên nhánh `nhom12-66httt2` (`C14`).
  2. **PM (Phạm Văn Nam)** bật Issues trên repo Fork và cập nhật đồng bộ 20 Issues lên GitHub Projects theo bảng Mục 4.4 của tệp `03`, sau đó cập nhật trạng thái `C13` và `C14` thành `[x]`.
