# W6 - Hướng Dẫn Chụp Evidence

File này chỉ dùng để hướng dẫn chụp hình. File evidence chính để nộp là `docs/W6_evidence.md`.

## Quy Tắc Chung

- AWS account: `602247541590`.
- Region: `us-east-1`.
- Ưu tiên lưu ảnh vào thư mục `W6/evidence/`.
- Mỗi ảnh nên thấy tên resource, trạng thái, region/account nếu có thể.
- Với terminal/curl/Postman, ảnh cần thấy command hoặc URL và output.
- Sau khi chụp, chèn ảnh vào `docs/W6_evidence.md` và giữ ghi chú 1-2 dòng dưới ảnh.
- Không dùng ảnh mờ, ảnh bị crop mất resource name, hoặc ảnh chỉ có dashboard nhưng không thấy metric/status.

Ví dụ chèn ảnh:

```md
![Cost allocation tags activated](../W6/evidence/cost-allocation-tags.png)
```

## 1. Ảnh Core App

### Route 53

Vào Route 53 -> Hosted zones -> `topjob.id.vn`.

Chụp:

- Record `api.topjob.id.vn` trỏ về ALB.
- Record `app.topjob.id.vn` trỏ về CloudFront.
- Record `assets.topjob.id.vn` trỏ về CloudFront/S3 assets nếu đang dùng.

### ACM

Vào ACM -> Certificates.

Chụp:

- Certificate wildcard `*.topjob.id.vn`.
- Status `Issued`.
- Region `us-east-1`.

### CloudFront

Vào CloudFront -> Distribution `E31QVNP2945UGL`.

Chụp:

- Status `Deployed`.
- Alternate domain names có `app.topjob.id.vn` và `assets.topjob.id.vn`.
- Origin trỏ về frontend S3 bucket.

### ALB Và Target Group

Vào EC2 -> Load Balancers.

Chụp:

- ALB DNS `sportfields-alb-dev-1195492065.us-east-1.elb.amazonaws.com`.
- HTTPS listener 443.

Vào EC2 -> Target Groups.

Chụp:

- Backend target group.
- Instance `i-02a68b3f2f76cab6c` ở trạng thái healthy.

### Auto Scaling Group

Vào EC2 -> Auto Scaling Groups -> `sportfields-asg-dev`.

Chụp:

- Desired/min/max: `1/1/2`.
- Healthy instance.
- Tags nếu tiện chụp cùng.

### RDS

Vào RDS -> Databases -> `sportfields-dev`.

Chụp:

- Status `Available`.
- Endpoint.
- Encryption enabled.
- Backup retention 7 days.
- Single-AZ nếu console hiển thị.

### Frontend/API

Chụp bằng browser hoặc terminal:

- `https://app.topjob.id.vn` load được UI.
- `https://api.topjob.id.vn/health` trả 200.
- `https://api.topjob.id.vn/api/fields` trả dữ liệu fields.

## 2. Ảnh MH-COST-V

### Resource Tags

Chụp tab Tags của các resource sau:

- EC2 instance active.
- Auto Scaling Group `sportfields-asg-dev`.
- RDS `sportfields-dev`.
- S3 frontend/artifact/image buckets.
- Lambda `sportfields-cost-guard`.
- Lambda `sportfields-security-guard`.
- Lambda `sportfields-image-resizer`.

Ảnh cần thấy các tag:

- `Owner`
- `Environment`
- `CostCenter`
- `Application`
- `keep=true` với compute cần giữ chạy

### Cost Allocation Tags

Vào Billing and Cost Management -> Cost allocation tags.

Chụp:

- `Owner` ở trạng thái `Active`.
- `Environment` ở trạng thái `Active`.
- `CostCenter` ở trạng thái `Active`.
- `Application` ở trạng thái `Active`.

Đây là ảnh rất quan trọng. W6 yêu cầu chứng minh bước activate riêng, không chỉ tag resource.

### AWS Budget

Vào Billing -> Budgets -> `SportFields-daily-150`.

Chụp:

- Budget period: Daily.
- Limit: USD 150.
- Notification/SNS/action path.

### Cost Explorer

Vào Cost Explorer.

Chụp:

- Breakdown theo service.
- Breakdown/filter theo `Application=SportFields` hoặc `CostCenter=Gx` nếu tag data đã hiện.
- Tổng account spend <= USD 150.

Sau đó điền top 3 cost drivers vào `docs/W6_evidence.md`.

## 3. Ảnh MH-COST-A

### CostGuard Lambda

Vào Lambda -> `sportfields-cost-guard`.

Chụp:

- Overview function.
- Runtime.
- Execution role.

### CostGuard IAM Policy

Vào IAM -> Roles -> role của `sportfields-cost-guard`.

Chụp policy.

Ảnh cần thể hiện:

- Có quyền describe EC2/RDS.
- Có quyền stop EC2/RDS.
- Không có quyền terminate/delete không cần thiết.

### EventBridge Daily Rule

Vào EventBridge -> Rules -> `sportfields-costguard-daily`.

Chụp:

- Schedule/daily cron.
- Target là Lambda `sportfields-cost-guard`.

### Budget/SNS Path

Chụp:

- Budget `SportFields-daily-150`.
- SNS topic/subscription hoặc test publish path tới Lambda.

### Before/After Stop

Chụp theo thứ tự:

