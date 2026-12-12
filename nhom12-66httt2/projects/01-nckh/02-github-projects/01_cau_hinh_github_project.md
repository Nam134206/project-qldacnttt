# 01. CẤU HÌNH GITHUB PROJECT, LABELS, MILESTONES VÀ VIEWS

> **Thông tin tài liệu & Phân công thực hiện**
> - **Dự án / Đề tài NCKH:** Xây dựng hệ thống AI Agent tư vấn và tìm JOB thông minh cho sinh viên mới ra trường (**SmartCareer AI Agent**)
> - **Mã nhiệm vụ:** Task 02 — Ánh xạ phạm vi dự án NCKH vào GitHub Projects và quản trị công việc nhóm
> - **Nhóm thực hiện:** `nhom12-66httt2` (Lớp `66HTTT2`)
> - **Thành viên phụ trách chính:** **Phạm Văn Nam** — MSV: `2451160813` — Vai trò: **Nhóm trưởng (PM)**

---

## 1. Liên Kết Hạ Tầng GitHub (Public)

- **Kho lưu trữ Fork của nhóm:** `https://github.com/Nam134206/project-qldacnttt`
- **Tab Issues của kho Fork:** `https://github.com/Nam134206/project-qldacnttt/issues`
- **GitHub Project (Public):** `[QLDACNTT] nhom12-66httt2 - Xây dựng hệ thống AI Agent tư vấn và tìm JOB thông minh cho sinh viên mới ra trường`
- **Quyền truy cập:** Chế độ **Public**; 5/5 thành viên có quyền **Write**.

---

## 2. Danh Sách 05 Milestones (Ánh Xạ WBS Cấp 2)

| STT | Tên Milestone | Phạm vi WBS | Ngày hoàn thành (Due date) |
| :-: | :--- | :---: | :---: |
| 1 | `GĐ1 (WBS 1.1) - Khởi tạo dự án & Nghiên cứu tổng quan NCKH` | `1.1.1` – `1.1.3` | `20/12/2026` |
| 2 | `GĐ2 (WBS 1.2) - Phân tích yêu cầu & Thiết kế kiến trúc hệ thống` | `1.2.1` – `1.2.4` | `10/01/2027` |
| 3 | `GĐ3 (WBS 1.3) - Chuẩn bị dữ liệu & Phát triển lõi AI Agent (Backend)` | `1.3.1` – `1.3.5` | `22/02/2027` |
| 4 | `GĐ4 (WBS 1.4) - Phát triển Frontend & Tích hợp hệ thống` | `1.4.1` – `1.4.4` | `22/02/2027` |
| 5 | `GĐ5 (WBS 1.5) - Kiểm thử, Thực nghiệm khoa học & Nghiệm thu bàn giao` | `1.5.1` – `1.5.4` | `28/03/2027` |

---

## 3. Bộ Nhãn Chuẩn (Labels) Và Custom Fields

### 3.1. Bộ 11 Labels chuẩn
- **Loại công việc:** `type:research`, `type:docs`, `type:design`, `type:dev`, `type:test`, `type:change-request`
- **Độ ưu tiên:** `priority:high`, `priority:medium`, `priority:low`
- **Kiểm soát trạng thái / phạm vi:** `blocked`, `out-of-scope`

### 3.2. Custom Fields trên GitHub Project
- `Status` (Single select): `Todo`, `In Progress`, `In Review`, `Done`
- `Phase` (Single select): `GĐ1 (1.1)` → `GĐ5 (1.5)`
- `Priority` (Single select): `High`, `Medium`, `Low`
- `Start Date` (Date) & `Target Date` (Date)
- `Estimate` (Number — đơn vị: giờ công)

---

## 4. Biểu Mẫu Mô Tả Issue Chuẩn (Issue Template — 5 Mục Bắt Buộc)

```markdown
### (1) Mã WBS
`x.y.z` — Hạng mục: `...`

### (2) Mô tả công việc
...

### (3) Sản phẩm đầu ra (Deliverable)
- ...

### (4) Phụ thuộc công việc
Depends on #<id>

### (5) Tiêu chí nghiệm thu (Acceptance Criteria)
- [ ] Tiêu chí 1...
- [ ] Tiêu chí 2...
```

---

## 5. Minh Chứng 03 Khung Nhìn (Views) Và Kiểm Duyệt Issue

### 5.1. View 1 — Table (Danh mục WBS chi tiết, Group by Milestone/Phase)
![Table View](./images/table_view.png)

### 5.2. View 2 — Board (Bảng Kanban 4 cột Status)
![Board View](./images/board_view.png)

### 5.3. View 3 — Roadmap (Biểu đồ tiến độ Start Date – Target Date)
![Roadmap View](./images/roadmap_view.png)

### 5.4. Minh chứng kiểm duyệt Issue (Vòng đời 4 bước)
![Issue Review Sample](./images/issue_review_sample.png)
