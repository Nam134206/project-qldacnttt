# 02. TUYÊN BỐ PHẠM VI DỰ ÁN (PROJECT SCOPE STATEMENT)

> **Thông tin tài liệu & Phân công thực hiện**
> - **Dự án / Đề tài NCKH:** Xây dựng hệ thống AI Agent tư vấn và tìm JOB thông minh cho sinh viên mới ra trường
> - **Mã nhiệm vụ:** Task 01 — Xác định phạm vi dự án từ đề tài NCKH
> - **Nhóm thực hiện:** `nhom12-66httt2` (Lớp `66HTTT2`)
> - **Thành viên phụ trách chính:** **Lê Thu Hòa** — MSV: `2451160777` — Vai trò: **Thành viên (Business Analyst - BA)**
> - **Email:** `hoathu2309@gmail.com`
> - **Phiên bản:** v1.0 | **Ngày lập:** 08/12/2026 | **Phối hợp rà soát:** Phạm Văn Nam (PM), Vũ Hải Đường (QA)

---

## 1. Mục Đích Và Đường Cơ Sở Phạm Vi (Scope Baseline)

Tuyên bố phạm vi dự án xác lập ranh giới chính xác những gì dự án **SmartCareer AI Agent** sẽ thực hiện và không thực hiện trong khuôn khổ đề tài Nghiên cứu khoa học (NCKH) kéo dài **16 tuần** (`01/12/2026` – `28/03/2027`). Tài liệu này là **đường cơ sở phạm vi (Scope Baseline)** để lập cấu trúc WBS, ước lượng công việc, nghiệm thu bàn giao và kiểm soát mọi yêu cầu thay đổi phát sinh (Change Request).

---

## 2. Danh Mục Sản Phẩm Bàn Giao Và Tiêu Chí Nghiệm Thu

Mỗi sản phẩm bàn giao (`DEL-xx`) chỉ được công nhận hoàn thành khi đáp ứng đầy đủ các tiêu chí nghiệm thu định tính và định lượng dưới đây:

