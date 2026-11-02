# 📈 Business Model Canvas — AI Study Planner
### Ứng dụng lập kế hoạch ôn tập có AI hỗ trợ cho sinh viên

**Trạng thái:** mô hình đề xuất cho giai đoạn học phần/pilot. Các chỉ tiêu, ngân sách và kịch bản doanh thu dưới đây là giả định để nhóm thảo luận; chưa có kết quả kinh doanh, người dùng trả phí hay thỏa thuận đối tác. MVP hiện không có thanh toán.

## Bản đồ 9 khối
| Đối tác chính | Hoạt động / nguồn lực | Giá trị đề xuất | Quan hệ / kênh | Phân khúc |
|---|---|---|---|---|
| Nhà cung cấp AI/hạ tầng dự kiến; sinh viên thử nghiệm; giảng viên nếu đồng ý | Phát triển, kiểm thử, nghiên cứu người dùng; nhóm, source code và DB | Từ chủ đề đến việc theo ngày; AI đề xuất, người học kiểm soát | Hướng dẫn trong app; demo lớp/nhóm học; phản hồi tự nguyện | Sinh viên đại học chuẩn bị kiểm tra/thi |
| **Chi phí** | API AI, hosting, DB, vận hành và công sức phát triển | **Doanh thu** | MVP miễn phí; freemium là hướng cần kiểm chứng | **Chỉ số chính:** người thực sự dùng kế hoạch trong tuần |

---
## 1. 👥 Customer Segments — Phân khúc người dùng
### Phân khúc chính
Sinh viên có kỳ kiểm tra/thi sắp tới, nhiều chủ đề, thời gian hữu hạn và chưa có cách chia việc rõ ràng.

### Ngữ cảnh sử dụng
- Bắt đầu ôn một môn từ danh sách chủ đề.
- Chuẩn bị buổi học trong ngày.
- Cập nhật sau buổi học và điều chỉnh khi chậm tiến độ.

### Nhóm thử nghiệm đầu tiên
Sinh viên trong lớp/khoa mà nhóm có thể mời tự nguyện. Không gán quy mô trường, tỷ lệ nhu cầu hoặc tệp thị trường khi chưa có dữ liệu.

**Mục tiêu pilot đề xuất:** 5–8 cuộc phỏng vấn; khoảng 10 người thử tác vụ có quan sát; 20 người được mời dùng thử 7 ngày sau khi luồng MVP ổn định. Ba nhóm có thể trùng nhau, không cộng thành số người duy nhất.

## 2. 💎 Value Propositions — Giá trị đề xuất
- **Dễ bắt đầu:** nhận bản nháp từ môn/chủ đề/ngày thi/phút mỗi ngày.
- **Cụ thể:** chuyển chủ đề lớn thành công việc có tên/ngày/thời lượng.
- **Vừa giới hạn đã nhập:** kiểm tra lịch không vượt ngày và ngân sách theo ước lượng.
- **Có quyền quyết định:** chỉnh sửa trước khi xác nhận; AI không tự đổi lịch đã lưu.
- **Theo dõi liên tục:** xem việc hôm nay, hoàn thành và phần còn lại.

### Chỉ tiêu trải nghiệm đề xuất cho pilot
| Chỉ tiêu | Ngưỡng để thảo luận | Cách hiểu |
|---|---|---|
| Hoàn thành tác vụ tạo–sửa–lưu | Ít nhất 8/10 người thử không cần hướng dẫn | Mục tiêu usability, chưa phải kết quả |
| Thời gian lập kế hoạch | Trung vị giảm ít nhất 20% so với cách thủ công trong bài thử | Gồm thời gian chỉnh sửa; không suy rộng từ mẫu nhỏ |
| Mức phù hợp tự đánh giá | Trung vị ít nhất 4/5 | Cảm nhận người dùng, không đo kiến thức |
| Lịch được lưu đáp ứng ràng buộc | Tất cả trường hợp kiểm thử đã định nghĩa đạt | Mục tiêu chất lượng, không chứng minh mọi đầu vào đều an toàn |

Điểm tập trung là trải nghiệm ôn tập tiếng Việt có kiểm soát. Nghiên cứu thị trường đã thấy đối thủ có AI; chưa chứng minh đây là lợi thế độc quyền.

