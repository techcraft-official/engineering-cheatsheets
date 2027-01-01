# 01 — PostgreSQL Production Diagnostic Queries (Chỉ-Đọc An Toàn)

> Lưu ý: toàn bộ câu SQL dưới đây là **read-only**, an toàn chạy để chẩn đoán sự cố. Luôn tránh dùng `pg_terminate_backend` đại trà khi chưa xác định đúng `pid` gây chặn.

## 1. Xem các query đang chạy lâu hoặc đang chờ Lock / I/O

```sql
SELECT
  pid,
  usename,
  application_name,
  state,
  wait_event_type,
  wait_event,
  now() - query_start AS query_age,
  now() - xact_start  AS xact_age,
  left(query, 180)    AS query_preview
FROM pg_stat_activity
WHERE state <> 'idle'
  AND pid <> pg_backend_pid()
ORDER BY xact_start ASC NULLS LAST
LIMIT 25;
```

## 2. Tìm cây chặn Lock (ai đang chặn ai?)

```sql
SELECT
  blocked.pid           AS blocked_pid,
  blocked.usename       AS blocked_user,
  now() - blocked.query_start AS blocked_duration,
  left(blocked.query, 120)    AS blocked_query,
  blocking.pid          AS blocking_pid,
  blocking.state        AS blocking_state,
  left(blocking.query, 120)   AS blocking_query
FROM pg_stat_activity AS blocked
JOIN pg_stat_activity AS blocking
  ON blocking.pid = ANY(pg_blocking_pids(blocked.pid))
ORDER BY blocked_duration DESC;
```

## 3. Kiểm tra giao dịch treo `idle in transaction`

```sql
SELECT
  pid,
  application_name,
  client_addr,
  now() - xact_start  AS xact_age,
  now() - state_change AS idle_since,
  left(query, 160)    AS last_query
FROM pg_stat_activity
WHERE state = 'idle in transaction'
  AND now() - xact_start > interval '30 seconds'
ORDER BY xact_start ASC;
```

<a id="dead-tuples"></a>

## 4. Phát hiện bảng có nhiều Dead Tuples (nguy cơ bloat / trễ Autovacuum)

```sql
SELECT
  schemaname || '.' || relname AS table_name,
  n_live_tup,
  n_dead_tup,
  round(100.0 * n_dead_tup / GREATEST(n_live_tup + n_dead_tup, 1), 2) AS dead_pct,
  last_autovacuum,
  pg_size_pretty(pg_total_relation_size(relid)) AS total_size
FROM pg_stat_user_tables
WHERE n_dead_tup > 10000
ORDER BY n_dead_tup DESC
LIMIT 20;
```

`n_dead_tup` là ước tính. Ví dụ 50.000 dead tuples và 450.000 live tuples cho tỉ lệ 10% theo số dòng. Không thể suy ra 10% dung lượng sẽ được trả về hệ điều hành. Kiểm tra giao dịch và snapshot cũ trước khi kết luận.

Estimated dead rows are not reclaimable bytes. Check long-running transactions and old snapshots. [Thử mô phỏng](https://techcraft-official.github.io/cases/postgresql-vacuum/vi/?utm_source=github) · [Try the simulation](https://techcraft-official.github.io/cases/postgresql-vacuum/en/?utm_source=github)

## 5. Tìm Index không được sử dụng (ứng viên rà soát gỡ bỏ)

> Chỉ đánh giá sau ít nhất **2–4 tuần** thống kê ổn định (`pg_stat_reset` chưa mới chạy) và kiểm tra xem index có phục vụ ràng buộc `UNIQUE`/FK hoặc job quý/năm không!

```sql
SELECT
  s.schemaname || '.' || s.relname AS table_name,
  s.indexrelname AS index_name,
  s.idx_scan,
  pg_size_pretty(pg_relation_size(s.indexrelid)) AS index_size
FROM pg_stat_user_indexes s
JOIN pg_index i ON i.indexrelid = s.indexrelid
WHERE s.idx_scan = 0
  AND NOT i.indisunique
  AND NOT i.indisprimary
ORDER BY pg_relation_size(s.indexrelid) DESC
LIMIT 25;
```

## 6. Top query tốn tổng thời gian nhất (`pg_stat_statements`)

```sql
SELECT
  calls,
  round(total_exec_time::numeric, 1) AS total_ms,
  round(mean_exec_time::numeric, 2)  AS mean_ms,
  rows,
  left(query, 180) AS query_preview
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 15;
```

---

> **Đi sâu hơn từ chủ đề này (TechCraft):** Cheat sheet này tập trung vào các câu SQL chỉ đọc lúc cần kiểm tra nhanh; bản chuyên sâu giải thích bản chất từng bộ đếm hệ thống và cách ra quyết định tối ưu có căn cứ.
> - **Đọc chuyên sâu:** [Database Optimization (Dev Insider)](https://www.patreon.com/collection/2555584)
> - **Xem giáo trình và học phí:** [Database Internals (Udemy)](https://dub.sh/database-udemy)
> - **Tài liệu liên quan trên GitHub:** [`database-internals`](https://github.com/techcraft-official/database-internals)
