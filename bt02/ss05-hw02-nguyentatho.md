## Phân tích

Prompt gốc yêu cầu viết code ngay nên dễ bỏ qua việc đánh giá kiến trúc. Cần yêu cầu AI đề xuất nhiều phương án, phân tích ưu/nhược điểm và đánh giá khả năng chịu tải trước khi sinh mã.

## Các bước thực hiện

1. Thiết kế prompt với **Multiple Options**, **Trade-offs** và **What-if Scenario**.
2. Yêu cầu AI so sánh các giải pháp.
3. Chọn giải pháp phù hợp rồi mới sinh mã Java.

## Kết quả

**Prompt tối ưu:**

```text
Hãy đóng vai Solution Architect. Đề xuất ít nhất 3 giải pháp gửi email/SMS bất đồng bộ trong Spring Boot (ví dụ: @Async, RabbitMQ, Kafka). Lập bảng so sánh ưu, nhược điểm, hiệu năng và khả năng mở rộng của từng giải pháp. Phân tích tình huống hệ thống phải gửi thông báo cho 1 triệu người dùng và chỉ ra rủi ro của từng phương án. Sau đó chọn giải pháp phù hợp nhất và sinh mã Java minh họa.
```

```text
| Giải pháp | Ưu điểm | Nhược điểm |
|-----------|----------|------------|
| @Async | Đơn giản, dễ triển khai | Không phù hợp tải rất lớn |
| RabbitMQ | Xử lý hàng đợi tốt | Cần thêm hạ tầng |
| Kafka | Khả năng mở rộng cao | Triển khai và quản lý phức tạp |
```

## Nhận xét

Việc yêu cầu AI phân tích nhiều phương án và đánh đổi giúp lựa chọn kiến trúc phù hợp hơn thay vì viết code ngay từ đầu.
