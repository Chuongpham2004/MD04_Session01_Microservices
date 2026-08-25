# Phân Loại Subdomain Trong Domain-Driven Design (DDD): Case Study Sàn TMĐT Shopee

Trong thiết kế chiến lược (**Strategic Design**) của **Domain-Driven Design (DDD)**, việc phân loại chính xác các miền con (**Subdomains**) là bước đi quyết định giúp doanh nghiệp định hình chiến lược đầu tư công nghệ, phân bổ nguồn lực kỹ sư và tối ưu hóa chi phí phát triển.

Dưới đây là bản phân tích chi tiết 3 nhóm Subdomain của một sàn Thương mại Điện tử quy mô lớn (điển hình như Shopee):

---

## 1. Core Domain (Vùng Cốt Lõi) - Lợi Thế Cạnh Tranh Độc Quyền

> [!IMPORTANT]
> **Định nghĩa & Chiến lược:** Đây là "vũ khí bí mật" tạo ra doanh thu và sự khác biệt tuyệt đối của sàn TMĐT so với mọi đối thủ trên thị trường. Các module này **bắt buộc phải được tự xây dựng (In-house)** bởi những kỹ sư xuất sắc nhất, kiểm soát toàn diện và tuyệt đối không được phép rò rỉ mã nguồn ra ngoài.

### 1.1. Search & Recommendation (Tìm kiếm & Gợi ý Thông minh)
- **Bản chất nghiệp vụ:**
  - Hệ thống áp dụng các mô hình học máy và AI để phân tích hành vi duyệt sản phẩm, lịch sử tìm kiếm, tỷ lệ click (CTR), thời gian dừng xem (dwell time), giỏ hàng và lịch sử mua sắm theo thời gian thực.
  - Tự động cá nhân hóa luồng sản phẩm trên trang chủ (*For You Feed*) và bảng xếp hạng tìm kiếm theo từng mili-giây.
- **Giá trị cốt lõi:** Đây chính là **"mỏ vàng" chốt sale** của nền tảng, trực tiếp quyết định tỷ lệ chuyển đổi (Conversion Rate) và giá trị đơn hàng trung bình (AOV).
- **Chiến lược kỹ thuật:** Phát triển các thuật toán Deep Learning / Vector Search riêng, xây dựng Real-time Feature Store và Big Data Pipeline nội bộ.

### 1.2. Promotion & Gamification (Khuyến mãi & Trò chơi Giữ chân)
- **Bản chất nghiệp vụ:**
  - Xử lý các luồng nghiệp vụ phức tạp: Flash Sale theo từng khung giờ, áp dụng đồng thời mã giảm giá nhiều lớp (*Voucher Shopee + Voucher Shop + Voucher Freeship + Voucher Đối tác ngân hàng*), và tích lũy/sử dụng Shopee Xu.
  - Vận hành các minigame tương tác (Nông trại Shopee, Vòng quay may mắn, Điểm danh nhận quà).
- **Giá trị cốt lõi:** Đây là **"chất gây nghiện" giữ chân người dùng** (User Retention), kích thích tần suất mở ứng dụng hàng ngày và thúc đẩy hành vi săn sale vào các đợt Siêu Sale (9.9, 11.11, 12.12).
- **Chiến lược kỹ thuật:** Xây dựng Rule Engine linh hoạt, xử lý chịu tải cực cao (High Concurrency) và thiết kế hệ thống bảo vệ chống gian lận/hack voucher.

---

## 2. Supporting Domain (Vùng Hỗ Trợ) - Vận Hành Thiết Yếu

> [!NOTE]
> **Định nghĩa & Chiến lược:** Những module này là bắt buộc phải có để một sàn thương mại điện tử vận hành trơn tru. Tuy nhiên, chúng không tạo ra sự khác biệt độc quyền khiến người dùng quyết định cài đặt app. Thường được tự xây dựng hoặc tùy biến (customized) nhằm tối ưu quy trình nội bộ.

### 2.1. Delivery & Routing (Điều phối Giao vận & Định tuyến Logistics)
- **Bản chất nghiệp vụ:**
  - Điều phối mạng lưới bưu cục nội bộ (SPX Express), phân luồng giao hàng tự động giữa các đối tác vận chuyển (GHTK, GHN, Viettel Post,...).
  - Đồng bộ hóa cơ sở dữ liệu phân tán, kiểm thử và thực thi các quy tắc định tuyến bưu kiện nhiều chặng (*Multi-hop Routing*).
- **Đánh giá giá trị:** 
  - Về mặt kỹ thuật, khối công việc này **cực kỳ phức tạp** và đòi hỏi năng lực xử lý dữ liệu lớn.
  - Dưới góc độ kinh doanh, đây đóng vai trò hỗ trợ tối ưu hóa quy trình giao hàng phía sau, giảm chi phí vận hành (Operational Cost) chứ không trực tiếp tạo ra sự khác biệt thu hút khách hàng mở app mua sắm.
