# 🔄 User Flows — AI Study Planner

Tài liệu mô tả thiết kế tương tác của MVP. Các màn hình và luồng nghiệp vụ bên dưới **dự kiến triển khai**, không phải ảnh chụp tính năng đã chạy.

Ba giai đoạn chính: **Setup — xác định mục tiêu; Planning — xây và xác nhận kế hoạch; Execution — học và cập nhật tiến độ.**

## 1. 🎯 Tạo mục tiêu ôn tập — Setup · P1
**Điểm bắt đầu:** sinh viên đã đăng nhập và mở danh sách mục tiêu. **Kết quả:** mục tiêu hợp lệ được lưu, có thể bắt đầu lập lịch.

```mermaid
flowchart TD
    A["Chọn Tạo mục tiêu"] --> B["Nhập môn, chủ đề, ngày và phút/ngày"]
    B --> C{"Đầu vào hợp lệ?"}
    C -->|Không| D["Báo lỗi tại trường, giữ dữ liệu đã nhập"]
    D --> B
    C -->|Có| E["Server lưu cho tài khoản hiện tại"]
    E --> F["Mở chi tiết mục tiêu"]
```

| Bước | Người dùng | Phản hồi hệ thống |
|---|---|---|
| 1 | Chọn Tạo mục tiêu | Mở form, nêu trường bắt buộc |
| 2 | Nhập môn/chủ đề, ngày bắt đầu/ngày thi, phút/ngày | Hướng dẫn định dạng và giới hạn |
| 3 | Chọn Lưu | Validate ở server; trong khi chờ ngăn gửi lặp |
| 4 | Sửa nếu có lỗi | Báo rõ lỗi, không xóa các thông tin hợp lệ |
| 5 | Lưu thành công | Chuyển sang mục tiêu vừa tạo |

