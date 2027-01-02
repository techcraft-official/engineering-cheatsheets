# 04 — Kubernetes Graceful Shutdown Cheatsheet

## 1. Dòng thời gian chuẩn khi tắt 1 Pod (Zero `502` Deploy)

```text
t = 0s   : K8s đánh dấu pod Terminating
           ├─ Song song A: Gỡ IP khỏi Endpoints / Ingress / ALB
           └─ Song song B: Chạy lifecycle.preStop (sleep 5–10s)
t = 10s  : Hết preStop -> K8s gửi SIGTERM vào PID 1
           ├─ App đánh dấu readiness = FAIL
           ├─ Ngừng nhận kết nối mới (server.close())
           └─ Giữ DB Pool / Redis mở để request đang chạy hoàn tất!
t = 15s  : Request cuối cùng trả response xong
           └─ Đóng DB Pool, Redis, dừng Kafka consumer -> exit(0)
```

## 2. Cấu hình mẫu `Deployment` an toàn

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  template:
    spec:
      terminationGracePeriodSeconds: 45
      containers:
        - name: api
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "sleep 8"]
          startupProbe:
            httpGet: { path: /health/live, port: 8080 }
            failureThreshold: 30
            periodSeconds: 2
          livenessProbe:
            httpGet: { path: /health/live, port: 8080 }
            periodSeconds: 10
            failureThreshold: 3
          readinessProbe:
            httpGet: { path: /health/ready, port: 8080 }
            periodSeconds: 5
            failureThreshold: 2
```

**Công thức kiểm tra:**
`terminationGracePeriodSeconds` `>` `preStop_seconds` + `max_in_flight_request_seconds` + `5–10s` dự phòng.

## 3. Hai lỗi kinh điển khi viết Probe & Dockerfile

1. **Cho `/health/live` ping Database hoặc Redis:** khi DB chậm `3s`, K8s tưởng toàn bộ app treo và **restart dây chuyền cả cụm pod**, tạo bão kết nối lúc DB đang cần hồi phục! Chỉ kiểm tra dependency ở **`/health/ready`**.
2. **Dùng shell form `CMD "npm start"` trong Dockerfile:** `npm`/`sh` nuốt tín hiệu `SIGTERM` khiến container không bao giờ shutdown mượt và bị `SIGKILL` cứng sau `45s`. Hãy dùng **exec form** (`CMD ["node", "dist/server.js"]`) hoặc `tini`/`dumb-init`.

---

> **Thử trên TechCraft Hub** · [Bớt một máy khi đang có tải](https://techcraft-official.github.io/playgrounds/load-balancer/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=sheet_kubernetes) · **EN** [Remove a server under load](https://techcraft-official.github.io/playgrounds/load-balancer/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=sheet_kubernetes)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Cấu hình trên là khung mẫu tránh rớt request khi deploy; bản chuyên sâu mổ xẻ luồng SIGTERM, EndpointSlice propagation, connection draining và phối hợp probe theo tải thật.
> - **Đọc chuyên sâu:** [Backend Internals (Dev Insider)](https://www.patreon.com/collection/2114789)
> - **Xem giáo trình và học phí:** [Backend Engineering chuẩn Production (Udemy)](https://dub.sh/backend-udemy)
> - **Tài liệu liên quan trên GitHub:** [Playbook 07 — Graceful Shutdown & Lỗi 502 K8s](https://github.com/techcraft-official/production-incident-handbook/blob/main/playbooks/07-graceful-shutdown-502-k8s.md)
