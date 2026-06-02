# BÀI 1: Vận dụng cơ bản - Dọn dẹp code đo hiệu năng

## Phân tích

Việc chèn thủ công:

```java
long startTime = System.currentTimeMillis();
long endTime = System.currentTimeMillis();
```

trong từng phương thức làm vi phạm nguyên tắc **Separation of Concerns (SoC)**.

TransactionService chỉ nên xử lý nghiệp vụ thanh toán.

Việc đo thời gian và ghi log là chức năng phụ, không phải nghiệp vụ chính.

Khi đặt chung trong cùng một method sẽ gây:

- Code lặp lại nhiều nơi
- Code khó đọc
- Khó bảo trì
- Khó mở rộng

Đây là vấn đề **Code Tangling**.

Giải pháp phù hợp là dùng Spring AOP.

Tạo một Aspect riêng dùng `@Around Advice` để tự động đo thời gian cho tất cả method trong package:

```text
com.bank.digital.transaction.service
```

Như vậy:

- Service chỉ chứa business logic
- Logging tách riêng
- Code gọn hơn
- Dễ bảo trì hơn