**Quy tắc:** ngày thi sau ngày bắt đầu, tối đa 90 ngày; ngân sách nguyên 15–480 phút/ngày; chỉ người sở hữu truy cập được. [AC #2](https://github.com/duckymomoUWU/AI-Study-Planner/issues/2).

## 2. ✨ Nhận đề xuất và xác nhận kế hoạch — Planning · P3/P4
**Điểm bắt đầu:** đã có mục tiêu; còn ngân sách trong thời gian ôn. **Kết quả:** bản nháp đã được người học xem xét trở thành công việc chính thức.

```mermaid
flowchart TD
    A["Yêu cầu AI đề xuất"] --> B["Backend gọi AI và kiểm tra kết quả"]
    B --> C{"Kết quả hợp lệ và đủ ngân sách?"}
    C -->|Không| D["Báo lý do: AI lỗi / sai dữ liệu / thiếu phút"]
    D --> E{"Người dùng chọn"}
    E -->|Điều chỉnh và thử lại| A
    E -->|Lập thủ công| M["Luồng công việc thủ công"]
    C -->|Có| F["Hiển thị bản nháp"]
    F --> G["Người dùng chỉnh sửa"]
    G --> H{"Xác nhận lưu?"}
    H -->|Chưa| F
    H -->|Có| I{"Server kiểm tra lại còn hợp lệ?"}
    I -->|Không| J["Báo lỗi; yêu cầu sửa hoặc tạo lại"]
    J --> G
    I -->|Có| K["Lưu toàn bộ một lần; hiển thị lịch"]
```

### Các bước tương tác
1. **Kích hoạt:** tại mục tiêu, chọn Tạo đề xuất AI.
2. **Chờ:** hiển thị đang tạo kế hoạch; không báo thành công trước khi server kiểm tra.
3. **Xem:** mỗi việc có tên, ngày, phút; mỗi ngày thể hiện tổng phút so với ngân sách.
4. **Điều chỉnh:** sửa nội dung, ngày, thời lượng; thêm/bỏ việc trong bản nháp.
5. **Quyết định:** chọn Xác nhận lưu. Rời bản nháp mà không xác nhận không làm thay đổi việc chính thức; cách giữ bản nháp tạm cần nhóm chốt.
6. **Kiểm tra lại:** server kiểm tra ownership, phiên bản mục tiêu, hạn bản nháp, ngày và ngân sách.
7. **Kết quả:** lưu nguyên tử, chống trùng; hiển thị các việc trong lịch.

### Ngoại lệ cần thiết kế
| Tình huống | Phản hồi mong muốn |
|---|---|
| Dịch vụ AI lỗi/timeout | Báo chưa tạo được; có thử lại hoặc thủ công |
| JSON sai, thiếu trường, phút không hợp lệ | Không coi đó là lịch có thể lưu; trả trạng thái lỗi phù hợp |
| Đề xuất vượt quỹ thời gian | Báo số phút thiếu theo ước lượng; chỉnh phạm vi/ngân sách |
| Người dùng sửa làm vượt phút/ngày | Chỉ rõ ngày vượt; yêu cầu sửa trước lưu |
| Mục tiêu thay đổi hoặc bản nháp hết hạn | Yêu cầu tạo lại; không lưu âm thầm |
| Mất kết nối khi xác nhận | Có thể gửi lại mà không nhân đôi công việc |

**Chính sách cần chốt:** đề xuất thêm việc mới, giữ việc cũ và tính chung ngân sách. AI không tự xóa/thay lịch đã xác nhận. [AC #4](https://github.com/duckymomoUWU/AI-Study-Planner/issues/4) · [AC #5](https://github.com/duckymomoUWU/AI-Study-Planner/issues/5).

## 3. 📝 Thêm và sửa công việc thủ công — Planning · P2
Luồng này dùng độc lập với AI.

1. Mở mục tiêu, chọn Thêm công việc.
2. Nhập tên, ngày, số phút; giao diện cho biết ngân sách còn lại của ngày.
3. Chọn Lưu; server kiểm tra ngày thuộc khoảng ôn và tổng phút không vượt.
4. Thành công: công việc xuất hiện đúng ngày; thất bại: giữ dữ liệu và chỉ rõ nguyên nhân.
5. Khi sửa lịch, kiểm tra cả ngày cũ và ngày mới theo dữ liệu mới nhất.
6. Khi xóa, xác nhận trước khi loại bỏ công việc.

**Ví dụ:** ngày có ngân sách 60 phút, đã có việc 40 phút; thêm việc 30 phút bị từ chối vì vượt 10 phút. Người học có thể giảm thời lượng hoặc đổi ngày. [AC #3](https://github.com/duckymomoUWU/AI-Study-Planner/issues/3).

## 4. ✅ Xem việc hôm nay và tiến độ — Execution · P5
**Điểm bắt đầu:** đã có kế hoạch lưu. **Kết quả:** người dùng biết việc tiếp theo và cập nhật được thực hiện.

```mermaid
flowchart TD
    A["Mở công việc hôm nay"] --> B{"Có công việc?"}
    B -->|Không| C["Trạng thái trống; xem ngày khác hoặc thêm việc"]
    B -->|Có| D["Xem việc và thời lượng"]
    D --> E["Đánh dấu hoàn thành / mở lại"]
    E --> F{"Lưu thành công?"}
    F -->|Có| G["Cập nhật danh sách và tiến độ"]
    F -->|Không| H["Báo chưa lưu; giữ trạng thái đã xác nhận trước đó"]
    H --> E
```

**Các bước:** mở hôm nay theo múi giờ mục tiêu → học một công việc → đánh dấu → server lưu → hiển thị số việc hoàn thành/còn lại. Có thể bỏ đánh dấu khi cần làm lại.

**Công thức:** 2 việc hoàn thành / 4 việc = 50%. Chưa có việc: 0/0 và hướng dẫn tạo việc. Phần trăm này không đo mức độ hiểu bài. [AC #6](https://github.com/duckymomoUWU/AI-Study-Planner/issues/6).

## 5. 🔐 Luồng tài khoản và quyền truy cập
Đăng ký với email/mật khẩu → server kiểm tra → đăng nhập → mở dữ liệu cá nhân. Thông tin sai được báo phù hợp; đăng xuất làm vô hiệu phiên. Mọi thao tác API kiểm tra ownership, kể cả khi người dùng đổi ID trên URL. [AC #1](https://github.com/duckymomoUWU/AI-Study-Planner/issues/1).

## 6. 📅 Ví dụ xuyên suốt
**Dữ liệu minh họa do người viết tài liệu đặt ra, không phải kết quả AI hoặc số liệu nghiên cứu.**

Bắt đầu 03/11/2026, thi 06/11/2026; ôn Agile/Scrum/XP; 60 phút/ngày. Có 3 ngày ôn, tổng ngân sách 180 phút.

| Ngày | Công việc minh họa | Phút | Tổng ngày |
|---|---|---|---|
| 03/11 | Ôn nguyên lý Agile; tự giải thích và trả lời câu hỏi | 35 + 25 | 60/60 |
| 04/11 | Vai trò/sự kiện/artifact Scrum; câu hỏi ôn tập | 40 + 20 | 60/60 |
| 05/11 | Thực hành XP; so sánh và tổng ôn | 35 + 25 | 60/60 |

Không xếp việc ngày thi. Nếu ước lượng cần 210 phút thì thiếu 30 phút; người học điều chỉnh thay vì ép 210 phút vào 180 phút. Nếu bỏ lỡ buổi học, MVP cho sửa lịch thủ công và kiểm tra lại ràng buộc; chưa tự tái lập lịch.

## 7. 🎨 Nguyên tắc UX
- Form có nhãn, giới hạn và thông báo lỗi dễ hiểu.
- Hiển thị số phút từng ngày, không buộc người dùng tự cộng.
- Phân biệt rõ Bản nháp và Đã lưu; trạng thái đang xử lý không giả thành thành công.
- Thao tác chính dùng được trên điện thoại, có focus bàn phím và không chỉ dùng màu để báo trạng thái.
- Cho người dùng đường đi tiếp theo khi AI lỗi hoặc lịch không khả thi.
- Với nhiều môn, giải thích ngân sách đang tính riêng từng mục tiêu.

---
[🏠 Home](Home) · [🧩 Project Overview](Project-Overview) · [🔍 Market Research](Market-Research) · [🚀 MVP Features & Priority](MVP-Features-&-Priority) · [🔄 User Flows](User-Flows) · [📈 Business Model Canvas](Business-Model-Canvas)