## 3. 📣 Channels — Kênh tiếp cận
### Kênh pilot dự kiến
- Demo tại lớp, trình bày một tình huống ôn thi.
- Mời tự nguyện qua nhóm học tập/câu lạc bộ khi được phép.
- Link web và hướng dẫn bắt đầu ngắn.
- Người thử giới thiệu thêm bạn nếu thấy hữu ích.

### Phễu cần theo dõi
Mời tham gia → Đồng ý dùng thử → Tạo mục tiêu → Xác nhận kế hoạch → Quay lại cập nhật công việc.

Đo số người từng bước và lý do rời luồng; chưa đặt chi phí thu hút bằng 0 vì thời gian của nhóm vẫn là nguồn lực, kể cả khi không mua quảng cáo.

## 4. 🤝 Customer Relationships — Quan hệ với người dùng
- Hướng dẫn ngắn ngay lần lập kế hoạch đầu.
- Thông báo lỗi có hướng xử lý, đặc biệt khi AI lỗi/thiếu thời gian.
- Kênh góp ý tự nguyện do nhóm thống nhất; không tự động gửi dữ liệu học cá nhân ra ngoài.
- Ghi nhận phản hồi và chọn cải thiện trong Review/Retrospective.

**Chỉ tiêu pilot đề xuất:** trong 20 người thực sự bắt đầu dùng, ít nhất 10 người có kế hoạch đã xác nhận và cập nhật ít nhất một công việc trong tuần. Báo cả số tuyệt đối và mẫu số; cần xem xét mùa thi khi diễn giải việc quay lại.

## 5. 💰 Revenue Streams — Doanh thu
### Giai đoạn MVP
Miễn phí để thử giá trị sản phẩm; chưa có doanh thu và chưa triển khai thanh toán.

### Sau MVP: giả thuyết freemium
Giữ luồng cốt lõi dùng được; có thể thử gói tăng giới hạn AI hoặc tiện ích nâng cao sau khi có bằng chứng người dùng cần và sẵn lòng trả. Không hứa “AI không giới hạn” trước khi đo chi phí.

### Kịch bản tính toán minh họa, không phải dự báo
Giả sử sau này có 100 người dùng hoạt động/tháng, 5% trả phí và mức giá giả định 20.000đ/tháng:

- Người trả phí: 100 × 5% = **5 người**.
- Doanh thu: 5 × 20.000 = **100.000đ/tháng**.
- Doanh thu bình quân trên người hoạt động: 100.000 / 100 = **1.000đ/tháng**.

Nếu chi vận hành tiền mặt là 300.000đ/tháng, kịch bản trên còn thiếu 200.000đ, chưa tính lao động. Phép chia 300.000 / 20.000 = 15 người trả phí chỉ là mốc doanh thu gộp bằng chi phí giả định; hòa vốn thật phải trừ chi phí biến đổi, phí thanh toán và chi phí khác. Chưa tính LTV vì chưa có thời gian duy trì hoặc biên lợi nhuận thực tế.

## 6. 🧱 Key Resources — Nguồn lực chính
- Thành viên có khả năng React/Java Spring Boot và kiểm thử.
- Repository, Issues, Project board và Wiki.
- Schema PostgreSQL, Flyway, môi trường chạy local.
- Quyền sử dụng dịch vụ AI và hạn mức phù hợp.
- Người thử tự nguyện và thông tin nghiên cứu được xử lý phù hợp.

**Hiện có:** scaffold backend, cấu hình DB và frontend React đã merge. **Cần bổ sung:** nghiệp vụ MVP, nhà cung cấp AI, phân công vai trò và môi trường thử nghiệm. Không tự gán số thành viên/giảng viên khi nhóm chưa cung cấp.

## 7. ⚙️ Key Activities — Hoạt động cốt lõi
1. Refinement user story/AC và chia việc theo phụ thuộc.
2. Xây luồng thủ công trước, sau đó thêm AI có kiểm tra.
3. Kiểm thử phân quyền, ngày, ngân sách, lưu trùng và AI lỗi.
4. Đo công sức lập kế hoạch, phản hồi và hành vi dùng lại.
5. Theo dõi số lần gọi AI, lỗi và chi phí; cải thiện qua từng Sprint.

