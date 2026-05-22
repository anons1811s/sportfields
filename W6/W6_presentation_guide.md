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

## 🤖 PHẦN 4: MH-COST-A — COST CONTROL & ACTION (TỰ ĐỘNG BẢO VỆ CHI PHÍ)
* **Mục tiêu**: Chứng minh nhóm có hệ thống hành động chủ động (Action) để thực thi luật tiết kiệm chi phí tự động, thay vì chỉ dừng lại ở gửi cảnh báo tĩnh.
* **Người trình bày**: Kỹ sư Vận hành FinOps / CostGuard Owner.

```mermaid
graph TD
    A["Budget Breach (Actual/Forecast > 80%)<br>OR Daily Cron 23:00"] --> B["sportfields-cost-guard Lambda"]
    B --> C["Least-Privilege IAM Role<br>(No Terminate/Delete)"]
    C --> D["Scan EC2 & RDS in VPC"]
    D --> E{Has tag 'keep=true'?}
    E -- No --> F["Stop Resource<br>(StopInstances / StopDBInstance)"]
    E -- Yes --> G["Keep Running<br>(No Action)"]
    F --> H["Log to CloudWatch<br>& Audit in CloudTrail"]
```

### **Kịch bản nói (Speaker Notes):**
> *"Kính thưa thầy cô và các bạn, tiếp theo chúng em xin phép trình bày về **MH-COST-A — Cost Control & Action**, đây được coi là **'Trái tim FinOps'** bảo vệ tài khoản của dự án SportFields.*
>
> *Hầu hết các lỗi vượt trần chi tiêu của học viên trên AWS Sandbox đều đến từ việc **quên tắt tài nguyên thử nghiệm**. Để giải quyết triệt để, chúng em không chỉ gửi cảnh báo qua email mà đã xây dựng một **CostGuard tự động hành động** để ngắt chi phí nhàn rỗi.*
>
> * **1. Cơ chế hoạt động của sportfields-cost-guard Lambda**:
>   * *Chúng em triển khai một Lambda function bằng Python 3.11 mang tên `sportfields-cost-guard`. Logic của Lambda rất chặt chẽ: Nó sẽ scan toàn bộ tài nguyên compute chịu phí (EC2 và RDS) trong VPC. Nếu phát hiện tài nguyên nào **thiếu tag `keep=true`**, nó sẽ lập tức phát lệnh dừng hoạt động (`StopInstances` cho EC2 hoặc `StopDBInstance` cho RDS) để ngắt việc tính phí theo giờ chạy.*
>
> * **2. Bảo mật tối đa với Quyền tối thiểu (Least-Privilege IAM Policy)**:
>   * *Để đảm bảo an toàn tuyệt đối cho hệ thống, chúng em đã cấu hình IAM Role cho Lambda với nguyên tắc quyền tối thiểu. Policy của Lambda **chỉ có quyền Describe và Stop**, hoàn toàn **không có quyền Terminate (xóa bỏ EC2) hay Delete (xóa RDS)**. Thiết kế này giúp đảm bảo dù có sự cố lỗi logic, hệ thống cũng không bao giờ bị mất mát dữ liệu mà chỉ ở trạng thái tạm dừng.*
>
> * **3. Cơ chế kích hoạt kép (Dual Trigger Path)**:
>   * *CostGuard của chúng em được kích hoạt tự động qua 2 con đường:*
>     * **Luồng 1 (Chủ động hàng ngày):** EventBridge Scheduled Rule (`sportfields-costguard-daily`) tự động trigger Lambda quét dọn vào **23:00 hàng đêm** để dọn sạch các resource dev bị lãng quên trong ngày.
>     * **Luồng 2 (Phản ứng khẩn cấp):** AWS Budget được kết nối trực tiếp với một **SNS Topic (Cost-Alert)**. Khi chi phí thực tế hoặc dự báo chạm mốc cảnh báo, SNS sẽ trigger Lambda thực thi ngay lập tức để ngắt các resource không thiết yếu trước khi hóa đơn phình to.
>
> * **4. Chứng minh thực tế qua Case Study**:
>   * *Để minh chứng với thầy cô cơ chế này hoạt động hoàn hảo 100% trên môi trường thật, chúng em đã thực hiện một ca kiểm thử thực tế:*
>     * **Đối tượng thử nghiệm:** Instance EC2 mang ID `i-081c1fd197fa38bce` ở trạng thái `running` và hoàn toàn không có tag `keep=true`.
>     * **Hành động tự động:** Khi Lambda chạy, CloudWatch Logs ghi nhận chính xác dòng log: Lambda quét thấy instance này vi phạm và gọi API `stop_instances`.
>     * **Kết quả:** Instance ngay lập tức chuyển sang trạng thái **`Stopped`**.
>     * **Bằng chứng kiểm toán (Audit Trail):** Chúng em đã truy xuất **CloudTrail** và chụp lại sự kiện **`StopInstances`** diễn ra vào lúc `13:51:16` ngày hôm nay. Sự kiện này ghi nhận rõ ràng: Invoker (người gọi API) chính là **IAM Role của Lambda `sportfields-cost-guard`**, chứ không phải thao tác tay của con người.
>
> * **5. Giải trình về độ trễ dữ liệu chi phí (ADR on Cost Data Latency)**:
>   * *Chúng em cũng đã lập hồ sơ Quyết định kiến trúc (ADR) ghi rõ: Do dữ liệu chi phí của AWS Budgets có độ trễ cập nhật từ 8 đến 24 giờ, nên luồng trigger từ Budget khẩn cấp có thể không kích hoạt kịp trong các buổi workshop ngắn hạn. Vì thế, **Daily Schedule và cơ chế SNS Test Publish** chính là trục xương sống giúp đảm bảo tính sẵn sàng hoạt động của Cost Control Path trong mọi hoàn cảnh.*
>
> *Sau đây, em xin chuyển sang phần trình bày về **MH-COST-V** để thầy cô thấy cách nhóm đo lường và định dạng chi phí chi tiết."*

