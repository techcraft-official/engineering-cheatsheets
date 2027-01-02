# 05 — Code Review: Intent Before Implementation

> Một đoạn code có thể rất sạch nhưng giải sai bài toán. Trước khi soi từng dòng đặt tên hay format, reviewer nên xác nhận rõ **Intent** và **Rủi ro Production**.

## 1. Bốn câu hỏi Intent (đọc trước khi nhìn diff)

1. **User / Business outcome là gì?** Thay đổi hành vi *trước* và *sau* khi merge khác nhau ở điểm nào?
2. **Invariant nào tuyệt đối không được phép vỡ?** (Ví dụ: số dư không âm, 1 đơn không thanh toán 2 lần, user A không thấy dữ liệu user B.)
3. **Những gì nằm ngoài phạm vi PR này?** (Để tránh mở rộng scope không cần thiết.)
4. **Cách kiểm chứng & rollback là gì?** Nếu lỗi trên Production lúc `22:00`, tắt feature flag hay revert mất bao lâu?

## 2. Checklist rủi ro Production (chỉ tập trung điểm thực sự đau)

- **Concurrency & Idempotency:**
  - Có mẫu *check-then-act* (`if (!exists) insert`) ngoài transaction / thiếu `UNIQUE` constraint không?
  - Nếu client hoặc webhook gọi lặp 2 lần song song thì chuyện gì xảy ra?
- **Database & Migration:**
  - Có query nằm trong vòng lặp (**N+1**)? Có `SELECT *` hoặc thiếu pagination/limit?
  - Migration có tương thích ngược với **code cũ** đang chạy khi rolling deploy không? Đã có `lock_timeout` / `CONCURRENTLY` chưa?
- **Failure Modes & Timeouts:**
  - Mọi lời gọi HTTP / Redis / Queue mới có timeout tường minh không?
  - Có khối `try/catch` nuốt lỗi rồi trả `null` / `200 OK` giả không?
  - Có gọi HTTP ngoài bên trong **DB transaction** đang giữ connection pool không?
- **Security & Observability:**
  - Endpoint mới có kiểm tra **ownership/authorization** (`user_id` / `tenant_id`), không chỉ authentication?
  - Log có vô tình in token, password, email/SĐT nhạy cảm (PII) không?
  - Đã có metric / log lỗi đủ để khoanh vùng khi xảy ra sự cố chưa?

## 3. Phân loại góp ý rõ ràng cho tác giả

- **`[BLOCKER]`** — sai tính đúng đắn, lỗ hổng bảo mật, rủi ro mất dữ liệu hoặc sập Production.
- **`[SUGGESTION]`** — cải thiện thiết kế, dễ bảo trì hơn nhưng không chặn merge.
- **`[NIT]`** — chi tiết nhỏ về đặt tên/style (nên giao formatter/linter tự động thay vì tranh luận tay).

---

> **Thử trên TechCraft Hub** · [Thử review một thay đổi](https://techcraft-official.github.io/awesome-engineering/repo/eng-practices/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=sheet_code) · **EN** [Review a change](https://techcraft-official.github.io/awesome-engineering/repo/eng-practices/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=sheet_code)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Danh sách này gợi ý khung câu hỏi khi duyệt PR; chuỗi chuyên sâu đi vào phân tích invariant, biên lỗi đồng thời, đánh đổi thiết kế và tư duy review như Senior Engineer.
> - **Đọc chuyên sâu:** [Backend Internals (Dev Insider)](https://www.patreon.com/collection/2114789)
> - **Xem giáo trình và học phí:** [Backend Engineering chuẩn Production (Udemy)](https://dub.sh/backend-udemy)
> - **Tài liệu liên quan trên GitHub:** [`backend-engineering-roadmap`](https://github.com/techcraft-official/backend-engineering-roadmap)
