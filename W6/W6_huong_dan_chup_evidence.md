# Hướng Dẫn Chi Tiết: Cost Explorer & Evidence Pack W6 (Nhóm 14)

Tài liệu này cung cấp hướng dẫn từng bước để sử dụng **AWS Cost Explorer** phân tích chi phí theo Tag (`Application=SportFields` hoặc `CostCenter=Gx`), cách giải quyết hạn chế về quyền Billing trên tài khoản Workshop, và checklist chụp ảnh minh chứng (**Evidence Pack**) đầy đủ cho tuần W6 của dự án **SportFields**.

File evidence chính để nộp là `docs/W6_evidence.md`. Ảnh chụp nên được lưu vào thư mục `W6/evidence/`.

---

## 1. HƯỚNG DẪN CẤU HÌNH & TRUY VẤN COST EXPLORER THEO TAG

Mục tiêu của việc sử dụng Cost Explorer theo Tag là chứng minh nhóm có khả năng **attribution (quy trách nhiệm chi phí)** về đúng workload cụ thể (`SportFields`) thay vì nhìn tổng chi phí tài khoản một cách chung chung.

### Quy Trình Lọc (Filter) và Nhóm (Group) Theo Tag trong AWS Console

Để thực hiện việc này trên AWS Console, hãy làm theo các bước sau:

1. **Truy cập Cost Explorer:**
   - Đăng nhập vào AWS Console bằng tài khoản `602247541590`.
   - Tìm kiếm dịch vụ **Cost Explorer** hoặc truy cập từ menu Billing.

2. **Cấu hình biểu đồ:**
   - **Time range:** Chọn khoảng thời gian diễn ra W6 (ví dụ: *Last 7 days* hoặc *Custom* từ ngày bắt đầu triển khai W6).
   - **Granularity:** Chọn **Daily** (Hằng ngày) để thấy biến động chi phí rõ ràng nhất.
   - **Charge type:** Để mặc định (*Exclude refunds, credits, etc.*).

3. **Thực hiện Attribution bằng cách Group theo Tag:**
   - Ở thanh menu bên phải, tìm mục **Group by**.
   - Chọn tùy chọn **Tag**.
   - Nhấp vào ô chọn Tag key và tìm kiếm `Application` hoặc `CostCenter`.
   - Nhấp **Apply**. Biểu đồ sẽ chuyển sang hiển thị các thanh màu sắc tương ứng với các giá trị như `SportFields` (hoặc các giá trị tag khác nếu có).

4. **Thực hiện Cô lập Workload bằng cách Filter theo Tag:**
   - Ở thanh menu bên phải, kéo xuống mục **Filters**.
   - Chọn **Tag** -> chọn Tag key là `Application` -> chọn check-box giá trị `SportFields`.
   - Nhấp **Apply**. Lúc này biểu đồ chỉ hiển thị duy nhất chi phí phát sinh bởi các tài nguyên được gắn tag `Application=SportFields`, giúp chứng minh chính xác workload này tiêu tốn bao nhiêu.

---

### Xử Lý Giới Hạn Quyền Billing (Cost Allocation Tags Access Denied)

> [!WARNING]
> **Hạn chế kỹ thuật trong tài khoản Workshop:**
> Đối với tài khoản học viên/workshop (`602247541590`), trang **Cost allocation tags** trong Billing Console sẽ báo lỗi `Access Denied`. Lý do là vì tài khoản này thuộc một AWS Organization lớn, và quyền kích hoạt User-Defined Cost Allocation Tags (như `Application`, `CostCenter`, `Owner`) nằm ở **Payer Account** (Tài khoản gốc của hệ thống workshop).

#### Cách chứng minh trong Evidence Pack & Thuyết trình:
Khi gặp lỗi này, nhóm của bạn không thể thấy các tag này xuất hiện trong menu chọn của Cost Explorer ngay lập tức. Để đạt điểm tối đa và chứng minh năng lực thiết kế đúng đắn, hãy làm theo phương án sau:

1. **Chụp ảnh màn hình Access Denied:**
   - Truy cập **Billing and Cost Management -> Cost allocation tags**.
   - Chụp lại màn hình hiển thị lỗi `Access Denied` kèm theo rõ AWS Account ID ở góc trên bên phải để làm bằng chứng khách quan (Đặt tên ảnh là `cost-allocation-tags-denied.png` hoặc chèn trực tiếp vào mục 3 của file evidence).
