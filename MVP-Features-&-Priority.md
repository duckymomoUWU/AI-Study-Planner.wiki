# 🚀 MVP Features & Priority — AI Study Planner

## 1. 🎯 Mục tiêu bản phát hành đầu
Sinh viên có thể chuyển nội dung ôn tập thành một kế hoạch theo ngày, chỉnh sửa và thực hiện kế hoạch trong cùng ứng dụng.

**Luồng tối thiểu:** Đăng nhập → Tạo mục tiêu → Lập thủ công hoặc nhận đề xuất AI → Chỉnh sửa/xác nhận → Xem việc theo ngày → Cập nhật hoàn thành.

---
## 2. 🧮 Ma trận Impact – Effort
Ước lượng dưới đây là đánh giá ban đầu của tài liệu, chưa phải kết quả estimation chung của Developers. Effort là tương đối giữa các tính năng, không quy đổi thành số ngày.

| Tính năng | Impact | Effort | Ưu tiên / lý do |
|---|---|---|---|
| Tài khoản và phân quyền | Cao | Trung bình | Nền tảng để dữ liệu thuộc đúng người |
| Quản lý mục tiêu | Cao | Thấp–TB | P1: đầu vào của mọi kế hoạch |
| Công việc thủ công và xem theo ngày | Rất cao | Trung bình | P2: tạo giá trị sử dụng và luồng dự phòng |
| AI chia nhỏ và đề xuất lịch | Rất cao | Cao | P3: giá trị AI chính; phụ thuộc cấu trúc việc |
| Chỉnh sửa/xác nhận bản nháp | Rất cao | Trung bình–Cao | P4: kiểm soát và tính nhất quán khi lưu |
| Hoàn thành và tiến độ | Cao | Thấp–TB | P5: khép kín vòng thực hiện |
| Đọc PDF | Trung bình | Cao | Sau MVP: tăng độ phức tạp đầu vào |
| Đồng bộ lịch/LMS | Trung bình | Cao | Sau MVP: thêm hệ thống và quyền truy cập |
| Tự đánh giá kiến thức | Chưa kiểm chứng | Rất cao | Sau MVP: cần phương pháp và bằng chứng riêng |

Impact cao chưa có nghĩa làm đầu tiên: phải xét cả phụ thuộc. Vì vậy công việc thủ công được làm trước AI.

## 3. ✅ Top 5 tính năng cốt lõi
### 3.1 🎯 Quản lý mục tiêu — P1 · Sprint 1
**User story:** Là sinh viên, tôi muốn khai báo phạm vi và thời gian để có cơ sở lập kế hoạch.

**Chức năng:** tạo, xem, sửa, xóa mục tiêu gồm môn, chủ đề, ngày bắt đầu, ngày thi, số phút/ngày.

**Lý do ưu tiên:** lịch AI hay thủ công đều cần một phạm vi và ngân sách rõ ràng.

**AC tiêu biểu:**
- Môn/chủ đề không rỗng; ngày thi sau ngày bắt đầu, chênh lệch không quá 90 ngày.
- Ngân sách là số nguyên 15–480 phút/ngày; server từ chối dữ liệu sai.
- Tải lại vẫn giữ dữ liệu; chỉ truy cập mục tiêu của mình.
- Sửa mục tiêu làm lịch hiện có không hợp lệ phải được báo và xử lý trước khi lưu.

