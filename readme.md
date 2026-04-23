Phần 1: Phân tích & Đề xuất

1. Phân tích I/O:

Input:
- userId: ID khách hàng
- productId: ID sản phẩm
- quantity: số lượng thêm vào giỏ
- action: ADD_TO_CART / CHECKOUT / PAY / CANCEL
- timestamp: thời điểm thực hiện

Output:
- Khi thêm vào giỏ:
    + Giữ (reserve) số lượng sản phẩm trong 15 phút
    + Trạng thái: PENDING
- Khi thanh toán thành công:
    + Trừ kho vĩnh viễn
    + Trạng thái: COMPLETED
- Khi hết 15 phút hoặc hủy:
    + Hoàn lại kho (release)
    + Trạng thái: EXPIRED / CANCELLED

Vấn đề:
- Không thể dùng transaction kéo dài 15 phút (gây lock DB, deadlock)
- Cần cơ chế tách việc "giữ hàng" và "hoàn kho"
- Phải xử lý được trường hợp session user hết hạn hoặc product bị xóa

2. Đề xuất giải pháp:

Giải pháp 1: Transaction + trạng thái đơn hàng tạm (PENDING)

Ý tưởng:
- Không giữ transaction lâu
- Khi checkout:
    + Mở transaction ngắn
    + Trừ tạm stock ngay lập tức
    + Tạo Order với trạng thái PENDING + expiredAt = now + 15 phút
- Sau đó commit ngay

Luồng:
- ADD_TO_CART → chưa trừ kho
- CHECKOUT:
    1. begin transaction
    2. kiểm tra stock
    3. trừ stock
    4. tạo order (PENDING, expiredAt)
    5. commit
- PAY:
    1. begin transaction
    2. update order → COMPLETED
    3. commit
- Nếu hết hạn:
  → cần job riêng để hoàn kho

Ưu điểm:
- Transaction ngắn → không gây deadlock
- Dữ liệu nhất quán tại thời điểm checkout

Nhược điểm:
- Cần thêm cơ chế xử lý đơn hết hạn

---

Giải pháp 2: Scheduled Task (hoặc Interceptor) để hoàn kho

Ý tưởng:
- Dùng job chạy định kỳ (ví dụ mỗi 1 phút)
- Quét các order:
    + status = PENDING
    + expiredAt < currentTime
- Thực hiện hoàn kho

Luồng:
1. Scheduler chạy định kỳ
2. Query danh sách order hết hạn
3. Với mỗi order:
    - begin transaction
    - kiểm tra product còn tồn tại không
        + nếu đã bị xóa → chỉ update order = EXPIRED
    - nếu còn:
        + cộng lại stock
    - update order = EXPIRED
    - commit

Xử lý bẫy dữ liệu:
- Product bị xóa:
    + Không thể hoàn kho → chỉ đánh dấu EXPIRED
- Session user timeout:
    + Không ảnh hưởng vì job chạy độc lập DB

Ưu điểm:
- Tách biệt xử lý thời gian (15 phút) khỏi transaction
- Không giữ lock lâu
- Phù hợp hệ thống lớn

Nhược điểm:
- Có độ trễ (delay) giữa hết hạn và hoàn kho
- Cần quản lý scheduler

---
Phần 2: So sánh và Lựa chọn

Bảng so sánh:

| Tiêu chí                | Giải pháp 1: Transaction + PENDING        | Giải pháp 2: Scheduled Task hoàn kho       |
|------------------------|-------------------------------------------|--------------------------------------------|
| Tốc độ xử lý           | Nhanh (transaction ngắn, xử lý ngay)     | Trung bình (phụ thuộc chu kỳ scheduler)    |
| Độ an toàn dữ liệu     | Cao (đảm bảo tại thời điểm checkout)     | Cao (nếu job chạy ổn định, có retry)       |
| Tài nguyên bộ nhớ      | Thấp (không giữ transaction lâu)         | Trung bình (cần tài nguyên cho job định kỳ)|
| Độ phức tạp bảo trì    | Trung bình (quản lý trạng thái order)    | Cao hơn (thêm scheduler + xử lý edge case) |
| Xử lý timeout 15 phút  | Không tự xử lý được                      | Xử lý tốt (tự động hoàn kho)               |
| Khả năng mở rộng       | Tốt                                      | Rất tốt (có thể scale job riêng)           |

Nhận xét:
- Giải pháp 1 xử lý nhanh và đơn giản hơn trong transaction, nhưng không giải quyết được bài toán hết hạn 15 phút.
- Giải pháp 2 giải quyết triệt để việc hoàn kho, nhưng phụ thuộc vào scheduler và có độ trễ nhỏ.
- Hai giải pháp thực tế không nên tách rời mà cần kết hợp.

Chốt lựa chọn:

Trong bối cảnh thương mại điện tử có lượng truy cập cao, giải pháp phù hợp nhất là:
→ Kết hợp Giải pháp 1 (Transaction + PENDING) và Giải pháp 2 (Scheduled Task)

Lý do:
- Transaction ngắn giúp hệ thống chịu tải tốt, tránh deadlock.
- Scheduler đảm bảo tự động hoàn kho, không phụ thuộc user.
- Tách biệt rõ trách nhiệm:
    + Transaction xử lý real-time (checkout, thanh toán)
    + Scheduler xử lý background (hết hạn, cleanup)
- Dễ scale theo hướng microservice (tách service xử lý job riêng)

Kết luận:
- Không dùng long transaction
- Dùng trạng thái PENDING để giữ hàng
- Dùng Scheduled Task để đảm bảo không thất thoát kho
  → Đây là mô hình thực tế được sử dụng phổ biến trong các hệ thống e-commerce lớn