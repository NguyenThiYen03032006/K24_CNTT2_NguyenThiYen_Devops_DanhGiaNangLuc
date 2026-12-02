# Bài làm DevOps – ShopLite

Họ tên: Nguyễn Thị Yến
Mã sinh viên:
Lớp: K24_CNTT2
Repository: https://github.com/NguyenThiYen03032006/K24_CNTT2_NguyenThiYen_Devops_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | Container `app` không kết nối được PostgreSQL (`UnknownHostException: postgres` hoặc lỗi xác thực mật khẩu), xem bằng `docker compose -f junior/docker-compose.yml logs app` | `junior/docker-compose.yml` đặt `DB_HOST: postgres` thay vì tên service `db`, và `db` dùng `${POSTGRES_PASSWORD}` trong khi `junior/.env.example` chỉ khai báo `DB_PASSWORD` | Sửa `DB_HOST: db` cho `app` và `POSTGRES_PASSWORD: ${DB_PASSWORD}` cho `db` trong `junior/docker-compose.yml` | `docker compose -f junior/docker-compose.yml logs app` và `curl http://localhost:8080/actuator/health` |
| 2 | Container `proxy` (Nginx) crash liên tục với lỗi `"server" directive is not allowed here in /etc/nginx/nginx.conf:1`, xem bằng `docker compose -f junior/docker-compose.yml logs proxy` | `junior/docker-compose.yml` mount `./nginx/default.conf` đè lên `/etc/nginx/nginx.conf` thay vì `/etc/nginx/conf.d/default.conf` | Sửa volume mount thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` | `docker compose -f junior/docker-compose.yml ps` và `curl -i http://localhost:8080/api/products` |
| 3 | Sau khi sửa mount, Nginx crash với lỗi `host not found in upstream "shop-app"`, xem bằng `docker compose -f junior/docker-compose.yml logs proxy` | `junior/nginx/default.conf` dùng `proxy_pass http://shop-app:8080;` không khớp tên service `app` trong `docker-compose.yml` | Đổi thành `proxy_pass http://app:8080;` trong `junior/nginx/default.conf` | `curl -i http://localhost:8080/api/products` trả HTTP 200 |
| 4 | Khi khởi động trên volume trống, `app` báo lỗi kết nối DB và phải khởi động lại | `depends_on: - db` chỉ chờ container `db` chạy chứ chưa chờ PostgreSQL sẵn sàng; thiếu `healthcheck` cho `db` và `app` | Thêm `healthcheck` (`pg_isready` cho `db`, `wget` `/actuator/health` cho `app`), dùng `depends_on` với `condition: service_healthy`, thêm `restart: unless-stopped` và `mem_limit: 512m` | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build && docker compose -f junior/docker-compose.yml ps` |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai trigger sự kiện:** `on.push.branches: ['release-*']` không kích hoạt khi push tag -> sửa thành `on.push.tags: ['release-*']`.
2. **Thiếu quyền ghi GHCR:** bổ sung `permissions: contents: read, packages: write`.
3. **Sai phiên bản Java:** `java-version: '11'` không chạy được project Java 17 -> sửa thành `'17'` và thêm `cache: gradle`.
4. **Sai thư mục chạy Gradle:** `./gradlew test` chạy ở root repo thay vì `app/` -> thêm `working-directory: app` và `chmod +x gradlew`.
5. **Sai build context Docker:** `context: .` không tìm thấy `Dockerfile` -> sửa thành `context: ./app`.
6. **Tên tài khoản GHCR viết hoa:** `github.repository_owner` chứa chữ hoa khiến GHCR từ chối tag -> chuyển sang chữ thường (`OWNER_LC`) trước khi build/push.
7. **Nâng cao:** tách job `test` và job `image` (`needs: test`), gắn thêm tag `:latest`, truyền `build-args: APP_VERSION=${{ github.ref_name }}`.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Nhờ AI rà soát lỗi trong `junior/docker-compose.yml`, `junior/nginx/default.conf` và cách cấu hình `healthcheck` không cần cài thêm `curl` | Gợi ý sửa `DB_HOST`, biến `DB_PASSWORD`, đường dẫn mount Nginx `/etc/nginx/conf.d/default.conf`, `proxy_pass http://app:8080`, dùng `pg_isready` và `wget` trên Alpine cho `healthcheck` | Giữ các chỉnh sửa đúng với cấu trúc service hiện tại; kiểm chứng thực tế bằng `docker compose up -d --build` và `curl` qua cổng 8080 |
| 2 | Nhờ AI kiểm tra lỗi `.github/workflows/release.yml` và cách xử lý tên owner viết hoa trên GHCR | Gợi ý đổi `branches` sang `tags`, thêm `permissions`, đổi JDK 17, `context: ./app`, tách job `needs: test`, chuyển `github.repository_owner` sang chữ thường và truyền `APP_VERSION` | Giữ và điều chỉnh đúng đường dẫn `app/` của repo; kiểm chứng bằng push tag `release-*` lên GitHub Actions và kéo image từ GHCR về chạy thử |
