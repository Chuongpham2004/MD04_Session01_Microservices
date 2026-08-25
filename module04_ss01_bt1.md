# Báo cáo Tư vấn: Chiến lược Kiến trúc phần mềm cho Startup

## 1. Tại sao chọn kiến trúc lại là bước "sống còn" trước khi viết dòng code đầu tiên?

Kiến trúc phần mềm giống như bản vẽ nền móng của một tòa nhà. Nền móng quyết định tòa nhà đó sẽ là một căn nhà cấp 4 xây thần tốc hay một tòa tháp có thể cơi nới thêm hàng chục tầng trong tương lai. Việc chọn đúng kiến trúc ngay từ đầu mang tính sống còn vì:

- **Quyết định thời gian ra mắt (Time-to-Market):** Nếu Startup cần xây dựng nhanh một phiên bản MVP (Minimum Viable Product) để gọi vốn hoặc demo cho khách hàng, việc đâm đầu vào những kiến trúc phức tạp sẽ làm cạn kiệt tài chính và thời gian trước khi sản phẩm kịp ra mắt.

- **Chi phí nợ kỹ thuật (Technical Debt):** Nếu chọn một kiến trúc quá đơn giản cho một bài toán nghiệp vụ phức tạp, khi hệ thống phình to, việc scale (mở rộng) hay bảo trì sẽ trở thành cơn ác mộng. Hệ thống nguyên khối sẽ khiến các lập trình viên dẫm chân lên nhau, gây ra xung đột mã nguồn (merge conflicts) liên miên khi đẩy tính năng mới. Lúc đó, chi phí để đập đi xây lại (Refactoring) sẽ lớn hơn rất nhiều so với việc làm đúng ngay từ đầu.

## 2. 3 Mô hình Kiến trúc phần mềm phổ biến

Để giải quyết bài toán của Startup, chúng ta có 3 lựa chọn kiến trúc nền tảng sau:

### A. Kiến trúc Monolithic (Nguyên khối)
Tất cả các thành phần của ứng dụng (Giao diện, Xử lý nghiệp vụ, Truy cập dữ liệu) đều được đóng gói thành một khối duy nhất (ví dụ: một file .jar hoặc .war duy nhất trong Java Spring Boot) và chạy trên một process.

- **Ưu điểm:** Cực kỳ phù hợp cho Startup làm MVP. Dễ phát triển ban đầu, dễ test, dễ deploy.
- **Nhược điểm:** Khi ứng dụng lớn lên, code base trở nên khổng lồ, khó bảo trì, khó scale độc lập từng phần. Sửa một lỗi nhỏ cũng phải deploy lại toàn bộ hệ thống.

### B. Kiến trúc Layered (Phân tầng)
Đây là bước tiến hóa cơ bản, chia ứng dụng thành các tầng (layer) riêng biệt, thường là 3 tầng (3-Tier):

- **Tầng Presentation (Trình diễn):** Chịu trách nhiệm giao tiếp với người dùng (UI/UX).
- **Tầng Business Logic (Nghiệp vụ):** Chứa các quy tắc, thuật toán tính toán cốt lõi.
- **Tầng Data Access (Dữ liệu):** Chịu trách nhiệm tương tác với Database (như SQL Server, PostgreSQL, MongoDB).
- **Ưu điểm:** Phân tách trách nhiệm rõ ràng (Separation of Concerns), dễ quản lý hơn Monolithic thuần túy.

### C. Kiến trúc Microservices (Vi dịch vụ)
Chia nhỏ một ứng dụng lớn thành nhiều dịch vụ (service) nhỏ, độc lập. Mỗi service phụ trách một nghiệp vụ riêng biệt, có database riêng và giao tiếp với nhau qua mạng (thường là API).

- **Ưu điểm:** Khả năng mở rộng vô tận, tính cô lập lỗi (Fault Isolation) cực tốt. Phù hợp với các hệ thống nghiệp vụ phức tạp như lõi ngân hàng thương mại điện tử hoặc các hệ thống đặt vé quy mô lớn.
- **Nhược điểm:** Chi phí vận hành, giám sát và triển khai vô cùng đắt đỏ và phức tạp.

## 3. Các Thuộc tính Chất lượng (Quality Attributes) cốt lõi

Kiến trúc tốt không chỉ là code chạy được, mà phải đáp ứng được các tiêu chí phi chức năng (Non-functional requirements) sau:

### Scalability (Khả năng mở rộng):
Hệ thống có khả năng chịu tải tốt hơn khi lượng người dùng tăng đột biến mà không làm giảm hiệu năng.

- **Scale-up (Chiều dọc):** Tăng RAM, CPU cho server hiện tại.
- **Scale-out (Chiều ngang):** Chạy thêm nhiều bản sao (instances) của ứng dụng trên các server khác nhau. Microservices hỗ trợ Scale-out từng phần cực kỳ xuất sắc.

### Availability (Tính sẵn sàng):
Tỉ lệ thời gian hệ thống hoạt động bình thường (Uptime). Một hệ thống tốt phải đảm bảo chịu lỗi cao. Ví dụ, nếu một dịch vụ phụ trợ gặp sự cố, hệ thống vẫn phải giữ được các chức năng cốt lõi thay vì chết toàn tập (Graceful Degradation). Đối với các hệ thống tài chính hay ngân hàng thương mại, tính sẵn sàng luôn bị đòi hỏi ở mức 99.99%.

### Maintainability (Khả năng bảo trì):
Mức độ dễ dàng khi một lập trình viên đọc hiểu, sửa lỗi, hoặc thêm tính năng mới vào hệ thống cũ. Một kiến trúc có tính bảo trì cao (độ Coupling thấp, Cohesion cao) sẽ giúp team dev tự tin áp dụng các luồng làm việc chuẩn mực, gỡ lỗi nhanh chóng mà không lo sợ hiệu ứng domino "sửa một chỗ, hỏng mười chỗ".