---

### 📝 Checklist Demo Live cho MH-COST-A:
Khi thầy cô yêu cầu chạy thử (live action) trên AWS Console, bạn hãy thao tác nhanh chóng như sau:
1.  [ ] **Bước 1**: Truy cập **EC2 Dashboard**, chỉ ra một instance EC2 demo đang chạy và **không** có tag `keep=true`.
2.  [ ] **Bước 2**: Truy cập **AWS Lambda**, chọn function `sportfields-cost-guard`.
3.  [ ] **Bước 3**: Nhấn nút **`Test`** (sử dụng một event rỗng `{}`) để chạy thủ công Lambda ngay lập tức trước mặt thầy cô.
4.  [ ] **Bước 4**: Quay lại **EC2 Dashboard**, nhấn refresh và chỉ ra instance đó đã lập tức chuyển sang trạng thái **`Stopping` / `Stopped`**.
5.  [ ] **Bước 5**: Mở **CloudWatch Logs** của Lambda để hiển thị dòng log phân tích logic và lệnh Stop thành công.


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

## 📈 PHẦN 6: MH-OBS — MONITORING & OBSERVABILITY (GIÁM SÁT TOÀN DIỆN)
* **Mục tiêu**: Chứng minh nhóm có khả năng quan sát hệ thống ở mức độ sâu, phát hiện và phân tích lỗi trước khi người dùng cuối phát hiện.
* **Người trình bày**: Kỹ sư Vận hành Giám sát / Observability Owner.

```mermaid
graph TD
    A["EC2 / ASG Compute Logs & Metrics"] -->|CloudWatch Agent| B["mem_used_percent<br>(RAM Monitoring)"]
    C["ImageResizer Lambda Code"] -->|Custom Metric API| D["ImageResizeLatencyMs<br>(Application Latency)"]
    D -->|Evaluate OK / ALARM| E["SportFields-ImageResizeLatency-High<br>(CloudWatch Alarm)"]
    F["CloudWatch Logs Group"] -->|Saved Queries| G["Logs Insights Query Engine<br>(sportfields-security-guard, etc)"]
    B & D & E & G --> H["SportFields-W6-Operations Dashboard"]
```

