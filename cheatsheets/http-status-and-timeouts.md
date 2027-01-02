# 02 — HTTP Status Codes & Timeout Budget

## 1. Status Code hay dùng nhầm trong API thực tế

| Code | Ý nghĩa chuẩn | Dùng đúng khi nào |
|---:|---|---|
| **`200 OK`** | Thành công, trả kết quả ngay | Đọc hoặc cập nhật đồng bộ hoàn tất |
| **`201 Created`** | Đã tạo mới tài nguyên | `POST` tạo order/user (trả kèm state mới hoặc `Location`) |
| **`202 Accepted`** | **Đã tiếp nhận xử lý nền** | Tác vụ dài (export video/PDF) — trả kèm `job_id` & URL tra trạng thái, không giấu lỗi nền! |
| **`400 Bad Request`** | Lỗi cú pháp / thiếu trường bắt buộc | JSON hỏng, kiểu dữ liệu sai định dạng |
| **`401 Unauthorized`** | Chưa xác thực danh tính | Thiếu hoặc hết hạn JWT / API key |
| **`403 Forbidden`** | Đã xác thực nhưng không đủ quyền | User A gọi tài nguyên của User B (**chặn BOLA/IDOR**) |
| **`409 Conflict`** | Xung đột trạng thái hiện tại | Trùng `Idempotency-Key` khác payload, xung đột `version` Optimistic Lock |
| **`422 Unprocessable`** | Đúng cú pháp nhưng vi phạm luật nghiệp vụ | Số tiền âm, ngày kết thúc trước ngày bắt đầu |
| **`429 Too Many Req`** | Vượt rate limit | Luôn kèm header `Retry-After` |
| **`502 Bad Gateway`** | Proxy/LB nhận phản hồi hỏng từ upstream | Pod vừa đóng socket do deploy không graceful, hoặc Keep-Alive mismatch |
| **`503 Service Unavail`** | Server quá tải / bảo trì / dependency lõi down | Load shedding, mạch Circuit Breaker đang mở |
| **`504 Gateway Timeout`** | Upstream không trả lời kịp | Chờ downstream / DB vượt timeout budget của proxy |

## 2. Phân tầng Timeout Budget (lớn ở ngoài → nhỏ dần ở trong)

```text
Browser / Mobile Client : 10.0s
  └─ API Gateway / ALB  :  8.0s  (keep-alive idle: 60s)
       └─ App Server    :  5.0s  (server.keepAliveTimeout: 65s, headersTimeout: 66s)
            ├─ Redis    :  0.3s - 0.5s
            ├─ HTTP API :  2.0s - 3.0s
            └─ Postgres :  statement_timeout = 2.0s, lock_timeout = 1.0s
```

**Vì sao `server.keepAliveTimeout` phải lớn hơn idle timeout của LB?**
Nếu LB giữ kết nối rảnh `60s` mà Node.js tự đóng ở giây thứ `5`, sẽ có xác suất LB đẩy request mới vào đúng socket vừa đóng → nổ `502 Bad Gateway` ngẫu nhiên!

## 3. Quy tắc vàng cho `POST` & Retry

- Chỉ retry tự động với `GET/HEAD/PUT/DELETE` hoặc `POST` có **`Idempotency-Key`** rõ ràng.
- Không trả `200 OK` bọc `{ "error": true }` cho lỗi hệ thống — làm mù toàn bộ dashboard giám sát `5xx` và alert On-Call!

---

> **Thử trên TechCraft Hub** · [Chia ngân sách timeout](https://techcraft-official.github.io/playgrounds/retry/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=sheet_http) · **EN** [Budget a retry](https://techcraft-official.github.io/playgrounds/retry/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=sheet_http)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Bảng trên chuẩn hóa mã trạng thái và timeout rút gọn; nội dung chuyên sâu đi kỹ vào hợp đồng API idempotent, retryability và phân bổ deadline xuyên suốt chuỗi microservice.
> - **Đọc chuyên sâu:** [Backend Internals (Dev Insider)](https://www.patreon.com/collection/2114789)
> - **Xem giáo trình và học phí:** [Payment System (Udemy)](https://dub.sh/payment-udemy) · [Backend Engineering chuẩn Production (Udemy)](https://dub.sh/backend-udemy)
> - **Tài liệu liên quan trên GitHub:** [`system-design-visualized/04-load-balancer-api-gateway-cdn.md`](https://github.com/techcraft-official/system-design-visualized/blob/main/diagrams/04-load-balancer-api-gateway-cdn.md)
