# HƯỚNG DẪN THUYẾT TRÌNH & SO SÁNH KIẾN TRÚC W6 (SPORTFIELDS)
> [!NOTE]
> Tài liệu này được biên soạn nhằm chuẩn bị cho buổi thuyết trình bảo vệ **W6 Evidence Pack (Nhóm 14)**. Tài liệu bao gồm kịch bản nói chi tiết cho **Part 1 — Project Recap (~1.5 phút)**, bảng so sánh trực quan giữa kiến trúc W5 Target và W6 Actual, cùng các phân tích tối ưu chi phí (FinOps Quick Wins) để thuyết phục hội đồng giám khảo.

---

## 📋 PHẦN 1: KỊCH BẢN THUYẾT TRÌNH CHI TIẾT
### **PART 1 — PROJECT RECAP (Thời gian: ~1.5 phút)**
* **Mục tiêu**: Tái hiện bối cảnh dự án, các quyết định kiến trúc cốt lõi từ W1-W5 và cách nhóm đã giải quyết triệt để các feedback từ W5 để làm bệ phóng cho phần vận hành W6.
* **Người trình bày**: Trưởng nhóm hoặc Kỹ sư Kiến trúc (Architecture Owner).

```mermaid
graph TD
    A["Business Domain:<br>Football Field Booking Platform"] --> B["W1-W5 Core Decisions:<br>3-Tier, ALB/ASG, RDS, CloudFront"]
    B --> C["W5 Feedback Resolved:<br>Shared Ownership, Alert vs Action, FinOps Optimization"]
    C --> D["W6 Operations Hardening:<br>MH-COST-V, MH-COST-A, MH-OBS, MH-SEC"]
```

#### **Kịch bản nói (Speaker Notes):**
> *"Kính chào thầy cô và các bạn, đại diện cho Nhóm 14, em xin phép bắt đầu buổi thuyết trình W6 với phần **Project Recap** ngắn gọn nhằm định hình toàn bộ bối cảnh vận hành của hệ thống SportFields.*
>
> * **Về Ứng dụng & Business Domain**: **SportFields** là nền tảng đặt sân bóng đá trực tuyến, giải quyết bài toán kết nối giữa chủ sân và người chơi theo thời gian thực. Hệ thống xử lý các tác vụ critical như: tìm kiếm sân, quản lý lịch đặt trống, thanh toán trực tuyến qua Stripe, và gửi thông báo xác nhận.
>
> * **Về Các Quyết Định Kiến Trúc W1-W5**: Để hệ thống vận hành ổn định và sẵn sàng scale-up, chúng em đã mang theo các quyết định thiết kế cốt lõi từ các tuần trước:
>   1. **Kiến trúc 3 lớp (3-tier)** bảo mật tuyệt đối với Public Subnets (chứa ALB), Private App Subnets (chứa EC2 Backend) và Private Data Subnets (chứa RDS) chỉ cho phép truy cập local.
>   2. **High Availability**: Phân phối traffic qua Application Load Balancer (ALB) kết hợp Auto Scaling Group (ASG) đa vùng (Multi-AZ).
>   3. **Tối ưu trải nghiệm tĩnh**: Sử dụng S3 Private Bucket làm Frontend Static Web, phân phối toàn cầu qua CloudFront kết hợp Origin Access Control (OAC) để khóa hoàn toàn truy cập public vào S3.
>
> * **Giải Quyết Feedback W5**: Tiếp thu sâu sắc ý kiến từ hội đồng tuần trước, trong W6 này chúng em đã cải tiến vượt bậc ở 3 điểm:
>   1. **Team Ownership**: Chia rõ 5 vai trò chuyên biệt (Architecture, Cost Visibility, CostGuard, Observability, SecurityGuard) thay vì phụ thuộc vào một cá nhân.
>   2. **Phân biệt rạch ròi Alert & Action**: Tách riêng luồng Cảnh báo (Budget -> SNS -> Email) và luồng Hành động tự động (EventBridge -> CostGuard Lambda -> Stop Resources).
>   3. **Thực tiễn hóa FinOps**: Chuyển đổi từ mô hình lý thuyết đắt đỏ sang kiến trúc thực tế cực kỳ tiết kiệm chi phí nhưng vẫn đảm bảo tính an toàn hạ tầng.*
>
> *Sau đây, chúng em xin phép trình bày chi tiết sự khác biệt trong tư duy thiết kế giữa hai phiên bản kiến trúc W5 Target và W6 Actual."*

