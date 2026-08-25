# Bản Thiết Kế Kiến Trúc: Chiến Lược Phân Tách Linh Hoạt Cho Hệ Thống Dữ Liệu Cực Lớn (Massive-Scale Data Partitioning)

Trong các hệ thống có quy mô dữ liệu khổng lồ (hàng tỷ bản ghi, hàng chục Petabyte, lưu lượng truy cập hàng trăm ngàn QPS như Shopee, Netflix, Uber), một cơ sở dữ liệu nguyên khối (Monolithic Database) sẽ nhanh chóng chạm ngưỡng giới hạn phần cứng (CPU, RAM, Disk I/O, Network Bandwidth) và trở thành **"điểm nghẽn cổ chai" (Single Point of Failure - SPoF)** lớn nhất của toàn hệ thống.

Để đạt được khả năng mở rộng không giới hạn (**Horizontal Scalability**), tính sẵn sàng cao (**High Availability**) và khả năng thích ứng linh hoạt theo thời gian, hệ thống cần một **Chiến lược Phân tách Dữ liệu Đa chiều (Multi-Dimensional Data Partitioning Strategy)**.

---

## 1. Sơ Đồ Kiến Trúc Phân Tách Dữ Liệu Tổng Thể

Kiến trúc dưới đây kết hợp **Database Sharding**, **CQRS (Tách luồng Đọc/Ghi)**, **Multi-Tier Caching**, **CDC Event Streaming** và **Data Lifecycle Tiering (Phân tầng nóng/lạnh)**:

```mermaid
graph TD
    Client[Client: Web / Mobile App] --> APIGW[API Gateway / Load Balancer]
    
    subgraph "Application Layer (Microservices Cluster)"
        APIGW --> OrderSvc[Order Service]
        APIGW --> ProductSvc[Catalog & Search Service]
        APIGW --> AnalyticsSvc[Analytics & Report Service]
    end

    subgraph "Caching Layer (Sub-millisecond Latency)"
        OrderSvc --> RedisCluster[(Distributed Cache\nRedis Cluster / Key-Value)]
        ProductSvc --> RedisCluster
    end

    subgraph "Write Path (OLTP - Command Side - Sharded DB)"
        OrderSvc --> ShardingProxy[Sharding Proxy / Router\nConsistent Hashing]
        ShardingProxy --> Shard1[(MySQL/PostgreSQL\nShard 01 : IDs 0-3M)]
        ShardingProxy --> Shard2[(MySQL/PostgreSQL\nShard 02 : IDs 3-6M)]
        ShardingProxy --> ShardN[(MySQL/PostgreSQL\nShard N : IDs 6M+)]
    end

    subgraph "Change Data Capture (CDC) & Event Streaming"
        Shard1 -.->|Binlog / WAL| Debezium[CDC Connector: Debezium]
        Shard2 -.->|Binlog / WAL| Debezium
        ShardN -.->|Binlog / WAL| Debezium
        Debezium --> KafkaTopic[Kafka Event Streaming\norder-events-topic]
    end

    subgraph "Read Path (CQRS - Query Side - Read Optimized)"
        KafkaTopic --> SyncWorker[Event Consumers / Sync Workers]
        SyncWorker --> ElasticSearch[(Elasticsearch Cluster\nFull-text Search & Filters)]
        SyncWorker --> ReadReplica[(Read Replicas\nRead-only Queries)]
        ProductSvc --> ElasticSearch
        ProductSvc --> ReadReplica
    end

    subgraph "Cold Storage & Analytics (OLAP - Petabyte Scale)"
        KafkaTopic --> SparkETL[Data Ingestion / Spark ETL]
        SparkETL --> ClickHouse[(ClickHouse Cluster\nReal-time OLAP Analytics)]
        SparkETL --> DataLake[(Data Lake S3 / MinIO\nParquet / Iceberg Format)]
        AnalyticsSvc --> ClickHouse
        AnalyticsSvc --> DataLake
    end
```

---

## 2. 5 Trụ Cột Phân Tách Hệ Thống Dữ Liệu Cực Lớn

### 2.1. Phân Tách Dữ Liệu Theo Chiều Dọc (Vertical Partitioning / Functional Decomposition)

> [!NOTE]
> **Khái niệm:** Phân chia cơ sở dữ liệu dựa trên **Ranh giới nghiệp vụ (Bounded Contexts)** của Domain-Driven Design (DDD). Thay vì gom toàn bộ bảng vào một Database khổng lồ, mỗi Microservice sẽ độc quyền sở hữu cơ sở dữ liệu riêng (**Database-per-Service**).

