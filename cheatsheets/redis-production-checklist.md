# 03 — Redis Production Checklist

## 1. Quy ước đặt tên Key an toàn (chống Cache Key Leak)

Luôn có cấu trúc cố định kèm **phạm vi phân tách tenant/user/locale**:

```text
{env}:{service}:{tenant_id}:{entity}:{id}:v{schema_version}
Ví dụ: prod:catalog:t102:product:9941:v2
```

- **Đổi schema dữ liệu?** Tăng hậu tố `:v3` thay vì `FLUSHDB` giữa giờ cao điểm.
- **Đừng bao giờ** quên `user_id`, `role`, `tenant_id` hoặc `locale` khi payload trả về phụ thuộc vào các yếu tố đó!

## 2. Năm quy tắc sống còn trên Production

1. **Cấm tuyệt đối `KEYS *` trên Production:** Redis chạy single-threaded cho command chính — `KEYS *` quét toàn bộ keyspace làm đóng băng toàn bộ hệ thống. Dùng **`SCAN`** theo từng lô nhỏ hoặc công cụ phân tích trên replica.
2. **Luôn đặt TTL + Random Jitter:** tránh Cache Avalanche khi hàng vạn key hết hạn cùng một giây:
   ```text
   ttl_seconds = base_ttl + random(0, int(base_ttl * 0.2))
   ```
3. **Chọn đúng `maxmemory-policy`:**
   - **Cache thuần** (mất dữ liệu nạp lại được từ DB): `allkeys-lru` hoặc `allkeys-lfu`.
   - **Queue / Rate limit / Session** (không được tự xóa bừa): `noeviction` + cảnh báo RAM sớm ở `70–75%`. Tách instance Redis khác với cache thuần!
4. **Cảnh giác Big Key & Hot Key:**
   - Big key (`> 100KB` string hoặc hash/list hàng trăm nghìn phần tử) làm spike độ trễ khi đọc/ghi/xóa → dùng **`UNLINK`** thay vì `DEL` (giải phóng RAM bất đồng bộ) và chia nhỏ dữ liệu.
   - Hot key (1 key chiếm `> 30%` RPS của shard) → cân nhắc tầng local in-memory cache rất ngắn (`1–5s`) ngay trong pod.
5. **Redis Down thì App sống thế nào?**
   - Dùng connect/command timeout cực ngắn (`200–500ms`) — đừng để Redis treo làm tắc toàn bộ app server.
   - Kết hợp **Singleflight / rate limit fallback** khi cache rớt để không đẩy 100% traffic đè sập PostgreSQL.

## 3. Lệnh kiểm tra nhanh an toàn

- `INFO memory` — xem `used_memory_human`, `maxmemory_human`, `mem_fragmentation_ratio`.
- `INFO stats` — xem `evicted_keys`, `keyspace_hits` / `keyspace_misses`.
- `SLOWLOG GET 10` — tìm 10 lệnh chậm gần nhất.

---

> **Thử trên TechCraft Hub** · [Gộp lượt đọc khi cache hết hạn](https://techcraft-official.github.io/playgrounds/stampede/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=sheet_redis) · **EN** [Coalesce cache misses](https://techcraft-official.github.io/playgrounds/stampede/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=sheet_redis)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Checklist này giúp rà nhanh rủi ro vận hành Redis; bản đầy đủ phân tích sâu memory fragmentation, hot key isolation, failover consistency và chiến lược phục hồi cache lạnh.
> - **Đọc chuyên sâu:** [Backend Internals (Dev Insider)](https://www.patreon.com/collection/2114789)
> - **Xem giáo trình và học phí:** [Backend Engineering chuẩn Production (Udemy)](https://dub.sh/backend-udemy)
> - **Tài liệu liên quan trên GitHub:** [Playbook 02 — Cache Stampede & Redis Failover](https://github.com/techcraft-official/production-incident-handbook/blob/main/playbooks/02-cache-stampede-redis-failover.md)
