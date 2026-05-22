# W6 Evidence Pack

## Cover

| | |
|---|---|
| **Group ID** | Nhóm 14 |
| **Thành viên** | Điền danh sách thành viên nhóm khi nộp |
| **Link repo** | https://github.com/anons2003/sportfields |
| **Evidence Pack tuần trước** | Điền link W5 Evidence Pack hoặc commit W5 khi nộp |
| **Commit W6** | Điền commit hash cuối cùng khi nộp |

**AWS Account:** `602247541590`  
**Region:** `us-east-1`  
**Domain:** `topjob.id.vn`  
**Hosted Zone:** `Z041925030KHQ8WM2ZYLQ`  
**Frontend:** `https://app.topjob.id.vn`  
**API:** `https://api.topjob.id.vn`  
**Assets:** `https://assets.topjob.id.vn`  
**VPC:** `vpc-026f87cebca24e5bc`

---

## Project Recap — SportFields

SportFields là nền tảng đặt sân bóng đá trực tuyến. Người dùng có thể xem danh sách sân, xem chi tiết sân, đặt lịch và đánh giá sân. Chủ sân có thể quản lý sân/subfield. Admin có thể theo dõi dữ liệu và trạng thái vận hành của hệ thống.

W6 tiếp tục từ các quyết định W1-W5: kiến trúc web 3-tier, backend/data tier private, IAM và S3 controls, PostgreSQL trên RDS, Lambda xử lý ảnh, ALB + Auto Scaling cho backend compute, và automation cho security/cost. W6 không chứng minh lại toàn bộ feature sản phẩm; W6 chứng minh workload đã deploy có khả năng quan sát, quy chi phí bằng tag, tự kiểm soát chi phí, và tự sửa một lỗi cấu hình bảo mật.

---

## Kiến Trúc Tổng Thể W6 — Nhóm 14

![W6 actual architecture](../W6/evidence/00-w6-actual-architecture.png)

W6 actual architecture gồm Route 53, ACM, CloudFront/S3 frontend, ALB, ASG/EC2 backend, RDS PostgreSQL, S3 assets, Image Resizer Lambda, CostGuard Lambda, SecurityGuard Lambda, EventBridge, CloudWatch, Budgets/SNS và CloudTrail.

| Layer | Triển khai W6 |
|---|---|
| DNS/TLS | Route 53 hosted zone `topjob.id.vn`, ACM wildcard certificate `*.topjob.id.vn` |
| Frontend | CloudFront distribution `E31QVNP2945UGL` -> private S3 frontend bucket |
| API edge | `api.topjob.id.vn` -> Application Load Balancer |
| Backend compute | Auto Scaling Group `sportfields-asg-dev`, desired capacity `1`, instance `i-02a68b3f2f76cab6c` |
| Data | RDS PostgreSQL `sportfields-dev`, encrypted, backup retention 7 days, Single-AZ |
| Assets | S3 buckets + CloudFront/assets domain; image resize Lambda `sportfields-image-resizer` |
| Config | SSM Parameter Store `/sportfields/dev/backend/env` |
| Cost control | Lambda `sportfields-cost-guard`, EventBridge daily rule, Budget/SNS path |
| Security guard | Lambda `sportfields-security-guard`, EventBridge rule cho public SSH remediation |
| Observability | CloudWatch dashboard, alarms, Logs Insights saved queries, CWAgent memory metric |
| Audit | CloudTrail events cho `StopInstances` và `RevokeSecurityGroupIngress` |

Lựa chọn cost-aware của W6: ASG giữ desired capacity 1, RDS dùng Single-AZ, xử lý ảnh dùng Lambda serverless, và không có OpenSearch domain active ở trạng thái cuối. Nếu Cost Explorer còn hiện OpenSearch, đó là historical cost driver; W6 actual state đã loại bỏ OpenSearch để giữ chi phí dưới USD 150.

---

## Application Carry-Forward Verification

Mục này chứng minh ứng dụng SportFields vẫn chạy sau khi thêm các lớp W6: CostGuard, SecurityGuard, CloudWatch dashboard/alarms, tagging và Budget.

### 1. Frontend chạy qua CloudFront custom domain

![Frontend app custom domain](../W6/evidence/app-frontend-topjob.png)

```
URL: https://app.topjob.id.vn
Expected: SportFields frontend loads successfully
CloudFront distribution: E31QVNP2945UGL
```

### 2. API health chạy qua custom domain

