# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Hà Quang Vinh · 2A202603720 |
| Cloud và cách triển khai | AWS CLI, CloudFormation và ECS Fargate |
| Tên lab và Region | `day16-2a202603720` · `ap-southeast-2` |
| Release, provider và model | `v1` · `claude` · `claude-haiku-5-5` |
| Image digest | `sha256:2eb51a6302692bcd46d7cbc429941e995d6adad9f4aa14ce02467ec618e73b2c` |

## Deploy và kiểm chứng API

```text
Deployed v1 (sha256:2eb51a6302692bcd46d7cbc429941e995d6adad9f4aa14ce02467ec618e73b2c). Run aws/lab.sh endpoint to get the task URL.
```

Script `endpoint` tìm được task `HEALTHY`. Gọi `/healthz` từ máy triển khai trả `HTTP/1.1 200 OK` và `{"status":"ok"}`. Dưới đây là kết quả `./aws/lab.sh verify`.

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "claude-haiku-5-5", "provider": "claude", "request_id": "b19eff8be4ce4430b71c096b36ded588", "reply": "Theo ghi chú Day 16, việc triển khai chatbot lên cloud gồm các thành phần sau:\n\n**AWS:**\n- **ECR** lưu container image.\n- **ECS** lập lịch chạy service.\n- **Fargate** cung cấp tài nguyên tính toán.\n- **CloudWatch** nhận logs.\n\n**Google Cloud:**\n- **Artifact Registry** lưu container image.\n- **Cloud Run** chạy container.\n- **Cloud Logging** nhận logs.\n\nGhi chú chỉ liệt kê các thành phần, không nêu thứ tự cụ thể. Thứ tự hợp lý là đóng gói chatbot thành image, đẩy image lên registry, triển khai service để chạy image, rồi theo dõi logs."}
```

## Đối chiếu log

```text
2026-11-30T10:39:33.255000+00:00 ecs/chatbot/5ef7898d2c4c4a20ac8c689bd05ab32c INFO:     chat_ok request_id=b19eff8be4ce4430b71c096b36ded588 version=v1 latency_ms=4957 tool_calls=2
```

Dòng CloudWatch khớp `request_id` và release `v1` của `DAY16_SMOKE`. Chatbot thực hiện 2 lần gọi công cụ và ghi nhận thời gian xử lý `4957 ms`.

## Danh tính, đường request và secret

Phiên AWS CLI sử dụng role `AccountFullAccessRole` để chạy các lệnh triển khai, tạo hạ tầng qua CloudFormation và đẩy Docker image lên ECR. Khi khởi động container, ECS dùng task execution role để kéo image, đọc đúng ARN trong AWS Secrets Manager và gửi log của container vào CloudWatch. ECS đưa giá trị secret vào container qua biến `LLM_API_KEY`.

Máy gọi API qua địa chỉ IPv4 công khai của task Fargate trên cổng 8080. Security group giới hạn kết nối đến từ IPv4 của máy triển khai (`/32`). Container xử lý `/chat`, gọi API của Anthropic qua HTTPS và trả về `request_id` để đối chiếu với log CloudWatch.

## Dọn tài nguyên

Đã chạy `./aws/lab.sh destroy` cho `day16-2a202603720` tại `ap-southeast-2`. Script chờ AWS xóa stack và xác nhận:

```text
cleanup_ok lab=day16-2a202603720
```

Sau đó đã chạy `aws secretsmanager delete-secret --region "$AWS_REGION" --secret-id "$AWS_LLM_SECRET_ARN" --query DeletionDate --output text` để lên lịch xóa secret của lab. Giá trị `DeletionDate` do AWS trả về:

```text
2026-12-30T17:42:00.094000+07:00
```

## Sự cố khi triển khai

Secrets Manager trả `AccessDeniedException` do chính sách tổ chức khi gọi từ Region `us-east-1`. Truy vấn Secrets Manager thành công ở `ap-southeast-2`, nên lượt triển khai dùng Region này. Docker Credential Manager gặp lỗi `The stub received bad data` khi lưu thông tin đăng nhập ECR. Lượt chạy thành công sử dụng cấu hình Docker tạm có đường dẫn plugin Buildx. Một lượt trước đó đã deploy thành công nhưng smoke test báo `URLError`. Lượt cuối kiểm tra `/healthz` bằng `curl` và chạy lại smoke test thành công.
