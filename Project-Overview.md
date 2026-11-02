# 🧩 Project Overview — Tổng quan dự án

## 1. Danh tính sản phẩm
| Thuộc tính | Nội dung |
|---|---|
| Tên | AI Study Planner |
| Slogan đề xuất | Học có kế hoạch, chủ động mỗi ngày. |
| Lĩnh vực | Education — Giáo dục |
| Loại sản phẩm | Ứng dụng web lập kế hoạch ôn tập cá nhân có AI hỗ trợ |
| Người dùng trọng tâm | Sinh viên đại học chuẩn bị kiểm tra hoặc thi |
| Mô hình tương tác | AI-assisted: AI đề xuất, người học xác nhận |

---
## 2. Bối cảnh và Problem Statement
Sinh viên thường có đề cương, danh sách chương và ngày thi nhưng thiếu một kế hoạch có thể thực hiện ngay. Việc tự chuyển nội dung thành các buổi học đòi hỏi chia nhỏ công việc, ước lượng thời lượng và phân bổ theo ngày.

| Khó khăn cần kiểm chứng | Hệ quả có thể xảy ra | Hướng giải quyết |
|---|---|---|
| Chủ đề quá rộng | Khó bắt đầu và khó biết đã làm đến đâu | Chia thành công việc cụ thể |
| Không rõ lượng việc mỗi ngày | Phân bổ quá nhiều hoặc quá ít | Kiểm tra ngân sách thời gian |
| Kế hoạch nằm rải rác | Khó cập nhật và xem phần còn lại | Lưu và theo dõi trong cùng ứng dụng |
| Tình hình thực tế thay đổi | Kế hoạch cũ mất tính phù hợp | Cho phép sửa trước/sau khi lưu theo quy tắc |

Đây là bài toán sản phẩm nhóm lựa chọn, chưa có khảo sát xác nhận tần suất hoặc mức độ phổ biến.

## 3. Mục đích và mục tiêu cụ thể
1. **Làm rõ hành động:** từ “ôn Scrum” thành những việc có tên, ngày và thời lượng.
2. **Giảm công lập lịch:** AI tạo bản nháp để người học điều chỉnh.
3. **Giữ quyền kiểm soát:** chỉ lưu kế hoạch sau xác nhận.
4. **Tôn trọng giới hạn thời gian:** phát hiện lịch vượt ngân sách hoặc quá hạn.
5. **Hỗ trợ thực hiện hằng ngày:** hiển thị việc cần làm và cập nhật hoàn thành.
6. **Tạo nền tảng phát triển:** tách giao diện, nghiệp vụ và dữ liệu để mở rộng từng Sprint.

## 4. Người dùng và ngữ cảnh sử dụng
**Chân dung minh họa:** một sinh viên sắp thi môn Phát triển phần mềm, có 3 chủ đề và 60 phút học/ngày. Đây là nhân vật thiết kế, chưa phải người tham gia khảo sát.

- Khi bắt đầu ôn: cần chia nội dung và lập lịch nhanh.
- Trước một buổi học: cần nhìn rõ việc hôm nay.
- Sau buổi học: cần cập nhật việc đã xong.
- Khi bỏ lỡ: cần sửa lịch thủ công và biết lịch mới có vượt quỹ thời gian không.

## 5. Giá trị cốt lõi
| Giá trị | Cách sản phẩm thể hiện | Cách dự kiến đánh giá |
|---|---|---|
| Rõ ràng | Công việc có tên/ngày/thời lượng | Người thử xác định được việc tiếp theo |
| Tiết kiệm công sức | Bản nháp AI từ đầu vào văn bản | Thời gian lập kế hoạch so với thủ công |
| Chủ động | Người dùng xem và sửa trước khi lưu | Hoàn thành được luồng chỉnh sửa/xác nhận |
| Minh bạch | Báo giới hạn thời gian và phần còn lại | Lịch không vượt quy tắc; lỗi được giải thích |

Tiến độ công việc không được diễn giải thành mức hiểu bài hay điểm thi.

## 6. Phạm vi MVP và giới hạn
**Trong phạm vi:** tài khoản cá nhân, mục tiêu ôn tập, công việc thủ công, đề xuất AI, chỉnh sửa/xác nhận, việc theo ngày và tiến độ.

**Quy tắc đã ghi trong requirements:**
- Ngày thi sau ngày bắt đầu; khoảng tối đa 90 ngày; không xếp việc vào ngày thi hoặc sau đó.
- Ngân sách 15–480 phút/ngày; từng công việc 1–480 phút.
- Tổng thời lượng tính trên các công việc cùng mục tiêu trong một ngày.
- AI chỉ ước lượng; nếu thiếu thời gian theo ước lượng, yêu cầu điều chỉnh.
- Nhiều mục tiêu có ngân sách riêng; chưa có bộ tối ưu lịch nhiều môn.

