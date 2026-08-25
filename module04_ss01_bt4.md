# Thiết Kế Kiến Trúc Microservices: Phân Rã Bounded Context Cho Sàn Thương Mại Điện Tử

Hệ thống Thương mại Điện tử quy mô lớn (tương tự mô hình Shopee) được phân rã thành **7 Bounded Contexts (Dịch vụ độc lập)** theo nguyên lý thiết kế hướng miền (**Domain-Driven Design - DDD**). Mỗi dịch vụ nắm giữ cơ sở dữ liệu riêng (*Database-per-Service*), giao tiếp thông qua API (REST/gRPC) và cơ chế hướng sự kiện (*Event-Driven Architecture*).

---

## Sơ đồ Tổng quan Kiến trúc 7 Dịch vụ (Bounded Contexts)

```mermaid
graph TD
    Client[Client / Mobile App / Web] --> APIGW[API Gateway]
    
    subgraph "1. Identity & Access"
        APIGW --> S1[User & Identity Service]
    end

    subgraph "2. Media & Engagement"
        APIGW --> S7[Interactive Media Service\n(Live/Video/Chat)]
    end

    subgraph "3. Commerce Core"
        APIGW --> S2[Catalog & Inventory Service]
        APIGW --> S6[Promotion & Marketing Service]
        APIGW --> S3[Order Management Service\n(State Machine Orchestrator)]
    end

    subgraph "4. Fulfillment & Finance"
        S3 --> S4[Payment Service]
        S3 --> S5[Delivery & Routing Service]
    end

    MB[(Message Broker / Event Bus\nKafka / RabbitMQ)]
    
    S3 -.->|Order Events| MB
    S4 -.->|Payment Events| MB
    S5 -.->|Delivery Events| MB
    MB -.-> S2
    MB -.-> S6
```

---

## Chi tiết 7 Bounded Context & Dịch vụ Độc lập

### 1. User & Identity Service (Quản lý Người dùng & Định danh)
- **Vai trò:** "Người gác cổng" (Gatekeeper) của toàn bộ hệ thống. Chịu trách nhiệm xác thực danh tính, phân quyền tài khoản (Người mua / Cửa hàng / Quản trị viên), quản lý hồ sơ cá nhân và thiết lập các token bảo mật (JWT, OAuth2).
- **Ranh giới dữ liệu (Data Domain):**
  - Thông tin tài khoản, mật khẩu (đã mã hóa), phương thức xác thực 2 lớp (2FA).
  - Phân quyền (RBAC - Role-Based Access Control) cho Buyer, Seller, Admin.
  - Thông tin hồ sơ, sổ địa chỉ nhận hàng của người dùng.
- **Tương tác:** Mọi service khác khi cần xác minh danh tính hoặc lấy thông tin người dùng đều phải giao tiếp qua module này (hoặc xác thực qua Token do service này ký phát).

---

### 2. Catalog & Inventory Service (Quản lý Sản phẩm & Kho)
- **Vai trò:** Hoàn toàn độc lập với quy trình mua bán/đặt hàng. Chuyên trách việc hiển thị thông tin sản phẩm, hình ảnh, phân loại danh mục, biến thể (màu sắc, kích thước) và đặc biệt là **quản lý số lượng tồn kho theo thời gian thực (Real-time Inventory)** để tránh tình trạng bán vượt mức (Overselling).
- **Ranh giới dữ liệu (Data Domain):**
  - Cây danh mục sản phẩm (Categories), thuộc tính kỹ thuật.
  - Danh sách SKU sản phẩm, mô tả, media/hình ảnh.
  - Số lượng tồn kho khả dụng (Available Stock), tồn kho tạm giữ (Reserved Stock).
- **Cơ chế kỹ thuật:** Tách biệt luồng đọc (Read: sử dụng Elasticsearch, Redis Cache cho tốc độ hiển thị cực cao) và luồng ghi (Write: sử dụng cơ chế Distributed Lock / Optimistic Locking để trừ kho an toàn).

---

### 3. Order Management Service (Quản lý Đơn hàng & Vòng đời)
- **Vai trò:** Hợp nhất `orderservice`, `ordermanagementservice` và dịch vụ đổi trả thành một Bounded Context chung. Module này hoạt động như một **Cỗ máy trạng thái (State Machine)**, kiểm soát toàn bộ vòng đời của một đơn hàng:
  $$\text{Khởi tạo} \longrightarrow \text{Chờ thanh toán} \longrightarrow \text{Đang lấy hàng} \longrightarrow \text{Đang giao} \longrightarrow \text{Hoàn tất} \longrightarrow \text{Yêu cầu Đổi trả/Hoàn tiền}$$
- **Ranh giới dữ liệu (Data Domain):**
  - Chi tiết đơn hàng (Mã đơn, danh sách mặt hàng, giá tạm tính, tổng tiền).
  - Lịch sử biến chuyển trạng thái đơn hàng (Order State Transition Logs).
  - Yêu cầu khiếu nại, đổi trả và lý do hoàn tiền.
- **Cơ chế kỹ thuật:** Đóng vai trò là **Saga Orchestrator** để điều phối giao dịch phân tán giữa các service (Kho -> Khuyến mãi -> Thanh toán -> Vận chuyển).

---

