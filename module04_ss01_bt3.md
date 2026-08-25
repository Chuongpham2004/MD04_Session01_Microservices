# Domain-Driven Design (DDD): Phân Tích Ưu & Nhược Điểm

## 1. Ưu điểm: Lấy nghiệp vụ làm kim chỉ nam

- **Ngôn ngữ chung (Ubiquitous Language):** Thuật ngữ ngoài đời thực thế nào thì trong các class, tên biến, hay tên hàm phải phản ánh y hệt. Nếu BA gọi là `Transaction` (Giao dịch) và `AccountBalance` (Số dư), thì lập trình viên tuyệt đối không được tự ý chế tên thành `TransferRecord` hay `MoneyAmount`. Điều này xóa bỏ hoàn toàn "bức tường" phiên dịch giữa đội ngũ kỹ thuật và phi kỹ thuật.

- **Xóa sổ đống bùn lầy (Big Ball of Mud):** Bằng việc sử dụng khái niệm **Bounded Context** (Ngữ cảnh giới hạn), hệ thống được chia cắt rạch ròi. Logic tính lãi suất của bộ phận tín dụng sẽ được cô lập hoàn toàn, không dính dáng hay gây hiệu ứng phụ (side-effect) lên logic cấp phát thẻ của bộ phận dịch vụ khách hàng.

- **Giá trị cốt lõi (Core Domain):** Nguồn lực lập trình được dồn vào việc giải quyết những bài toán nghiệp vụ sinh ra lợi thế cạnh tranh cho doanh nghiệp, thay vì loay hoay tranh cãi xem nên cấu hình entity như thế nào.

---

## 2. Nhược điểm: Cái giá của sự hoàn hảo

- **Đường cong học tập (Learning Curve) dốc đứng:** Để code được DDD chuẩn chỉnh (đặc biệt trong các framework phổ biến), đội ngũ phải thực sự hiểu sâu sắc về thiết kế hướng đối tượng (OOP) cũng như cách vận hành của các mô hình nâng cao như CQRS hay Event Sourcing.

- **Tiêu tốn tài nguyên thời gian:** Team sẽ phải dành một lượng thời gian khổng lồ cho các buổi họp Event Storming cùng chuyên gia nghiệp vụ (Domain Expert) để bóc tách từng sự kiện, tranh luận và vẽ ra ranh giới hệ thống trước khi có thể gõ bất kỳ dòng code thực tế nào.

- **Rủi ro Over-engineering:** Nếu áp dụng triết lý này một cách máy móc cho những chức năng quá đơn giản, hệ thống sẽ bị "chết ngộp" trong hàng tá các tầng interface, DTO, và mapper dư thừa.
