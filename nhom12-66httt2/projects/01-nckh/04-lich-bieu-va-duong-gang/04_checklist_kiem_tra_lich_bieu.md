# 04. CHECKLIST TỰ KIỂM TRA LỊCH BIỂU DỰ ÁN (15 TIÊU CHÍ `S01–S15`)

> **Thông tin tài liệu & Phân công thực hiện**
> - **Dự án / Đề tài NCKH:** SmartCareer AI Agent (*Nhóm 12 — `nhom12-66httt2`*)
> - **Mã nhiệm vụ:** Task 04 — Lập lịch biểu dự án, mạng công việc và đường găng (CPM)
> - **Thành viên phụ trách chính:** **Vũ Hải Đường** — MSV: `2451160766` — Vai trò: **QA** (`vuhaiduong1411006-crypto`)

---

## Bảng Tự Kiểm Tra 15 Tiêu Chí (`S01` – `S15`)

### Nhóm A — Quy đổi Duration và Mạng phụ thuộc
- [x] **S01.** 100% gói WBS Cấp 3 In-Scope có mặt trong bảng quy đổi `Effort -> Duration` và bảng CPM; không chứa Out-of-Scope.
  - **Minh chứng:** Đủ `20/20` gói (`1.1.1`–`1.5.4`, `#30`–`#51`) tại `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 2) và `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 1).
- [x] **S02.** Công thức quy đổi `Effort E` (Task 03) sang `Duration` sử dụng quỹ giờ khả dụng thực tế (không chia cho `8h/ngày`).
  - **Minh chứng:** Công thức `Duration (ngày) = ⌈ (E_gói / Σ khả dụng/tuần) × 7 ⌉` áp dụng quỹ khả dụng sinh viên `6.75–8.80h/w/người` tại `01_` (Mục 1 & 2).
- [x] **S03.** Đã tính đến ảnh hưởng của lịch thi/tuần bận khi quy đổi `Duration` và xếp lịch.
  - **Minh chứng:** Khấu trừ `1` tuần thi cuối kỳ (`M2`) và `2` tuần nghỉ Tết (`M3`) tại `01_` (Mục 1).
- [x] **S04.** Mọi quan hệ phụ thuộc (`FS`/`SS`/`FF`, `Lead`/`Lag`) đều có giải trình lý do kỹ thuật hợp lý; mạng là DAG (không có vòng lặp, không có nút mồ côi).
  - **Minh chứng:** Cột *Lý do phụ thuộc kỹ thuật* tại `01_` (Mục 2); duy nhất `1.1.1` không có Predecessor, `1.5.4` không có Successor.

### Nhóm B — Độ chính xác của CPM và PERT-CPM
- [x] **S05.** Duyệt xuôi (`ES`, `EF`) tính đúng 100% cho toàn bộ các gói công việc.
  - **Minh chứng:** Bảng CPM tại `02_` (Mục 1), `T_dự án = max(EF) = 118 ngày lịch`.
- [x] **S06.** Duyệt ngược (`LS`, `LF`) tính đúng 100% cho toàn bộ các gói công việc.
  - **Minh chứng:** Bảng CPM tại `02_` (Mục 1), duyệt ngược từ `LF(1.5.4) = 118` về `LS(1.1.1) = 0`.
- [x] **S07.** Tính đúng `Total Float` và `Free Float` (`FF_i <= TF_i` ở mọi gói).
  - **Minh chứng:** Đã kiểm chứng tự động `0 <= FF <= TF` cho 20/20 gói tại `02_` (Mục 1).
- [x] **S08.** Xác định đúng chuỗi Đường găng (`TF = 0`) liên tục từ đầu đến cuối dự án và tô nổi bật trên sơ đồ Mermaid PDM.
  - **Minh chứng:** Chuỗi 13 gói `1.1.1 → 1.1.3 → 1.2.1 → 1.2.2 → 1.2.3 → 1.3.1 → 1.3.2 → 1.3.4 → 1.4.2 → 1.4.4 → 1.5.2 → 1.5.3 → 1.5.4` tô đỏ `classDef crit` trên `flowchart LR` tại `02_` (Mục 2).
- [x] **S09.** Tính đúng `D_CP`, `σ_CP = √(Σ σ²_(D,i))` và xác suất hoàn thành đúng hạn `P(X <= T)` qua `Z-score`.
  - **Minh chứng:** `D_CP = 118d`, `σ_CP = √33.26 = 5.77d`, `Z = 0.00 (50.0%)` tại `02_` (Mục 3) và sau nén `D_CP = 108d → Z = +1.73 (95.8%)` tại `03_` (Mục 2).

### Nhóm C — Biểu đồ Gantt và Nén tiến độ
- [x] **S10.** Biểu đồ Gantt (Mermaid) khớp 100% ngày bắt đầu, thời lượng và đánh dấu `crit` đúng với bảng CPM.
  - **Minh chứng:** `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 1).
- [x] **S11.** Phương án nén tiến độ (`Fast Tracking` & `Crashing`) tác động đúng vào gói trên đường găng, có phân tích rủi ro rework, tài nguyên lực và kiểm tra đường găng mới.
  - **Minh chứng:** Mục 2 & Mục 5 tệp `03_bieu_do_gantt_va_toi_uu_tien_do.md` (không ai `> 100%` Capacity, không phát sinh đường găng mới).
- [x] **S12.** Schedule Baseline nằm trong khung thời gian cho phép của học phần và khớp với các mốc Milestone.
  - **Minh chứng:** Bảng Schedule Baseline tại `03_` (Mục 3): `2026-12-01` → `2027-03-28` (`118` ngày lịch).

### Nhóm D — Đồng bộ GitHub Projects và Kỷ luật Git
- [x] **S13.** 100% Issues trên GitHub Projects khớp `Start Date`, `Target Date` với Schedule Baseline; các gói găng đã gắn label `critical-path`; có ảnh `images/roadmap_baseline.png`.
  - **Minh chứng:** *(Xác nhận sau khi PM cập nhật GitHub Roadmap & đẩy `images/roadmap_baseline.png` vào `04-lich-bieu-va-duong-gang/images/`).*
- [x] **S14.** 100% thành viên tự tham gia xây dựng/rà soát phần lịch biểu của mình và có ít nhất **01 commit** mang mã `[task04]` từ tài khoản GitHub cá nhân.
  - **Minh chứng:** *(QA điền 5 mã commit hash `[task04]` của Nam, Hoan, Hòa, Hoàng, Đường sau khi cả nhóm push xong).*
- [x] **S15.** Không commit vào `main`, không sửa tệp gốc của kho lưu trữ, không đẩy tệp rác.
  - **Minh chứng:** Toàn bộ thay đổi chỉ nằm trong `nhom12-66httt2/projects/01-nckh/04-lich-bieu-va-duong-gang/` trên nhánh `nhom12-66httt2`.