**Sau MVP:** đọc PDF, kết nối LMS, đồng bộ lịch, tự tái lập lịch và đánh giá kiến thức. Thanh toán chưa nằm trong phạm vi triển khai.

## 7. Kiến trúc và công nghệ
| Thành phần | Công nghệ | Trách nhiệm |
|---|---|---|
| Frontend | React + Vite + JavaScript + CSS | Form, lịch, bản nháp, trạng thái thao tác |
| Backend | Java 21 + Spring Boot + Maven | Xác thực, nghiệp vụ, kiểm tra dữ liệu, gọi AI |
| Database | PostgreSQL 17 | Người dùng, mục tiêu, công việc, bản nháp |
| Migration | Flyway | Tạo/cập nhật schema có phiên bản |
| AI | API mô hình ngôn ngữ, nhà cung cấp chưa chốt | Chuyển chủ đề thành đề xuất có cấu trúc |

```mermaid
flowchart TD
    U["Trình duyệt / React"] --> B["Spring Boot API"]
    B --> V["Service: kiểm tra và xử lý"]
    V --> D[("PostgreSQL")]
    V --> A["Dịch vụ AI"]
    A --> C["Kiểm tra đề xuất"]
    C --> B
```

Controller nhận yêu cầu, Service xử lý nghiệp vụ, Repository truy cập dữ liệu là cách tổ chức dự kiến cho các tính năng. API key ở backend; frontend không kết nối DB trực tiếp.

**Dữ liệu:** app_users lưu tài khoản; study_goals lưu phạm vi và ngân sách; study_tasks lưu việc theo ngày/trạng thái; plan_drafts lưu đề xuất chờ xác nhận. Các kiểm tra ownership, tổng phút và phạm vi ngày cần thực hiện ở backend.

## 8. Tình trạng môi trường và bằng chứng
| Đã có | Bằng chứng / giới hạn |
|---|---|
| Backend skeleton, Compose, migration, health | Có trong repository; chưa đồng nghĩa nghiệp vụ hoàn thành |
| Frontend khởi tạo và dev proxy | [PR #7](https://github.com/duckymomoUWU/AI-Study-Planner/pull/7) đã merge vào main |
| Lint, test, build frontend | Đã đạt trong kiểm tra local và CI của PR |
| Proxy health và /api | Đã kiểm tra với backend HTTP thử nghiệm |
| End-to-end với Spring Boot và PostgreSQL thật | Chưa có kết quả chạy được xác nhận trong tài liệu này |
| Các chức năng MVP | Chưa triển khai; quản lý qua Issues #1–#6 |

Chạy frontend ở localhost:5173; backend mặc định localhost:8080. Vite dev proxy chuyển /api và /actuator/health đến backend. Bản production cần cấu hình reverse proxy riêng. Xem [setup](https://github.com/duckymomoUWU/AI-Study-Planner/blob/main/setup.md).

## 9. Áp dụng Scrum và AI Workflow
- **Sprint 1:** tài khoản, mục tiêu, công việc thủ công.
- **Sprint 2:** đề xuất AI và chỉnh sửa/xác nhận.
- **Sprint 3:** tiến độ, kiểm thử xuyên luồng và cải thiện trải nghiệm.
- Kiểm thử/xử lý lỗi thuộc từng Sprint; không dồn toàn bộ đến Sprint cuối.

PO, Scrum Master, Developers và ngày Sprint cần nhóm phân công. Planning xác định mục tiêu và việc; Daily kiểm tra tiến triển; Review thu phản hồi; Retrospective chốt một hành động cải thiện.

AI dự kiến hỗ trợ phân tích user story/AC, lập trình và gợi ý test case. Mọi đầu ra phải được thành viên kiểm tra, chạy thử và review; chỉ ghi nhận hoạt động đã dùng AI khi có bằng chứng thực tế.

## 10. Quyết định còn mở và định hướng
Chốt nhà cung cấp/model AI, cơ chế phiên xác thực, giới hạn gọi API, thời hạn bản nháp và người phụ trách. Chính sách chỉnh sửa mục tiêu và bổ sung bản nháp phải được thống nhất trước khi triển khai. Sau MVP, ưu tiên mở rộng theo kết quả thử với sinh viên, thay vì thêm tính năng chỉ để tăng số lượng.

---
[🏠 Home](Home) · [🧩 Project Overview](Project-Overview) · [🔍 Market Research](Market-Research) · [🚀 MVP Features & Priority](MVP-Features-&-Priority) · [🔄 User Flows](User-Flows) · [📈 Business Model Canvas](Business-Model-Canvas)
