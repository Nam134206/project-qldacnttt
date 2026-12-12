# 03. PHÂN CÔNG, CÂN BẰNG TẢI VÀ BÁO CÁO MÔ PHỎNG VÒNG ĐỜI

## (a) Thống kê tải công việc theo từng thành viên

| Thành viên (Vai trò) | GitHub Username | Số Issue phụ trách chính (`R`) | Tổng Estimate (`E`) theo WBS chính | Đánh giá mức độ cân bằng tải |
| :--- | :--- | :---: | :---: | :--- |
| **Phạm Văn Nam** (PM) | `Nam134206` | 4 (`1.1.1, 1.1.3, 1.5.3, 1.5.4`) | 139h *(chia sẻ 1.1.3, 1.5.3, 1.5.4)* | Hợp lý ở giai đoạn đầu (`M1`) và cuối (`M4`) |
| **Lê Thu Hòa** (BA) | `hafthle` | 3 (`1.1.2, 1.2.1, 1.2.4`) + `CR-01` | 113h *(+ hỗ trợ 1.3.1, 1.5.2)* | Cân bằng tốt ở `M1–M2` |
| **Trần Công Hoan** (TL) | `CongHoan2608` | 7 (`1.2.2, 1.2.3, 1.3.1–1.3.4, 1.4.4`) | 351h *(cùng Dev chia tải 1.3)* | Tải cao ở `M3` — cần Dev (`yunbie666`) chia sẻ cặp đôi |
| **Phạm Việt Hoàng** (Dev) | `yunbie666` | 4 (`1.3.5, 1.4.1–1.4.3`) + phụ `1.3` | 177h *(+ phối hợp 1.2.3, 1.3.1–1.3.4, 1.4.4)* | Tải tập trung ở `M3–M4` — cần gối đầu sớm từ Tuần 06 |
| **Vũ Hải Đường** (QA) | `vuhaiduong1411006-crypto` | 2 (`1.5.1, 1.5.2`) | 100h *(+ rà soát M1–M3)* | Tập trung `M4` — tham gia viết Test Case sớm từ Tuần 10 |
| **TỔNG CỘNG** | **5 thành viên** | **20 Issues WBS + 1 CR** | **880h** | **100% thành viên đều có Issue & cân bằng ở Task 03** |


## (b) Báo cáo kết quả mô phỏng vòng đời tối thiểu 02 Issue (`#42`, `#43`)

1. **Issue [#42 — `[WBS-1.1.1] Lập Project Charter, mục tiêu SMART và Stakeholder`](https://github.com/Nam134206/project-qldacnttt/issues/42):**
   - **Bước 1 (Nhận việc):** `Nam134206` chuyển `Todo` → `In Progress` và bình luận xác nhận bắt đầu từ `01/12/2026`.
   - **Bước 2 (Liên kết Commit):** Commit `50724d8` (`01_tong_quan_va_muc_tieu.md`, `danhsachnhom.md`) và commit Task 02 gắn `(Refs #42)`.
   - **Bước 3 (Kiểm duyệt):** Chuyển `In Review`, đính kèm minh chứng; PM tích chọn `[x]` 3/3 tiêu chí Acceptance Criteria và bình luận phê duyệt.
   - **Bước 4 (Đóng hoàn tất):** Chuyển Project Status → `Done` và đóng Issue (`Closed`).

2. **Issue [#43 — `[WBS-1.1.3] Xác định phạm vi, WBS 3 cấp, RACI và quy trình kiểm soát thay đổi`](https://github.com/Nam134206/project-qldacnttt/issues/43):**
   - **Bước 1 (Nhận việc):** `Nam134206` chuyển `Todo` → `In Progress` và bình luận xác nhận bắt đầu từ `05/12/2026`.
   - **Bước 2 (Liên kết Commit):** Bộ 4 commits Task 01 (`60c5475`, `f8f0ea7`, `316033f`, `960de72`) và commit Task 02 gắn `(Refs #43)`.
   - **Bước 3 (Kiểm duyệt):** Chuyển `In Review`; PM tích chọn `[x]` 3/3 tiêu chí Acceptance Criteria và bình luận phê duyệt.
   - **Bước 4 (Đóng hoàn tất):** Chuyển Project Status → `Done` và đóng Issue (`Closed`).

## (c) Báo cáo xử lý tình huống Change Request `[CR-01]`

- **Issue tham chiếu:** [#41 — `[CR-01] Bổ sung tính năng đọc CV dạng ảnh chụp/scan bằng OCR nâng cao`](https://github.com/Nam134206/project-qldacnttt/issues/41)
- **Nguồn phát sinh:** Trong quá trình khảo sát sinh viên (`#37`), một số CV xuất từ Canva/Photoshop ở dạng ảnh JPEG/PNG hoặc PDF scan không có text layer.
- **Đánh giá tác động:** Vi phạm mục #4 **Out-of-Scope** (`02_tuyen_bo_pham_vi.md`); phát sinh ~45 giờ công xử lý ảnh/layout 2 cột, tăng tải RAM vượt mức Free-tier 512MB và có nguy cơ trễ mốc `M3` (`22/02/2027`).
- **Quyết định xử lý:** **Từ chối** đưa vào phạm vi MVP 16 tuần; gắn nhãn `out-of-scope`, giữ nguyên ràng buộc nhận `.pdf` (có text layer) và `.docx`, đồng thời đóng Issue theo trạng thái `Close as not planned`.