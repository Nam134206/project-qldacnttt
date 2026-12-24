# 03. BIỂU ĐỒ GANTT, PHƯƠNG ÁN NÉN TIẾN ĐỘ VÀ SCHEDULE BASELINE

> **Thông tin tài liệu & Phân công thực hiện**
> - **Dự án / Đề tài NCKH:** SmartCareer AI Agent (*Nhóm 12 — `nhom12-66httt2`*)
> - **Mã nhiệm vụ:** Task 04 — Lập lịch biểu dự án, mạng công việc và đường găng (CPM)
> - **Thành viên phụ trách chính:** **Lê Thu Hòa** (`hafthle`) — **Phối hợp kỹ thuật:** Phạm Việt Hoàng (`yunbie666`)

---

## 1. Biểu Đồ Gantt Chuẩn Hóa (Mermaid `gantt` — Khớp Bảng CPM)

```mermaid
gantt
    title Lịch biểu SmartCareer AI Agent (Nhóm 12 - 66HTTT2)
    dateFormat  YYYY-MM-DD
    axisFormat  %d/%m

    section GĐ1 (1.1) Khởi tạo & Nghiên cứu
    1.1.1 Project Charter & SMART          :crit, w111, 2026-12-01, 6d
    1.1.2 Khảo sát SV & Literature Review  :w112, 2026-12-07, 16d
    1.1.3 Phạm vi, WBS, RACI & CR          :crit, w113, 2026-12-07, 10d

    section GĐ2 (1.2) Phân tích & Thiết kế
    1.2.1 Đặc tả yêu cầu SRS               :crit, w121, 2026-12-17, 19d
    1.2.2 Kiến trúc AI Agent & Tech Stack  :crit, w122, 2026-12-21, 15d
    1.2.3 Thiết kế CSDL pgvector           :crit, w123, 2026-12-26, 11d
    1.2.4 Thiết kế UI/UX Wireframe         :w124, 2026-12-25, 13d

    section GĐ3 (1.3) Dữ liệu & Lõi AI (BE)
    1.3.1 Dữ liệu >=1.000 JD & Taxonomy    :crit, w131, 2026-12-29, 18d
    1.3.2 CV Parser & Skill Gap            :crit, w132, 2027-01-06, 17d
    1.3.3 Semantic Matching & Reranking    :w133, 2027-01-06, 19d
    1.3.4 AI Advisor Agent (RAG & Tools)   :crit, w134, 2027-01-23, 22d
    1.3.5 FastAPI Backend & JWT Auth       :w135, 2026-12-30, 20d

    section GĐ4 (1.4) Frontend & Tích hợp
    1.4.1 UI Hồ sơ, Upload CV & Skill Gap  :w141, 2027-01-07, 18d
    1.4.2 UI Chat AI Streaming (SSE)       :crit, w142, 2027-01-30, 19d
    1.4.3 UI Tìm kiếm & Giải thích Job     :w143, 2027-01-13, 17d
    1.4.4 Tích hợp E2E & Docker Demo       :crit, w144, 2027-02-18, 12d

    section GĐ5 (1.5) Kiểm thử, Thực nghiệm & NCKH
    1.5.1 Test Plan & 55 Test Cases        :w151, 2027-02-13, 21d
    1.5.2 Thực nghiệm AI & UAT 30 SV       :crit, w152, 2027-03-02, 14d
    1.5.3 Báo cáo NCKH, Guide & Slide      :crit, w153, 2027-03-06, 16d
    1.5.4 Nghiệm thu & Bàn giao GitHub     :crit, w154, 2027-03-22, 7d
```

### 1.1. Sơ Đồ Tiến Độ Tóm Tắt (`flowchart LR` — Xem Trước Trong IDE)

> *Ghi chú: Khối `gantt` ở trên hiển thị đầy đủ trên **GitHub** và **mermaid.live**. Sơ đồ `flowchart LR` dưới đây mô phỏng lại lịch biểu 5 giai đoạn và đường găng (`viền đỏ`) để bạn xem trước trực tiếp trong IDE.*