### 4. Payment Service (Xử lý Thanh toán)
- **Vai trò:** Tách biệt hoàn toàn khỏi đơn hàng. Nhiệm vụ duy nhất là làm việc với các hệ thống tài chính: trừ ví điện tử (ShopeePay), tích hợp cổng thanh toán ngân hàng (VNPay, NAPAS, Visa/Mastercard), thanh toán khi nhận hàng (COD), đối soát dòng tiền và trả về kết quả `Thành công` hoặc `Thất bại` cho Order Service.
- **Ranh giới dữ liệu (Data Domain):**
  - Giao dịch thanh toán (Transaction ID, Cổng thanh toán, Số tiền, Trạng thái).
  - Lịch sử nạp/rút tiền ví nội bộ.
  - Nhật ký đối soát tài chính (Reconciliation Logs).
- **Cơ chế kỹ thuật:** Thiết kế API theo chuẩn **Idempotency** (đảm bảo không bị trừ tiền 2 lần khi mạng chập chờn) và sử dụng Webhook/Callback xử lý bất đồng bộ từ các đối tác tài chính.

---

### 5. Delivery & Routing Service (Điều phối Giao vận & Logistics)
- **Vai trò:** Module giao vận (Delivery Service) không quan tâm chi tiết người dùng mua sản phẩm gì. Nhiệm vụ cốt lõi là nhận tọa độ điểm A (Kho người bán) và điểm B (Địa chỉ người mua), tính toán phí ship, thiết lập các quy tắc định tuyến mạng lưới vận chuyển và đẩy dữ liệu đồng bộ sang các đối tác vận chuyển (GHTK, SPX Express, GHN,...).
- **Ranh giới dữ liệu (Data Domain):**
  - Mã vận đơn (Waybill Tracking Number), mã hãng vận chuyển.
  - Ma trận tính cước phí (theo khoảng cách, trọng lượng, kích thước).
  - Lịch sử di chuyển của bưu kiện (Tracking Milestones).
- **Cơ chế kỹ thuật:** Đồng bộ trạng thái giao hàng theo thời gian thực từ các đơn vị vận chuyển qua Webhook và phát event cho Order Service cập nhật trạng thái đơn.

---

### 6. Promotion & Marketing Service (Quản lý Khuyến mãi & Flash Sale)
- **Vai trò:** Một cỗ máy tính toán độc lập chuyên xử lý các thuật toán phức tạp về Voucher giảm giá toàn sàn, Voucher cửa hàng, Flash Sale theo khung giờ, tích lũy và sử dụng Xu (Loyalty Points). 
- **Ranh giới dữ liệu (Data Domain):**
  - Định nghĩa mã giảm giá (Mức giảm, điều kiện áp dụng, giới hạn lượt dùng).
  - Lịch trình các chiến dịch Flash Sale và hạn mức sản phẩm tham gia.
  - Sổ cái điểm thưởng / Xu của từng người dùng.
- **Cơ chế kỹ thuật:** Được tối ưu hóa cho khả năng chịu tải cực lớn (High Throughput & Low Latency) vào các ngày hội siêu sale (như 11/11, 12/12) thông qua In-Memory Caching (Redis) và rate limiter.

---

### 7. Interactive Media Service (Tương tác Đa phương tiện - Live Stream & Video)
- **Vai trò:** Phụ trách mảng giải trí tương tác (`Shopee Live`, `Shopee Video`). Sử dụng nền tảng công nghệ truyền phát luồng (Streaming) hoàn toàn khác biệt với các API giao dịch CRUD thông thường.
- **Ranh giới dữ liệu (Data Domain):**
  - Phiên phát sóng trực tiếp (Live Stream Sessions, Stream Keys, View Count).
  - Luồng tin nhắn chat theo thời gian thực (Real-time Chat Rooms).
  - Danh sách sản phẩm được ghim động (Dynamic Pinned Products) trong lúc phát sóng.
  - Video ngắn, lượt tương tác (Like, Share, Comment).
- **Cơ chế kỹ thuật:** Sử dụng giao thức WebSockets, WebRTC, RTMP/HLS để truyền tải video với độ trễ siêu thấp và xử lý hàng triệu tin nhắn chat đồng thời mà không ảnh hưởng đến cụm Core Commerce.

---

## Bảng Tổng Hợp So Sánh Các Bounded Contexts

| STT | Bounded Context | Trọng tâm Nghiệp vụ | Công nghệ / Giao thức Tiêu biểu | Yêu cầu Kỹ thuật Cốt lõi |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **User & Identity** | Xác thực, phân quyền, hồ sơ người dùng | REST / gRPC, OAuth2, JWT | Tính bảo mật & Tốc độ xác thực cao |
| **2** | **Catalog & Inventory** | Quản lý sản phẩm, danh mục, tồn kho | REST, Elasticsearch, Redis | Chống bán vượt mức (Overselling) |
| **3** | **Order Management** | Vòng đời đơn hàng, hủy/đổi trả | REST / gRPC, State Machine, Saga | Tính nhất quán dữ liệu (Consistency) |
| **4** | **Payment** | Trừ ví, cổng thanh toán ngân hàng, đối soát | REST, Webhook, Idempotency Keys | Độ tin cậy tuyệt đối (ACID/Zero-loss) |
| **5** | **Delivery & Routing** | Định tuyến giao hàng, tính phí, đồng bộ vận đơn | REST, Webhook đối tác Logistics | Tính toán định tuyến & Tích hợp đối tác |
| **6** | **Promotion & Marketing** | Voucher, Flash Sale, tích lũy xu | In-Memory Cache (Redis), Event Bus | Chịu tải đột biến cực đại (Mega Sale) |
| **7** | **Interactive Media** | Livestream, Video ngắn, Chat Realtime | WebSockets, WebRTC, RTMP/HLS | Băng thông lớn, độ trễ cực thấp |