```mermaid
graph LR
    subgraph "Monolith DB (Cũ - Quá Tải)"
        OldDB[(Single DB:\nUsers, Orders, Items,\nPayments, Shipping, Reviews)]
    end

    subgraph "Vertical Decomposition (Database-per-Service)"
        S1[User DB\nPostgreSQL]
        S2[Catalog DB\nMongoDB / Document]
        S3[Order DB\nMySQL Sharded]
        S4[Payment DB\nPostgreSQL ACID]
        S5[Log & Tracking DB\nCassandra / ClickHouse]
    end

    OldDB -->|Chia tách nghiệp vụ| S1
    OldDB -->|Chia tách nghiệp vụ| S2
    OldDB -->|Chia tách nghiệp vụ| S3
    OldDB -->|Chia tách nghiệp vụ| S4
    OldDB -->|Chia tách nghiệp vụ| S5
```

- **Lợi ích linh hoạt:**
  - **Độc lập công nghệ (Polyglot Persistence):** Dịch vụ Catalog cần cấu trúc linh hoạt dùng MongoDB/Document DB; Dịch vụ Payment cần ACID nghiêm ngặt dùng PostgreSQL; Dịch vụ Tracking cần ghi dữ liệu lớn dùng ClickHouse/Cassandra.
  - **Cô lập rủi ro (Fault Isolation):** Sự cố quá tải ở bảng Logs/Audit không bao giờ làm gián đoạn bảng Giao dịch Đơn hàng.
  - **Tối ưu chi phí:** Chỉ nâng cấp phần cứng (RAM/SSD) cho những Database chịu tải cao thay vì nâng cấp toàn bộ hệ thống.

---

### 2.2. Phân Tách Dữ Liệu Theo Chiều Ngang (Horizontal Partitioning / Sharding)

Khi một bảng đơn lẻ phình to vượt quá **hàng chục/trăm triệu dòng** (ví dụ: Bảng `Orders` có 500 triệu dòng), các câu lệnh đánh chỉ mục (Index B-Tree), quét bảng và bộ nhớ đệm (Buffer Pool) sẽ trở nên quá tải. Sharding là giải pháp chia nhỏ bảng đó ra thành nhiều Database Node vật lý độc lập.

```
                  ┌──────────────────────────────────────────────────┐
                  │          Bảng Orders (500 triệu bản ghi)         │
                  └─────────────────────────┬────────────────────────┘
                                            │
                          [Shard Key: hash(user_id) % 4]
                                            │
       ┌──────────────────┬─────────────────┴────────────────┬──────────────────┐
       ▼                  ▼                                  ▼                  ▼
┌──────────────┐   ┌──────────────┐                   ┌──────────────┐   ┌──────────────┐
│   Shard 0    │   │   Shard 1    │                   │   Shard 2    │   │   Shard 3    │
│  (125M rows) │   │  (125M rows) │                   │  (125M rows) │   │  (125M rows) │
└──────────────┘   └──────────────┘                   └──────────────┘   └──────────────┘
```

#### A. Các Chiến Lược Lựa Chọn Khóa Phân Vùng (Shard Key Strategies)

| Chiến lược Sharding | Nguyên lý Hoạt động | Ưu điểm | Nhược điểm & Rủi ro | Kịch bản Áp dụng Tối ưu |
| :--- | :--- | :--- | :--- | :--- |
| **Hash-based Sharding** | `Shard_ID = Hash(Shard_Key) % N` | Dữ liệu được rải đều tuyệt đối lên các node; loại bỏ điểm nghẽn tập trung. | Cực khó khăn khi thêm node mới (phải Resharding lại toàn bộ dữ liệu). | Hệ thống thanh toán, đơn hàng phân bổ ngẫu nhiên. |
| **Consistent Hashing with Virtual Nodes** | Băm Shard Key và các Shard Server lên một **Vòng tròn băm (Hash Ring)** 32-bit/64-bit. | Khi thêm/bớt Shard Node, **chỉ $1/N$ lượng dữ liệu cần di chuyển**; Scale linh hoạt không cần downtime. | Cấu hình router phức tạp hơn; cần thuật toán cân bằng node ảo (Virtual Nodes). | **Hệ thống dữ liệu lớn tiêu chuẩn hàng đầu (DynamoDB, Cassandra, Shopee DB Router).** |
| **Range-based Sharding** | Phân vùng theo dải giá trị (ví dụ: Ngày tạo, hoặc ID: 1-1M -> Node 1, 1M-2M -> Node 2). | Dễ truy vấn theo khoảng (Range query như: lấy đơn hàng tháng 5). | Dễ sinh ra **"Điểm nóng" (Hotspot)**: Node chứa dữ liệu mới nhất sẽ gánh 99% tải ghi. | Quản lý dữ liệu lưu trữ lịch sử, hóa đơn tài chính theo năm. |
| **Geo / Regional Sharding** | Chia theo mã quốc gia/khu vực (`country_code = 'VN'`, `'TH'`, `'SG'`). | Độ trễ cực thấp do dữ liệu đặt gần người dùng; tuân thủ luật an ninh mạng (Data Sovereignty/GDPR). | Dữ liệu không đồng đều (Việt Nam có thể gấp 10 lần Singapore); khó join dữ liệu toàn cầu. | Nền tảng TMĐT đa quốc gia (Shopee SEA, Grab). |