![API health custom domain](../W6/evidence/app-api-health.png)

```bash
curl -i https://api.topjob.id.vn/health
# HTTP/2 200
```

### 3. API đọc được dữ liệu từ database

![API fields data](../W6/evidence/app-api-fields.png)

```bash
curl -i https://api.topjob.id.vn/api/fields
# HTTP/2 200
# Response contains SportFields field data from backend/database path
```

### 4. ALB target group healthy

![ALB target group healthy](../W6/evidence/app-alb-target-healthy.png)

```
ASG:      sportfields-asg-dev
Instance: i-02a68b3f2f76cab6c
State:    healthy
```

---

## MH-COST-V — Cost Visibility & Attribution

**Mục tiêu:** chứng minh nhóm biết account đang tiêu gì, tiêu vào workload nào, và có thể group/filter chi phí bằng tags.

### 1. Tagging Strategy

| Tag key | Giá trị W6 | Quy tắc |
|---|---|---|
| `Owner` | `lkdung0612@gmail.com` | Một người chịu trách nhiệm, viết hoa nhất quán |
| `Environment` | `dev` | Chỉ dùng lowercase `dev` |
| `CostCenter` | `Gx` | Cost center của nhóm để filter/group trong Cost Explorer |
| `Application` | `SportFields` | Một giá trị thống nhất cho toàn bộ workload |
| `Project` | `W6-OperationsHardening` | Nhóm riêng cho evidence W6 |
| `ManagedBy` | `terraform` hoặc `manual-w6` | Phân biệt resource do IaC hay tạo thủ công |
| `keep` | `true` khi resource không được CostGuard stop | Dev compute thiếu `keep=true` có thể bị CostGuard dừng |

Enforcement trong account thật:

- Required tags được đưa vào Terraform variables/modules và apply cho mọi resource hỗ trợ tag.
- Tag Editor hoặc AWS Config có thể dùng để phát hiện resource thiếu tag.
- `keep=true` chỉ dùng cho compute cần chạy thật sự.
- Business tags phải được activate trong Billing để Cost Explorer group/filter được.

### 2. Resource Tags

![EC2 tags](../W6/evidence/cost-v-ec2-tags.png)

EC2 backend instance được gắn các tag bắt buộc để quy chi phí và để CostGuard biết instance nào cần giữ chạy.

![ASG tags](../W6/evidence/cost-v-asg-tags.png)

ASG `sportfields-asg-dev` có tag `Application`, `Environment`, `Owner`, `CostCenter`, `keep` và propagate tags cho instance mới.

![RDS tags](../W6/evidence/cost-v-rds-tags.png)

RDS `sportfields-dev` là billable data resource nên được gắn tag theo cùng tagging strategy.

![S3 tags](../W6/evidence/cost-v-s3-tags.png)

Frontend/artifact/assets buckets được gắn tag để chi phí storage và request có thể quy về SportFields.

![CostGuard Lambda tags](../W6/evidence/sportfields-cost-guard.png)

Lambda `sportfields-cost-guard` được gắn tag theo cùng strategy để quy chi phí phần cost automation về SportFields.

![SecurityGuard Lambda tags](../W6/evidence/sportfields-security-guard.png)

Lambda `sportfields-security-guard` được gắn tag theo cùng strategy để quy chi phí phần security automation về SportFields.

![Image Resizer Lambda tags](../W6/evidence/sportfields-image-resizer.png)

Lambda `sportfields-image-resizer` được gắn tag theo cùng strategy để quy chi phí pipeline xử lý ảnh về SportFields.

### 3. Cost Allocation Tags Activation Limitation

Trong W6 participant account `602247541590`, trang **Billing and Cost Management -> Cost allocation tags** báo `Access Denied` với nội dung cost allocation tags được quản lý ở payer account level. Vì vậy nhóm không thể tự activate các user-defined tags `Owner`, `Environment`, `CostCenter`, `Application` trong member account này.

Phần nhóm kiểm soát được đã được thực hiện đầy đủ: các billable resources chính được gắn tagging strategy nhất quán, Budget daily USD 150 được cấu hình, và Cost Explorer được dùng theo service breakdown để theo dõi tổng chi phí. Việc Cost Explorer không group được theo `Application`/`CostCenter` là limitation quyền Billing của workshop account, không phải do thiếu tag trên resource.

### 4. Budget Và Cost Explorer

![Daily budget 150](../W6/evidence/cost-v-budget-daily-150.png)