| Mã bàn giao | Tên sản phẩm bàn giao (Deliverable) | Mô tả tóm tắt nội dung | Tiêu chí nghiệm thu (Acceptance Criteria) |
| :---: | :--- | :--- | :--- |
| **DEL-01** | **Bộ hồ sơ Quản lý dự án & Báo cáo tổng kết NCKH** | Gồm các tài liệu khởi tạo, phạm vi, WBS, RACI, kiểm soát thay đổi, sổ rủi ro và báo cáo nghiên cứu khoa học + Slide bảo vệ | - Đầy đủ 05 tệp Task 01 và `danhsachnhom.md` chuẩn định dạng trong `nhom12-66httt2/projects/01-nckh/01-pham-vi-du-an/`.<br>- 100% thành viên (5/5) có commit hợp lệ trên GitHub.<br>- Báo cáo NCKH trình bày rõ: bài toán, kiến trúc AI Agent, phương pháp thực nghiệm, bảng số liệu so sánh Baseline và kết luận khoa học, không sai lỗi chính tả/định dạng. |
| **DEL-02** | **Tài liệu Đặc tả yêu cầu (SRS) & Thiết kế kiến trúc (SAD)** | Đặc tả Use Case, yêu cầu chức năng/phi chức năng, sơ đồ kiến trúc Multi-Agent/RAG, thiết kế ERD + Vector Schema và UI Wireframe | - 100% Use Case cốt lõi (Tải CV, Phân tích Skill Gap, Tìm Job ngữ nghĩa, Chat AI Agent) có luồng chính, luồng ngoại lệ và ràng buộc dữ liệu.<br>- Sơ đồ kiến trúc chỉ rõ các Tool của Agent, luồng dữ liệu Embedding/Rerank và cơ chế chống ảo giác.<br>- Được Tech Lead (TL) và PM ký duyệt nội bộ trước Tuần 06. |
| **DEL-03** | **Kho dữ liệu việc làm Fresher & Bộ phân loại kỹ năng (Skill Taxonomy)** | Tập dữ liệu tin tuyển dụng Intern/Fresher đã làm sạch và chuẩn hóa schema kèm từ điển kỹ năng & bộ dữ liệu kiểm thử (Ground Truth) | - Có tối thiểu **1.000 tin tuyển dụng** hợp lệ cho đối tượng sinh viên mới ra trường/thực tập sinh (thuộc nhóm ngành CNTT/HTTT), tỷ lệ trùng lặp **0%**, thiếu trường bắt buộc (tiêu đề, kỹ năng, mô tả) **< 2%**.<br>- Bộ **Skill Taxonomy >= 150 kỹ năng** chuẩn hóa ánh xạ được đồng nghĩa (VD: `JS` <-> `JavaScript`).<br>- Có tối thiểu **20 hồ sơ CV mẫu ẩn danh** kèm nhãn cặp CV–JD chuẩn do nhóm gán nhãn làm tập đánh giá. |
| **DEL-04.1** | **Module CV Parser & Skill Gap Analyzer** | Phân hệ đọc CV (`.pdf`, `.docx`), trích xuất thông tin có cấu trúc (học vấn, kỹ năng, dự án, kinh nghiệm) và phân tích thiếu hụt kỹ năng | - Đọc thành công **>= 95%** tệp CV `.pdf` (dạng text) và `.docx` có dung lượng <= 5MB trong thời gian **<= 8 giây/CV**.<br>- Độ chính xác trích xuất danh sách kỹ năng & thông tin học vấn đạt **>= 90%** trên bộ 20 CV mẫu.<br>- Xuất ra được danh sách kỹ năng hiện có, kỹ năng còn thiếu và điểm phù hợp tổng quan so với vị trí mục tiêu. |
| **DEL-04.2** | **Module Semantic Job Matching & Explainable Ranking** | Phân hệ tìm kiếm ngữ nghĩa (Hybrid Search + Reranking) xếp hạng Top-K việc làm phù hợp cho sinh viên mới ra trường | - Kết quả đánh giá trên tập Ground Truth đạt **Precision@5 >= 80%** và **MRR >= 0.75**.<br>- Trả về Top-10 việc làm phù hợp trong **<= 3 giây**.<br>- Mỗi job gợi ý hiển thị **>= 02 lý do giải thích cụ thể** (kỹ năng trùng khớp, điểm phù hợp theo % và kỹ năng cần bổ sung). |
| **DEL-04.3** | **Module AI Career Advisor Agent (RAG & Tool-Calling)** | Trợ lý AI Agent hội thoại đa lượt, tự quyết định gọi công cụ (tra cứu JD, phân tích CV, gợi ý lộ trình học, phỏng vấn thử) | - Tỷ lệ gọi đúng công cụ (Tool Selection Accuracy) đạt **>= 90%** trên 30 kịch bản hội thoại mẫu.<br>- Tỷ lệ ảo giác (bịa tên tin tuyển dụng/công ty không tồn tại trong DB) **<= 3%**.<br>- Thời gian bắt đầu trả lời (TTFT với Streaming) **<= 3 giây**; hỗ trợ ghi nhớ ngữ cảnh tối thiểu **10 lượt hội thoại** liên tiếp. |
| **DEL-04.4** | **Web UI Dashboard & Tích hợp hệ thống MVP** | Giao diện web cho sinh viên đăng nhập, quản lý CV, chat trực tiếp với AI Agent và xem danh sách Job gợi ý | - Hoạt động ổn định trên Chrome/Edge mới nhất (Desktop & Mobile responsive cơ bản).<br>- Hỗ trợ đầy đủ luồng end-to-end: Đăng ký/Đăng nhập -> Tải CV -> Xem Job gợi ý -> Chat hỏi đáp với AI Agent -> Xem lộ trình học.<br>- Không còn lỗi nghiêm trọng (Severity Critical/High = 0) tại thời điểm nghiệm thu. |
| **DEL-05** | **Bộ hồ sơ Kiểm thử, Thực nghiệm khoa học & Hướng dẫn** | Test Plan, Test Cases, báo cáo kết quả thực nghiệm AI, biên bản UAT và tài liệu hướng dẫn cài đặt/sử dụng | - Thực thi tối thiểu **50 Test Cases** chức năng/tích hợp với tỷ lệ Pass **>= 90%**.<br>- Báo cáo thực nghiệm so sánh tối thiểu **02 phương pháp** (Keyword Search Baseline vs Hybrid Semantic + AI Agent).<br>- Tối thiểu **30 sinh viên** tham gia khảo sát UAT với điểm hài lòng trung bình **>= 4.0/5.0**.<br>- Hướng dẫn cài đặt cho phép thành viên khác dựng lại môi trường demo thành công trong <= 30 phút. |