#### B. Khắc Phục Vấn Đề Khóa Chính: Bộ Sinh ID Phân Tán (Distributed ID Generator - Snowflake ID)

> [!IMPORTANT]
> Khi chia nhỏ dữ liệu ra hàng chục Database Shards, cơ chế `AUTO_INCREMENT` của cơ sở dữ liệu truyền thống sẽ bị trùng lặp ID giữa các Shards. Giải pháp tiêu chuẩn là sử dụng thuật toán **Twitter Snowflake ID (64-bit)**:

```
 0 (1 bit)   41 bits (Timestamp mili-giây)      10 bits (Node/Shard ID)   12 bits (Sequence)
 ┌───┐┌────────────────────────────────────────┐┌──────────────────┐┌──────────────────────┐
 │ 0 ││ 011010010101010101101010101010101010100││    0101010101    ││     000000000001     │
 └───┘└────────────────────────────────────────┘└──────────────────┘└──────────────────────┘
  Sign                ~ 69 năm                       1024 Shards        4096 IDs / mili-giây
```
- **Lợi ích:** Đảm bảo duy nhất trên toàn cầu (Globally Unique), có thể sắp xếp theo thời gian (Time-sortable), kích thước chỉ 64-bit (Bigint) giúp tăng tốc độ đánh chỉ mục Index vượt trội so với chuỗi UUID 128-bit.

---

### 2.3. Phân Tách Theo Trách Nhiệm Đọc & Ghi (CQRS & Read/Write Separation)

Trong hầu hết các hệ thống lớn, **tỷ lệ Đọc (Read) luôn gấp từ 10 đến 100 lần tỷ lệ Ghi (Write)**. Gom cả hai tác vụ vào cùng một bảng dữ liệu sẽ gây tranh chấp tài nguyên và khóa dòng (Row/Table Lock).

```mermaid
sequenceDiagram
    autonumber
    actor User as Khách Hàng (User)
    participant GW as API Gateway
    participant OrderWrite as Order Command Service (Write)
    participant PrimaryDB as Sharded Primary DB (Master - ACID)
    participant CDC as Debezium (CDC Connector)
    participant Kafka as Kafka Event Stream
    participant Consumer as Sync Consumer
    participant Elastic as Elasticsearch (Query View)
    participant Redis as Redis Cache
    participant OrderRead as Order Query Service (Read)

    rect rgb(240, 248, 255)
    Note over User, PrimaryDB: LUỒNG GHI (COMMAND PATH - TỐI ƯU GIAO DỊCH NHANH)
    User->>GW: POST /orders (Tạo đơn hàng)
    GW->>OrderWrite: Chuyển tiếp Request Ghi
    OrderWrite->>PrimaryDB: INSERT INTO Orders (Ghi nhận tức thì)
    PrimaryDB-->>OrderWrite: Commit Thành Công
    OrderWrite-->>User: Phản hồi 201 Created (Kèm Order ID)
    end

    rect rgb(255, 250, 240)
    Note over PrimaryDB, Elastic: ĐỒNG BỘ DỮ LIỆU BẤT ĐỒNG BỘ (CDC ASYNC STREAMING)
    PrimaryDB->>CDC: Trích xuất DB Binlog / Write-Ahead Log
    CDC->>Kafka: Phát sự kiện: OrderCreatedEvent
    Kafka->>Consumer: Tiêu thụ sự kiện
    Consumer->>Elastic: Cập nhật chỉ mục Search Document
    Consumer->>Redis: Invalidate / Cập nhật Cache Đơn hàng
    end

    rect rgb(240, 255, 240)
    Note over User, OrderRead: LUỒNG ĐỌC (QUERY PATH - TỐC ĐỘ DƯỚI 10ms)
    User->>GW: GET /orders?status=PENDING&keyword=iPhone
    GW->>OrderRead: Chuyển tiếp Request Đọc
    OrderRead->>Redis: Kiểm tra Cache nhanh
    alt Cache Miss
        OrderRead->>Elastic: Truy vấn lọc đa chiều trên Elasticsearch
        Elastic-->>OrderRead: Trả về kết quả tìm kiếm tối ưu
        OrderRead->>Redis: Nạp kết quả vào Cache (TTL 5 phút)
    end
    OrderRead-->>User: Trả về danh sách đơn hàng siêu tốc
    end
```

