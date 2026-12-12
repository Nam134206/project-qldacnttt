# 02. BẢNG MA TRẬN TRUY VẾT WBS CẤP 3 SANG GITHUB ISSUES

> **Kho GitHub:** `https://github.com/Nam134206/project-qldacnttt/issues`

| Mã WBS | Tên gói công việc | Mã & Link Issue | Milestone | Người thực hiện (`R`) | Estimate (h) | Start Date | Target Date | Phụ thuộc (`Depends on`) | Trạng thái |
| :---: | :--- | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| **1.1.1** | Lập Project Charter, mục tiêu SMART & Stakeholder | [#42](https://github.com/Nam134206/project-qldacnttt/issues/42) | `GĐ1` | `Nam134206` | `22` | `2026-12-01` | `2026-12-06` | — | `Done` |
| **1.1.2** | Khảo sát nhu cầu sinh viên & Literature Review | [#37](https://github.com/Nam134206/project-qldacnttt/issues/37) | `GĐ1` | `hafthle`, `CongHoan2608` | `43` | `2026-12-02` | `2026-12-19` | `Depends on #42` | `In Progress` |
| **1.1.3** | Xác định phạm vi, WBS 3 cấp, RACI & Change Control | [#43](https://github.com/Nam134206/project-qldacnttt/issues/43) | `GĐ1` | `Nam134206`, Cả nhóm | `36` | `2026-12-05` | `2026-12-14` | `Depends on #42` | `Done` |
| **1.2.1** | Thu thập yêu cầu & Xây dựng đặc tả SRS | [#38](https://github.com/Nam134206/project-qldacnttt/issues/38) | `GĐ2` | `hafthle` | `39` | `2026-12-15` | `2027-01-03` | `Depends on #37, #43` | `Todo` |
| **1.2.2** | Thiết kế kiến trúc AI Agent & Tech Stack | [#30](https://github.com/Nam134206/project-qldacnttt/issues/30) | `GĐ2` | `CongHoan2608` | `43` | `2026-12-16` | `2027-01-05` | `Depends on #37, #38` | `Todo` |
| **1.2.3** | Thiết kế CSDL PostgreSQL, pgvector & Schema | [#31](https://github.com/Nam134206/project-qldacnttt/issues/31) | `GĐ2` | `CongHoan2608`, `yunbie666` | `33` | `2026-12-28` | `2027-01-09` | `Depends on #38, #30` | `Todo` |
| **1.2.4** | Thiết kế giao diện UI/UX (Wireframe & Prototype) | [#39](https://github.com/Nam134206/project-qldacnttt/issues/39) | `GĐ2` | `hafthle`, `yunbie666` | `31` | `2026-12-28` | `2027-01-10` | `Depends on #38` | `Todo` |
| **1.3.1** | Thu thập, làm sạch `>= 1.000` JD & Skill Taxonomy | [#32](https://github.com/Nam134206/project-qldacnttt/issues/32) | `GĐ3` | `CongHoan2608`, `hafthle`, `yunbie666` | `58` | `2026-12-29` | `2027-01-18` | `Depends on #31` | `Todo` |
| **1.3.2** | Phát triển Pipeline CV Parser & Skill Gap | [#33](https://github.com/Nam134206/project-qldacnttt/issues/33) | `GĐ3` | `CongHoan2608`, `yunbie666` | `49` | `2027-01-11` | `2027-01-31` | `Depends on #30, #32` | `Todo` |
| **1.3.3** | Phát triển Semantic Job Matching & Reranking | [#34](https://github.com/Nam134206/project-qldacnttt/issues/34) | `GĐ3` | `CongHoan2608`, `yunbie666` | `61` | `2027-01-19` | `2027-02-08` | `Depends on #30, #32` | `Todo` |
| **1.3.4** | Phát triển AI Career Advisor Agent (RAG & Tools) | [#35](https://github.com/Nam134206/project-qldacnttt/issues/35) | `GĐ3` | `CongHoan2608`, `yunbie666` | `70` | `2027-01-25` | `2027-02-20` | `Depends on #33, #34` | `Todo` |
| **1.3.5** | Phát triển FastAPI Backend, JWT Auth & Logging | [#46](https://github.com/Nam134206/project-qldacnttt/issues/46) | `GĐ3` | `yunbie666` | `49` | `2027-01-05` | `2027-02-14` | `Depends on #31, #33` | `Todo` |
| **1.4.1** | Xây dựng UI Hồ sơ, Tải lên CV & Skill Gap | [#48](https://github.com/Nam134206/project-qldacnttt/issues/48) | `GĐ4` | `yunbie666` | `43` | `2027-01-06` | `2027-02-14` | `Depends on #39, #46` | `Todo` |
| **1.4.2** | Xây dựng UI Chat AI Agent Streaming (SSE) | [#50](https://github.com/Nam134206/project-qldacnttt/issues/50) | `GĐ4` | `yunbie666` | `46` | `2027-02-01` | `2027-02-25` | `Depends on #39, #35` | `Todo` |
| **1.4.3** | Xây dựng UI Tìm kiếm, Lọc & Giải thích Job | [#51](https://github.com/Nam134206/project-qldacnttt/issues/51) | `GĐ4` | `yunbie666` | `39` | `2027-01-26` | `2027-02-25` | `Depends on #39, #34` | `Todo` |
| **1.4.4** | Tích hợp toàn trình FE–BE–AI, Docker & Deploy Demo | [#36](https://github.com/Nam134206/project-qldacnttt/issues/36) | `GĐ4` | `CongHoan2608`, `yunbie666` | `37` | `2027-02-15` | `2027-02-27` | `Depends on #48, #50, #51` | `Todo` |
| **1.5.1** | Lập Test Plan, `>= 50` Test Cases & Kiểm thử QA | [#47](https://github.com/Nam134206/project-qldacnttt/issues/47) | `GĐ5` | `vuhaiduong1411006-crypto` | `54` | `2027-02-02` | `2027-03-10` | `Depends on #38, #36` | `Todo` |
| **1.5.2** | Thực nghiệm AI (`P@5`, `MRR`) & Khảo sát UAT | [#49](https://github.com/Nam134206/project-qldacnttt/issues/49) | `GĐ5` | `vuhaiduong1411006-crypto`, `hafthle`, `CongHoan2608` | `46` | `2027-02-28` | `2027-03-15` | `Depends on #36, #47` | `Todo` |
| **1.5.3** | Biên soạn Báo cáo NCKH, User Guide & Slide | [#44](https://github.com/Nam134206/project-qldacnttt/issues/44) | `GĐ5` | `Nam134206`, Cả nhóm | `57` | `2027-02-10` | `2027-03-24` | `Depends on #49` | `Todo` |
| **1.5.4** | Nghiệm thu nội bộ, Rà soát GitHub & Bàn giao | [#45](https://github.com/Nam134206/project-qldacnttt/issues/45) | `GĐ5` | `Nam134206`, Cả nhóm | `24` | `2027-03-22` | `2027-03-28` | `Depends on #44` | `Todo` |