1. EC2/RDS victim đang running và thiếu `keep=true`.
2. CloudWatch Logs của CostGuard cho thấy resource bị stop.
3. EC2/RDS victim chuyển sang stopped.
4. CloudTrail Event history filter `StopInstances`.

CloudTrail cần thấy:

- `EventName=StopInstances`.
- Resource `i-081c1fd197fa38bce`.
- User/role là CostGuard Lambda role.
- Timestamp.

## 4. Ảnh MH-OBS

### CloudWatch Dashboard

Vào CloudWatch -> Dashboards -> `SportFields-W6-Operations`.

Chụp dashboard có ít nhất:

- Custom metric `SportFields/ImageResizeLatencyMs`.
- API/compute metric.
- RDS/data metric.
- CWAgent memory metric.

### Custom Metric

Vào CloudWatch -> Metrics -> namespace `SportFields`.

Chụp:

- Metric `ImageResizeLatencyMs`.
- Có datapoint thật, ví dụ W6 đã có `123 ms`.

### CWAgent Memory Metric

Vào CloudWatch -> Metrics -> namespace `CWAgent`.

Chụp:

- Metric `mem_used_percent`.
- Dimension có instance `i-02a68b3f2f76cab6c` hoặc ASG `sportfields-asg-dev`.

### Alarms

Vào CloudWatch -> Alarms.

Chụp:

- `SportFields-ImageResizeLatency-High` hoặc `SportFields-Lambda-Errors`.
- State là `OK` hoặc `ALARM`.
- Không được là `INSUFFICIENT_DATA`.
- Có action/SNS target configured.

### Logs Insights

Vào CloudWatch -> Logs Insights.

Chụp:

- Saved query `SportFields-Lambda-Errors-Analysis`.
- Saved query `SportFields-CostGuard-Actions`.
- Query result có rows hoặc aggregate result.

## 5. Ảnh MH-SEC

### SecurityGuard Lambda

Vào Lambda -> `sportfields-security-guard`.

Chụp:

- Overview function.
- Runtime.
- Execution role.

### SecurityGuard IAM Policy

Vào IAM -> Roles -> role của `sportfields-security-guard`.

Chụp policy.

Ảnh cần thể hiện:

- Có quyền describe security groups.
- Có quyền `RevokeSecurityGroupIngress`.
- Không cấp wildcard rộng nếu không cần.

### EventBridge Rule

Vào EventBridge -> Rules -> `sportfields-securityguard-ssh`.

Chụp:

- Event pattern cho `AuthorizeSecurityGroupIngress` hoặc schedule fallback.
- Target là Lambda `sportfields-security-guard`.

### Before/After Security Group

Nếu đã có ảnh demo cũ thì dùng ảnh đó. Nếu chưa có ảnh before, tạo demo security group riêng, không dùng production backend SG.

Chụp theo thứ tự:

1. Security group có inbound SSH port 22 từ `0.0.0.0/0`.
2. CloudWatch Logs của SecurityGuard cho thấy detect và revoke.
3. Security group sau remediation không còn public SSH rule.
4. CloudTrail Event history filter `RevokeSecurityGroupIngress`.

CloudTrail cần thấy:

- `EventName=RevokeSecurityGroupIngress`.
- Resource `sg-00ed6354de07d8ad3` nếu dùng demo đã có.
- User/role là SecurityGuard Lambda role.
- Timestamp.

### Preventive Control

Chọn ít nhất một control và chụp:

- S3 Block Public Access account-level hoặc bucket-level bật cả bốn setting.
- Hoặc S3 bucket policy deny non-TLS / unencrypted upload.
- Hoặc KMS Customer Managed Key có alias, rotation enabled, và data store đang dùng key.
- Hoặc IAM Access Analyzer enabled và một finding đã triage.

### GuardDuty Và CloudTrail

Chụp:

- GuardDuty enabled/detector status.
- CloudTrail Event history/trail enabled.

## 6. Kiểm Tra Trước Khi Nộp

Chạy lệnh này trong repo để tìm các dòng còn cần điền trong evidence pack:

```bash
rg "Chưa điền|Evidence image|Không nộp bonus" docs/W6_evidence.md
```

Các dòng `Evidence image` trong mục bắt buộc cần được thay bằng ảnh thật trước khi nộp. Các dòng `Chưa điền` cần điền link, commit hash, hoặc số liệu thật. Dòng `Không nộp bonus` có thể giữ nếu nhóm không làm bonus.

Chạy thêm:

```bash
git status --short
```

Đảm bảo file evidence, hướng dẫn, và ảnh trong `W6/evidence/` đã được đưa vào commit cuối.

## 7. Gợi Ý Khi Thuyết Trình

- Project recap: giải thích SportFields là gì và kiến trúc W1-W5 nào được mang sang W6.
- W6 architecture: đi theo thứ tự Cost Visibility, Cost Control, Monitoring, Security Guard.
- Live demo: ưu tiên CloudWatch dashboard, CostGuard CloudTrail `StopInstances`, SecurityGuard CloudTrail `RevokeSecurityGroupIngress`, và Cost Explorer/Budget.
- QnA: mọi thành viên nên giải thích được vì sao cost data bị trễ, vì sao alarm không được `INSUFFICIENT_DATA`, và EventBridge -> Lambda -> AWS API remediation hoạt động thế nào.