---

## 🏛️ PHẦN 2: SO SÁNH KIẾN TRÚC W5 TARGET VS. W6 ACTUAL
Dưới đây là bảng đối chiếu chi tiết giữa bản vẽ **W5 Production Target** (thiết kế lý tưởng để scale) và **W6 Actual Architecture** (thiết kế tối ưu hóa chi phí thực tế trên AWS).

| Thành phần hạ tầng | W5 Production Target Architecture | W6 Actual Architecture (Thực tế W6) | Rationale & Ý nghĩa FinOps |
| :--- | :--- | :--- | :--- |
| **Database (RDS)** | **Multi-AZ** PostgreSQL (Tự động failover, đồng bộ dữ liệu liên tục giữa 2 AZs). | **Single-AZ** PostgreSQL (`db.t3.micro`), Storage Type **gp3**. | Giảm **50%** chi phí database trực tiếp. Workload hiện tại chủ yếu là chạy thử nghiệm và training, không yêu cầu HA tức thời của Multi-AZ. |
| **Auto Scaling Group** | Capacity: **Desired = 2**, Min = 2, Max = 4. Chạy Multi-AZ. | Capacity: **Desired = 1**, Min = 1, Max = 2. Chạy Single-AZ. | Tiết kiệm **50%** chi phí giờ chạy EC2. Vẫn giữ nguyên cơ chế Auto-healing (nếu instance chết, ASG sẽ tự tạo instance mới thay thế). |
| **NAT Gateway** | **2 NAT Gateways** (Mỗi AZ một cổng riêng biệt để tránh Single Point of Failure). | **1 NAT Gateway** dùng chung cho toàn bộ VPC. | Giảm chi phí baseline cố định của NAT Gateway đi **50%** (chỉ tốn ~$32/tháng thay vì ~$64/tháng). |
| **Network Firewall** | Bật đầy đủ với Firewall Subnets riêng biệt để audit inbound/outbound. | Không deploy thực tế (Optional / Target). | Tiết kiệm chi phí vận hành firewall đắt đỏ (~$55/tháng) trong môi trường thử nghiệm mà vẫn giữ an toàn bằng Security Groups nghiêm ngặt. |
| **Caching (ElastiCache)** | Redis Cluster (Primary & Replica) để tối ưu hóa session và chat socket.io. | Không deploy thực tế / Downgrade xuống 1 node siêu nhỏ. | Tránh lãng phí tài nguyên khi lượng CCU trong môi trường dev chưa cao. |
| **Volume Type (EBS)** | Sử dụng gp2 mặc định. | Toàn bộ chuyển sang **gp3**. | gp3 cho hiệu năng IOPS cao hơn gp2, độc lập với dung lượng, nhưng giá thành rẻ hơn gp2 tới **20%**. |

---

## ⚡ PHẦN 3: PHÂN TÍCH CÁC "QUICK WINS" TỐI ƯU CHI PHÍ FINOPS
Để chứng minh với hội đồng thi rằng nhóm bạn thực sự hiểu sâu về **Cost Optimization** chứ không chỉ đơn thuần là tắt bớt resource, hãy nhấn mạnh 4 giải pháp FinOps cực kỳ thông minh này:

### 1. ASG Schedule & Instance Right-Sizing (Giảm ~50% phí EC2)
* **Giải pháp**: Cấu hình ASG mong muốn (desired) bằng 1 trong giờ làm việc. Thiết lập **ASG Scheduled Actions** tự động scale down về `min=0, desired=0` từ 22:00 tối đến 07:00 sáng hôm sau.
* **Hiệu quả**: Hệ thống chỉ chạy 15 giờ/ngày thay vì 24 giờ. Tiết kiệm ngay **37.5% chi phí vận hành EC2** mỗi tháng mà không ảnh hưởng tới khách hàng ban ngày.

### 2. S3 VPC Gateway Endpoint (Bypass NAT Gateway Traffic - Tiết kiệm phí data processed)
* **Giải pháp**: Mặc định, khi EC2 hoặc Lambda ImageResizer download/upload ảnh lên S3, dữ liệu phải đi qua NAT Gateway và bị tính phí **$0.045 per GB data processed**. Nhóm đã tạo một **S3 VPC Endpoint (Gateway type)** và định tuyến bảng định tuyến (Route Table) đi qua Endpoint này.
* **Hiệu quả**: Toàn bộ traffic truyền tải dữ liệu hình ảnh giữa ứng dụng và S3 hoàn toàn đi trong mạng nội bộ của AWS, **miễn phí hoàn toàn 100% phí truyền tải dữ liệu qua NAT Gateway**, nâng cao tốc độ tải và bảo mật tối đa.