```
Budget name: SportFields-daily-150
Period:      Daily
Limit:       USD 150
Purpose:     Hard guardrail for W6 account cost cap
```

![Cost Explorer by service](../W6/evidence/cost-v-cost-explorer-service.png)

Cost Explorer được dùng để xem chi phí theo service và xác định top cost drivers của account trong tuần W6.

![Cost Explorer by tag](../W6/evidence/cost-v-cost-explorer-tag.png)

Cost Explorer trong tài khoản workshop hiển thị phân nhóm theo Tag hệ thống `aws:createdBy` (là tag duy nhất được Payer Account kích hoạt sẵn). Do giới hạn phân quyền kích hoạt User-Defined Cost Allocation Tags (Access Denied ở mục Billing), nhóm không thể nhóm theo `Application=SportFields` hay `CostCenter=Gx` trực tiếp trên biểu đồ này. Tuy nhiên, toàn bộ tài nguyên cốt lõi (EC2, RDS, ASG, S3) đã được gắn thẻ nhất quán như chứng minh ở phần 2 để sẵn sàng cho việc phân bổ chi phí khi quyền Payer Account được kích hoạt.

### 5. Baseline Cost Breakdown

![Cost cap total spend](../W6/evidence/cost-v-total-spend-under-150.png)

| Rank | Cost driver | Chi phí ước tính | Nhận xét/action |
|---:|---|---:|---|
| 1 | **Amazon RDS PostgreSQL** | ~$15.00 | Database chạy liên tục phục vụ backend SportFields (lưu trữ booking, payments, users). RDS tính phí theo instance hour, storage và backup. Tối ưu: Dùng **Single-AZ** cho demo, chọn instance nhỏ `db.t3.micro`/`db.t4g.micro`, storage GP3 20GB và gắn tag `keep=true` để tránh CostGuard tự động stop. |
| 2 | **NAT Gateway** | ~$10.00 | EC2 trong private subnet cần outbound Internet để cập nhật package hoặc gọi API bên ngoài (Stripe, Google). NAT Gateway tính phí theo giờ chạy và data processed. Tối ưu: Chỉ chạy **1 NAT Gateway** duy nhất cho toàn bộ VPC thay vì NAT per AZ. Đề xuất thêm VPC Endpoints cho S3/DynamoDB trong production để giảm traffic qua NAT. |
| 3 | **EC2 / ALB (Backend Application)** | ~$4.00 | Host backend Node.js. EC2 tính theo instance hour, ALB tính theo giờ chạy và LCU. Tối ưu: Chạy sau Application Load Balancer với Auto Scaling Group (ASG) cấu hình mong muốn `desired=1` và tối thiểu `min=1`, giúp tối ưu chi phí trong lúc demo mà vẫn giữ khả năng tự động khôi phục (auto-healing). |


> [!NOTE]
> **Giải trình quan trọng về dịch vụ OpenSearch:** 
> Amazon OpenSearch Service có thể xuất hiện trong biểu đồ lịch sử chi phí (historical cost) của Cost Explorer. Nhóm xin làm rõ: **OpenSearch hoàn toàn không phải là dịch vụ do nhóm khởi tạo, không được sử dụng và không liên quan đến kiến trúc ứng dụng SportFields** trong dự án tuần này. Đây là phần chi phí tồn dư lịch sử của các bài lab trước đó (hoặc từ người dùng trước trên tài khoản Sandbox dùng chung của AWS Academy). 
> 
> Trong trạng thái hoạt động cuối cùng của W6, nhóm hoàn toàn không kích hoạt hay duy trì bất kỳ tài nguyên OpenSearch hay EKS nào. Kiến trúc SportFields đã loại bỏ các thành phần tốn kém này, chỉ tập trung tối ưu hóa các dịch vụ cốt lõi (RDS Single-AZ, EC2 chạy dưới ASG với `desired=1`, và tận dụng Serverless Lambda/EventBridge cho tự động hóa) nhằm giữ tổng chi tiêu thực tế luôn ở mức an toàn tối đa dưới USD 150.


---

## MH-COST-A — Cost Control & Action

**Mục tiêu:** chứng minh nhóm có automation hành động để kiểm soát chi phí, không chỉ gửi cảnh báo.

### 1. CostGuard Lambda

![CostGuard Lambda overview](../W6/evidence/cost-a-costguard-lambda-overview.png)

```
Function: sportfields-cost-guard
Purpose:  Stop billable dev compute missing keep=true
Target:   EC2/RDS dev resources
```