2. **Chứng minh Resource-Level Tagging đầy đủ:**
   - Chụp ảnh tab **Tags** của tất cả billable resources quan trọng để chứng minh nhóm đã cấu hình đúng tagging strategy trên hạ tầng (EC2, RDS, ASG, S3 buckets, Lambda).
   - Giải thích: *“Hạ tầng đã được tag đầy đủ và nhất quán thông qua IaC (Terraform). Việc Cost Explorer chưa group được là do hạn chế phân quyền kích hoạt Cost Allocation Tags cấp Payer Account trong môi trường AWS Sandbox/Workshop.”*
3. **Phân tích Baseline Cost bằng Service Breakdown:**
   - Do không group được theo Tag, hãy chụp biểu đồ Cost Explorer group theo **Service**.
   - Sử dụng phương pháp loại trừ để xác định chi phí của SportFields (ví dụ: RDS PostgreSQL, EC2 Instance, S3 Storage chính là các driver của SportFields vì tài khoản này không chạy ứng dụng nào khác).

---

## 2. HƯỚNG DẪN CHỤP EVIDENCE PACK W6 TOÀN DIỆN

Dưới đây là checklist chụp ảnh minh chứng cho từng phần trong `docs/W6_evidence.md` để đảm bảo không bị thiếu sót và đạt điểm cao nhất từ hội đồng chấm thi.

### Quy Tắc Chung Khi Chụp Ảnh
- **AWS account:** `602247541590`.
- **Region:** `us-east-1`.
- **Độ phân giải và bố cục:** Mỗi ảnh chụp từ AWS Console nên thấy rõ tên resource, trạng thái hoạt động, region (us-east-1), và account ID ở góc trên bên phải nếu có thể.
- **Không crop quá đà:** Không cắt mất thanh điều hướng hoặc tên dịch vụ khiến giám khảo không nhận diện được ngữ cảnh.
- **Terminal/CLI:** Ảnh chụp command cần hiển thị rõ cả câu lệnh nhập vào và kết quả output tương ứng.

---

### BẢNG CHECKLIST CHI TIẾT CÁC BỨC ẢNH CẦN CHỤP

