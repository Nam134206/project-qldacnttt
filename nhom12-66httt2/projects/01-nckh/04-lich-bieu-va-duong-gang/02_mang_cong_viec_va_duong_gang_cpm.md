# 02. SƠ ĐỒ MẠNG CÔNG VIỆC PDM VÀ TÍNH TOÁN ĐƯỜNG GĂNG (CPM)

> **Thông tin tài liệu & Phân công thực hiện**
> - **Dự án / Đề tài NCKH:** SmartCareer AI Agent (*Nhóm 12 — `nhom12-66httt2`*)
> - **Mã nhiệm vụ:** Task 04 — Lập lịch biểu dự án, mạng công việc và đường găng (CPM)
> - **Thành viên phụ trách chính:** **Trần Công Hoan** — MSV: `2451160779` — Vai trò: **Tech Lead** (`CongHoan2608`)

---

## 1. Bảng Tính Toán CPM Đầy Đủ (Duyệt Xuôi `ES/EF`, Duyệt Ngược `LS/LF`, `TF`, `FF`)

- **Quy ước:** Thời điểm bắt đầu dự án `t = 0` (`01/12/2026`); đơn vị **ngày lịch**.
- **Công thức:** `EF = ES + D` | `LS = LF - D` | `TF = LS - ES = LF - EF` | `FF = min(ES_succ - Lag) - EF` (với `FS`; kiểm tra `0 <= FF <= TF` cho 20/20 gói).

| Mã WBS | `D` (ngày) | Predecessors | `ES` | `EF` | `LS` | `LF` | `TF` | `FF` | Đường găng (`TF = 0`)? |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.1.1** | 6 | — | 0 | 6 | 0 | 6 | **0** | 0 | **Có (`crit`)** |
| **1.1.2** | 16 | `1.1.1 (FS)` | 6 | 22 | 8 | 24 | 2 | 2 | Không |
| **1.1.3** | 10 | `1.1.1 (FS)` | 6 | 16 | 6 | 16 | **0** | 0 | **Có (`crit`)** |
| **1.2.1** | 19 | `1.1.2 (SS+8d)`, `1.1.3 (FS)` | 16 | 35 | 16 | 35 | **0** | 0 | **Có (`crit`)** |
| **1.2.2** | 15 | `1.2.1 (SS+4d)` | 20 | 35 | 20 | 35 | **0** | 0 | **Có (`crit`)** |
| **1.2.3** | 11 | `1.2.1 (SS+8d)`, `1.2.2 (SS+5d)` | 25 | 36 | 25 | 36 | **0** | 0 | **Có (`crit`)** |
| **1.2.4** | 13 | `1.2.1 (SS+8d)` | 24 | 37 | 47 | 60 | 23 | 0 | Không |
| **1.3.1** | 18 | `1.2.3 (SS+3d)` | 28 | 46 | 28 | 46 | **0** | 0 | **Có (`crit`)** |
| **1.3.2** | 17 | `1.2.2 (FS)`, `1.3.1 (SS+8d)` | 36 | 53 | 36 | 53 | **0** | 0 | **Có (`crit`)** |
| **1.3.3** | 19 | `1.2.2 (FS)`, `1.3.1 (SS+8d)` | 36 | 55 | 44 | 63 | 8 | 0 | Không |
| **1.3.4** | 22 | `1.3.2 (FS)`, `1.3.3 (SS+9d)` | 53 | 75 | 53 | 75 | **0** | 0 | **Có (`crit`)** |
| **1.3.5** | 20 | `1.2.3 (SS+4d)` | 29 | 49 | 57 | 77 | 28 | 4 | Không |
| **1.4.1** | 18 | `1.2.4 (FS)`, `1.3.5 (SS+4d)` | 37 | 55 | 61 | 79 | 24 | 24 | Không |
| **1.4.2** | 19 | `1.2.4 (FS)`, `1.3.4 (SS+7d)` | 60 | 79 | 60 | 79 | **0** | 0 | **Có (`crit`)** |
| **1.4.3** | 17 | `1.2.4 (FS)`, `1.3.3 (SS+7d)` | 43 | 60 | 62 | 79 | 19 | 19 | Không |
| **1.4.4** | 12 | `1.4.1 (FS)`, `1.4.2 (FS)`, `1.4.3 (FS)` | 79 | 91 | 79 | 91 | **0** | 0 | **Có (`crit`)** |
| **1.5.1** | 21 | `1.2.1 (FS)`, `1.4.4 (FF+4d)` | 74 | 95 | 83 | 104 | 9 | 9 | Không |
| **1.5.2** | 14 | `1.4.4 (FS)`, `1.5.1 (SS+10d)` | 91 | 105 | 91 | 105 | **0** | 0 | **Có (`crit`)** |
| **1.5.3** | 16 | `1.5.2 (SS+4d)` | 95 | 111 | 95 | 111 | **0** | 0 | **Có (`crit`)** |
| **1.5.4** | 7 | `1.5.1 (FS)`, `1.5.2 (FS)`, `1.5.3 (FS)` | 111 | 118 | 111 | 118 | **0** | 0 | **Có (`crit`)** |