`sportfields-cost-guard` scan billable dev compute và stop resource không nên tiếp tục chạy. Rule W6 là dev compute thiếu `keep=true` có thể bị stop.

### 2. Least-Privilege IAM Role

![CostGuard IAM policy](../W6/evidence/cost-a-costguard-iam-policy.png)

IAM role của CostGuard chỉ cần quyền describe và stop EC2/RDS. Role không cần quyền terminate/delete.

### 3. EventBridge Daily Schedule

![CostGuard EventBridge schedule](../W6/evidence/cost-a-eventbridge-daily.png)

```
Rule:   sportfields-costguard-daily
Target: sportfields-cost-guard
Mode:   Daily scheduled cost control
```

### 4. Budget/SNS Path

![Budget to SNS path](../W6/evidence/cost-a-budget-sns-path.png)

Budget `SportFields-daily-150` được wire vào notification/SNS path để có cost-driven control path. Do cost data có độ trễ, demo W6 dùng scheduled run hoặc SNS test publish để chứng minh cùng Lambda path.

### 5. Demonstrated Stop Action

![CostGuard victim before](../W6/evidence/cost-a-victim-before-running.png)

Resource victim đang `running` và thiếu `keep=true`.

![CostGuard CloudWatch logs](../W6/evidence/cost-a-costguard-logs.png)

CloudWatch Logs của CostGuard cho thấy Lambda phát hiện resource không được giữ chạy và gọi stop action.

![CostGuard victim after](../W6/evidence/cost-a-victim-after-stopped.png)

Cùng resource đã chuyển sang `stopped`.

![CloudTrail StopInstances](../W6/evidence/cost-a-cloudtrail-stopinstances.png)

```
Event:    StopInstances
Resource: i-081c1fd197fa38bce
Invoker:  sportfields-cost-guard Lambda execution role
Time:     2026-05-22 13:51:16 +07:00
```

### 6. Cost Data Latency ADR

AWS cost and usage data không real-time. Budget và Cost Explorer data có thể trễ khoảng 8-24 giờ, nên cost threshold thật có thể không fire trong account workshop ngắn hạn. Với W6, production behavior vẫn được wire theo đường Budget `SportFields-daily-150` -> SNS -> CostGuard path, còn demo chứng minh cùng control path bằng EventBridge scheduled run và/hoặc SNS test publish. Cách này bảo vệ ngay khỏi dev waste và vẫn giữ cost-driven path cho account chạy lâu hơn.

---

## MH-OBS — Monitoring And Observability

**Mục tiêu:** chứng minh nhóm quan sát được app và infrastructure trước khi user báo lỗi.

### 1. CloudWatch Dashboard

![CloudWatch dashboard](../W6/evidence/obs-dashboard-overview.png)

```
Dashboard: SportFields-W6-Operations
Contains:  custom app metric, API/compute metric, RDS/data metric, CWAgent memory metric
```

Dashboard có các widget quan trọng cho W6: custom metric, metric tầng API/compute, metric tầng data, và memory metric từ CloudWatch Agent.

### 2. Custom Metric

![Custom metric ImageResizeLatencyMs](../W6/evidence/obs-custom-metric-image-resize-latency.png)

```
Namespace:  SportFields
Metric:     ImageResizeLatencyMs
Datapoint:  123 ms
```

Metric này chứng minh ứng dụng hoặc pipeline W6 publish custom metric thật, không chỉ dùng default AWS metrics.

### 3. CWAgent Memory Metric

![CWAgent memory metric](../W6/evidence/obs-cwagent-memory.png)

```
Namespace:  CWAgent
Metric:     mem_used_percent
Instance:   i-02a68b3f2f76cab6c
ASG:        sportfields-asg-dev
```

CloudWatch không thu memory theo mặc định. CWAgent được cài trên backend EC2 để publish memory metric vào namespace `CWAgent`.

### 4. CloudWatch Alarm

![CloudWatch alarm config](../W6/evidence/obs-alarm-config.png)

```
Alarm:  SportFields-ImageResizeLatency-High
State:  OK or ALARM
Action: SNS/action configured
```

![CloudWatch alarm state](../W6/evidence/obs-alarm-state-ok.png)

Alarm ở trạng thái `OK` hoặc `ALARM`, không phải `INSUFFICIENT_DATA`. Điều này chứng minh metric có datapoint thật để alarm evaluate.