### 3. RDS gp3 Volume Type Conversion (Tiết kiệm 20% phí Database Storage)
* **Giải pháp**: Thay đổi cấu hình RDS PostgreSQL từ volume mặc định gp2 sang **gp3**.
* **Phân tích so sánh chi phí**:
  * *gp2*: Tính phí $0.115/GB/tháng. Hiệu năng IOPS bị giới hạn bởi dung lượng (phải mua dung lượng lớn để có IOPS cao).
  * *gp3*: Tính phí $0.092/GB/tháng (Rẻ hơn **20%**). Cung cấp sẵn 3,000 IOPS miễn phí mà không cần tăng dung lượng ổ đĩa.
* **Hiệu quả**: Database chạy nhanh hơn, mượt hơn với chi phí lưu trữ rẻ hơn 20%.

### 4. S3 & EFS Lifecycle Policies (Auto-clean rác hệ thống)
* **Giải pháp**:
  * Thiết lập **S3 Lifecycle Policy** tự động xóa (Permanently Delete) các file ảnh tạm trong input/output bucket sau **7 ngày**.
  * Thiết lập **EFS Lifecycle Policy** tự động chuyển các model artifacts hoặc tệp tin ít truy cập sau **14 ngày** sang vùng lưu trữ **EFS Infrequent Access (IA)** (giảm đến 90% chi phí lưu trữ của EFS Standard).
* **Hiệu quả**: Tránh tình trạng phình to dung lượng lưu trữ theo thời gian (storage accumulation), duy trì hóa đơn ở mức tối thiểu.

---

## 🤖 PHẦN 4: AUTOMATED COST GUARD (VŨ KHÍ FINOPS CHỦ LỰC)
> [!IMPORTANT]
> Đây là phần cốt lõi của MH-COST-A để phân biệt Nhóm 14 với các nhóm khác. Cost Guard không chỉ cảnh báo, nó **HÀNH ĐỘNG** để bảo vệ tài khoản khỏi vượt cap $150.

### Luồng Hoạt Động Cực Kỳ Chặt Chẽ:
```mermaid
sequenceDiagram
    participant User as Developer / Admin
    participant AWSBudget as AWS Budget (Daily $150 Cap)
    participant SNS as SNS Topic (Cost-Alert)
    participant Cron as EventBridge Daily Cron (23:00)
    participant Lambda as CostGuard Lambda (Python 3.11)
    participant Victim as EC2 / RDS (Missing keep=true)

    Note over User, Victim: Luồng 1: Hàng ngày quét dọn resource thừa
    Cron->>Lambda: Trigger Daily Run
    Lambda->>Victim: Quét tag và phát hiện thiếu tag 'keep=true'
    Lambda->>Victim: Gọi API StopInstances() / StopDBInstance()
    Victim-->>Lambda: Resource Dừng Thành Công (Stopped)

    Note over User, Victim: Luồng 2: Cắt đứt khẩn cấp khi vượt Budget
    AWSBudget->>SNS: Phát hiện chi tiêu tăng vọt vượt ngưỡng
    SNS->>Lambda: Gửi thông báo Alert qua SNS
    Lambda->>Victim: Trigger khẩn cấp dừng TOÀN BỘ EC2 & RDS không thiết yếu
```

### Các điểm nhấn khi thuyết trình về Cost Guard:
1. **Kiểm soát chặt chẽ qua Tagging**: Chỉ những resource cực kỳ quan trọng được gán tag `keep=true` (như Production RDS, main EC2) mới được phép tồn tại. Tất cả các tài nguyên thử nghiệm tạo ra rồi quên xóa sẽ bị dọn dẹp sạch sẽ vào 23:00 hàng ngày.
2. **Minh chứng thực tế qua CloudTrail**: Trong phần demo, nhóm có ảnh chụp CloudTrail ghi nhận chính xác sự kiện **`StopInstances`** hoặc **`StopDBInstance`** được thực thi bởi IAM Role của `sportfields-cost-guard` Lambda, chứ không phải do con người thao tác tay. Đây là bằng chứng thép về tính tự động hóa 100%!

---

