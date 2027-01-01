# Engineering Cheatsheets (Tiếng Việt)

> Bộ tài liệu tra cứu nhanh hằng ngày cho Backend Engineer — tập trung vào các câu lệnh **chỉ đọc an toàn**, checklist phòng ngừa sự cố và quy tắc review PR thực chiến trên Production.

**Ví dụ thực tế** · Giới hạn 100 request/giây trên từng máy chủ. Với 4 máy và tải chia đều, một client có thể gửi tới 400 request/giây. Kiểm tra giới hạn được áp dụng ở đâu trước khi tăng số máy.

**Example** · At 100 requests/s per server, one client can reach 400 requests/s across four evenly loaded servers. Check where the limit is enforced before scaling out.

[Thử mô phỏng](https://techcraft-official.github.io/playgrounds/rate-limit/vi/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons&utm_content=engineering-cheatsheets) · [Try the simulation](https://techcraft-official.github.io/playgrounds/rate-limit/en/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons&utm_content=engineering-cheatsheets)

Triết lý của **TechCraft**: `Truth > Virality` · `Production > Theory`. Mọi câu SQL chẩn đoán trong repo này đều ưu tiên **an toàn trên Production** (không tự động hủy query hay khóa bảng).

---

> **Dùng câu truy vấn nào để tìm transaction đang giữ lock?**
> [Đọc ví dụ miễn phí](./cheatsheets/postgresql-production-queries.md) · [Học tiếp với Database Optimization trên Dev Insider](https://www.patreon.com/collection/2555584)
>
> [Bài tập trên TechCraft Hub · Diễn tập khôi phục PostgreSQL](https://techcraft-official.github.io/awesome-engineering/repo/awesome-postgres/vi/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons)
>
> [English · Practice a PostgreSQL point-in-time restore](https://techcraft-official.github.io/awesome-engineering/repo/awesome-postgres/en/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons)

## Mẫu thực hành miễn phí · Free templates

- [Phiếu review API](./templates/api-review.md) · [API design review](./templates/api-review.en.md)
- [Kiểm thử giao diện mobile trước khi chia sẻ](./cheatsheets/mobile-ui.md) · [Mobile UI checklist](./cheatsheets/mobile-ui.en.md)

## Chọn nhanh Cheat Sheet theo tình huống

```mermaid
flowchart TD
  Q{"Bạn đang xử lý việc gì?"}
  Q -->|"Query chậm / Lock / Bloat"| PG["01. PostgreSQL Queries & 06. SQL Anti-patterns"]
  Q -->|"Timeout / API 4xx-5xx"| HTTP["02. HTTP Status & Timeouts"]
  Q -->|"Redis memory / Hot key"| RD["03. Redis Production Checklist"]
  Q -->|"Deploy dính 502 / 504"| K8S["04. K8s Graceful Shutdown"]
  Q -->|"Review Pull Request"| CR["05. Code Review Intent"]
```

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

> *Cheat sheet giúp tra cứu nhanh khi review PR hoặc trực Production. Để hiểu rõ cơ chế phía sau từng tham số, câu query và quyết định vận hành:*

- **TechCraft Dev Insider (Patreon):** [Đọc miễn phí bài đầu](https://www.patreon.com/posts/155821288?collection=2114789) · [Backend Internals](https://www.patreon.com/collection/2114789) · [Database Internals](https://www.patreon.com/collection/2115129) · [Database Optimization](https://www.patreon.com/collection/2555584)
- **Khóa học video trên Udemy:** [Backend Engineering chuẩn Production](https://dub.sh/backend-udemy) · [Database Internals](https://dub.sh/database-udemy) · [Production Database Design](https://dub.sh/db-design-udemy) · [Payment System · Thiết kế hệ thống thanh toán](https://dub.sh/payment-udemy)
- **Tài liệu liên quan trên GitHub:** [`backend-engineering-roadmap`](https://github.com/techcraft-official/backend-engineering-roadmap) · [`database-internals`](https://github.com/techcraft-official/database-internals) · [`system-design-visualized`](https://github.com/techcraft-official/system-design-visualized) · [`production-incident-handbook`](https://github.com/techcraft-official/production-incident-handbook) · [`distributed-systems-patterns`](https://github.com/techcraft-official/distributed-systems-patterns)

Giấy phép: [MIT](./LICENSE)
