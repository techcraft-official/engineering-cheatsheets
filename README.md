# Engineering Cheatsheets (Tiếng Việt)

> Bộ tài liệu tra cứu nhanh hằng ngày cho Backend Engineer — tập trung vào các câu lệnh **chỉ đọc an toàn**, checklist phòng ngừa sự cố và quy tắc review PR thực chiến trên Production.

Triết lý của **TechCraft**: `Truth > Virality` · `Production > Theory`. Mọi câu SQL chẩn đoán trong repo này đều ưu tiên **an toàn trên Production** (không tự động hủy query hay khóa bảng).

---

## Danh mục `6` Cheat Sheets

| # | Chủ đề | Dùng khi nào |
|---:|---|---|
| **01** | [PostgreSQL Production Queries](./cheatsheets/postgresql-production-queries.md) | Kiểm tra `pg_stat_activity`, lock tree, dead tuples, unused index & `pg_stat_statements` |
| **02** | [HTTP Status Codes & Timeout Budget](./cheatsheets/http-status-and-timeouts.md) | Thiết kế API contract rõ ràng (`202`, `409`, `422`, `429`) & phân tầng timeout/keep-alive |
| **03** | [Redis Production Checklist](./cheatsheets/redis-production-checklist.md) | Đặt key namespace, TTL jitter, eviction, tránh `KEYS *` & bảo vệ big/hot key |
| **04** | [Kubernetes Graceful Shutdown](./cheatsheets/kubernetes-graceful-shutdown.md) | Triệt tiêu lỗi `502/504` khi rolling deploy với `preStop`, `SIGTERM` & probe đúng |
| **05** | [Code Review: Intent Before Implementation](./cheatsheets/code-review-intent-checklist.md) | Review PR theo hành vi, invariant, concurrency, rollback thay vì soi style |
| **06** | [SQL Anti-patterns & SARGable Rules](./cheatsheets/sql-antipatterns-sargable.md) | Chữa các bẫy làm mất index, N+1 ORM, `OFFSET` & Soft Delete unique constraint |

---

## Liên kết hệ sinh thái TechCraft

- **Lộ trình học:** [`backend-engineering-roadmap`](https://github.com/techcraft-official/backend-engineering-roadmap)
- **Đào sâu Database:** [`database-internals`](https://github.com/techcraft-official/database-internals)
- **Sơ đồ kiến trúc:** [`system-design-visualized`](https://github.com/techcraft-official/system-design-visualized)
- **Xử lý sự cố:** [`production-incident-handbook`](https://github.com/techcraft-official/production-incident-handbook)
- **Pattern phân tán:** [`distributed-systems-patterns`](https://github.com/techcraft-official/distributed-systems-patterns)
- **TechCraft Dev Insider (5 phần mở miễn phí):** [patreon.com/cw/techcraft_official](https://www.patreon.com/cw/techcraft_official?source=github)

Giấy phép: [MIT](./LICENSE)