## 📊 PHẦN 5: MH-COST-V — COST VISIBILITY & ATTRIBUTION
* **Mục tiêu**: Chứng minh khả năng đo lường, phân bổ và kiểm soát chi phí minh bạch. Chứng minh hạ tầng tuân thủ kỷ luật tagging nghiêm ngặt và được giám sát bởi các công cụ thông minh.
* **Người trình bày**: Kỹ sư Tài chính đám mây / Cost Visibility Owner.

```mermaid
graph LR
    Tag["4 Tag Keys:<br>Owner, Env, CostCenter, App"] --> Act["Billing Console:<br>Cost Allocation Tags Activated"]
    Act --> Tools["Multi-Layer Monitoring:<br>Cost Explorer, Budgets, Anomaly Detection"]
    Tools --> Driver["Cost Drivers Identification:<br>RDS, NAT Gateway, EC2/ALB"]
```

### **Kịch bản nói (Speaker Notes):**
> *"Kính thưa thầy cô, sau khi đã có một kiến trúc tối ưu hóa và một Cost Guard tự động bảo vệ, câu hỏi đặt ra là: **Làm sao để chúng ta luôn có cái nhìn trực quan và minh bạch nhất về dòng tiền trên AWS?** Đó chính là vai trò của **MH-COST-V — Cost Visibility & Attribution**.*
>
> * **1. Kỷ luật Tagging nghiêm ngặt (Tagging Discipline)**:
>   * *Chúng em đã thiết lập chính sách gắn thẻ bắt buộc trên mọi tài nguyên chịu phí (billable resources) bao gồm: EC2, RDS, ALB, S3, Lambda và VPC. Mỗi tài nguyên bắt buộc phải có đầy đủ 4 thẻ định danh:*
>     * `Owner`: `Nhom14` (Xác định nhóm chịu trách nhiệm).
>     * `Environment`: `dev` hoặc `production` (Phân định môi trường hoạt động).
>     * `CostCenter`: `training` hoặc `operation` (Phân bổ ngân sách sử dụng).
>     * `Application`: `SportFields` (Gắn chi phí trực tiếp với sản phẩm).
>
> * **2. Tránh cạm bẫy kích hoạt Tag (Cost Allocation Tags)**:
>   * *Một kinh nghiệm thực tế cực kỳ quan trọng mà nhóm rút ra là: **Chỉ gắn tag trên tài nguyên thôi là chưa đủ**. Nếu không được kích hoạt trong Billing Console, AWS Cost Explorer sẽ hoàn toàn bỏ qua các tag này. Nhóm đã chủ động truy cập vào Billing Console -> mục **Cost Allocation Tags**, tìm kiếm các key này và chuyển trạng thái sang **Active**. Đây là bằng chứng cho thấy nhóm thực sự hiểu sâu cơ chế Billing của AWS.*
>
> * **3. Giám sát chi phí đa lớp (Multi-layer Cost Monitoring)**:
>   * *Chúng em đã cấu hình đồng thời 3 công cụ mạnh mẽ để bảo vệ tài khoản:*
>     * **AWS Budgets**: Thiết lập ngân sách trần **$150 hàng ngày**. Cấu hình cảnh báo qua SNS gửi Email/Slack ngay khi chi phí thực tế hoặc dự báo vượt quá 80% hạn mức.
>     * **Cost Explorer**: Sử dụng bộ lọc thông minh `Application = SportFields` và gom nhóm theo `Service` để phân tích xu hướng chi dùng.
>     * **AWS Cost Anomaly Detection**: Ứng dụng Machine Learning để liên tục giám sát và tự động phát hiện bất kỳ sự tăng vọt chi phí bất thường nào (anomaly alert) ngoài dự đoán.
>
> * **4. Phân tích Baseline Cost & Hành động Tối ưu (Cost Drivers)**:
>   * *Qua Cost Explorer, chúng em xác định rõ 3 dịch vụ tiêu tốn nhiều chi phí nhất (Top 3 Cost Drivers):*
>     * **Top 1 là Amazon RDS**: Phí chạy liên tục của cơ sở dữ liệu. Nhóm đã tối ưu bằng cách hạ cấp xuống Single-AZ và chuyển sang ổ cứng gp3 tiết kiệm 20% chi phí.
>     * **Top 2 là NAT Gateway**: Phí duy trì cổng mạng private. Nhóm đã thu gọn từ 2 NAT xuống 1 NAT duy nhất và đề xuất dùng S3 Gateway Endpoint để bypass lưu lượng truyền tải lớn hoàn toàn miễn phí.
>     * **Top 3 là EC2/ALB**: Phí Compute và Định tuyến. Nhóm đã thiết lập ASG mong muốn bằng 1 và áp dụng lịch tự động tắt vào ban đêm.
>
> *Nhờ hệ thống giám sát và phân bổ minh bạch này, nhóm cam kết tổng chi phí tài khoản luôn nằm trong giới hạn an toàn tuyệt đối và mỗi đồng dollar chi ra đều được giải trình rõ ràng."*