---

## 3. Phân Định Phạm Vi: Trong Phạm Vi (In-Scope) Và Ngoài Phạm Vi (Out-of-Scope)

### 3.1. Trong phạm vi dự án (In-Scope)

| Lĩnh vực | Các hạng mục thuộc phạm vi thực hiện |
| :--- | :--- |
| **Đối tượng & Ngữ cảnh** | - Tập trung phục vụ **sinh viên năm cuối và sinh viên mới ra trường** (cấp bậc Intern / Fresher / Junior 0–1 năm kinh nghiệm).<br>- Phạm vi dữ liệu việc làm cốt lõi tập trung vào **khối ngành Công nghệ Thông tin / Hệ thống Thông tin** (Backend, Frontend, Data/AI, BA, QA/Tester) để đảm bảo độ sâu chuyên môn khi đánh giá thực nghiệm NCKH. |
| **Quản lý hồ sơ & CV** | - Cho phép người dùng đăng ký/đăng nhập tài khoản sinh viên.<br>- Tải lên CV định dạng `.pdf` (có lớp văn bản) và `.docx` (tối đa 5MB), hoặc nhập hồ sơ kỹ năng thủ công.<br>- Tự động trích xuất thông tin CV và cho phép người dùng chỉnh sửa/xác nhận lại trước khi tìm việc. |
| **Tìm kiếm & Xếp hạng Job** | - Tìm kiếm việc làm thông minh theo ngữ nghĩa dựa trên nội dung CV và truy vấn ngôn ngữ tự nhiên (tiếng Việt và tiếng Anh chuyên ngành IT).<br>- Bộ lọc kết hợp theo địa điểm, hình thức làm việc (Full-time/Part-time/Intern), cấp bậc và mức độ phù hợp.<br>- Hiển thị phần giải thích khớp kỹ năng (Matched Skills & Missing Skills) cho từng JD. |
| **AI Career Advisor Agent** | - Tư vấn định hướng nghề nghiệp dựa trên hồ sơ thực tế của sinh viên.<br>- Phân tích Skill Gap theo từng JD cụ thể và gợi ý **lộ trình học tập bổ sung** (chủ đề/kỹ năng cần học theo thứ tự ưu tiên).<br>- Chức năng **mô phỏng hỏi đáp phỏng vấn** (Mock Interview dạng text) dựa trên nội dung CV và JD mục tiêu, kèm nhận xét câu trả lời. |
| **Dữ liệu & Nghiên cứu NCKH** | - Thu thập dữ liệu tin tuyển dụng công khai phục vụ nghiên cứu (được làm sạch, chuẩn hóa và loại bỏ dữ liệu nhạy cảm cá nhân).<br>- Thiết kế thực nghiệm so sánh hiệu quả giữa tìm kiếm từ khóa truyền thống (Baseline) và hệ thống AI Agent đề xuất. |

