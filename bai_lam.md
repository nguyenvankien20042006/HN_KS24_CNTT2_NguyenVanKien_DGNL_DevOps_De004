# Bài làm DevOps – ShopLite

Họ tên: Nguyễn Văn Kiên
Mã sinh viên: HN-PTIT-072
Lớp: CNTT2
Repository: https://github.com/nguyenvankien20042006/HN_KS24_CNTT2_NguyenVanKien_DGNL_DevOps_De004

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [ ] 4.1.2 Nginx  - [ ] 4.1.3 PostgreSQL
- [ ] 4.2.1 Dockerfile  - [ ] 4.2.2 docker-compose  - [ ] 4.2.3 CI

*(Ghi chú: 4.1.2–4.2.3 và 4.3 được hoàn thiện và push trong Pha 2).*

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose -f junior/docker-compose.yml up -d --build` báo `service "web" depends on undefined service "api"` ở stdout | Service backend trong `junior/docker-compose.yml` tên là `shop`, nhưng `web.depends_on` lại khai báo `api` | Đổi `web.depends_on` thành `shop` với `condition: service_healthy` | `docker compose -f junior/docker-compose.yml config` và `docker compose -f junior/docker-compose.yml ps` |
| 2 | Container `web` lỗi khi khởi động (`not a directory` khi mount `/etc/nginx/conf.d/default.conf`, xem bằng `docker compose logs web` / output `up`) | `junior/docker-compose.yml` gắn thư mục `./nginx` vào đường dẫn tệp `/etc/nginx/conf.d/default.conf` | Sửa mount thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` | `docker compose -f junior/docker-compose.yml ps` thấy `web` trạng thái `Up` |
| 3 | Container `shop` lỗi kết nối DB (`FATAL: database "shoplite" does not exist`, xem ở `docker compose -f junior/docker-compose.yml logs shop`) | `db` đặt `POSTGRES_DB: shop` không khớp với `DB_NAME: shoplite` của `shop` | Sửa `POSTGRES_DB: shoplite` trong `junior/docker-compose.yml` | `docker compose -f junior/docker-compose.yml logs shop` không còn lỗi DB; `curl http://localhost:8085/actuator/health` |
| 4 | Gọi `http://localhost:8085/api/products` trả `502 Bad Gateway`; log `web` báo `Connection refused` tới `shop:8080` | `shop` chạy ở cổng `9090` (`SERVER_PORT: "9090"`), nhưng `junior/nginx/default.conf` lại `proxy_pass http://shop:8080;` | Sửa `junior/nginx/default.conf` thành `proxy_pass http://shop:9090;` | `curl -i http://localhost:8085/api/products` trả `200`, `curl http://localhost:8085/actuator/health` trả `UP` và `db: UP` |
| 5 | Trên volume trống, `shop` khởi động sớm khi `db` chưa sẵn sàng nhận kết nối; `db` và `shop` chưa có trạng thái `healthy` (xem ở `docker compose ps` và `docker inspect`) | Thiếu `healthcheck` cho `db` và `shop`; `shop.depends_on` chỉ chờ container `db` start chứ chưa chờ `service_healthy` | Thêm `healthcheck` cho `db` (`pg_isready -U shoplite -d shoplite`) và `shop` (`wget` `/actuator/health` cổng 9090), dùng `condition: service_healthy`, đồng thời thêm `restart: unless-stopped` cho 3 service và `mem_limit: 512m` cho `shop` (4.3.4a, b) | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build`, `docker compose -f junior/docker-compose.yml ps`, `docker inspect --format "{{.RestartCount}}" shoplite-tk-shop-1` trả `0`, `docker inspect --format "{{.HostConfig.Memory}}" shoplite-tk-shop-1` trả `536870912` |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai trigger**: Đang dùng `on: release: types: [published]` nên push tag `phat-hanh-*` không kích hoạt workflow → đổi thành `on: push: tags: ['phat-hanh-*']`.
2. **Thiếu quyền ghi GHCR**: `permissions` chỉ có `contents: read` → thêm `packages: write`.
3. **Thiếu `distribution` ở `actions/setup-java@v4`**: Gây lỗi khi chạy bước cài Java → bổ sung `distribution: temurin` và `gradle/actions/setup-gradle@v4`.
4. **Lỗi gọi `gradlew` trên Linux**: `run: gradlew test` không tìm thấy lệnh trên `ubuntu-latest` → sửa thành `./gradlew test`.
5. **Không đẩy image**: `push: false` ở `docker/build-push-action@v6` → sửa thành `push: true`.
6. **Chuẩn hóa chữ thường và phần nâng cao (4.3.4 c, d)**: Chuyển `github.repository_owner` về chữ thường, tách job `test` và `image` (`needs: test`) để chỉ push khi test xanh, gắn thêm tag `latest`, và truyền `build-args: APP_VERSION=${{ github.ref_name }}` để `GET /api/version` trả đúng tên tag.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Hoàn thiện script 4.1.2, 4.1.3 và chuẩn hóa line ending trên Windows | Viết `intern/run_nginx.sh` và `intern/run_db.sh` dùng `docker rm -f ... || true` trước `docker run -d` với đủ tham số tên, cổng, volume, memory, restart policy | **Giữ** cấu trúc idempotent; **sửa** bỏ dòng `#!/bin/sh` bị lặp ở `run_nginx.sh` và ép LF (`core.autocrlf input`) để chạy chuẩn trên Linux. Đã kiểm chứng chạy mỗi script 2 lần liên tiếp không lỗi và `curl http://localhost:8084`. |
| 2 | Thiết kế `app/Dockerfile` multi-stage nhỏ gọn (<300MB), user thường, `HEALTHCHECK` | Dùng `gradle:8.10.2-jdk17-alpine` build `bootJar` rồi copy sang `eclipse-temurin:17-jre-alpine`, tạo user `app`, thêm `ARG/ENV APP_VERSION=dev` và `HEALTHCHECK` bằng `wget` | **Giữ** kiến trúc 2 stage và user `app`; **sửa** đổi BuildKit cache mount từ `/home/gradle/.gradle` sang `/root/.gradle` (vì kiểm tra `id`/`env` trong image gradle thấy chạy bằng `root`), thêm `-Djava.net.preferIPv4Stack=true`, và dùng `${SERVER_PORT:-8080}` trong `HEALTHCHECK` để tương thích cả cổng 8080 lẫn cổng 9090 của `junior/`. |
| 3 | Viết `docker-compose.yml` gốc (4.2.2) và `.github/workflows/ci.yml` (4.2.3) | Khai báo `database` + `shop`, đọc đúng 5 khóa từ `.env`, khai báo `volumes` + `networks` ở cấp gốc; CI chạy `test`, `bootJar`, upload artifact `app-jar` | **Giữ** toàn bộ và bổ sung `healthcheck` + `condition: service_healthy` cho `database`, `restart: on-failure` cho `shop`. Đã kiểm chứng `POST /api/products`, `down` rồi `up -d` dữ liệu vẫn còn. |
| 4 | Chẩn đoán lỗi `junior/` và sửa `.github/workflows/release.yml` (4.3.1, 4.3.2, 4.3.4) | Liệt kê 5 lỗi ở `junior/` (`depends_on: api`, mount thư mục vào file, lệch `POSTGRES_DB`, `proxy_pass :8080`, thiếu healthcheck) và các lỗi ở `release.yml` (trigger, `packages: write`, `distribution`, `./gradlew`, `push: true`, `needs: test`, `latest`, `APP_VERSION`) | **Giữ** các bản sửa và **bổ sung** kiểm chứng trên volume trống (`down -v` rồi `up -d --build`), xác nhận `RestartCount=0`, `Memory=536870912`, chỉ `web` mở cổng `8085`, và test `--build-arg APP_VERSION=phat-hanh-1`. |