---

## 📝 PHẦN 6: TÓM TẮT THÔNG SỐ VÀ CHECKLIST TRÌNH BÀY LIVE
Khi chạy slide hoặc thao tác Console trực tiếp để chứng minh cho hội đồng, hãy chuẩn bị sẵn các thông tin sau:

1.  **Checklist mở sẵn trên trình duyệt (để demo nhanh)**:
    *   [ ] **AWS Billing Console -> Cost Allocation Tags**: Cho thầy cô thấy các tag `Application`, `CostCenter`, `Environment`, `Owner` đang ở trạng thái **Active**.
    *   [ ] **AWS Cost Explorer**: Chọn filter `Tag: Application = SportFields` để hiển thị biểu đồ cột chi phí phân bổ chuẩn xác.
    *   [ ] **AWS Budgets**: Hiển thị Budget **SportFields-W6-Daily-Budget** đang hoạt động tốt với Limit $150.
2.  **Thông số cốt lõi để nhấn mạnh**:
    *   **Ngưỡng Budget**: `$150.00 / ngày` (Hoặc tổng chu kỳ).
    *   **Mức tiêu thụ thực tế**: Luôn ở mức tối thiểu (< $10/ngày trong giai đoạn dev nhờ đã tắt đêm và rút gọn NAT).
    *   **Standard Tags**: Thể hiện tính kỷ luật cao của dự án dạng doanh nghiệp (Enterprise-ready).

---

## ❓ PHẦN 7: CÂU HỎI PHẢN BIỆN THƯỜNG GẶP (Q&A PREPARATION) & CÁCH TRẢ LỜI ĐẠT ĐIỂM TỐI ĐA
Dưới đây là các câu hỏi "hóc búa" mà ban giám khảo rất thích hỏi để kiểm tra mức độ hiểu sâu của nhóm về cơ chế AWS Billing & FinOps, kèm theo câu trả lời mẫu xuất sắc nhất:

### **Câu 1 (Hỏi về Tagging Strategy):**
> **Ban giám khảo:** *"Tại sao các em lại chọn đúng 4 tag keys này (`Owner`, `Environment`, `CostCenter`, `Application`)? Tại sao không dùng nhiều hơn hoặc ít hơn?"*

*   **Cách trả lời ghi điểm:**
    > *"Thưa thầy cô, đây là bộ khung tag cốt lõi tuân thủ đúng **AWS Tagging Best Practices** cho các hệ thống doanh nghiệp (Enterprise-ready). Chúng em chọn bộ 4 tag này vì nó bao phủ toàn diện 3 khía cạnh quản trị cốt lõi:*
    > 1.  **Ownership (Con người):** Tag `Owner` xác định rõ cá nhân/nhóm chịu trách nhiệm vận hành để xử lý sự cố.
    > 2.  **Financial (Tài chính):** Tag `CostCenter` giúp phòng tài chính phân bổ chi phí về đúng quỹ đầu tư (ở đây là quỹ training/dev).
    > 3.  **Technical (Kỹ thuật):** Tag `Application` và `Environment` giúp phân định rạch ròi chi phí giữa các dự án khác nhau và giữa môi trường chạy thử (dev) với chạy thật (production).
    >
    > *Nếu dùng ít hơn (ví dụ chỉ dùng tag Name), chúng em sẽ không thể phân tích sâu chi phí theo phòng ban. Nếu dùng nhiều hơn sẽ gây ra tình trạng **Over-engineering** (quá tải cấu hình) và khó duy trì kỷ luật gán nhãn cho các kỹ sư lập trình trong dự án."*

### **Câu 2 (Hỏi về Cost Allocation Delay):**
> **Ban giám khảo:** *"Từ lúc các em gán tag lên EC2/RDS cho đến lúc chi phí của nó thực sự hiển thị trên biểu đồ Cost Explorer là bao lâu? Nếu có độ trễ thì xử lý thế nào?"*