### **Kịch bản nói (Speaker Notes):**
> *"Kính thưa thầy cô, một hệ thống bền vững không chỉ cần tối ưu hóa chi phí mà phải có khả năng tự giám sát. Đó là lý do chúng em xây dựng **MH-OBS — Monitoring & Observability**.*
>
> *Chúng em đã vượt qua giới hạn của các công cụ giám sát mặc định để kiến tạo một **Hệ thống giám sát đa tầng (Full-Stack Observability)** tập trung tại CloudWatch Dashboard mang tên `SportFields-W6-Operations`.*
>
> * **1. Custom Metric - Đo lường trải nghiệm thực tế**:
>   * *Thay vì chỉ đo CPU hay Network rỗng, chúng em đã chủ động viết mã nguồn để ứng dụng tự phát hành một **Custom Metric** mang tên `ImageResizeLatencyMs` trong namespace `SportFields`. Metric này đo chính xác thời gian xử lý ảnh của hệ thống. Trong dữ liệu chứng minh, hệ thống ghi nhận một điểm latency thực tế là **123 ms**, cho thấy pipeline xử lý ảnh cực kỳ tối ưu.*
>
> * **2. CloudWatch Agent - Bẻ gãy giới hạn giám sát RAM**:
>   * *Mặc định, AWS không thể đo dung lượng Memory (RAM) sử dụng của EC2 do rào cản ảo hóa. Nhóm chúng em đã cài đặt thành công **CloudWatch Agent** bên trong backend instance `i-02a68b3f2f76cab6c` thuộc Auto Scaling Group `sportfields-asg-dev` để đẩy chỉ số `mem_used_percent` về CloudWatch.*
>
> * **3. Cấu hình Alarm chuẩn chỉ**:
>   * *Chúng em cấu hình cảnh báo `SportFields-ImageResizeLatency-High` dựa trên custom metric latency. Trạng thái Alarm được hiển thị rõ ràng ở mức **`OK`** (hoặc `ALARM` khi test tải), chứng minh metric có luồng dữ liệu sống (live datapoints) đổ về liên tục chứ không bị lỗi `INSUFFICIENT_DATA` thường gặp.*
>
> * **4. Khai thác sức mạnh CloudWatch Logs Insights**:
>   * *Khi hệ thống gặp sự cố, việc tìm kiếm log thủ công rất mất thời gian. Nhóm đã lập trình sẵn 2 Saved Queries cực kỳ hữu ích:*
>     * Query 1: `SportFields-Lambda-Errors-Analysis` giúp lọc và phân tích lỗi trên toàn bộ các Lambda (CostGuard, SecurityGuard, ImageResizer) trong tích tắc.
>     * Query 2: `SportFields-CostGuard-Actions` giúp thống kê nhanh toàn bộ hoạt động dừng tài nguyên bảo vệ tài khoản.*
>
> *Hệ thống giám sát này giúp chúng em chủ động 100% trước mọi biến động hiệu năng của SportFields."*

---

### 📝 Checklist Demo Live cho MH-OBS:
1.  [ ] **Bước 1**: Mở **CloudWatch -> Dashboards**, chọn `SportFields-W6-Operations`. Chỉ ra các widget: Memory Agent, custom metric latency và Alarm trạng thái `OK`.
2.  [ ] **Bước 2**: Mở **CloudWatch -> Logs Insights**.
3.  [ ] **Bước 3**: Nhấn vào nút **`Queries`** bên phải, chọn query `SportFields-Lambda-Errors-Analysis`.
4.  [ ] **Bước 4**: Nhấn **`Run query`** để hiển thị kết quả phân tích log sống động trước mặt thầy cô.

---

## 🛡️ PHẦN 7: MH-SEC — SELF-HEALING SECURITY GUARD (TỰ CHỮA LÀNH BẢO BẬT)
* **Mục tiêu**: Chứng minh khả năng tự phát hiện sai sót cấu hình bảo mật và lập tức tự sửa chữa (Self-Healing) trong vòng vài giây mà không cần con người can thiệp.
* **Người trình bày**: Kỹ sư Bảo mật / SecurityGuard Owner.

```mermaid
sequenceDiagram
    participant Admin as Developer (Lỗi cấu hình SSH công cộng)
    participant SG as Security Group (sg-00ed6354de07d8ad3)
    participant Trail as CloudTrail (Ghi nhận API call)
    participant EB as EventBridge Rule (sportfields-securityguard-ssh)
    participant Lambda as SecurityGuard Lambda (sportfields-security-guard)

    Admin->>SG: Mở SSH port 22 cho 0.0.0.0/0
    Trail-->>EB: Bắn sự kiện AuthorizeSecurityGroupIngress
    EB->>Lambda: Trigger khẩn cấp
    Lambda->>SG: Gọi API RevokeSecurityGroupIngress
    SG-->>Lambda: Xóa bỏ rule công cộng thành công (Remediated)
```