```mermaid
flowchart LR
    subgraph GD1["GĐ1: Khởi tạo (01/12 - 22/12)"]
        w111["1.1.1 Charter (6d) *"]
        w112["1.1.2 Khảo sát (16d)"]
        w113["1.1.3 WBS & RACI (10d) *"]
        w111 --> w112
        w111 --> w113
    end

    subgraph GD2["GĐ2: Phân tích & Thiết kế (17/12 - 06/01)"]
        w121["1.2.1 SRS (19d) *"]
        w122["1.2.2 Kiến trúc AI (15d) *"]
        w123["1.2.3 CSDL pgvector (11d) *"]
        w124["1.2.4 UI/UX (13d)"]
        w121 --> w122 --> w123
        w121 --> w124
    end

    subgraph GD3["GĐ3: Dữ liệu & Lõi AI (29/12 - 13/02)"]
        w131["1.3.1 1000 JD (18d) *"]
        w132["1.3.2 CV Parser (17d) *"]
        w133["1.3.3 Matching (19d)"]
        w134["1.3.4 AI Agent RAG (22d) *"]
        w135["1.3.5 FastAPI BE (20d)"]
        w131 --> w132 --> w134
        w131 --> w133
    end

    subgraph GD4["GĐ4: Frontend & Tích hợp (07/01 - 01/03)"]
        w141["1.4.1 UI Profile/CV (18d)"]
        w142["1.4.2 UI Chat SSE (19d) *"]
        w143["1.4.3 UI Search Job (17d)"]
        w144["1.4.4 E2E & Docker (12d) *"]
        w142 --> w144
        w141 --> w144
        w143 --> w144
    end

    subgraph GD5["GĐ5: Kiểm thử & NCKH (13/02 - 28/03)"]
        w151["1.5.1 Test Plan (21d)"]
        w152["1.5.2 UAT & Eval AI (14d) *"]
        w153["1.5.3 Báo cáo NCKH (16d) *"]
        w154["1.5.4 Nghiệm thu (7d) *"]
        w152 --> w153 --> w154
        w151 --> w154
    end

    w113 --> w121
    w122 --> w131
    w123 --> w132
    w123 --> w135
    w124 --> w141
    w134 --> w142
    w135 --> w143
    w144 --> w152
    w144 --> w151

    classDef crit fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#991b1b
    class w111,w113,w121,w122,w123,w131,w132,w134,w142,w144,w152,w153,w154 crit
```

---

## 2. Kịch Bản Giả Lập Nén Tiến Độ (Schedule Compression)

- **Tình huống giả lập:** Gói có `sigma` lớn nhất trên đường găng là **`1.3.4` (`#35`, AI Career Advisor Agent, `sigma = 4.00h`)** bị **trễ 7 ngày** do lỗi gọi Tool LangGraph và rate-limit API → tổng thời lượng dự kiến tăng từ `118` ngày lên **`125` ngày** (trễ hạn chót `28/03/2027` **7 ngày**).
- **Bảng so sánh 02 phương án nén tiến độ:**

| Phương án | Gói găng tác động | Số ngày rút ngắn | Ảnh hưởng Utilization / Chi phí | Rủi ro phát sinh (Rework / Đường găng mới) | Quyết định chọn |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **Fast Tracking** | `1.4.2` (`#50`) chạy gối sớm hơn với `1.3.4` (`SS+4d` thay vì `SS+7d`) & `1.5.3` (`#44`) viết Chương 1–3 sớm song song với `1.5.2` (`SS+1d`) | **-6 ngày** (`-3d` ở `1.4.2`, `-3d` ở `1.5.3`) | **Không tăng giờ công & chi phí (`0 VNĐ`)**. | Có thể phải sửa nhẹ UI Streaming nếu JSON Tool schema đổi lần cuối; nhánh `1.5.1` (`TF = 9d`) giảm còn `TF = 3d` (chưa thành đường găng mới). | **Chọn kết hợp (ưu tiên 1)** |
| **Crashing** | `1.3.4` (`#35`): Bổ sung `PM` + `BA` viết sẵn 30 kịch bản eval/prompt test và `Dev` ghép cặp wrapper tool (`+3.5h/w`) + thêm `1.5.2` huy động thêm `PM` điều phối mời UAT sớm | **-4 ngày** (`-2d` ở `1.3.4`, `-2d` ở `1.5.2`) | Tăng tải hỗ trợ của PM (`77.9% → 81.5%`) & BA (`78.8% → 82.0%`), **0đ chi phí phát sinh**, vẫn **`< 100%` Capacity**. | Cần ~`1h` họp thống nhất format prompt & kịch bản test trước khi tách việc. | **Chọn kết hợp (ưu tiên 2)** |

- **Kết quả sau nén kết hợp:** Tổng thời lượng rút về **`115 ngày` (trong tình huống trễ 7 ngày)** và tạo **đệm an toàn `10 ngày` (`D_CP = 108 ngày`)** ở kế hoạch cơ sở → **$Z = \dfrac{118 - 108}{5.77} = +1.73 \Rightarrow P(X \le 118) = \mathbf{95.8\%}$** (đạt mức tin cậy khuyến nghị `>= 95%`!).

## 3. Bảng Schedule Baseline Chốt Cuối Cùng (Đồng Bộ GitHub Projects Roadmap)

*(Cột `Start Date` và `Target Date` bám sát CPM `118 ngày` và khớp hoàn toàn với 5 Milestones `GĐ1`–`GĐ5` trên `Nam134206/project-qldacnttt`.)*

