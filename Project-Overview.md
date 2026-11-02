# Project Overview
## Tầm nhìn
Giúp sinh viên chuyển nội dung cần ôn thành kế hoạch theo ngày, phù hợp thời hạn và quỹ thời gian tự khai báo, đồng thời theo dõi việc thực hiện trong cùng ứng dụng.

## Problem Statement
Sinh viên có thể nhớ deadline nhưng chưa biết chia nội dung thành việc nhỏ và phân bổ theo ngày. Tự lập lịch mất công và dễ dẫn đến học dồn. Đây là giả thuyết vấn đề cần kiểm chứng với người dùng thực tế.

## Target Users
Sinh viên đại học chuẩn bị kiểm tra/thi, có nhiều chủ đề và thời gian ôn giới hạn. Phiên bản đầu phục vụ việc ôn cá nhân, không quản lý lớp học.

## Giá trị và nguyên tắc
- Giảm công sức lập kế hoạch, làm rõ việc hôm nay và phần còn lại.
- AI-assisted: AI đề xuất; người dùng chỉnh sửa, xác nhận.
- Ước lượng có sai số; không hứa học kịp hoặc tăng điểm.
- Đánh dấu hoàn thành không chứng minh đã hiểu bài.

## Kiến trúc
| Thành phần | Hiện có / dự kiến | Trách nhiệm |
|---|---|---|
| Frontend | Chưa triển khai, công nghệ chưa chốt | Form mục tiêu, bản nháp, công việc và tiến độ |
| Backend | Khung Java 21, Spring Boot, Maven | Nhận yêu cầu; dự kiến thêm xác thực, nghiệp vụ và gọi AI |
| PostgreSQL 17 | Có cấu hình Docker Compose | Lưu tài khoản, mục tiêu, công việc, bản nháp |
| Flyway | Có migration ban đầu | Quản lý phiên bản cấu trúc database |
| AI API | Chưa tích hợp, nhà cung cấp chưa chốt | Đề xuất công việc có cấu trúc |

Backend dự kiến tổ chức Controller (nhận yêu cầu), Service (nghiệp vụ/kiểm tra/AI), Repository (dữ liệu). Đây là hướng phát triển, chưa phải các lớp đã hoàn thành.

Luồng dự kiến: frontend gửi thông tin → backend kiểm tra/gọi AI → backend kiểm tra kết quả → hiển thị bản nháp → người dùng sửa/xác nhận → backend kiểm tra lại và lưu.

API key ở backend; frontend không gọi database trực tiếp.

## Dữ liệu chính
| Bảng | Ý nghĩa |
|---|---|
| app_users | Tài khoản, email, mật khẩu đã băm |
| study_goals | Môn/chủ đề, khoảng ôn, ngân sách, múi giờ, phiên bản |
| study_tasks | Công việc, ngày, thời lượng, hoàn thành, nguồn manual/ai |
| plan_drafts | Bản nháp AI, phiên bản mục tiêu và hạn dùng |

Schema có ràng buộc cơ bản. Ownership, tổng phút mỗi ngày, ngày task trong phạm vi và cấu trúc bản nháp vẫn cần code ở service.

## Tình trạng setup
Đã có trong repository: cấu hình backend, Compose cho DB, migration và Actuator health. Theo README, chưa có đăng nhập, API nghiệp vụ, frontend hay tích hợp AI. Không khẳng định build/kết nối thành công trên máy nhóm nếu chưa chạy kiểm chứng.

Kiểm chứng theo [setup.md](https://github.com/duckymomoUWU/AI-Study-Planner/blob/main/setup.md):
1. Kiểm tra JDK 21, Maven, Docker Compose.
2. Truyền DB_PASSWORD vào môi trường Docker và Java.
3. Khởi động DB, build, chạy backend.
4. Kiểm tra /actuator/health trả UP và các bảng đã tạo.
5. Ghi lại kết quả chạy; build chưa có test nghiệp vụ không chứng minh tính năng.

## AI Workflow của nhóm
Dự kiến dùng AI gợi ý story/AC, hỗ trợ lập trình và đề xuất test case. Thành viên kiểm tra đầu ra, chạy thử và review trước khi tích hợp. Chỉ báo cáo đã áp dụng khi có hoạt động thực tế.

## Scrum và cải thiện
Nhóm cần xác định Product Owner, Scrum Master và Developers; chưa ghi tên khi chưa phân công. Thực hiện Planning, Daily Scrum, Review và Retrospective. Sau mỗi Sprint chọn một vấn đề và một hành động cải thiện có thể kiểm tra.

## Quyết định còn mở
- Frontend, nhà cung cấp/model AI, cơ chế phiên và chính sách mật khẩu.
- Ngày Sprint, người phụ trách, thời hạn bản nháp và giới hạn gọi AI.
- Xác nhận cách sửa mục tiêu và bổ sung bản nháp vào công việc hiện có.

[Home](https://github.com/duckymomoUWU/AI-Study-Planner/wiki) · [Project Overview](https://github.com/duckymomoUWU/AI-Study-Planner/wiki/Project-Overview) · [MVP Features & Priority](https://github.com/duckymomoUWU/AI-Study-Planner/wiki/MVP-Features-%26-Priority) · [User Flows](https://github.com/duckymomoUWU/AI-Study-Planner/wiki/User-Flows) · [Market Research](https://github.com/duckymomoUWU/AI-Study-Planner/wiki/Market-Research) · [Business Model Canvas](https://github.com/duckymomoUWU/AI-Study-Planner/wiki/Business-Model-Canvas)