### **Kịch bản nói (Speaker Notes):**
> *"Kính thưa thầy cô, bảo mật luôn là ưu tiên tối thượng của SportFields. Tại phần **MH-SEC — Self-Healing Security Guard**, chúng em xin trình bày một cơ chế tự phòng ngự vô cùng thông minh.*
>
> *Một trong những rủi ro bảo mật lớn nhất là lập trình viên vô tình mở **cổng SSH port 22 công cộng (`0.0.0.0/0`)** ra Internet, khiến server dễ dàng bị tấn công brute-force. Nhóm chúng em đã xây dựng một cơ chế tự chữa lành khẩn cấp như sau:*
>
> * **1. Kịch bản tự chữa lành (Self-Healing Loop)**:
>   * *Chúng em cấu hình EventBridge Rule `sportfields-securityguard-ssh` liên tục lắng nghe sự kiện từ CloudTrail. Ngay khi có ai đó thực hiện lệnh mở SSH công cộng (`AuthorizeSecurityGroupIngress`), EventBridge sẽ trigger ngay lập tức hàm Lambda `sportfields-security-guard`.*
>   * *Hàm Lambda sử dụng Custom IAM Role bảo mật cao (chỉ có quyền Describe và Revoke), lập tức thực thi API **`RevokeSecurityGroupIngress`** để xóa bỏ luật mở cổng nguy hiểm này.*
>
> * **2. Minh chứng thực tế qua Audit Trail**:
>   * *Trong ca thử nghiệm thực tế trên Security Group `sg-00ed6354de07d8ad3`:*
>     * *Bước 1: Chúng em cố tình thêm luật cho phép SSH từ `0.0.0.0/0`.*
>     * *Bước 2: Hệ thống tự phát hiện và kích hoạt Lambda xử lý.*
>     * *Bước 3: Chỉ trong **dưới 15 giây**, luật vi phạm đã bị xóa sạch hoàn toàn khỏi Security Group.*
>     * *Bước 4: Chúng em truy xuất **CloudTrail** chụp lại bằng chứng sự kiện `RevokeSecurityGroupIngress` được thực thi tự động bởi IAM Role của Lambda `sportfields-security-guard` vào lúc `22:40:22` ngày hôm qua.*
>
> * **3. Các lớp phòng ngự chủ động (Preventive Controls)**:
>   * *Bên cạnh luồng tự chữa lành (reactive), chúng em còn bật các tính năng phòng ngự chủ động mạnh mẽ:*
>     * **S3 Block Public Access** bật ở cấp tài khoản để ngăn chặn triệt để rò rỉ dữ liệu lưu trữ.
>     * **Amazon GuardDuty** hoạt động liên tục để phát hiện sớm các nguy cơ tấn công hạ tầng.
>     * **KMS Customer Managed Key (CMK)** với tính năng tự động xoay vòng khóa định kỳ để mã hóa dữ liệu nhạy cảm.*
>
> * **4. Tuyên bố về Chi Phí và Bảo Mật (Security-Cost Balance ADR)**:
>   * *Chúng em xin nhấn mạnh: Việc dùng luồng Serverless EventBridge + Lambda thay vì mua các appliance bảo mật nặng nề giúp nhóm đạt được mục tiêu bảo mật tối đa với **chi phí thực tế xấp xỉ 0 USD**, hoàn toàn phù hợp với tinh thần FinOps tối ưu hóa của tuần này."*

---

### 📝 Checklist Demo Live cho MH-SEC:
1.  [ ] **Bước 1**: Mở **EC2 -> Security Groups**, chọn Security Group của backend app (`sg-00ed6354de07d8ad3`).
2.  [ ] **Bước 2**: Nhấn Edit Inbound Rules, thêm một dòng cho phép **SSH (Port 22) từ Anywhere-IPv4 (`0.0.0.0/0`)** và nhấn Save.
3.  [ ] **Bước 3**: Yêu cầu thầy cô đếm ngược **15 giây**. Bấm refresh liên tục trên màn hình Security Group.
4.  [ ] **Bước 4**: Chỉ cho thầy cô thấy luật SSH vừa tạo **đã tự động biến mất hoàn toàn** mà không cần thao tác tay.
5.  [ ] **Bước 5**: Mở **CloudWatch Logs** của `sportfields-security-guard` Lambda hiển thị log revoke thành công để kết thúc màn demo ấn tượng!

---

## 📝 PHẦN 8: TÓM TẮT THÔNG SỐ VÀ CHECKLIST TRÌNH BÀY LIVE
Khi chạy slide hoặc thao tác Console trực tiếp để chứng minh cho hội đồng, hãy chuẩn bị sẵn các thông tin sau:

1.  **Checklist các tab trình duyệt cần mở sẵn**:
    *   [ ] **AWS Billing Console -> Cost Allocation Tags**: Cho thầy cô thấy các tag `Application`, `CostCenter`, `Environment`, `Owner` đang ở trạng thái **Active**.
    *   [ ] **AWS Cost Explorer**: Chọn filter `Tag: Application = SportFields` để hiển thị biểu đồ cột chi phí phân bổ chuẩn xác.
    *   [ ] **AWS Budgets**: Hiển thị Budget **SportFields-W6-Daily-Budget** đang hoạt động tốt với Limit $150.
    *   [ ] **CloudWatch Dashboard**: Tab dashboard `SportFields-W6-Operations`.
    *   [ ] **EC2 Security Group**: Tab cấu hình inbound rule của Security Group `sg-00ed6354de07d8ad3`.