| Mục Tiêu Chứng Minh | Tên File Ảnh Gợi Ý | Nội dung hiển thị bắt buộc trong ảnh | Mẹo để được đánh giá cao |
| :--- | :--- | :--- | :--- |
| **A. Core App Carry-Forward** | | | |
| Frontend qua CloudFront | `app-frontend-topjob.png` | Trình duyệt load trang `https://app.topjob.id.vn`, thấy rõ thanh địa chỉ URL HTTPS và giao diện chính. | Đăng nhập thử hoặc click 1-2 chức năng trên UI để thấy dữ liệu thật. |
| API Health Check | `app-api-health.png` | Kết quả `curl -i https://api.topjob.id.vn/health` trả về status code `200 OK`. | Chụp trực tiếp màn hình Terminal hoặc Postman. |
| API Database Connection | `app-api-fields.png` | Kết quả `curl -i https://api.topjob.id.vn/api/fields` trả JSON chứa danh sách sân bóng từ DB. | Chứng minh API và DB thực sự liên kết thông suốt. |
| ALB Target Group | `app-alb-target-healthy.png` | Màn hình Target Group của ALB hiển thị backend instance `i-02a68b3f2f76cab6c` là `healthy`. | Phải thấy rõ tên Target Group và trạng thái `healthy` màu xanh lá. |
| **B. MH-COST-V (Visibility)** | | | |
| Resource Tags | `cost-v-ec2-tags.png`<br>`cost-v-rds-tags.png`<br>`cost-v-asg-tags.png`<br>`cost-v-s3-tags.png` | Tab **Tags** của từng tài nguyên tương ứng chứa đủ: `Owner`, `Environment`, `CostCenter`, `Application`, `keep`. | ASG phải cấu hình để tự động copy tags sang EC2 instances mới khi scale. |
| Cost Allocation Tags | `cost-allocation-tags.png` | Màn hình trang Billing -> Cost allocation tags báo `Access Denied` (do giới hạn workshop). | Chụp rõ thông báo lỗi kèm theo AWS Account ID ở góc phải. |
| AWS Daily Budget | `cost-v-budget-daily-150.png` | Màn hình Budget tên `SportFields-daily-150` với Daily limit `$150`, trạng thái hoạt động tốt. | Thể hiện biểu đồ thanh Budget thực tế của tuần. |
| Cost Explorer | `cost-v-cost-explorer-service.png` | Biểu đồ Cost Explorer group theo **Service**, tổng spending cả tuần phải nhỏ hơn hoặc bằng `$150`. | Xác định và điền Top 3 dịch vụ tốn tiền nhất vào bảng spend breakdown. |
| **C. MH-COST-A (Control)** | | | |
| CostGuard Lambda | `cost-a-costguard-lambda-overview.png` | Trang overview của Lambda `sportfields-cost-guard`, thấy trigger EventBridge và Code. | Thể hiện runtime NodeJS/Python sạch sẽ. |
| IAM Role của CostGuard | `cost-a-costguard-iam-policy.png` | IAM policy chi tiết chỉ chứa các action: `ec2:DescribeInstances`, `ec2:StopInstances`, `rds:DescribeDBInstances`, `rds:StopDBInstance`. | **Cực kỳ quan trọng:** Tuyệt đối không chứa `*:*` hoặc các quyền delete/terminate. |
| EventBridge Schedule | `cost-a-eventbridge-daily.png` | Rule EventBridge cron daily trỏ target vào CostGuard Lambda. | Hiển thị rõ biểu thức Cron (ví dụ chạy vào 23:00 mỗi ngày). |
| Budget SNS Path | `cost-a-budget-sns-path.png` | Cấu hình Alarm trong Budget gửi thông báo về SNS Topic và trigger Lambda. | Chỉ ra luồng tự động hóa khi chi phí vượt ngưỡng. |
| Khóa tự động (Before) | `cost-a-victim-before-running.png` | Một instance EC2 / RDS test **không có tag** `keep=true` đang ở trạng thái `running`. | Tạo một tài nguyên phụ để làm "nạn nhân", tránh phá hỏng database chính. |
| Nhật ký khóa (Logs) | `cost-a-costguard-logs.png` | CloudWatch Logs của CostGuard hiển thị dòng thông báo quét thấy victim instance thiếu tag `keep=true` và ra lệnh stop. | Bôi đỏ hoặc highlight dòng text log xử lý dừng tài nguyên. |
| Khóa tự động (After) | `cost-a-victim-after-stopped.png` | Instance test trên đã chuyển sang trạng thái `stopped`. | Trạng thái hiển thị rõ chữ `stopped` màu đỏ/xám. |
| CloudTrail Audit | `cost-a-cloudtrail-stopinstances.png` | Nhật ký CloudTrail Event history lọc theo `EventName=StopInstances`, thấy rõ `User name` chính là IAM Role của CostGuard Lambda. | Chứng minh hệ thống tự thực thi chứ không phải con người bấm nút. |
| **D. MH-OBS (Observability)** | | | |
| CloudWatch Dashboard | `obs-dashboard-overview.png` | Toàn cảnh Dashboard `SportFields-W6-Operations` chứa đủ các widgets (Custom metric, API metric, RDS CPU, CWAgent RAM). | Sắp xếp dashboard đẹp mắt, trực quan, có các đồ thị sinh động. |
| Custom Metric | `obs-custom-metric-image-resize-latency.png`| Biểu đồ CloudWatch Metrics thuộc Namespace `SportFields`, hiển thị giá trị latency thật (ví dụ `123 ms`). | Phải có dữ liệu thật được sinh ra từ Lambda xử lý ảnh. |
| CWAgent Memory | `obs-cwagent-memory.png` | Biểu đồ RAM `mem_used_percent` thu thập từ CloudWatch Agent cài trên EC2 instance. | Chứng minh đã cấu hình Agent thành công (mặc định EC2 không có metric này). |
| CloudWatch Alarms | `obs-alarm-config.png`<br>`obs-alarm-state-ok.png` | Alarm trạng thái `OK` trỏ về SNS topic. Tuyệt đối không được để trạng thái `INSUFFICIENT_DATA`. | Trạng thái `OK` chứng minh alarm đang giám sát các datapoint thực tế thành công. |
| Logs Insights Query | `obs-logs-insights-results.png` | Saved query được lưu trong console và chạy ra kết quả phân tích log thật của hệ thống. | Hiện các query đếm lỗi Lambda hoặc thống kê hành vi CostGuard. |
| **E. MH-SEC (Security Guard)** | | | |
| SecurityGuard Lambda | `sec-securityguard-lambda-overview.png` | Màn hình Lambda `sportfields-security-guard` nhận event từ EventBridge. | Thể hiện cấu hình trigger sạch sẽ. |
| IAM Role của SecurityGuard | `sec-securityguard-iam-policy.png` | Policy chỉ cho phép `DescribeSecurityGroups` và `RevokeSecurityGroupIngress`. | **Cực kỳ quan trọng:** Tuân thủ nguyên tắc Least Privilege (quyền tối thiểu). |
| EventBridge Rule | `sec-eventbridge-rule.png` | Event pattern bắt sự kiện `AuthorizeSecurityGroupIngress` từ CloudTrail. | Cho thấy hệ thống lắng nghe sự kiện thay đổi SG thời gian thực. |
| Security Group (Before) | `sec-sg-before-public-ssh.png` | Bảng inbound rules của Security Group chứa quy tắc mở port `22` cho `0.0.0.0/0` (public SSH). | Đây là trạng thái vi phạm cần được phát hiện. |
| Nhật ký xóa (Logs) | `sec-securityguard-logs.png` | CloudWatch Logs của SecurityGuard ghi nhận việc phát hiện rule SSH public nguy hiểm và tiến hành xóa bỏ. | Bôi đậm dòng log thực hiện lệnh `revoke`. |
| Security Group (After) | `sec-sg-after-remediation.png` | Bảng inbound rules của SG sau 1-2 phút, quy tắc public SSH đã tự động biến mất. | Chứng minh hệ thống tự chữa lành (Self-Healing) thành công. |
| CloudTrail Audit | `sec-cloudtrail-revoke-sg-ingress.png` | CloudTrail ghi nhận event `RevokeSecurityGroupIngress` được gọi bởi SecurityGuard Lambda Role. | Điểm mấu chốt để chứng minh hệ thống chạy tự động hoàn toàn. |
| S3 Block Public Access | `sec-s3-block-public-access.png` | Trạng thái Block All Public Access được đặt thành `On` ở cấp độ tài khoản hoặc bucket. | Chứng minh khả năng phòng thủ chủ động (Preventive control). |

