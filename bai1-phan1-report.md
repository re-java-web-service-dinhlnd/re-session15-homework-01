# Bài tập 1 - Phần 1: Phân tích logic

## Câu hỏi

Tại sao tài khoản 'user' (không phải ADMIN) vẫn có thể truy cập được `/admin/orders` sau khi đăng nhập?

## Trả lời

Trong cấu hình `SecurityFilterChain` hiện tại, chỉ có hai quy tắc phân quyền:

```java
.requestMatchers("/").permitAll()
.anyRequest().authenticated()
```

Spring Security đánh giá các quy tắc **theo thứ tự từ trên xuống dưới**. Khi người dùng truy cập `/admin/orders`:

1. Quy tắc đầu tiên `requestMatchers("/").permitAll()` **không khớp** vì đường dẫn là `/admin/orders`, không phải `/`.
2. Quy tắc tiếp theo `anyRequest().authenticated()` **khớp** — quy tắc này chỉ yêu cầu người dùng **đã đăng nhập**, mà **không kiểm tra vai trò** (role).

Do đó, bất kỳ người dùng nào đã đăng nhập thành công (kể cả tài khoản `user` với role `USER`) đều thỏa mãn điều kiện `authenticated()` và được phép truy cập `/admin/orders`.

**Nguyên nhân gốc rễ:** Cấu hình thiếu quy tắc phân quyền theo vai trò cho đường dẫn `/admin/**`. Cần bổ sung `.requestMatchers("/admin/**").hasRole("ADMIN")` **trước** `anyRequest().authenticated()` để chỉ cho phép người dùng có vai trò ADMIN truy cập các trang quản trị.