### 3.2. Ngoài phạm vi dự án (Out-of-Scope)

Nhằm tránh phình to phạm vi (**Scope Creep**) vượt quá thời lượng 16 tuần và nguồn lực 05 sinh viên, các hạng mục sau đây được loại trừ tường minh khỏi phạm vi dự án:

| STT | Hạng mục ngoài phạm vi (Out-of-Scope) | Lý do loại trừ |
| :---: | :--- | :--- |
| **1** | **Cổng thông tin dành cho Nhà tuyển dụng (B2B Employer Portal / ATS)** | Dự án tập trung vào phía sinh viên tìm việc (Candidate-centric). Việc xây dựng hệ thống quản lý ứng viên, đăng tin, duyệt hồ sơ cho HR làm tăng gấp đôi khối lượng UI/Backend không phục vụ trực tiếp bài toán NCKH. |
| **2** | **Tự động nộp đơn ứng tuyển hàng loạt (Auto-Apply) lên sàn bên thứ 3** | Tự động điền biểu mẫu và gửi CV trên các trang tuyển dụng khác vi phạm điều khoản sử dụng (ToS), dễ bị chặn anti-bot và gây rủi ro spam cho sinh viên. Hệ thống chỉ điều hướng liên kết gốc hoặc cung cấp thông tin tham khảo. |
| **3** | **Phỏng vấn thử bằng Giọng nói / Video thời gian thực (Voice/Video AI Interview)** | Xử lý Speech-to-Text, Text-to-Speech độ trễ thấp và phân tích biểu cảm video đòi hỏi hạ tầng GPU/băng thông lớn ngoài ngân sách dự án. MVP chỉ thực hiện phỏng vấn mô phỏng qua văn bản (Text-based). |
| **4** | **Xử lý CV dạng ảnh chụp/scan hoàn toàn không có text (OCR phức tạp)** | Các CV thiết kế dạng ảnh JPEG/PNG hoặc PDF scan mờ đòi hỏi mô hình OCR chuyên biệt và hậu xử lý bố cục phức tạp; giai đoạn MVP giới hạn ở PDF có text layer và DOCX. |
| **5** | **Hệ thống thanh toán trực tuyến, gói cước trả phí & Ứng dụng di động Native (iOS/Android)** | Đây là sản phẩm nghiên cứu học thuật (MVP Web App). Không xây dựng luồng thương mại hóa (Payment Gateway) và không phát triển ứng dụng Mobile Native riêng. |
| **6** | **Mở rộng dữ liệu sang toàn bộ các ngành nghề ngoài CNTT (Y tế, Xây dựng, Luật...)** | Mở rộng đa ngành làm loãng bộ Skill Taxonomy và khó chuẩn hóa tập Ground Truth để đánh giá chính xác trong khuôn khổ 16 tuần. |

---

## 4. Các Giả Định Của Dự Án (Project Assumptions)

1. **Giả định về dữ liệu tuyển dụng:** Các nguồn tin tuyển dụng công khai phục vụ nghiên cứu có cấu trúc ổn định trong thời gian thu thập (Tuần 04–07) để xây dựng bộ dữ liệu >= 1.000 tin tuyển dụng sạch cho nhóm ngành CNTT.
2. **Giả định về dịch vụ AI / LLM API:** Nhóm tiếp cận được API của các mô hình ngôn ngữ lớn (như Gemini/OpenAI hoặc mô hình Open-weight qua API miễn phí/chi phí thấp) và mô hình Embedding đa ngôn ngữ với hạn mức đủ cho phát triển và thực nghiệm UAT.
3. **Giả định về dữ liệu kiểm thử & UAT:** Có ít nhất 30 sinh viên năm cuối/mới ra trường tại khoa CNTT (bao gồm sinh viên lớp `66HTTT2` và các lớp lân cận) tự nguyện cung cấp CV ẩn danh hoặc tham gia trải nghiệm đánh giá hệ thống trong Tuần 13–14.
4. **Giả định về hạ tầng phát triển:** Máy tính cá nhân của 05 thành viên đáp ứng đủ cấu hình chạy Docker, Python, Node.js và kết nối internet ổn định; nhóm có quyền sử dụng môi trường triển khai demo miễn phí/học thuật (như Render, Vercel, Railway hoặc máy chủ trường nếu được cấp).
5. **Giả định về tính sẵn sàng của nhóm:** Cả 05 thành viên duy trì cam kết làm việc xuyên suốt 16 tuần và tuân thủ quy trình cộng tác Git/GitHub của học phần.