- **Tổng thời lượng dự án trước nén lịch (`T_dự án`):** **`118 ngày lịch`** (`01/12/2026` → `28/03/2027`).
- **Chuỗi Đường găng (`TF = 0`, 13 gói):** `1.1.1 → 1.1.3 → 1.2.1 → 1.2.2 → 1.2.3 → 1.3.1 → 1.3.2 → 1.3.4 → 1.4.2 → 1.4.4 → 1.5.2 → 1.5.3 → 1.5.4`.

---

## 2. Sơ Đồ Mạng Công Việc PDM (Mermaid `flowchart LR`)

```mermaid
flowchart LR
    classDef crit fill:#fee2e2,stroke:#b91c1c,stroke-width:2.5px,color:#7f1d1d
    classDef norm fill:#f1f5f9,stroke:#475569,stroke-width:1px,color:#1e293b

    W111["1.1.1 (6d)<br/>ES:0 EF:6"]:::crit
    W112["1.1.2 (16d)<br/>TF:2"]:::norm
    W113["1.1.3 (10d)<br/>ES:6 EF:16"]:::crit
    W121["1.2.1 (19d)<br/>ES:16 EF:35"]:::crit
    W122["1.2.2 (15d)<br/>ES:20 EF:35"]:::crit
    W123["1.2.3 (11d)<br/>ES:25 EF:36"]:::crit
    W124["1.2.4 (13d)<br/>TF:23"]:::norm
    W131["1.3.1 (18d)<br/>ES:28 EF:46"]:::crit
    W132["1.3.2 (17d)<br/>ES:36 EF:53"]:::crit
    W133["1.3.3 (19d)<br/>TF:8"]:::norm
    W134["1.3.4 (22d)<br/>ES:53 EF:75"]:::crit
    W135["1.3.5 (20d)<br/>TF:28"]:::norm
    W141["1.4.1 (18d)<br/>TF:24"]:::norm
    W142["1.4.2 (19d)<br/>ES:60 EF:79"]:::crit
    W143["1.4.3 (17d)<br/>TF:19"]:::norm
    W144["1.4.4 (12d)<br/>ES:79 EF:91"]:::crit
    W151["1.5.1 (21d)<br/>TF:9"]:::norm
    W152["1.5.2 (14d)<br/>ES:91 EF:105"]:::crit
    W153["1.5.3 (16d)<br/>ES:95 EF:111"]:::crit
    W154["1.5.4 (7d)<br/>ES:111 EF:118"]:::crit

    W111 ==>|FS| W113
    W111 -->|FS| W112
    W113 ==>|FS| W121
    W112 -->|SS+8d| W121
    W121 ==>|SS+4d| W122
    W121 ==>|SS+8d| W123
    W122 ==>|SS+5d| W123
    W121 -->|SS+8d| W124
    W123 ==>|SS+3d| W131
    W123 -->|SS+4d| W135
    W122 ==>|FS| W132
    W131 ==>|SS+8d| W132
    W122 -->|FS| W133
    W131 -->|SS+8d| W133
    W132 ==>|FS| W134
    W133 -->|SS+9d| W134
    W124 -->|FS| W141
    W135 -->|SS+4d| W141
    W124 -->|FS| W142
    W134 ==>|SS+7d| W142
    W124 -->|FS| W143
    W133 -->|SS+7d| W143
    W141 -->|FS| W144
    W142 ==>|FS| W144
    W143 -->|FS| W144
    W121 -->|FS| W151
    W144 -->|FF+4d| W151
    W144 ==>|FS| W152
    W151 -->|SS+10d| W152
    W152 ==>|SS+4d| W153
    W151 -->|FS| W154
    W152 -->|FS| W154
    W153 -->|FS| W154
```

---

## 3. Phân Tích Xác Suất Hoàn Thành Đúng Hạn (PERT-CPM `Z-score`)

Quy đổi độ lệch chuẩn từ giờ công (`sigma_h` ở Task 03) sang ngày lịch theo công thức $\sigma_{D,i} = \dfrac{\sigma_{h,i}}{\text{cap\_w}_i} \times 7$ cho **13 gói trên Đường găng**:

- **Tổng thời lượng kỳ vọng đường găng:** **`D_CP = 118 ngày lịch`**
- **Tổng phương sai trên đường găng:** $\sum_{i \in CP} \sigma_{D,i}^2 = \mathbf{33.26}$
- **Độ lệch chuẩn đường găng:** $\sigma_{CP} = \sqrt{33.26} = \mathbf{5.77\text{ ngày lịch}}$
- **Chỉ số $Z$-score ứng với hạn chót học phần (`T_mục tiêu = 118 ngày`):**
  $$Z = \frac{118 - 118}{5.77} = \mathbf{0.00} \Rightarrow P(X \le 118) = \mathbf{50.0\%}$$

> **Nhận xét quản trị:** Vì $P(X \le 118) = 50.0\% < 85\%$, dự án **chưa có đệm tiến độ an toàn** — bất kỳ trễ hạn nhỏ nào ở `1.3.4` (`#35`, $\sigma = 4.0\text{h} \approx 2.43\text{ ngày}$), `1.3.1` (`#32`, $\sigma = 3.33\text{h}$) hoặc `1.5.2` (`#49`) đều đẩy dự án quá hạn `28/03/2027`. Bắt buộc thiết kế phương án **nén lịch biểu (`Fast Tracking` + `Crashing`)** ở tệp `03_bieu_do_gantt_va_toi_uu_tien_do.md` để đưa xác suất hoàn thành lên **`>= 90%–95%`**.
