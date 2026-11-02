# AI Study Planner
**Biến nội dung cần ôn thành những việc cụ thể mỗi ngày.**

AI Study Planner là dự án ứng dụng giáo dục dành cho sinh viên đại học: nhập môn học, chủ đề, ngày thi và thời gian học; AI đề xuất kế hoạch, sinh viên xem và chỉnh sửa trước khi lưu.

## Các trang tài liệu
| Trang | Nội dung |
|---|---|
| [Project Overview](https://github.com/duckymomoUWU/AI-Study-Planner/wiki/Project-Overview) | Tầm nhìn, vấn đề, phạm vi, kiến trúc và tình trạng |
| [MVP Features & Priority](https://github.com/duckymomoUWU/AI-Study-Planner/wiki/MVP-Features-%26-Priority) | Top 5 backlog, AC, kế hoạch 3 Sprint, điều kiện hoàn thành |
| [User Flows](https://github.com/duckymomoUWU/AI-Study-Planner/wiki/User-Flows) | Luồng thủ công, AI, xác nhận và xử lý ngoại lệ |
| [Market Research](https://github.com/duckymomoUWU/AI-Study-Planner/wiki/Market-Research) | Nghiên cứu thứ cấp, giải pháp thay thế và kế hoạch kiểm chứng |
| [Business Model Canvas](https://github.com/duckymomoUWU/AI-Study-Planner/wiki/Business-Model-Canvas) | 9 khối mô hình kinh doanh ở mức giả thuyết |

## Giá trị cốt lõi
- Giảm công sức chia nội dung và lập kế hoạch ban đầu.
- Biết hôm nay cần học gì và còn việc nào.
- Người dùng kiểm soát kế hoạch; AI không tự lưu hay sửa lịch đã xác nhận.
- Tiến độ là tiến độ công việc, không phản ánh mức độ hiểu bài.

## Tình trạng hiện tại
Repository có bộ khung Java 21 / Spring Boot, PostgreSQL qua Docker Compose, Flyway migration và cấu hình health endpoint. Chưa triển khai đăng nhập, API nghiệp vụ, frontend hoặc tích hợp AI. Việc chạy thành công trên máy nhóm cần có bằng chứng riêng; tài liệu không thay thế kết quả chạy thử.

## Liên kết làm việc
- [Repository](https://github.com/duckymomoUWU/AI-Study-Planner)
- [Yêu cầu sản phẩm](https://github.com/duckymomoUWU/AI-Study-Planner/blob/main/requirements.md)
- [Hướng dẫn setup](https://github.com/duckymomoUWU/AI-Study-Planner/blob/main/setup.md)
- [Backlog / Issues](https://github.com/duckymomoUWU/AI-Study-Planner/issues)
- [GitHub Project](https://github.com/users/duckymomoUWU/projects/7) — riêng tư, cần quyền để truy cập.

## Đọc trước buổi báo cáo
1. Project Overview: ai gặp vấn đề gì và sản phẩm giải quyết ra sao.
2. MVP Features & Priority: sau 3 Sprint có gì dùng được.
3. User Flows: minh họa luồng nhận đề xuất và xác nhận.
4. Mở Issue #4 để xem AC chức năng AI.

## Quy ước tài liệu
- “Hiện tại”: có trong mã nguồn/cấu hình được xem; không ngụ ý đã kiểm chứng chạy.
- “Dự kiến”: kế hoạch cần nhóm thống nhất.
- “Giả thuyết”: chưa có phỏng vấn hoặc thử nghiệm xác nhận.
- AC chi tiết theo dõi trong Issues; thay đổi quy tắc phải cập nhật cả requirements và Issue liên quan.

_Cập nhật tài liệu: 02/11/2026._