---

## 5. Các Ràng Buộc Của Dự Án (Project Constraints)

### 5.1. Ràng buộc về Thời gian (Schedule Constraints)
- Toàn bộ chu trình từ khởi tạo, nghiên cứu khoa học, phát triển MVP đến thực nghiệm và bảo vệ phải hoàn tất trong **16 tuần** (`01/12/2026` – `28/03/2027`).
- Các mốc nộp bài trên kho GitHub theo yêu cầu giảng viên (Task 01, Task 02...) là **mốc cứng (Hard Deadlines)** không được phép trễ hạn.

### 5.2. Ràng buộc về Nhân lực & Chi phí (Resource & Cost Constraints)
- **Nhân lực cố định:** Đúng **05 thành viên** sinh viên đại học năm thứ 3/4, làm việc bán thời gian song song với lịch học các môn khác (ước tính quỹ thời gian trung bình **12–15 giờ/thành viên/tuần**, tổng quỹ công toàn dự án khoảng **960–1.050 giờ công**).
- **Ngân sách tài chính:** Dự án tự túc với ngân sách tối thiểu (**<= 1.000.000 VNĐ** cho toàn bộ 16 tuần, ưu tiên dùng công cụ mã nguồn mở, Free-tier Cloud và API credit sinh viên). Không thuê nhân sự ngoài hoặc mua dữ liệu thương mại đắt tiền.

### 5.3. Ràng buộc về Công nghệ & Hiệu năng (Technical Constraints)
- Kiến trúc phần mềm phải đóng gói gọn nhẹ để có thể chạy thử nghiệm độc lập trên môi trường local hoặc free-tier cloud mà không yêu cầu GPU chuyên dụng cục bộ.
- Mã nguồn phải quản lý tập trung trên nhánh `nhom12-66httt2`, không commit khóa bí mật (`.env`, API key), không commit thư mục phụ thuộc (`node_modules/`, `venv/`).

### 5.4. Ràng buộc về Pháp lý, Đạo đức AI & Bảo mật dữ liệu (Compliance & Ethics)
- **Bảo mật thông tin cá nhân (PII):** Dữ liệu CV của sinh viên tham gia thử nghiệm (họ tên thật, số điện thoại, email, địa chỉ nhà) phải được ẩn danh hoặc chỉ lưu phục vụ phiên thử nghiệm có sự đồng thuận; không sử dụng dữ liệu CV thật của sinh viên để huấn luyện công khai ra bên ngoài.
- **Đạo đức thu thập dữ liệu:** Chỉ sử dụng dữ liệu tin tuyển dụng cho mục đích nghiên cứu học thuật phi thương mại, tôn trọng giới hạn truy cập của website nguồn.
- **Minh bạch học thuật:** Mọi mô hình, thư viện mã nguồn mở và bộ dữ liệu tham khảo sử dụng trong đề tài NCKH phải được trích dẫn rõ ràng trong báo cáo.

---

*Mọi thay đổi liên quan đến các hạng mục In-Scope, Out-of-Scope hoặc tiêu chí nghiệm thu ở tài liệu này bắt buộc phải đi qua quy trình đánh giá và phê duyệt tại tệp `05_kiem_soat_thay_doi_pham_vi.md`.*