---

## 3. KINH NGHIỆM ĐỂ BÀI BÁO CÁO CỦA BẠN ĐẠT ĐIỂM TỐI ĐA

Khi nộp và trình bày evidence pack W6, hãy lưu ý các điểm sau để wow hội đồng giám khảo:

1. **Kiểm tra kỹ trước khi nộp (Self-Check):**
   Hãy chạy câu lệnh dưới đây ngay tại thư mục gốc của repository để quét xem còn phần nào chưa hoàn tất:
   ```bash
   rg "Chưa điền|Evidence image|Không nộp bonus" docs/W6_evidence.md
   ```
   *Hãy đảm bảo không còn bất kỳ cụm từ "Chưa điền" hay "Evidence image" nào sót lại trong báo cáo của bạn.*

2. **Kịch bản Demo ấn tượng (Live Demo Flow):**
   - **Bước 1:** Mở CloudWatch Dashboard lên để chứng minh hệ thống đang được quan sát đầy đủ từ tầng ứng dụng đến hạ tầng.
   - **Bước 2:** Mở Security Group của một EC2 test ra, thực hiện thao tác thủ công thêm rule cho phép port `22` từ `0.0.0.0/0`.
   - **Bước 3:** Đợi 1 phút, refresh lại trang và chỉ cho người xem thấy rule đó đã biến mất một cách kỳ diệu nhờ **SecurityGuard Lambda**.
   - **Bước 4:** Mở CloudTrail Event history lên, filter `RevokeSecurityGroupIngress` để chứng minh Lambda chính là người đã dọn dẹp lỗ hổng này.
   - **Bước 5:** Trình bày về **Cost Explorer & Budget** để kết luận nhóm kiểm soát và quy trách nhiệm chi phí một cách cực kỳ chuyên nghiệp.