- **Ưu điểm vượt trội:**
  - **Tối ưu hóa chuyên biệt:** Luồng Ghi chỉ tập trung vào việc đảm bảo tính toàn vẹn (ACID), không cần gánh các Index tìm kiếm nặng nề. Luồng Đọc sử dụng công cụ tìm kiếm mạnh mẽ (Elasticsearch) cho phép lọc theo nhiều tiêu chí mà không làm chậm Database chính.
  - **Zero Impact:** Các truy vấn thống kê, tìm kiếm phức tạp của khách hàng không bao giờ gây khóa dòng (Lock) lên Database xử lý đơn hàng.

---

### 2.4. Phân Tầng Dữ Liệu Theo Vòng Đời (Data Lifecycle Tiering: Hot - Warm - Cold)

> [!TIP]
> **Quy luật Pareto (80/20):** Trong thương mại điện tử, 95% các truy vấn của người dùng chỉ tập trung vào dữ liệu phát sinh trong **30 ngày gần nhất** (Hot Data). Lưu trữ toàn bộ 10 năm lịch sử trên cùng một cụm SSD cao cấp là sự lãng phí ngân sách khổng lồ.

```mermaid
graph TD
    DataStream[Dữ Liệu Phát Sinh Liên Tục] --> HotTier

    subgraph "1. Hot Tier (0 - 30 Ngày)"
        HotTier["Dữ Liệu Nóng (Active Data)\n• Công nghệ: Redis Cluster + NVMe SSD Shards\n• Đặc điểm: Tần suất đọc/ghi cực cao, độ trễ < 5ms\n• Chi phí: Cao nhất ($$$$)"]
    end

    HotTier -->|Sau 30 ngày / Chạy Job Batch| WarmTier

    subgraph "2. Warm Tier (1 Tháng - 1 Năm)"
        WarmTier["Dữ Liệu Ấm (Reference Data)\n• Công nghệ: Standard HDD/SSD RDBMS / MongoDB Cluster\n• Đặc điểm: Truy vấn tra cứu đơn hàng cũ, độ trễ < 100ms\n• Chi phí: Trung bình ($$)"]
    end

    WarmTier -->|Sau 1 năm / Tự động nén & lưu trữ| ColdTier

    subgraph "3. Cold Tier (> 1 Năm - Lưu Trữ Vĩnh Viễn)"
        ColdTier["Dữ Liệu Lạnh (Archive / Compliance Data)\n• Công nghệ: AWS S3 Glacier / MinIO / Định dạng Parquet, ORC\n• Phân tích: Trực tiếp qua ClickHouse / AWS Athena / Presto\n• Chi phí: Rất thấp ($)"]
    end
```

- **Cơ chế triển khai:**
  - **Auto-Archiving Worker:** Định kỳ mỗi đêm, tiến trình ngầm sẽ quét các đơn hàng ở trạng thái `COMPLETED` hoặc `CANCELLED` quá 90 ngày, nén thành file định dạng cột (**Apache Parquet**) và đẩy lên Object Storage (S3).
  - **Virtual Federation Query:** Khi người dùng tra cứu đơn hàng từ 3 năm trước, hệ thống định tuyến truy vấn đến dịch vụ lưu trữ lịch sử mà không cần nạp lại vào Hot Database.

---

### 2.5. Phân Tách Tải Đệm Đa Lớp (Multi-Layer Caching Architecture)

Để bảo vệ Database không bị quá tải trước hàng triệu lượt truy cập cùng lúc (Flash Sale), hệ thống áp dụng cơ chế đệm nhiều lớp:

```
[Khách Hàng] 
     │
     ▼
[Edge / CDN Cache] (Cloudflare / Akamai)
     │ ──> Phục vụ: Ảnh sản phẩm, CSS, JS, Trang HTML tĩnh (Hit Rate: ~70%)
     ▼
[API Gateway Local Cache] (In-memory LRU)
     │ ──> Phục vụ: Cấu hình hệ thống, Danh mục gốc, Thông tin Voucher toàn sàn
     ▼
[Distributed Cache] (Redis Cluster đa vùng)
     │ ──> Phục vụ: Chi tiết tồn kho SKU, Session, Giỏ hàng người dùng
     ▼
[Database Shards] (Chỉ gánh < 5% lượng Request thực sự cần ghi/đọc sâu)
```

