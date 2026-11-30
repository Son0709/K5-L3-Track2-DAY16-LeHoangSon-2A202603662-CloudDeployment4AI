# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS · CLI (`./aws/lab.sh deploy v1`, CloudFormation) · ECR, ECS Fargate, CloudWatch |
| Tên lab và Region | `day16-son-cli` · `ap-southeast-2` (Sydney) |
| Release, provider và model | `v1` · `gemini` · `gemini-3.5-flash-lite` |
| Image digest | `sha256:2eaa1367e29968fbf982922a21304d40c3cc7662b58391378eb8e0696c49030b` |

## Deploy và kiểm chứng API

Dòng xác nhận deploy:

```
Successfully created/updated stack - day16-son-cli
Deployed v1 (sha256:2eaa1367e29968fbf982922a21304d40c3cc7662b58391378eb8e0696c49030b). Run aws/lab.sh endpoint to get the task URL.
```

Kết quả `./aws/lab.sh verify` (health `/healthz` đạt, `/version` và `/chat` cùng release, provider, model):

```
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.5-flash-lite", "provider": "gemini", "request_id": "6dc31585a76243d2a876bf3aa71cd560", "reply": "Theo ghi chú Day 16, việc triển khai chatbot trên cloud gồm các bước chính sau:\n\n1. **Chuẩn bị mã nguồn và container hóa:** Đóng gói ứng dụng chatbot vào container (Docker).\n2. **Quản lý thông tin xác thực (Secrets):** Cung cấp credentials khi container khởi động, đồng thời giữ giá trị của chúng tách biệt khỏi image và không để lộ trong nhật ký ứng dụng (application logs).\n3. **Triển khai lên nền tảng đám mây (Cloud Deployment):** Đưa container hoặc dịch vụ ứng dụng lên môi trường cloud (ví dụ: AWS hoặc GCP) sử dụng các dịch vụ phù hợp."}
```

## Đối chiếu log

Dòng `chat_ok` từ CloudWatch Logs (log group `/ecs/day16-son-cli`, lấy bằng `./aws/lab.sh logs`), cùng `request_id` với response ở trên:

```
2026-11-30T17:16:21.647000+00:00 ecs/chatbot/d583bf518b214f75b8cc900b4622f92d INFO:     chat_ok request_id=6dc31585a76243d2a876bf3aa71cd560 version=v1 latency_ms=1843 tool_calls=1
```

Release trong log là `v1`, khớp với `/version`. Số tool call là `tool_calls=1`, tức agent gọi `lookup_lab_topic` một lần. Độ trễ là 1843 ms.

## Danh tính, đường request và secret

- **Danh tính deploy:** IAM user `day16-track2-cli` trong account AWS của tôi, đăng nhập bằng access key qua AWS CLI (profile `day16-sandbox`) và được gắn `AdministratorAccess` để tạo stack CloudFormation, VPC, ECR, ECS, IAM role và SSM parameter. Đây là danh tính của người chạy lệnh, chỉ tồn tại ở máy deploy.
- **Danh tính runtime:** task Fargate chạy bằng **task execution role** do stack tạo. Role này chỉ kéo image từ ECR repo của stack, ghi vào log stream của stack và đọc đúng ARN chứa key. Template không khai báo task role riêng, vì mã chatbot chỉ gọi provider LLM qua HTTPS và không gọi dịch vụ AWS nào. Danh tính runtime vì vậy tách biệt với danh tính deploy và không có quyền quản trị.
- **Đường request:** máy gọi (IPv4 của tôi) → public IPv4 của task Fargate, cổng TCP 8080 → container FastAPI. Security group chỉ nhận TCP 8080 từ IPv4 `/32` của máy học viên (`STUDENT_CIDR`) và cho phép HTTPS outbound để task gọi Gemini API. Không có load balancer. Task nằm trong subnet công khai của VPC do stack tạo. Log stdout/stderr được gửi sang CloudWatch bằng driver `awslogs`.
- **Nơi chứa key:** key Gemini nằm trong `.env` trên máy cá nhân và không đưa vào image hay repo. Script ghi nó vào SSM Parameter Store dưới dạng `SecureString`. Lúc khởi động container, ECS inject giá trị này vào biến môi trường `LLM_API_KEY` qua trường `Secrets` của task definition, dùng execution role để đọc. Giá trị key không xuất hiện trong log.

## Dọn tài nguyên

Lệnh: `./aws/lab.sh destroy` (cùng `LAB_NAME=day16-son-cli`, `AWS_REGION=ap-southeast-2`, cùng checkout và AWS account).

```
cleanup_ok lab=day16-son-cli
```

Kiểm tra sau khi dọn:

- `aws cloudformation describe-stacks --stack-name day16-son-cli` báo `Stack with id day16-son-cli does not exist`.
- `aws ssm describe-parameters` với bộ lọc tên bắt đầu bằng `/day16/` không trả về parameter nào.

## Phần tự chọn hoặc lỗi còn gặp

Không thực hiện L4 (`v1 → v2 → v1`). Các bước bị chặn hoặc lỗi trong lúc chạy, và cách xử lý:

1. **Region `us-east-1` bị chặn.** `aws cloudformation describe-stacks` ở `us-east-1` trả `AccessDenied ... with an explicit deny in a service control policy` (SCP của AWS Organizations). Gọi cùng lệnh ở `ap-southeast-2` thành công, nên tôi dùng `ap-southeast-2` cho toàn bộ lượt chạy và cả bước dọn.
2. **Git Bash trên Windows.** Các file `.sh` bị Git đổi sang CRLF (`core.autocrlf=true`), nên `./aws/lab.sh` báo `No such file or directory`. Tôi chuyển các file `.sh` về LF. Ngoài ra, `aws.exe` không đọc được đường dẫn kiểu `/d/...` trong `file://` và Git Bash tự đổi tên parameter `/day16/...` thành `C:/Program Files/Git/day16/...`, gây lỗi `PutParameter` và lỗi tìm ARN của key. Tôi vá `aws/lab.sh` để đổi đường dẫn file bằng `cygpath` và đặt `MSYS2_ARG_CONV_EXCL` cho các tên `/day16`, `/ecs` và bộ lọc `Key=Name`.
3. **IP công cộng đổi.** `verify` đầu tiên báo `URLError` (timeout) vì `STUDENT_CIDR` cũ không còn khớp IP hiện tại. Tôi đặt lại `STUDENT_CIDR` và chạy lại `deploy v1` để cập nhật security group.
4. **Model.** Lúc đầu cấu hình `gemini-3.6-flash`, nhưng gọi trực tiếp Gemini API trả `503 UNAVAILABLE` (high demand), nên `/chat` trả 502 (`chat_failed ... error_type=GoogleAPIError`). Tôi đổi sang `gemini-3.5-flash-lite` và deploy lại cùng tag `v1`, vì model được truyền qua tham số stack `LlmModel`, không nằm trong image. Image digest không đổi.
5. **Mã hóa console.** Lần `verify` đầu sau khi đổi model báo `UnicodeEncodeError` (cp1258) khi in câu trả lời tiếng Việt, dù request đã thành công. Đặt `PYTHONUTF8=1` rồi chạy lại `verify` cho kết quả ở trên.
6. **Lỗi mạng khi dọn.** Lần `destroy` đầu báo `Could not connect to the endpoint URL` do DNS timeout tạm thời. Chạy lại cùng lệnh thì thành công.