2.  **Thông số cốt lõi cần nhớ**:
    *   **Ngưỡng Budget**: `$150.00 / ngày` (AWS Academy limit).
    *   **Đối tượng EC2 Victim**: `i-081c1fd197fa38bce` (Dùng để demo stop EC2 thiếu tag `keep=true`).
    *   **Đối tượng Security Group**: `sg-00ed6354de07d8ad3` (Dùng để demo xóa SSH Port 22 public).

---

## ❓ PHẦN 9: CÂU HỎI PHẢN BIỆN THƯỜNG GẶP (Q&A PREPARATION) & CÁCH TRẢ LỜI ĐẠT ĐIỂM TỐI ĐA

### **Câu 1 (Hỏi về Tagging Strategy):**
> **Ban giám khảo:** *"Tại sao các em lại chọn đúng 4 tag keys này (`Owner`, `Environment`, `CostCenter`, `Application`)? Tại sao không dùng nhiều hơn hoặc ít hơn?"*

*   **Cách trả lời ghi điểm:**
    > *"Thưa thầy cô, đây là bộ khung tag cốt lõi tuân thủ đúng **AWS Tagging Best Practices** cho các hệ thống doanh nghiệp (Enterprise-ready). Chúng em chọn bộ 4 tag này vì nó bao phủ toàn diện 3 khía cạnh quản trị cốt lõi:*
    > 1.  **Ownership (Con người):** Tag `Owner` xác định rõ cá nhân/nhóm chịu trách nhiệm vận hành để xử lý sự cố.
    > 2.  **Financial (Tài chính):** Tag `CostCenter` giúp phòng tài chính phân bổ chi phí về đúng quỹ đầu tư (ở đây là quỹ training/dev).
    > 3.  **Technical (Kỹ thuật):** Tag `Application` và `Environment` giúp phân định rạch ròi chi phí giữa các dự án khác nhau và giữa môi trường chạy thử (dev) với chạy thật (production).
    > *Nếu dùng ít hơn (ví dụ chỉ dùng tag Name), chúng em sẽ không thể phân tích sâu chi phí theo phòng ban. Nếu dùng nhiều hơn sẽ gây ra tình trạng **Over-engineering** (quá tải cấu hình) và khó duy trì kỷ luật gán nhãn cho các kỹ sư lập trình trong dự án."*

### **Câu 2 (Hỏi về Cost Allocation Delay):**
> **Ban giám khảo:** *"Từ lúc các em gán tag lên EC2/RDS cho đến lúc chi phí của nó thực sự hiển thị trên biểu đồ Cost Explorer là bao lâu? Nếu có độ trễ thì xử lý thế nào?"*

*   **Cách trả lời ghi điểm:**
    > *"Thưa thầy cô, đây là một điểm thực tế cực kỳ quan trọng. Trên AWS, sau khi chúng em gán tag và bấm kích hoạt trong Billing Console, AWS cần từ **24 đến 48 giờ** để xử lý và phân bổ dữ liệu billing trước khi nó hiển thị trên Cost Explorer. Do đó, nhóm đã hoàn tất cấu hình này sớm trước 2 ngày so với buổi trình bày để dữ liệu hiển thị hoàn hảo.*
    > *Trong trường hợp hệ thống scale khẩn cấp và chúng em cần kiểm tra tag của tài nguyên ngay lập tức theo thời gian thực (real-time) mà không thể đợi Cost Explorer, nhóm sử dụng **AWS CLI hoặc SDK** để query trực tiếp qua API `Resource Groups Tagging API` nhằm kiểm tra tính tuân thủ tagging của toàn bộ tài khoản ngay lập tức."*

### **Câu 3 (Hỏi về Sự khác biệt giữa Budget và Anomaly Detection):**
> **Ban giám khảo:** *"AWS Budgets và AWS Cost Anomaly Detection khác nhau ở điểm nào? Tại sao phải bật cả hai dịch vụ này?"*