| Mã WBS | `#Issue` | Start Date | Target Date | Duration (`D`) | Nhãn `critical-path` | Milestone (Due date) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.1.1** | `#42` | `2026-12-01` | `2026-12-06` | `6d` | **`critical-path`** | `GĐ1` (`2026-12-20`) |
| **1.1.2** | `#37` | `2026-12-07` | `2026-12-22` | `16d` | — | `GĐ1` (`2026-12-22`) |
| **1.1.3** | `#43` | `2026-12-07` | `2026-12-16` | `10d` | **`critical-path`** | `GĐ1` (`2026-12-22`) |
| **1.2.1** | `#38` | `2026-12-17` | `2027-01-04` | `19d` | **`critical-path`** | `GĐ2` (`2027-01-06`) |
| **1.2.2** | `#30` | `2026-12-21` | `2027-01-04` | `15d` | **`critical-path`** | `GĐ2` (`2027-01-06`) |
| **1.2.3** | `#31` | `2026-12-26` | `2027-01-05` | `11d` | **`critical-path`** | `GĐ2` (`2027-01-06`) |
| **1.2.4** | `#39` | `2026-12-25` | `2027-01-06` | `13d` | — | `GĐ2` (`2027-01-06`) |
| **1.3.1** | `#32` | `2026-12-29` | `2027-01-15` | `18d` | **`critical-path`** | `GĐ3` (`2027-02-13`) |
| **1.3.2** | `#33` | `2027-01-06` | `2027-01-22` | `17d` | **`critical-path`** | `GĐ3` (`2027-02-13`) |
| **1.3.3** | `#34` | `2027-01-06` | `2027-01-24` | `19d` | — | `GĐ3` (`2027-02-13`) |
| **1.3.4** | `#35` | `2027-01-23` | `2027-02-13` | `22d` | **`critical-path`** | `GĐ3` (`2027-02-13`) |
| **1.3.5** | `#46` | `2026-12-30` | `2027-01-18` | `20d` | — | `GĐ3` (`2027-02-13`) |
| **1.4.1** | `#48` | `2027-01-07` | `2027-01-24` | `18d` | — | `GĐ4` (`2027-03-01`) |
| **1.4.2** | `#50` | `2027-01-30` | `2027-02-17` | `19d` | **`critical-path`** | `GĐ4` (`2027-03-01`) |
| **1.4.3** | `#51` | `2027-01-13` | `2027-01-29` | `17d` | — | `GĐ4` (`2027-03-01`) |
| **1.4.4** | `#36` | `2027-02-18` | `2027-03-01` | `12d` | **`critical-path`** | `GĐ4` (`2027-03-01`) |
| **1.5.1** | `#47` | `2027-02-13` | `2027-03-05` | `21d` | — | `GĐ5` (`2027-03-28`) |
| **1.5.2** | `#49` | `2027-03-02` | `2027-03-15` | `14d` | **`critical-path`** | `GĐ5` (`2027-03-28`) |
| **1.5.3** | `#44` | `2027-03-06` | `2027-03-21` | `16d` | **`critical-path`** | `GĐ5` (`2027-03-28`) |
| **1.5.4** | `#45` | `2027-03-22` | `2027-03-28` | `7d` | **`critical-path`** | `GĐ5` (`2027-03-28`) |

## 4. Minh Chứng Ảnh GitHub Projects Roadmap

![Roadmap Baseline](./images/roadmap_baseline.png)

## 5. Rà Soát Kỹ Thuật & Ràng Buộc Capacity Khi Nén Tiến Độ (Dev Review)

1. **Ràng buộc API Contract cho Fast Tracking (`1.4.2` ↔ `1.3.4`):**
   - Để `1.4.2` (`#50` — UI Chat Streaming SSE) chạy gối đầu sớm hơn (`SS+4d` thay vì `SS+7d`), nhóm chốt cứng định dạng JSON event SSE (`token`, `tool_start`, `tool_end`, `job_card`, `done`) ngay tại gói `1.2.2` (`#30`) và dựng mock server tạm để hạn chế tối đa rework phía Frontend.
2. **Kiểm tra ngược ràng buộc `Utilization %` từ Task 03 sau Crashing:**
   - **Phạm Văn Nam (PM):** `77.9%` → `81.5%` *(vẫn thuộc vùng Tối ưu `60%–85%`, `< 100%`)*
   - **Lê Thu Hòa (BA):** `78.8%` → `82.0%` *(vẫn thuộc vùng Tối ưu `60%–85%`, `< 100%`)*
   - **Trần Công Hoan (TL):** `75.3%` → `75.3%` *(không tăng thêm tải)*
   - **Phạm Việt Hoàng (Dev):** `77.4%` → `79.2%` *(ghép wrapper tool cùng TL, vẫn `< 85%`)*
   - **Chi phí tiền mặt phát sinh:** `0 VNĐ` (giữ nguyên trần `782.000 VNĐ <= 1.000.000 VNĐ`).
3. **Kiểm tra đường găng mới sau nén lịch:**
   - Sau khi rút `1.3.4` + `1.4.2` + `1.5.2` + `1.5.3`, nhánh `1.5.1` (`TF = 9d`) giảm xuống còn `TF = 3d` và nhánh `1.3.3` (`TF = 8d`) giảm xuống `TF = 2d` — **không phát sinh đường găng mới**, vẫn đảm bảo an toàn tiến độ.
