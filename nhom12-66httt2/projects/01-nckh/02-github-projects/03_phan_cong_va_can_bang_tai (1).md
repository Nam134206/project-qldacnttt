# 03. PHÂN CÔNG, CÂN BẰNG TẢI VÀ BÁO CÁO MÔ PHỎNG VÒNG ĐỜI

## (a) Thống kê tải công việc theo từng thành viên

## (b) Báo cáo kết quả mô phỏng vòng đời tối thiểu 02 Issue (`#42`, `#43`)

## (c) Báo cáo xử lý tình huống Change Request `[CR-01]`
- **Issue tham chiếu:** [#41 — `[CR-01] Bổ sung tính năng đọc CV dạng ảnh chụp/scan bằng OCR nâng cao`](https://github.com/Nam134206/project-qldacnttt/issues/41)
- **Nguồn phát sinh:** Trong quá trình khảo sát sinh viên (`#37`), một số CV xuất từ Canva/Photoshop ở dạng ảnh JPEG/PNG hoặc PDF scan không có text layer.
- **Đánh giá tác động:** Vi phạm mục #4 **Out-of-Scope** (`02_tuyen_bo_pham_vi.md`); phát sinh ~45 giờ công xử lý ảnh/layout 2 cột, tăng tải RAM vượt mức Free-tier 512MB và có nguy cơ trễ mốc `M3` (`22/02/2027`).
- **Quyết định xử lý:** **Từ chối** đưa vào phạm vi MVP 16 tuần; gắn nhãn `out-of-scope`, giữ nguyên ràng buộc nhận `.pdf` (có text layer) và `.docx`, đồng thời đóng Issue theo trạng thái `Close as not planned`.