*   **Cách trả lời ghi điểm:**
    > *"Thưa thầy cô, đây là hai công cụ bổ trợ đắc lực cho nhau ở hai góc nhìn khác nhau:*
    > *   **AWS Budgets là giám sát theo Ngưỡng Tĩnh (Static Guard):** Nó chỉ quan tâm đến việc tổng chi tiêu thực tế hoặc dự báo của chúng em có vượt qua một con số định sẵn (ví dụ `$150`) hay không. Nó không quan tâm chi phí tăng nhanh hay chậm.
    > *   **AWS Cost Anomaly Detection là giám sát theo Mô Hình Động (Dynamic Guard):** Dịch vụ này sử dụng thuật toán **Machine Learning** để học thói quen chi tiêu hàng ngày. Ví dụ: Bình thường EC2 chỉ tốn $2/ngày, đột ngột hôm nay tăng vọt lên $15/ngày (dù chưa hề vượt budget $150), thuật toán ML sẽ lập tức phát hiện đây là điểm bất thường (anomaly) và gửi cảnh báo ngay trong ngày.
    > *Việc bật cả hai giúp nhóm vừa kiểm soát được trần chi phí tối đa ($150), vừa phát hiện sớm các lỗi rò rỉ tài nguyên (như vòng lặp vô hạn hoặc bị tấn công DDoS làm phình to traffic) ngay lập tức để xử lý thay vì đợi đến cuối tháng."*

### **Câu 4 (Hỏi về Tối ưu chi phí NAT Gateway):**
> **Ban giám khảo:** *"NAT Gateway chiếm vị trí thứ 2 trong cost drivers của các em. Phí NAT rất đắt đỏ khi dữ liệu truyền qua lớn ($0.045/GB). Nếu hệ thống thực tế scale up, các em làm thế nào để giảm thiểu tối đa chi phí NAT này?"*

*   **Cách trả lời ghi điểm:**
    > *"Dạ thưa thầy cô, đây là bài toán tối ưu chi phí hạ tầng rất điển hình. Khi hệ thống scale up, nhóm sẽ áp dụng các giải pháp kiến trúc sau:*
    > 1.  **Sử dụng S3 VPC Gateway Endpoint (Miễn phí):** Dữ liệu truyền tải giữa EC2/Lambda và S3 là lớn nhất (do lưu trữ hình ảnh sân bóng). Việc dùng Gateway Endpoint giúp bypass NAT Gateway 100%, dữ liệu đi nội bộ và hoàn toàn miễn phí.
    > 2.  **Sử dụng Interface Endpoints (AWS PrivateLink):** Cho các dịch vụ AWS khác như CloudWatch, ECR, SSM để giữ traffic nội bộ thay vì đi vòng ra Internet qua NAT.
    > 3.  **Hạn chế Internet outbound không cần thiết:** Thiết lập Security Group và Network Firewall chặt chẽ để chỉ cho phép traffic đi ra Internet khi thực sự cần thiết (gọi Stripe API hoặc Google OAuth API), hạn chế việc download rác hoặc update hệ điều hành không định kỳ."*

### **Câu 5 (Hỏi về Stop vs. Terminate Trade-off):**
> **Ban giám khảo:** *"Tại sao hàm Lambda CostGuard của các em chỉ gọi lệnh STOP tài nguyên chứ không TERMINATE (xóa bỏ) để giải phóng hoàn toàn chi phí? Ở trạng thái STOPPED, chúng ta vẫn phải trả những chi phí nào?"*

*   **Cách trả lời ghi điểm:**
    > *"Thưa thầy cô, đây là một quyết định cân đối thiết kế (**Architecture Trade-off**) có chủ đích của nhóm:*
    > *   *Chúng em chọn lệnh **Stop** thay vì **Terminate** để bảo vệ công sức phát triển của đội ngũ lập trình (Developer). Môi trường Dev chứa rất nhiều cấu hình, mã nguồn, và dữ liệu thử nghiệm. Nếu Terminate (xóa sổ), chúng em sẽ mất rất nhiều thời gian để rebuild lại từ đầu.*
    > *   *Về mặt chi phí: Khi ở trạng thái **Stopped**, EC2 và RDS **ngừng bị tính phí compute (vCPU, RAM)** — vốn chiếm đến 90% chi phí chạy máy. Chúng ta **chỉ phải trả phí lưu trữ (storage) ổ đĩa EBS và RDS storage**.*
    > *   *Do nhóm đã tối ưu dung lượng ổ đĩa ở mức tối thiểu (EBS EC2 8GB, RDS storage 20GB gp3), tổng chi phí lưu trữ nhàn rỗi này cực kỳ nhỏ, chỉ khoảng **$2.8/tháng**, hoàn toàn xứng đáng để đổi lấy sự an toàn và tốc độ phát triển của dự án."*

### **Câu 6 (Hỏi về Lách luật Tagging & Cơ chế Circuit Breaker):**
> **Ban giám khảo:** *"Nếu một lập trình viên cố tình lách luật bằng cách gán tag `keep=true` bừa bãi cho tất cả các resource nháp khiến chi phí tăng vọt và có nguy cơ vượt trần $150, hệ thống có tự vệ được không?"*