### 5. Logs Insights Saved Query

![Logs Insights saved query](../W6/evidence/obs-logs-insights-saved-query.png)

Saved queries:

| Query | Log groups |
|---|---|
| `SportFields-Lambda-Errors-Analysis` | CostGuard, SecurityGuard, ImageResizer Lambda logs |
| `SportFields-CostGuard-Actions` | CostGuard Lambda log group |

![Logs Insights query results](../W6/evidence/obs-logs-insights-results.png)

Query chạy trên log group thật và có kết quả thật, không chỉ là query rỗng.

---

## MH-SEC — Self-Healing Security Guard

**Mục tiêu:** chứng minh hạ tầng tự phát hiện và tự sửa một security misconfiguration.

### 1. SecurityGuard Lambda

![SecurityGuard Lambda overview](../W6/evidence/sec-securityguard-lambda-overview.png)

```
Function: sportfields-security-guard
Target:   Public SSH ingress 0.0.0.0/0 on port 22
Fix API:  RevokeSecurityGroupIngress
```

### 2. Least-Privilege IAM Role

![SecurityGuard IAM policy](../W6/evidence/sec-securityguard-iam-policy.png)

IAM role của SecurityGuard chỉ cần quyền describe security groups và revoke ingress rule liên quan. Role không cần quyền quản trị rộng hơn.

### 3. EventBridge Trigger

![SecurityGuard EventBridge rule](../W6/evidence/sec-eventbridge-rule.png)

```
Rule:   sportfields-securityguard-ssh
Event:  AuthorizeSecurityGroupIngress
Target: sportfields-security-guard
```

EventBridge invoke Lambda khi có API event tạo inbound rule public SSH, hoặc dùng scheduled fallback nếu cần.

### 4. Before/After Remediation

![Security group before violation](../W6/evidence/sec-sg-before-public-ssh.png)

Security group demo có inbound SSH port 22 từ `0.0.0.0/0`.

![SecurityGuard logs](../W6/evidence/sec-securityguard-logs.png)

CloudWatch Logs cho thấy Lambda detect public SSH rule và gọi revoke action.

![Security group after remediation](../W6/evidence/sec-sg-after-remediation.png)

Sau remediation, public SSH rule đã bị xóa khỏi security group.

![CloudTrail RevokeSecurityGroupIngress](../W6/evidence/sec-cloudtrail-revoke-sg-ingress.png)

```
Event:          RevokeSecurityGroupIngress
Security group: sg-00ed6354de07d8ad3
Invoker:        sportfields-security-guard Lambda execution role
Time:           2026-05-21 22:40:22 +07:00
```

### 5. Preventive Control

![S3 Block Public Access](../W6/evidence/sec-s3-block-public-access.png)

S3 Block Public Access được bật để giảm rủi ro bucket public ngoài ý muốn.

![KMS CMK rotation](../W6/evidence/sec-kms-cmk-rotation.png)

Nếu dùng KMS làm preventive control, evidence cần thể hiện Customer Managed Key, alias, automatic rotation enabled, và data store đang dùng key.

![GuardDuty enabled](../W6/evidence/sec-guardduty-enabled.png)

GuardDuty được bật để hỗ trợ detection posture của account.

![CloudTrail enabled](../W6/evidence/sec-cloudtrail-enabled.png)

CloudTrail được bật và là audit source cho cả `StopInstances` và `RevokeSecurityGroupIngress`.

### 6. Security-Cost Statement

Trong W6, nhóm chọn self-healing control chi phí thấp bằng CloudTrail, EventBridge và Lambda thay vì các dịch vụ kiểm tra network luôn bật và tốn phí cao hơn. Lựa chọn này phù hợp cost cap USD 150 nhưng vẫn xử lý một rủi ro nghiêm trọng: vô tình mở SSH public. S3 Block Public Access và/hoặc KMS CMK bổ sung preventive protection cho dữ liệu lưu trữ mà không cần thêm appliance đắt tiền.

---

## Bonus Tùy Chọn

Nhóm không nộp bonus trong bản evidence hiện tại. Nếu có bằng chứng bonus thật, có thể bổ sung thêm các mục sau:

| Bonus | Trạng thái |
|---|---|
| Trusted Advisor remediation | Không nộp bonus này |
| gp2 -> gp3 migration | Không nộp bonus này |
| RI/Savings Plan break-even | Không nộp bonus này |
| Wasteful -> changed reflection | Không nộp bonus này |
