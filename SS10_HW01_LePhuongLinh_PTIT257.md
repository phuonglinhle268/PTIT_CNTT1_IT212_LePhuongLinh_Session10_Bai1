# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

## 1. Lựa chọn phương án tối ưu

### Phương án được lựa chọn: **Phương án B**

> Khởi tạo workspace trong Antigravity (version 1.23+), 
index toàn bộ thư mục Guai-api và sử dụng prompt để AI phân tích toàn bộ luồng xử lý.

Đây là phương án tối ưu nhất vì tận dụng được đầy đủ khả năng phân tích toàn bộ mã nguồn của Antigravity. 
Thay vì chỉ xem từng file riêng lẻ, AI có thể hiểu mối quan hệ giữa các thành phần trong hệ thống 
như Controller, Service, Repository, Security Filter, Entity, DTO và các lớp hỗ trợ khác.

Đối với một nghiệp vụ Checkout, logic xử lý thường không nằm trong một file duy nhất mà được chia thành nhiều tầng:

- API Endpoint tiếp nhận request.
- JWT Security Filter xác thực người dùng.
- Controller nhận request và gọi Service.
- Service xử lý nghiệp vụ thanh toán.
- Repository truy xuất dữ liệu.
- Có thể gọi thêm các Payment Gateway hoặc Service khác.

Sau khi index toàn bộ project, Antigravity có khả năng:

- Theo dõi luồng xử lý xuyên suốt giữa các lớp.
- Hiểu quan hệ gọi hàm (Call Graph).
- Phân tích dependency giữa các module.
- Tổng hợp toàn bộ nghiệp vụ thành tài liệu SRS có cấu trúc.
- Giảm đáng kể thời gian đọc và phân tích mã nguồn thủ công.

Prompt:

> Act as a System Analyst. Đọc toàn bộ luồng xử lý từ API endpoint `/api/v1/checkout`, 
đi qua các service và filter bảo mật. Hãy tổng hợp logic nghiệp vụ thành một bản đặc tả Use Case (SRS format) 
bao gồm: Pre-conditions, Main flow và Exceptions.

Prompt này giúp AI:

- Xác định đúng vai trò (System Analyst).
- Xác định phạm vi phân tích.
- Biết chính xác định dạng đầu ra mong muốn.
- Tập trung vào nghiệp vụ thay vì giải thích từng dòng code

# 2. Phân tích nhược điểm của Phương án A

## Mô tả

Mở từng file Java trong VSCode và dùng Github Copilot Chat để giải thích từng đoạn code.

## Ưu điểm

- Dễ thực hiện.
- Không cần cấu hình thêm.
- Phù hợp để học hoặc hiểu một đoạn code nhỏ.

## Nhược điểm

### 2.1 Không có góc nhìn toàn cục
Copilot chỉ nhìn thấy file hoặc đoạn code đang mở.
Copilot thường chỉ giải thích từng file riêng biệt mà không hiểu toàn bộ luồng nghiệp vụ.

### 2.2 Context Loss (mất ngữ cảnh)

Đây là rủi ro lớn nhất.

Ví dụ:

Trong Controller:

```java
checkoutService.checkout(request);
```