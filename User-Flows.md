# User Flows
> Luồng dự kiến cho MVP; chưa phải chức năng đã triển khai.

## 1. Đăng ký / đăng nhập
1. Người dùng đăng ký hoặc đăng nhập.
2. Server kiểm tra dữ liệu và tạo phiên khi hợp lệ.
3. Người dùng vào danh sách mục tiêu của mình.
4. Khi đăng xuất, phiên bị vô hiệu hóa.

Sai thông tin thì báo lỗi; chưa xác thực thì không truy cập API cá nhân. Mọi truy cập kiểm tra ownership ở server.

## 2. Tạo mục tiêu và lập lịch thủ công
1. Nhập môn, chủ đề, ngày bắt đầu, ngày thi và phút/ngày.
2. Kiểm tra ngày thi sau ngày bắt đầu, khoảng tối đa 90 ngày, ngân sách 15–480 phút.
3. Lưu mục tiêu.
4. Thêm công việc với tên, ngày và thời lượng.
5. Server kiểm tra ngày trong khoảng ôn và tổng phút trong ngày.
6. Lưu, hiển thị công việc theo ngày.

Nếu dữ liệu sai: báo lỗi trường tương ứng và giữ thông tin hợp lệ để sửa. Khi sửa làm vượt hạn/ngân sách: từ chối lưu và hướng dẫn điều chỉnh. Xóa cần xác nhận.

## 3. Nhận bản nháp AI
1. Mở mục tiêu, chọn tạo đề xuất AI.
2. Backend lấy nội dung, khoảng ôn, ngân sách và công việc hiện có.
3. Gọi AI để đề xuất tên công việc, ngày và thời lượng.
4. Kiểm tra cấu trúc và các ràng buộc.
5. Nếu hợp lệ, hiển thị bản nháp với thông báo thời lượng chỉ tham khảo.
6. Chưa tạo công việc chính thức ở bước này.

Nếu AI timeout hoặc trả dữ liệu không hợp lệ: báo lỗi, cho thử lại hoặc chuyển sang thủ công. Nếu thiếu ngân sách theo ước lượng: hiển thị số phút thiếu để người dùng thay đổi đầu vào.

## 4. Chỉnh sửa và xác nhận
1. Người dùng sửa tên, ngày, thời lượng; thêm/bỏ việc trong bản nháp.
2. Chọn xác nhận lưu.
3. Server kiểm tra quyền, hạn bản nháp và phiên bản mục tiêu.
4. Kiểm tra lại tổng phút, ngày và cấu trúc sau chỉnh sửa.
5. Lưu nguyên tử, chống tạo trùng khi gửi lại yêu cầu.
6. Chuyển sang danh sách công việc theo ngày.

Bản nháp hết hạn hoặc mục tiêu đã thay đổi: yêu cầu tạo lại. Mọi lỗi lưu đều không để lại một phần kế hoạch.

**Đề xuất cần nhóm chốt:** bản nháp bổ sung việc mới, giữ việc cũ và kiểm tra tổng ngân sách. Không ngầm thay thế/xóa việc đã xác nhận.

## 5. Thực hiện và theo dõi
1. Mở việc hôm nay theo múi giờ mục tiêu.
2. Thực hiện, đánh dấu hoàn thành hoặc mở lại.
3. Server lưu trạng thái và cập nhật tiến độ.
4. Hiển thị số hoàn thành / tổng việc; ví dụ 2/4 = 50%.
5. Chưa có việc: hiển thị 0/0 và lời hướng dẫn tạo việc.

Bỏ lỡ buổi học: người dùng sửa lịch thủ công; kiểm tra lại ngân sách/hạn khi lưu. MVP chưa tự động tái lập lịch. Với nhiều mục tiêu, chưa bảo đảm tổng lịch giữa các môn không chồng quỹ thời gian.

## 6. Ví dụ xuyên suốt
**Đầu vào:** bắt đầu 03/11/2026; thi 06/11/2026; Agile, Scrum, XP; 60 phút/ngày.

| Ngày | Công việc minh họa | Phút |
|---|---|---|
| 03/11 | Ôn nguyên lý Agile; tự diễn giải và trả lời câu hỏi | 35 + 25 |
| 04/11 | Ôn vai trò/sự kiện/artifact Scrum; làm câu hỏi ôn tập | 40 + 20 |
| 05/11 | Ôn thực hành XP; so sánh và tổng ôn | 35 + 25 |

Đây là dữ liệu minh họa viết cho tài liệu, không phải kết quả gọi AI hoặc bằng chứng đủ thời gian học. Không xếp việc ngày 06/11. Sinh viên có thể chỉnh sửa trước khi xác nhận.

## Liên kết kiểm thử
- Luồng mục tiêu: [Issue #2](https://github.com/duckymomoUWU/AI-Study-Planner/issues/2)
- Thủ công: [Issue #3](https://github.com/duckymomoUWU/AI-Study-Planner/issues/3)
- AI và ngoại lệ: [Issue #4](https://github.com/duckymomoUWU/AI-Study-Planner/issues/4)
- Xác nhận lưu: [Issue #5](https://github.com/duckymomoUWU/AI-Study-Planner/issues/5)
- Tiến độ: [Issue #6](https://github.com/duckymomoUWU/AI-Study-Planner/issues/6)

[Home](https://github.com/duckymomoUWU/AI-Study-Planner/wiki) · [Project Overview](https://github.com/duckymomoUWU/AI-Study-Planner/wiki/Project-Overview) · [MVP Features & Priority](https://github.com/duckymomoUWU/AI-Study-Planner/wiki/MVP-Features-%26-Priority) · [User Flows](https://github.com/duckymomoUWU/AI-Study-Planner/wiki/User-Flows) · [Market Research](https://github.com/duckymomoUWU/AI-Study-Planner/wiki/Market-Research) · [Business Model Canvas](https://github.com/duckymomoUWU/AI-Study-Planner/wiki/Business-Model-Canvas)