*   **Cách trả lời ghi điểm:**
    > *"Thưa thầy cô, đây là một điểm thực tế cực kỳ quan trọng. Trên AWS, sau khi chúng em gán tag và bấm kích hoạt trong Billing Console, AWS cần từ **24 đến 48 giờ** để xử lý và phân bổ dữ liệu billing trước khi nó hiển thị trên Cost Explorer. Do đó, nhóm đã hoàn tất cấu hình này sớm trước 2 ngày so với buổi trình bày để dữ liệu hiển thị hoàn hảo.*
    >
    > *Trong trường hợp hệ thống scale khẩn cấp và chúng em cần kiểm tra tag của tài nguyên ngay lập tức theo thời gian thực (real-time) mà không thể đợi Cost Explorer, nhóm sử dụng **AWS CLI hoặc SDK** để query trực tiếp qua API `Resource Groups Tagging API` nhằm kiểm tra tính tuân thủ tagging của toàn bộ tài khoản ngay lập tức."*

### **Câu 3 (Hỏi về Sự khác biệt giữa Budget và Anomaly Detection):**
> **Ban giám khảo:** *"AWS Budgets và AWS Cost Anomaly Detection khác nhau ở điểm nào? Tại sao phải bật cả hai dịch vụ này?"*

*   **Cách trả lời ghi điểm:**
    > *"Thưa thầy cô, đây là hai công cụ bổ trợ đắc lực cho nhau ở hai góc nhìn khác nhau:*
    > *   **AWS Budgets là giám sát theo Ngưỡng Tĩnh (Static Guard):** Nó chỉ quan tâm đến việc tổng chi tiêu thực tế hoặc dự báo của chúng em có vượt qua một con số định sẵn (ví dụ `$150`) hay không. Nó không quan tâm chi phí tăng nhanh hay chậm.
    > *   **AWS Cost Anomaly Detection là giám sát theo Mô Hình Động (Dynamic Guard):** Dịch vụ này sử dụng thuật toán **Machine Learning** để học thói quen chi tiêu hàng ngày. Ví dụ: Bình thường EC2 chỉ tốn $2/ngày, đột ngột hôm nay tăng vọt lên $15/ngày (dù chưa hề vượt budget $150), thuật toán ML sẽ lập tức phát hiện đây là điểm bất thường (anomaly) và gửi cảnh báo ngay trong ngày.
    >
    > *Việc bật cả hai giúp nhóm vừa kiểm soát được trần chi phí tối đa ($150), vừa phát hiện sớm các lỗi rò rỉ tài nguyên (như vòng lặp vô hạn hoặc bị tấn công DDoS làm phình to traffic) ngay lập tức để xử lý thay vì đợi đến cuối tháng."*

### **Câu 4 (Hỏi về Tối ưu chi phí NAT Gateway):**
> **Ban giám khảo:** *"NAT Gateway chiếm vị trí thứ 2 trong cost drivers của các em. Phí NAT rất đắt đỏ khi dữ liệu truyền qua lớn ($0.045/GB). Nếu hệ thống thực tế scale up, các em làm thế nào để giảm thiểu tối đa chi phí NAT này?"*

*   **Cách trả lời ghi điểm:**
    > *"Dạ thưa thầy cô, đây là bài toán tối ưu chi phí hạ tầng rất điển hình. Khi hệ thống scale up, nhóm sẽ áp dụng các giải pháp kiến trúc sau:*
    > 1.  **Sử dụng S3 VPC Gateway Endpoint (Miễn phí):** Dữ liệu truyền tải giữa EC2/Lambda và S3 là lớn nhất (do lưu trữ hình ảnh sân bóng). Việc dùng Gateway Endpoint giúp bypass NAT Gateway 100%, dữ liệu đi nội bộ và hoàn toàn miễn phí.
    > 2.  **Sử dụng Interface Endpoints (AWS PrivateLink):** Cho các dịch vụ AWS khác như CloudWatch, ECR, SSM để giữ traffic nội bộ thay vì đi vòng ra Internet qua NAT.
    > 3.  **Hạn chế Internet outbound không cần thiết:** Thiết lập Security Group và Network Firewall chặt chẽ để chỉ cho phép traffic đi ra Internet khi thực sự cần thiết (gọi Stripe API hoặc Google OAuth API), hạn chế việc download rác hoặc update hệ điều hành không định kỳ."*