- **Chiến lược kỹ thuật:** Xây dựng hệ thống điều phối logistics nội bộ kết nối qua Open API / Webhook với các đơn vị vận chuyển.

### 2.2. Order Management (Quản lý Vòng đời Đơn hàng)
- **Bản chất nghiệp vụ:**
  - Đảm bảo đơn hàng chuyển dịch chính xác qua từng trạng thái: *Khởi tạo $\rightarrow$ Chờ thanh toán $\rightarrow$ Đang xử lý $\rightarrow$ Đang vận chuyển $\rightarrow$ Giao thành công $\rightarrow$ Đổi trả/Hoàn tiền*.
  - Điều phối giao dịch phân tán (Saga Orchestration) giữa Kho hàng, Khuyến mãi, Thanh toán và Vận chuyển.
- **Đánh giá giá trị:** Nghiệp vụ này mang tính sống còn nhưng đã có khuôn mẫu chuẩn hóa (Standard Process), logic có thể dự đoán và ít yếu tố đột phá cạnh tranh.
- **Chiến lược kỹ thuật:** Áp dụng mô hình State Machine và Saga Pattern để đảm bảo tính nhất quán dữ liệu (Data Consistency).

---

## 3. Generic Domain (Vùng Chung) - Giải Pháp Tiêu Chuẩn Phổ Thông

> [!TIP]
> **Định nghĩa & Chiến lược:** Đây là những chức năng nền tảng mà bất kỳ ứng dụng hiện đại nào cũng cần có. Trọng tâm không nằm ở sự sáng tạo hay khác biệt hóa. Chiến lược tối ưu nhất là **tích hợp thư viện có sẵn, dùng phần mềm mã nguồn mở hoặc mua dịch vụ ngoài (SaaS)** để tiết kiệm thời gian và giảm thiểu rủi ro bảo mật.

### 3.1. User Identity & Authentication (Xác thực & Định danh Tài khoản)
- **Bản chất nghiệp vụ:** Đăng ký, đăng nhập, cấp phát JWT, xác thực đa yếu tố (2FA/MFA), OAuth2 (Google/Facebook/Apple Login), quản lý phân quyền (RBAC) và phiên làm việc (Session).
- **Giải pháp tối ưu:** 
  - Tận dụng các giải pháp IAM (Identity & Access Management) mã nguồn mở mạnh mẽ như **Keycloak**, hoặc dịch vụ đám mây chuyên dụng như **AWS Cognito**, **Auth0**, **Firebase Authentication**.
  - Tránh tự viết lại toàn bộ hệ thống xác thực từ đầu để loại bỏ nguy cơ dính lỗ hổng bảo mật.

### 3.2. Notification Service (Dịch vụ Gửi Thông báo)
- **Bản chất nghiệp vụ:** Gửi mã OTP xác thực qua SMS, email kích hoạt tài khoản/biên lai hóa đơn, thông báo đẩy (Push Notification) cập nhật trạng thái đơn hàng.
- **Giải pháp tối ưu:**
  - Tích hợp trực tiếp các dịch vụ SaaS hàng đầu thông qua REST API/SDK:
    - **SMS OTP / Voice OTP:** Twilio, SpeedSMS, VietGuys,...
    - **Email Transactional:** SendGrid, AWS SES, Mailgun,...
    - **Push Notification:** Firebase Cloud Messaging (FCM), OneSignal,...

---

## Bảng So Sánh & Phân Bổ Nguồn Lực Chiến Lược

| Tiêu chí | 1. Core Domain | 2. Supporting Domain | 3. Generic Domain |
| :--- | :--- | :--- | :--- |
| **Các Module Tiêu Biểu** | `Search & Recommendation`, `Promotion & Gamification` | `Delivery & Routing`, `Order Management` | `User Identity`, `Notification Service` |
| **Giá Trị Kinh Doanh** | Vũ khí cạnh tranh then chốt, tạo ra doanh thu trực tiếp | Hỗ trợ vận hành mượt mà, tối ưu chi phí | Chức năng hạ tầng cơ bản, không tạo khác biệt |
| **Độ Phức Tạp Nghiệp Vụ** | Rất cao, đặc thù riêng biệt theo doanh nghiệp | Trung bình đến Cao (đặc thù theo quy trình) | Thấp đến Trung bình (đã được tiêu chuẩn hóa) |
| **Chiến Lược Phát Triển** | **Xây dựng In-House 100%** | **In-House / Tùy biến framework chuyên biệt** | **Mua ngoài (SaaS) / Dùng Open-Source** |
| **Phân Bổ Nhân Lực** | Đội ngũ Kỹ sư & Nhà khoa học dữ liệu tinh hoa nhất | Đội ngũ Kỹ sư backend & vận hành hệ thống | Đội ngũ tích hợp hệ thống (Integration Engineers) |
| **Chính Sách Mã Nguồn** | Bảo mật tuyệt đối, tài sản trí tuệ độc quyền | Mã nguồn nội bộ doanh nghiệp | Dùng thư viện ngoài hoặc dịch vụ của bên thứ 3 |
