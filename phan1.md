# Phân tích lỗi "Invalid JWT" trong MovieTicketJwtExample

## Nguyên nhân

JWT không hợp lệ vì **key dùng để ký (sign) khác với key dùng để xác minh (verify)**.

- Dòng 32: `signWith(key, SignatureAlgorithm.HS256)` — JWT được ký bằng `key`.
- Dòng 38: `Key differentKey = Keys.secretKeyFor(SignatureAlgorithm.HS256);` — một key **mới, khác hoàn toàn** được tạo ra.
- Dòng 42: `setSigningKey(differentKey)` — parser dùng `differentKey` để xác minh JWT.

Vì `Keys.secretKeyFor()` sinh ra một key ngẫu nhiên mới mỗi lần gọi, `differentKey` và `key` là hai key khác nhau về mặt mã hoá. Do đó, quá trình xác minh chữ ký số thất bại, ném ra ngoại lệ `io.jsonwebtoken.security.SignatureException` (cha của `JwtException`), và bị catch bởi khối `catch (Exception e)` → in ra "Invalid JWT".

## Liên quan đến quy trình tạo và xác minh JWT

Quy trình JWT đúng chuẩn gồm 2 bước:

1. **Tạo (sign):** Dùng một secret key để ký header + payload, tạo ra chữ ký số. Bất kỳ thay đổi nào ở payload sau khi ký đều làm chữ ký không còn hợp lệ.
2. **Xác minh (verify):** Dùng **chính xác cùng một secret key** để giải mã và kiểm tra chữ ký số. Nếu key không khớp — dù chỉ khác 1 bit — quá trình xác minh sẽ thất bại.

Trong code lỗi, bước 1 dùng `key` nhưng bước 2 dùng `differentKey`, vi phạm nguyên tắc "cùng một key cho cả sign và verify", dẫn đến "Invalid JWT".