*   **Cách trả lời ghi điểm:**
    > *"Thưa thầy cô, nhóm đã thiết lập một **Cơ chế Ngắt mạch khẩn cấp (Circuit Breaker)** để phòng ngừa chính xác kịch bản này:*
    > *   *Khi AWS Budget phát hiện tổng chi dùng thực tế hoặc dự báo chạm mốc **80% hạn mức ($120)**, nó sẽ kích hoạt thông báo khẩn qua SNS tới Lambda.*
    > *   *Lúc này Lambda sẽ được chạy ở chế độ **Emergency Mode (Ngắt Khẩn Cấp)**: Nó sẽ bỏ qua hoàn toàn tag `keep=true` và thực thi lệnh **dừng khẩn cấp toàn bộ các instance EC2 và RDS không thuộc danh sách White-list hệ thống** (chỉ giữ lại duy nhất mạng VPC và các endpoint cốt lõi). Cơ chế này giúp đảm bảo tài khoản AWS Academy không bao giờ bị khóa do vượt trần $150 dưới bất kỳ lý do gì."*

### **Câu 7 (Hỏi về Quyền hạn tối thiểu của IAM Role):**
> **Ban giám khảo:** *"Các em cấu hình quyền hạn cho IAM Role của CostGuard Lambda như thế nào? Có rủi ro bảo mật gì nếu hacker chiếm được quyền của IAM Role này không?"*

*   **Cách trả lời ghi điểm:**
    > *"Thưa thầy cô, nhóm tuân thủ tuyệt đối nguyên tắc **Least-Privilege (Quyền tối thiểu)**:*
    > *   *IAM Role của CostGuard Lambda chỉ có duy nhất các quyền: Read-only để kiểm tra trạng thái (`DescribeInstances`, `DescribeDBInstances`) và quyền dừng hoạt động (`StopInstances`, `StopDBInstances`).*
    > *   *Chúng em **tuyệt đối không cấp quyền xóa** (`Delete*`, `Terminate*`) hay quyền cấu hình mạng, IAM.*
    > *   *Do đó, ngay cả trong trường hợp xấu nhất khi hacker chiếm được quyền của IAM Role này, chúng cũng **không thể đánh cắp dữ liệu, không thể xóa hạ tầng, và không thể tạo thêm máy ảo đào coin**. Thiệt hại tối đa chỉ là làm dừng các instance dev đang chạy, giảm thiểu rủi ro bảo mật về mức bằng 0."*

### **Câu 8 (Hỏi về Custom App Metrics vs AWS Default Metrics):**
> **Ban giám khảo:** *"Tại sao các em cần tạo custom metric `ImageResizeLatencyMs` trong khi CloudWatch đã có sẵn các metric như CPU, Network In/Out của EC2? Sự khác biệt cốt lõi là gì?"*

*   **Cách trả lời ghi điểm:**
    > *"Thưa thầy cô, AWS Default Metrics chỉ quan tâm đến hạ tầng phần cứng ở tầng ảo hóa. Chúng hoàn toàn không hiểu được logic của ứng dụng.*
    > *Ví dụ, nếu CPU vẫn ở mức 10% nhưng luồng resize ảnh bị nghẽn (do lỗi code hoặc API bên thứ ba) khiến người dùng phải đợi tới 10 giây thay vì 123 ms, default metric sẽ báo hệ thống bình thường. Việc tự phát hành custom metric `ImageResizeLatencyMs` giúp chúng em đo lường trực tiếp trải nghiệm người dùng cuối ở tầng application, phát hiện lỗi nghẽn logic ngay lập tức trước khi nó gây ức chế cho khách hàng."*

### **Câu 9 (Hỏi về CloudWatch Agent & Memory Metric):**
> **Ban giám khảo:** *"Tại sao CloudWatch không tự động thu thập Memory (RAM) của EC2 mà các em phải cài thêm CloudWatch Agent? Việc cài đặt này ảnh hưởng gì đến chi phí và hiệu năng?"*

*   **Cách trả lời ghi điểm:**
    > *"Thưa thầy cô, ở mức độ ảo hóa (hypervisor), AWS chỉ nhìn thấy tài nguyên CPU, Disk I/O và Network đi vào/ra của máy ảo EC2. RAM là tài nguyên nằm sâu bên trong Hệ điều hành khách (Guest OS) mà AWS hypervisor không có quyền đọc để đảm bảo tính riêng tư và bảo mật dữ liệu của khách hàng.*
    > *Do đó, nhóm bắt buộc phải cài đặt **CloudWatch Agent** bên trong máy ảo EC2 để Agent lấy chỉ số RAM (`mem_used_percent`) và publish lên CloudWatch. Về chi phí, việc đẩy metric này là cực kỳ rẻ (~$0.30/tháng), trong khi RAM là chỉ số sinh tử để tránh lỗi Out-of-Memory làm crash ứng dụng Node.js phát triển."*