**Nhịp dự kiến:** 3 Sprint, mỗi Sprint có mục tiêu, Review và một hành động cải thiện. Thời lượng/ngày cụ thể do nhóm chốt, không mặc định toàn dự án kéo dài một số tuần đã xác nhận.

## 8. 🧩 Key Partners — Đối tác và bên hỗ trợ
| Bên dự kiến | Giá trị hỗ trợ | Trạng thái |
|---|---|---|
| Nhà cung cấp AI | API mô hình ngôn ngữ | Chưa chọn/chốt điều kiện sử dụng |
| Nhà cung cấp hạ tầng | Chạy backend/DB khi cần pilot | Chưa chọn, chưa có báo giá |
| Sinh viên dùng thử | Phản hồi tác vụ và nhu cầu | Chưa xác nhận danh sách người tham gia |
| Giảng viên/lớp/câu lạc bộ | Góp ý hoặc hỗ trợ mời thử nếu đồng ý | Không coi là đối tác đã cam kết |

Không có thỏa thuận thương mại hoặc hợp tác được xác nhận trong tài liệu này.

## 9. 🧾 Cost Structure — Cơ cấu chi phí
### Hạng mục cần đo
| Hạng mục | Cách tính/ghi nhận |
|---|---|
| API AI | Token/lượt gọi, model, tỷ giá và đơn giá tại thời điểm chọn |
| Backend và database | Gói hạ tầng thực tế, dung lượng, tài nguyên và lưu trữ |
| Domain | Tùy chọn; lấy báo giá khi quyết định mua |
| Phát triển/kiểm thử/hỗ trợ | Giờ công, dù chưa chi tiền mặt |

### Phân bổ ngân sách pilot đề xuất
Trần tham khảo **300.000đ/tháng**, gồm 100.000đ cho AI, 150.000đ cho hạ tầng và 50.000đ dự phòng. Đây là **mức phân bổ do tài liệu đề xuất**, không phải báo giá hoặc cam kết đủ vận hành; chưa gồm domain và công sức thành viên. Nếu báo giá hoặc mức dùng vượt trần, phải thu hẹp pilot, giảm lượt gọi hoặc được nhóm thống nhất tăng ngân sách.

**Chỉ số chi phí:** chi phí AI/lượt tạo; chi phí AI/kế hoạch được xác nhận; chi phí tiền mặt/người hoạt động. Đo cả lượt lỗi/thử lại để không đánh giá thấp chi phí.

## 10. 🎯 Core Metrics và điều kiện đi tiếp
### North Star Metric đề xuất
**Số sinh viên trong tuần có ít nhất một kế hoạch đã xác nhận và cập nhật ít nhất một công việc.** Đếm người duy nhất; việc cập nhật có thể là hoàn thành hoặc mở lại. Chỉ số này đo sử dụng kế hoạch, không đo hiểu bài.

### Các giả thuyết cần kiểm chứng
| Giả thuyết | Bằng chứng cần thu |
|---|---|
| Khó khăn lập kế hoạch là vấn đề thật | Tình huống cụ thể từ phỏng vấn |
| AI giảm công sức | Thời gian gồm cả chỉnh sửa, so sánh tác vụ |
| Kế hoạch được dùng tiếp | Quan sát 7 ngày với sự đồng ý |
| Chi phí có thể kiểm soát | Nhật ký chi phí tổng hợp, không chứa nội dung học |
| Có thể thương mại hóa | Nghiên cứu sẵn lòng trả, rồi thử đề nghị cụ thể sau MVP |

Nếu chưa đạt mục tiêu pilot, phân tích điểm nghẽn và thử cải thiện. Không dùng lượt đăng ký hoặc lượt tạo đề xuất đơn thuần để kết luận sản phẩm đã tạo giá trị.

---
[🏠 Home](Home) · [🧩 Project Overview](Project-Overview) · [🔍 Market Research](Market-Research) · [🚀 MVP Features & Priority](MVP-Features-&-Priority) · [🔄 User Flows](User-Flows) · [📈 Business Model Canvas](Business-Model-Canvas)
