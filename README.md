# Engineering Cheatsheets (Tiếng Việt)

> Bộ tài liệu tra cứu nhanh hằng ngày cho Backend Engineer — tập trung vào các câu lệnh **chỉ đọc an toàn**, checklist phòng ngừa sự cố và quy tắc review PR thực chiến trên Production.

**Ví dụ thực tế** · Transaction nào đang giữ lock? Truy vấn sau liệt kê các phiên đang chờ lock cùng PID chặn chúng. Xem thời gian chờ và tác vụ liên quan trước khi cân nhắc can thiệp.

**Example** · Which transaction is holding a lock? List waiting sessions and their blocking PIDs, then inspect wait times and workloads before intervening.

```sql
SELECT pid AS waiting_pid, pg_blocking_pids(pid) AS blocking_pids
FROM pg_stat_activity
WHERE wait_event_type = 'Lock';
```

**Kết quả mẫu / Example** · `303 → {202}` nghĩa là phiên 303 đang đợi 202. Tra tiếp PID 202 để tìm phiên đầu chuỗi. / Session 303 waits on 202. Follow PID 202 to find the head blocker.

[Thử hàng đợi khóa](https://techcraft-official.github.io/playgrounds/migration/vi/?utm_source=github) · [Trace the queue](https://techcraft-official.github.io/playgrounds/migration/en/?utm_source=github) · [Playbook](https://github.com/techcraft-official/production-incident-handbook/blob/main/playbooks/03-zero-downtime-migration-lock.md)

[PostgreSQL · pg_blocking_pids](https://www.postgresql.org/docs/current/functions-info.html)

[Mô phỏng · Giới hạn tốc độ](https://techcraft-official.github.io/playgrounds/rate-limit/vi/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons&utm_content=engineering-cheatsheets) · [Simulation · Rate limits](https://techcraft-official.github.io/playgrounds/rate-limit/en/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons&utm_content=engineering-cheatsheets)

Triết lý của **TechCraft**: `Truth > Virality` · `Production > Theory`. Mọi câu SQL chẩn đoán trong repo này đều ưu tiên **an toàn trên Production** (không tự động hủy query hay khóa bảng).

---

> **Dùng câu truy vấn nào để tìm transaction đang giữ lock?**
> [Đọc ví dụ miễn phí](./cheatsheets/postgresql-production-queries.md)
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

## Tự kiểm chứng · Reproduce the result

Deadlock · Sau khi thống nhất thứ tự lấy khóa, số cạnh chờ trong chu trình giảm từ 2 xuống 0.

Deadlock · Circular wait edges, 2 → 0.

[Chạy 6 lab bằng Python](https://github.com/techcraft-official/production-incident-handbook/tree/main/production-failure-labs) · [Run the six labs](https://github.com/techcraft-official/production-incident-handbook/blob/main/production-failure-labs/README.en.md)

Trong thư mục `production-failure-labs` · From the lab directory

```sh
python -X utf8 labs.py deadlock --lang vi
python -X utf8 labs.py deadlock --lang en
```

Kết quả mô phỏng · Simulated results, not production benchmarks.

[Kiểm tra dead tuples](cheatsheets/postgresql-production-queries.md#dead-tuples) · [Thử VACUUM](https://techcraft-official.github.io/cases/postgresql-vacuum/vi/?utm_source=github&utm_medium=referral&utm_campaign=production-cases) · [Try VACUUM](https://techcraft-official.github.io/cases/postgresql-vacuum/en/?utm_source=github&utm_medium=referral&utm_campaign=production-cases)

## Học tiếp · Further study

Kiểm tra tiến trình giữ lock trước khi tối ưu SQL. *Identify lock holders before tuning the query.*

- [Dev Insider · Database Optimization (VI)](https://www.patreon.com/collection/2555584)
- [Udemy · Database Internals (VI)](https://dub.sh/database-udemy)

<details>
<summary>Khám phá tài liệu khác · More resources</summary>

- [Dev Insider · Đọc miễn phí bài đầu](https://www.patreon.com/posts/155821288?collection=2114789)
- [Dev Insider · Backend Internals](https://www.patreon.com/collection/2114789)
- [Dev Insider · Database Internals](https://www.patreon.com/collection/2115129)
- [Udemy · Backend Engineering chuẩn Production](https://dub.sh/backend-udemy)
- [Udemy · Production Database Design](https://dub.sh/db-design-udemy)
- [Udemy · Payment System · Thiết kế hệ thống thanh toán](https://dub.sh/payment-udemy)

</details>

- **Tài liệu liên quan trên GitHub:** [`backend-engineering-roadmap`](https://github.com/techcraft-official/backend-engineering-roadmap) · [`database-internals`](https://github.com/techcraft-official/database-internals) · [`system-design-visualized`](https://github.com/techcraft-official/system-design-visualized) · [`production-incident-handbook`](https://github.com/techcraft-official/production-incident-handbook) · [`distributed-systems-patterns`](https://github.com/techcraft-official/distributed-systems-patterns)

Giấy phép: [MIT](./LICENSE)