### **Câu 10 (Hỏi về Logs Insights vs Simple Log Search):**
> **Ban giám khảo:** *"Các em đã tạo các saved query trong CloudWatch Logs Insights làm gì? Nó khác gì với việc vào CloudWatch Logs và gõ ô tìm kiếm thông thường?"*

*   **Cách trả lời ghi điểm:**
    > *"Thưa thầy cô, CloudWatch Logs Search thông thường chỉ là tìm kiếm chuỗi thô rất chậm và khó lọc khi log phình to.*
    > *Với **CloudWatch Logs Insights**, chúng em viết truy vấn có cấu trúc (gần giống SQL) để phân tích log thời gian thực:*
    > 1.  *Saved query `SportFields-Lambda-Errors-Analysis` giúp gộp log từ nhiều nguồn (CostGuard, SecurityGuard, ImageResizer Lambda) để lọc ra các lỗi critical, tính toán tần suất lỗi theo phút, giúp debug nhanh nguyên nhân (root cause).*
    > 2.  *Saved query `SportFields-CostGuard-Actions` giúp ban quản trị thống kê nhanh số lượng tài nguyên đã bị tắt tự động trong ngày để báo cáo hiệu quả FinOps."*

### **Câu 11 (Hỏi về Event-Driven Security vs Periodic Scanner):**
> **Ban giám khảo:** *"Tại sao các em dùng luồng Event-Driven qua CloudTrail + EventBridge để tự chữa lành (Self-Healing) Security Group thay vì dùng một con cron-job quét định kỳ mỗi 5 phút?"*

*   **Cách trả lời ghi điểm:**
    > *"Thưa thầy cô, đây là bài toán về **Tốc độ phản ứng** và **Tối ưu chi phí**:*
    > 1.  **Tốc độ phản ứng**: *Nếu dùng cron-job quét mỗi 5 phút, hacker sẽ có một cửa sổ thời gian (window of vulnerability) lên đến 5 phút để xâm nhập qua cổng SSH public. Với cơ chế Event-Driven: Ngay khi có API call `AuthorizeSecurityGroupIngress`, CloudTrail sẽ bắn sự kiện và kích hoạt Lambda xử lý trong **dưới 15 giây**, giảm thiểu rủi ro xuống gần bằng 0.*
    > 2.  **Tối ưu chi phí**: *Cron-job đòi hỏi phải duy trì một compute resource chạy liên tục 24/7 để kiểm tra định kỳ (tốn phí duy trì). Cơ chế Event-Driven của chúng em hoàn toàn là **Serverless**: Chỉ khi nào có sự kiện thay đổi SG thì hệ thống mới chạy và chỉ tính phí Lambda trong vài mili-giây, chi phí thực tế xấp xỉ 0 USD!"*

### **Câu 12 (Hỏi về S3 Block Public Access & GuardDuty):**
> **Ban giám khảo:** *"Ngoài việc tự chữa lành tự động (reactive control), các em có những biện pháp phòng ngừa chủ động (preventive controls) nào khác cho tầng Security?"*

*   **Cách trả lời ghi điểm:**
    > *"Thưa thầy cô, nhóm thiết lập các lớp phòng ngự chủ động rất vững chắc:*
    > 1.  **S3 Block Public Access (Cấp Account)**: *Khóa cứng toàn bộ quyền public vào S3 ở cấp độ cao nhất. Dù cho một developer có vô tình cấu hình sai bucket policy thành public, cơ chế Block Public Access của AWS vẫn đè lên và chặn đứng rò rỉ dữ liệu (preventive control miễn phí 100%).*
    > 2.  **KMS Customer Managed Key (CMK) với Auto Rotation**: *Mã hóa toàn bộ dữ liệu nhạy cảm bằng Key riêng biệt do nhóm kiểm soát, tự động xoay vòng key để chống brute-force.*
    > 3.  **Amazon GuardDuty**: *Bật công cụ phát hiện đe dọa thông minh để liên tục quét log (VPC Flow Logs, CloudTrail Logs), tự động cảnh báo các hành vi đáng ngờ như scan port, dò mật khẩu SSH hay tài khoản IAM bị rò rỉ."*


