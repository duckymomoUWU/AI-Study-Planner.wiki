# MVP Features & Priority
## MVP Goal
Sau 3 Sprint dự kiến, sinh viên tạo mục tiêu, tự quản lý công việc hoặc nhận đề xuất AI, chỉnh sửa và xác nhận lưu, xem việc theo ngày và theo dõi tiến độ.

## Top 5 Product Backlog Items
| Ưu tiên | Chức năng / User Story rút gọn | AC tiêu biểu | Sprint dự kiến |
|---|---|---|---|
| P1 | Quản lý mục tiêu để xác định phạm vi ôn | Đủ môn/chủ đề; ngày thi sau ngày bắt đầu; tối đa 90 ngày; 15–480 phút/ngày | 1 |
| P2 | Quản lý công việc thủ công để chủ động lập lịch | Thêm/sửa/xóa; ngày trước ngày thi; tổng phút trong ngày không vượt ngân sách mục tiêu | 1 |
| P3 | AI đề xuất công việc để giảm công sức lập kế hoạch | Tên/ngày/thời lượng hợp lệ; kiểm tra cả việc hiện có; lỗi AI vẫn lập thủ công | 2 |
| P4 | Sửa và xác nhận đề xuất để giữ quyền quyết định | Chưa xác nhận thì chưa tạo việc chính thức; kiểm tra lại khi lưu; không lưu một phần hay tạo trùng | 2 |
| P5 | Theo dõi tiến độ để biết phần còn lại | Đánh dấu/mở lại; lưu trạng thái; tính đúng tỷ lệ; chưa có việc hiển thị 0/0 | 3 |

## Issues chi tiết và phụ thuộc
| Issue | Nội dung | Phụ thuộc |
|---|---|---|
| [#1](https://github.com/duckymomoUWU/AI-Study-Planner/issues/1) | Nền tảng: đăng ký, đăng nhập, đăng xuất, phân quyền | Chốt cơ chế phiên và quy tắc mật khẩu |
| [#2](https://github.com/duckymomoUWU/AI-Study-Planner/issues/2) | P1: mục tiêu ôn tập | #1 |
| [#3](https://github.com/duckymomoUWU/AI-Study-Planner/issues/3) | P2: công việc thủ công | #1, #2 |
| [#4](https://github.com/duckymomoUWU/AI-Study-Planner/issues/4) | P3: bản nháp AI | #2, #3; chọn API/model và schema |
| [#5](https://github.com/duckymomoUWU/AI-Study-Planner/issues/5) | P4: chỉnh sửa/xác nhận | #3, #4 |
| [#6](https://github.com/duckymomoUWU/AI-Study-Planner/issues/6) | P5: tiến độ | #1, #2, #3 |

Đăng nhập là việc nền tảng ngoài Top 5 chức năng chính. Các story tương đối lớn; nhóm cần tách task frontend/backend/kiểm thử trong Sprint Planning nếu cần.

## Mục tiêu theo Sprint
- **Sprint 1:** người dùng đăng nhập, tạo mục tiêu và quản lý công việc thủ công.
- **Sprint 2:** AI đề xuất bản nháp; người dùng sửa và xác nhận an toàn.
- **Sprint 3:** hoàn thiện tiến độ, kiểm thử luồng toàn hệ thống và cải thiện trải nghiệm.

Xử lý lỗi và kiểm thử phải có trong từng Sprint, không chờ Sprint 3. Ngày Sprint và người phụ trách chưa chốt; đây là kế hoạch dự kiến.

## Quy tắc nghiệp vụ
- Lập lịch từ ngày bắt đầu đến ngày trước ngày thi.
- Ngày thi sau ngày bắt đầu, chênh lệch tối đa 90 ngày.
- Ngân sách 15–480 phút/ngày; thời lượng công việc 1–480 phút.
- MVP tính ngân sách theo từng mục tiêu, chưa tối ưu nhiều môn đồng thời.
- Nếu ước lượng thiếu quỹ thời gian, thông báo số phút thiếu và cho điều chỉnh.
- AI không tự thay đổi kế hoạch đã xác nhận.
- Tiến độ là công việc hoàn thành / tổng việc; không đo mức hiểu bài.

## Trạng thái và độ sẵn sàng
[Project board](https://github.com/users/duckymomoUWU/projects/7) dùng:
**Backlog → Ready → In Progress → In Review → Done**.

Chỉ chuyển Ready khi nhóm đã hiểu story, thống nhất AC, giải quyết phụ thuộc đủ để bắt đầu và xác định cách kiểm thử. Chưa tự coi mọi Issue đã Ready chỉ vì có mô tả.

## Definition of Done dự kiến
- Chạy được qua giao diện/API và lưu dữ liệu đúng.
- Server validate và kiểm tra quyền sở hữu.
- AC cùng tình huống lỗi quan trọng đã được kiểm thử.
- Mã được review và demo được.
- Không lộ mật khẩu/API key/nội dung học trong log.

## Ngoài MVP
Đọc PDF, LMS, đồng bộ lịch, thanh toán, tự động đánh giá kiến thức và tự động tái lập lịch khi bỏ lỡ buổi học.

[Home](https://github.com/duckymomoUWU/AI-Study-Planner/wiki) · [Project Overview](https://github.com/duckymomoUWU/AI-Study-Planner/wiki/Project-Overview) · [MVP Features & Priority](https://github.com/duckymomoUWU/AI-Study-Planner/wiki/MVP-Features-%26-Priority) · [User Flows](https://github.com/duckymomoUWU/AI-Study-Planner/wiki/User-Flows) · [Market Research](https://github.com/duckymomoUWU/AI-Study-Planner/wiki/Market-Research) · [Business Model Canvas](https://github.com/duckymomoUWU/AI-Study-Planner/wiki/Business-Model-Canvas)