#### Giải pháp chống sập bộ nhớ đệm (Cache Failure Strategies):
1. **Chống Cache Avalanche (Tuyết lở):** Cài đặt `TTL (Time-To-Live)` ngẫu nhiên (`TTL = Base_TTL + Random_Jitter(1-300s)`) để hàng triệu bản ghi không bị hết hạn cùng một thời điểm.
2. **Chống Cache Breakdown (Điểm nóng hết hạn):** Sử dụng **Mutex Lock (Distributed Lock)** khi Cache Miss để chỉ cho phép duy nhất 1 request chọc xuống Database lấy dữ liệu và nạp lại Cache, các request khác chờ đợi.
3. **Chống Cache Penetration (Truy vấn dữ liệu rác không tồn tại):** Sử dụng **Bloom Filter** ở tầng Gateway để chặn đứng ngay lập tức các ID không hợp lệ trước khi chạm tới Database.

---

## 3. Bản Kế Hoạch Mở Rộng Linh Hoạt Khi Dữ Liệu Tăng Trưởng (Scaling Roadmap)

Bản thiết kế này đem lại tính linh hoạt tuyệt đối qua từng giai đoạn tăng trưởng của doanh nghiệp:

| Quy mô Dữ liệu / Tải | Điểm nghẽn Dự kiến | Chiến Lược Phân Tách Triển Khai | Kết Quả Đạt Được |
| :--- | :--- | :--- | :--- |
| **Giai đoạn 1**<br>(< 10M bản ghi,<br>< 1,000 QPS) | CPU Database tăng cao vào giờ cao điểm. | • Tách Database theo Domain (Vertical).<br>• Bổ sung Read Replicas (Master-Slave).<br>• Thêm Redis Cache cho dữ liệu xem nhiều. | Giảm 80% tải đọc cho Primary DB, chi phí vận hành thấp. |
| **Giai đoạn 2**<br>(10M - 100M bản ghi,<br>5,000 - 20,000 QPS) | Kích thước bảng vượt RAM bộ đệm; Full-text search gây nghẽn CPU. | • Triển khai **CQRS**: Tách luồng tìm kiếm sang **Elasticsearch** qua Kafka CDC.<br>• Phân tầng Hot/Cold Data sang S3. | Tốc độ tìm kiếm sản phẩm < 20ms, dung lượng Hot DB luôn duy trì ở mức tối ưu. |
| **Giai đoạn 3**<br>(> 1 Tỷ bản ghi,<br>> 100,000 QPS) | Giới hạn dung lượng Disk I/O trên 1 máy chủ vật lý; Ghi dữ liệu bị chậm. | • Triển khai **Consistent Hashing Sharding** (16 -> 64 Shards).<br>• Snowflake ID cho toàn bộ khóa chính.<br>• ClickHouse cho Real-time Big Data OLAP. | Hệ thống có khả năng scale ngang tuyến tính (**Linear Scalability**); sẵn sàng mở rộng thêm Shard mà không cần dừng hệ thống (Zero-downtime). |

---

## 4. Kết Luận & Giá Trị Cốt Lõi Của Bản Thiết Kế

> [!IMPORTANT]
> Bản thiết kế trên đạt được **3 mục tiêu tối thượng** của một hệ thống xử lý dữ liệu cực lớn:
> 1. **Khả năng Scale-out linh hoạt (Elastic Scalability):** Dễ dàng cắm thêm các Shard Database mới hoặc các Consumer Node mà không làm gián đoạn hệ thống đang chạy.
> 2. **Hiệu năng siêu tốc (Ultra-Low Latency):** Phân chia rõ ràng giữa luồng Ghi (nhẹ, nhanh, chuẩn ACID) và luồng Đọc (tối ưu hóa qua Redis, Elasticsearch và Read Replicas).
> 3. **Tối ưu hóa chi phí (Cost-Efficiency):** Nhờ cơ chế phân tầng dữ liệu (Data Tiering), doanh nghiệp chỉ phải chi trả phần cứng đắt đỏ cho 5% dữ liệu thực sự "nóng", 95% dữ liệu còn lại được lưu trữ trên nền tảng đám mây với chi phí rẻ hơn hàng chục lần.
