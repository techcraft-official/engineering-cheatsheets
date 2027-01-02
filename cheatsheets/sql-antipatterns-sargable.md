# 06 — SQL Anti-Patterns & SARGable Rules

> **SARGable** (*Search ARGument ABLE*): điều kiện `WHERE` cho phép Database tận dụng trực tiếp B+Tree index thay vì quét cả bảng và tính toán lại từng dòng.

## 1. Bảng sửa nhanh `5` bẫy mất Index phổ biến

| Anti-Pattern (làm mất Index) | Cách viết đúng (SARGable) |
|---|---|
| `WHERE DATE(created_at) = '2026-12-28'` | `WHERE created_at >= '2026-12-28' AND created_at < '2026-12-29'` |
| `WHERE LOWER(email) = 'a@b.com'` *(chỉ có index thường)* | Tạo **Expression Index**: `ON users (LOWER(email))` hoặc dùng `citext` |
| `WHERE status || ':' || type = 'paid:card'` | Tách 2 điều kiện rời: `WHERE status = 'paid' AND type = 'card'` |
| `WHERE phone = 901234567` *(cột `VARCHAR`)* | Truyền đúng kiểu: `WHERE phone = '901234567'` (tránh ép kiểu ngầm) |
| `WHERE name LIKE '%nguyen%'` | Dùng **GIN trigram (`pg_trgm`)** hoặc công cụ full-text search chuyên dụng |

## 2. Ba bẫy ORM & Schema thiết kế hay gặp nhất

### N+1 Query (5 dòng code sạch bắn `1.001` câu SQL)
- Triệu chứng: load `1.000` đơn hàng rồi lặp `order.customer.name` → `1` query lấy list + `1.000` query lẻ qua mạng nội bộ.
- Cách sửa: dùng `JOIN` / eager loading / `WHERE id = ANY($1)` (gộp lô), và luôn bật đếm số query trên request trong môi trường dev/staging!

### Soft Delete phá hỏng `UNIQUE` constraint
- Nếu bạn đặt `UNIQUE(email)` trên bảng có cột `deleted_at`, user xóa tài khoản xong **không thể đăng ký lại bằng cùng email đó**!
- **Sửa bằng Partial Unique Index (PostgreSQL):**
  ```sql
  CREATE UNIQUE INDEX CONCURRENTLY idx_users_email_active
  ON users (email)
  WHERE deleted_at IS NULL;
  ```

### Bẫy `SELECT *` & `OFFSET` sâu
- `SELECT *` kéo cả cột `JSONB`/`TEXT` nặng làm tăng mạng, phá `Index-Only Scan` và dễ vỡ code khi schema tiến hóa.
- Thay `OFFSET 100000 LIMIT 20` bằng **Keyset/Cursor Pagination** `WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT 20`.

## 3. Trước khi thêm Index mới — tự hỏi 3 câu

1. Query này thực sự nằm trong top tốn tài nguyên (`pg_stat_statements` / `EXPLAIN`) chưa?
2. Thứ tự cột trong Composite Index đã ưu tiên **điều kiện bằng (`=`) trước khoảng (`>`, `<`, `BETWEEN`)** chưa?
3. Có index cũ nào là tiền tố thừa có thể gộp lại để giảm chi phí ghi (`INSERT/UPDATE`) không?

---

> **Thử trên TechCraft Hub** · [Ước lượng chi phí đọc index](https://techcraft-official.github.io/playgrounds/index-scan/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=sheet_sql) · **EN** [Estimate index read cost](https://techcraft-official.github.io/playgrounds/index-scan/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=sheet_sql)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Trang này liệt kê nhanh các mẫu truy vấn dễ làm mất index; bản đầy đủ mổ xẻ lý do Optimizer từ chối index, bài lab đo lường thực tế và cách thiết kế bảng tối ưu từ đầu.
> - **Đọc chuyên sâu:** [Database Optimization (Dev Insider)](https://www.patreon.com/collection/2555584)
> - **Xem giáo trình và học phí:** [Production Database Design (Udemy)](https://dub.sh/db-design-udemy)
> - **Tài liệu liên quan trên GitHub:** [`database-internals/05-query-planner-and-explain`](https://github.com/techcraft-official/database-internals/blob/main/05-query-planner-and-explain/README.md)
