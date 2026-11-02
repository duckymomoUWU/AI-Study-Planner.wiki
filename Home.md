# 🎓 AI Study Planner
### Học có kế hoạch, chủ động mỗi ngày.

## 💡 Giới thiệu nhanh
**AI Study Planner** là ứng dụng web giúp sinh viên biến nội dung ôn thi thành kế hoạch học theo từng ngày. Người học nhập môn học, các chủ đề cần ôn, ngày thi và quỹ thời gian; AI đề xuất công việc nhỏ, sinh viên chỉnh sửa, xác nhận rồi theo dõi quá trình thực hiện.

**Luồng giá trị:** Nội dung cần ôn → Công việc cụ thể → Lịch theo ngày → Thực hiện và cập nhật tiến độ.

---
## ❓ Sản phẩm giải quyết vấn đề gì?
Một sinh viên có thể nhớ ngày thi nhưng vẫn chưa biết hôm nay nên học phần nào. Danh sách chủ đề dài chưa chỉ ra thứ tự học, thời lượng và lượng việc mỗi ngày. Tự lập lịch mất công; khi kế hoạch không rõ, sinh viên dễ học dồn hoặc bỏ sót nội dung.

Ứng dụng giúp trả lời ba câu hỏi:
- **Học gì?** Danh sách công việc cụ thể từ các chủ đề.
- **Học khi nào?** Lịch nằm trong thời hạn và quỹ thời gian đã nhập.
- **Còn gì?** Công việc đã hoàn thành và phần còn lại.

## 🚀 Tính năng cốt lõi của MVP
- 🎯 Tạo và quản lý mục tiêu ôn tập.
- 📝 Tự thêm, sửa, xóa công việc theo ngày.
- ✨ AI chia nhỏ chủ đề và đề xuất lịch học.
- ✏️ Xem, chỉnh sửa và xác nhận trước khi lưu đề xuất.
- ✅ Đánh dấu hoàn thành, xem công việc hôm nay và tiến độ.

Đây là **phạm vi đang phát triển**, chưa phải danh sách chức năng đã hoàn thành. Nguyên tắc xuyên suốt: **AI đề xuất — ứng dụng kiểm tra — người dùng quyết định.**

## 👥 Người dùng mục tiêu
Sinh viên đại học chuẩn bị kiểm tra/thi, có nhiều nội dung nhưng chưa quen chia nhỏ và phân bổ thời gian. MVP tập trung ôn tập cá nhân cho từng mục tiêu; chưa tự tối ưu thời gian giữa nhiều môn.

## 🧭 Tầm nhìn sản phẩm
Xây dựng một công cụ lập kế hoạch ôn tập dễ bắt đầu, minh bạch về thời lượng và linh hoạt khi người học cần chỉnh sửa. Mục tiêu đầu tiên là giảm công sức lập kế hoạch và giúp bắt đầu việc học rõ ràng hơn.

## 📌 Trạng thái hiện tại
| Hạng mục | Trạng thái đã xác định |
|---|---|
| Backend / database | Có khung Java Spring Boot, cấu hình PostgreSQL, Flyway và health endpoint |
| Frontend | React + Vite + JavaScript + CSS đã được gộp vào main qua PR #7 |
| Kiểm tra frontend | Lint, test, build và kiểm tra proxy với backend thử nghiệm đã đạt; CI của PR đạt |
| Đăng nhập, mục tiêu, công việc, AI | Chưa triển khai nghiệp vụ |
| Kết nối đầy đủ với DB/backend thật | Cần nhóm chạy xác nhận trên môi trường sử dụng |

## 📚 Điều hướng tài liệu
| Trang | Câu hỏi được trả lời |
|---|---|
| [Project Overview](Project-Overview) | Vì sao xây? Cho ai? Kiến trúc gì? Đang ở đâu? |
| [Market Research](Market-Research) | Đã có giải pháp nào? Nhóm chọn hướng tập trung nào? |
| [MVP Features & Priority](MVP-Features-&-Priority) | Xây gì trước, vì sao, nghiệm thu thế nào? |
| [User Flows](User-Flows) | Người dùng thao tác ra sao? Khi lỗi thì đi đâu? |
| [Business Model Canvas](Business-Model-Canvas) | Giá trị, người dùng, kênh tiếp cận và khả năng vận hành? |

## 🛠️ Không gian làm việc
- [Source code](https://github.com/duckymomoUWU/AI-Study-Planner) · [Setup](https://github.com/duckymomoUWU/AI-Study-Planner/blob/main/setup.md) · [Frontend](https://github.com/duckymomoUWU/AI-Study-Planner/tree/main/frontend)
- [Backlog / AC](https://github.com/duckymomoUWU/AI-Study-Planner/issues) · [Project board](https://github.com/users/duckymomoUWU/projects/7) (cần quyền truy cập)

Nhóm chốt người phụ trách và ngày Sprint tại Sprint Planning. Tài liệu này mô tả định hướng sản phẩm và thiết kế MVP; kết quả nghiên cứu, KPI và tính năng được phân biệt rõ với kế hoạch dự kiến.

---
[🏠 Home](Home) · [🧩 Project Overview](Project-Overview) · [🔍 Market Research](Market-Research) · [🚀 MVP Features & Priority](MVP-Features-&-Priority) · [🔄 User Flows](User-Flows) · [📈 Business Model Canvas](Business-Model-Canvas)