**Phụ thuộc:** tài khoản/phân quyền. [AC đầy đủ — Issue #2](https://github.com/duckymomoUWU/AI-Study-Planner/issues/2).

### 3.2 📝 Quản lý công việc thủ công — P2 · Sprint 1
**User story:** Tôi muốn tự quản lý việc theo ngày để chủ động lập lịch, kể cả khi AI lỗi.

**Chức năng:** thêm/sửa/xóa công việc, gán ngày/thời lượng, xem theo ngày.

**Lý do ưu tiên:** tạo một sản phẩm dùng được trước khi tích hợp AI và cung cấp luồng dự phòng.

**AC tiêu biểu:**
- Tên không rỗng; thời lượng nguyên 1–480 phút.
- Ngày từ ngày bắt đầu đến trước ngày thi.
- Khi thêm/sửa, tổng phút trong ngày không vượt ngân sách của mục tiêu.
- Dữ liệu tồn tại sau tải lại; ngày trống hiển thị rõ.

**Phụ thuộc:** mục tiêu và ownership. [AC đầy đủ — Issue #3](https://github.com/duckymomoUWU/AI-Study-Planner/issues/3).

### 3.3 ✨ AI đề xuất kế hoạch — P3 · Sprint 2
**User story:** Tôi muốn AI chia chủ đề thành việc nhỏ và gợi ý lịch để giảm công sức ban đầu.

**Đầu vào:** môn, chủ đề, khoảng ôn, quỹ thời gian và các việc hiện có. **Đầu ra:** bản nháp gồm tên việc, ngày và thời lượng.

**Lý do ưu tiên:** biến nội dung chung thành kế hoạch có thể xem xét; đây là phần AI tham gia trực tiếp vào công việc của người học.

**AC tiêu biểu:**
- Backend kiểm tra cấu trúc đầu ra, ngày và tổng phút bao gồm việc đã có.
- Bản nháp chưa trở thành công việc chính thức.
- Nếu ước lượng không đủ quỹ thời gian: báo thiếu bao nhiêu phút, cho thay đổi đầu vào.
- AI lỗi/timeout: báo rõ, cho thử lại và vẫn dùng được thủ công.
- Thời lượng AI có nhãn tham khảo; không tuyên bố đã đo được năng lực cá nhân.

**Phụ thuộc:** P1/P2, chọn model, schema JSON và giới hạn đầu vào. [AC đầy đủ — Issue #4](https://github.com/duckymomoUWU/AI-Study-Planner/issues/4).

### 3.4 ✏️ Chỉnh sửa và xác nhận — P4 · Sprint 2
**User story:** Tôi muốn xem và điều chỉnh đề xuất trước khi chấp nhận kế hoạch.

**Chức năng:** sửa tên/ngày/phút, thêm/bỏ việc trong bản nháp và xác nhận lưu.

**Lý do ưu tiên:** sinh viên hiểu hoàn cảnh học của mình; đề xuất AI cần được kiểm soát trước khi đưa vào lịch.

**AC tiêu biểu:**
- Chưa xác nhận thì lịch chính thức không đổi.
- Kiểm tra lại dữ liệu, ngân sách, quyền sở hữu khi xác nhận.
- Bản nháp hết hạn hoặc mục tiêu thay đổi phiên bản phải tạo lại.
- Lưu toàn bộ trong transaction; gửi lại yêu cầu không tạo trùng.

**Phụ thuộc:** bản nháp AI, công việc. Chính sách bổ sung việc mới và giữ việc cũ cần nhóm chốt. [AC đầy đủ — Issue #5](https://github.com/duckymomoUWU/AI-Study-Planner/issues/5).

### 3.5 ✅ Theo dõi công việc và tiến độ — P5 · Sprint 3
**User story:** Tôi muốn biết hôm nay làm gì, đã làm gì và còn bao nhiêu việc.

**Chức năng:** việc hôm nay, đánh dấu/mở lại và tổng hợp số hoàn thành.

**AC tiêu biểu:**
- Hiển thị đúng ngày theo múi giờ mục tiêu, giữ trạng thái sau tải lại.
- Tiến độ = số việc hoàn thành / tổng việc; 2/4 là 50%.
- Chưa có việc hiển thị 0/0; không chia cho 0.
- Thêm/xóa/đổi trạng thái cập nhật số liệu; không mô tả tỷ lệ này là hiểu kiến thức.

**Phụ thuộc:** P1/P2. [AC đầy đủ — Issue #6](https://github.com/duckymomoUWU/AI-Study-Planner/issues/6).

## 4. 🔐 Công việc nền tảng
[Issue #1](https://github.com/duckymomoUWU/AI-Study-Planner/issues/1): đăng ký, đăng nhập, đăng xuất, băm mật khẩu và kiểm tra dữ liệu thuộc đúng tài khoản. Đây là nền tảng ngoài Top 5 chức năng sản phẩm, cần trong Sprint 1.

## 5. 🗓️ Kế hoạch 3 Sprint
| Sprint | Mục tiêu | Backlog | Minh chứng trong Review |
|---|---|---|---|
| 1 | Lập kế hoạch thủ công dùng được | #1–#3 | Hai tài khoản riêng; tạo mục tiêu/việc; tải lại vẫn đúng; chặn dữ liệu sai |
| 2 | AI hỗ trợ lập lịch có kiểm soát | #4–#5 | Đề xuất → sửa → xác nhận; mô phỏng AI lỗi và thiếu ngân sách |
| 3 | Theo dõi thực hiện, cải thiện xuyên luồng | #6 + lỗi/refinement | Hoàn thành/mở lại; tiến độ đúng; xử lý phản hồi từ người thử |

Chưa chốt ngày hoặc người phụ trách. Story lớn sẽ được tách thành task nhỏ khi Planning. Mỗi Sprint đều bao gồm kiểm thử và xử lý lỗi cho phần được xây.

## 6. 📋 Ready, Done và quản lý backlog
[Project board](https://github.com/users/duckymomoUWU/projects/7): **Backlog → Ready → In Progress → In Review → Done**.

**Checklist Ready đề xuất:** story rõ, AC thống nhất, phụ thuộc đủ để bắt đầu, hợp đồng dữ liệu/màn hình được hiểu, có cách kiểm thử và đủ nhỏ để lập kế hoạch.

**Definition of Done đề xuất:** chạy được UI/API; dữ liệu lưu đúng; server validate/ownership; AC và ngoại lệ quan trọng được kiểm thử; mã được review; demo được; không ghi bí mật/nội dung học vào log. Nhóm thống nhất tiêu chuẩn trước khi áp dụng.

## 7. ⏭️ Chủ động để sau MVP
| Chức năng | Lý do để sau |
|---|---|
| PDF/OCR | Cần trích xuất và kiểm tra nội dung; đầu vào văn bản đủ cho thử nghiệm đầu |
| LMS và đồng bộ lịch | Tăng phụ thuộc dịch vụ ngoài và xử lý quyền |
| Tự tái lập lịch / tối ưu nhiều môn | Cần thêm quy tắc ưu tiên và xung đột thời gian |
| Đánh giá kiến thức | Cần nội dung kiểm tra và phương pháp đánh giá riêng |
| Thanh toán/Premium | Chưa kiểm chứng giá trị và sẵn lòng trả |

MVP hoàn chỉnh khi hành trình cốt lõi dùng được và đáp ứng AC; việc có scaffold frontend chưa tương đương hoàn thành các tính năng trên.

---
[🏠 Home](Home) · [🧩 Project Overview](Project-Overview) · [🔍 Market Research](Market-Research) · [🚀 MVP Features & Priority](MVP-Features-&-Priority) · [🔄 User Flows](User-Flows) · [📈 Business Model Canvas](Business-Model-Canvas)
