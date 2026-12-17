---
title: Cơ sở dữ liệu và bộ nhớ đệm
description: Lựa chọn, kết nối, bền vững và ranh giới di chuyển SQLite, PostgreSQL và Redis
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Cơ sở dữ liệu, Bộ nhớ đệm, Vận hành, Tiếng Việt
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Trước dùng cấu hình mặc định

MoviePilot mặc định dùng **SQLite + bộ nhớ đệm trong tiến trình (cachetools)**. Triển khai lần đầu không cần PostgreSQL hoặc Redis, trước kiểm chứng quy trình nghiệp vụ, rồi theo lượng dữ liệu, đồng thời và năng lực bảo trì quyết định có chuyển không.

| Thành phần | Phụ trách gì | Không phụ trách gì |
| --- | --- | --- |
| SQLite / PostgreSQL | Lưu dữ liệu bền vững như người dùng, đăng ký theo dõi, trang nguồn, lịch sử và cấu hình hệ thống | Không trực tiếp lưu tập tin media |
| Bộ nhớ đệm trong tiến trình / Redis | Bộ nhớ đệm và dữ liệu chia sẻ thời gian chạy | Không thay thế cơ sở dữ liệu chính và sao lưu |
| Hệ thống tập tin | Media, tập tin cấu hình, dữ liệu tập tin plugin và nhật ký | Không tự động gồm cơ sở dữ liệu bên ngoài |

Chuyển bộ nhớ đệm tới Redis không tự động di chuyển dữ liệu SQLite tới PostgreSQL.

# SQLite

Cơ sở dữ liệu mặc định nằm tại `user.db` của thư mục cấu hình thực tế. Thư mục cấu hình nên bền vững, và dùng hệ thống tập tin tại máy đáng tin; tránh để nhiều phiên bản đồng thời ghi cùng một tập tin.

`DB_WAL_ENABLE` hiện mặc định bật. Khi cơ sở dữ liệu bận, ghi chậm hoặc đĩa đầy, trước kiểm tra đĩa thực tế, tác vụ đồng thời và nhật ký, đừng qua xóa tập tin WAL hoặc sửa số phiên bản di chuyển xử lý.

Khi cần sao lưu trực tuyến dùng `moviepilot database backup`, xem [Sao lưu và khôi phục](/vi/backup).

## Nén ngoại tuyến

Sau khi dọn định giờ, SQLite sẽ tái sử dụng trang đã giải phóng. Muốn thu nhỏ tập tin kho chính, trước tạo và kiểm tra sao lưu, rồi dừng MoviePilot và tiến trình khác dùng cùng cơ sở dữ liệu. Sau khi dành khoảng hai lần kích thước tập tin kho hiện tại không gian trống trên đĩa kho chính nằm thực hiện nén.

```shell
moviepilot database compact --confirm
```

Lệnh xử lý `user.db` thư mục cấu hình hiện tại, hiển thị kích thước tập tin trước và sau nén. Khi cơ sở dữ liệu vẫn bị chiếm, chờ kết nối khác đóng rồi thực hiện.
Triển khai mã nguồn có thể dùng môi trường ảo dự án thực hiện `python -m app.cli database compact --confirm`.

Triển khai Docker Compose dùng biến môi trường và gắn `/config` dịch vụ gốc.

```shell
docker compose stop <service>
docker compose run --rm --no-deps --entrypoint moviepilot <service> database compact --confirm
docker compose start <service>
```

# PostgreSQL

Phù hợp tình huống sẵn sàng duy trì cơ sở dữ liệu độc lập. Trước khi dùng tạo cơ sở dữ liệu và tài khoản chuyên dụng, và bảo đảm tài khoản có quyền di chuyển kho chính cần; khi dùng schema độc lập plugin, còn cần đối chiếu quyền dùng schema, lập bảng plugin cần.

Tham số kết nối MoviePilot:

```env
DB_TYPE=postgresql
DB_POSTGRESQL_HOST=postgresql
DB_POSTGRESQL_PORT=5432
DB_POSTGRESQL_DATABASE=moviepilot
DB_POSTGRESQL_USERNAME=moviepilot
DB_POSTGRESQL_PASSWORD=xin thay bằng mật khẩu phức tạp độc lập
```

`postgresql` áp dụng tên dịch vụ trong cùng mạng Compose. Khi cơ sở dữ liệu ở máy chủ hoặc máy khác nên dùng địa chỉ MoviePilot thực tế tới được, chứ không trực tiếp sao chép `localhost`. Triển khai tập tin khóa xem [Tham chiếu cấu hình](/vi/configuration).

## Bền vững và phiên bản

- Rõ ràng chọn phiên bản chính PostgreSQL, đừng để nhãn không phiên bản tự động xuyên phiên bản chính đổi định dạng dữ liệu.
- Ảnh PostgreSQL 17 và sớm hơn thường gắn `/var/lib/postgresql/data`; ảnh chính thức 18+ điều chỉnh bố cục thư mục, cụ thể lấy giải thích ảnh đã chọn làm chuẩn.
- Nâng cấp ảnh cơ sở dữ liệu và nâng cấp MoviePilot là hai việc, trước sao lưu riêng và theo quy trình nâng cấp của chính cơ sở dữ liệu xử lý.
- `pg_dump`, `pg_restore` cần tương thích phiên bản phía máy chủ; đừng dùng máy khách cũ sao lưu máy chủ phiên bản chính cao hơn.

Quy ước thư mục và nâng cấp ảnh chính thức xem [Giải thích ảnh Postgres](https://hub.docker.com/_/postgres).

## Hồ kết nối

Kích thước hồ mặc định và tham số tràn xem [Chỉ mục mục cấu hình](/vi/configuration-reference). Trước khi tăng lớn hồ kết nối, nên đối chiếu tổng hạn mức `max_connections` cơ sở dữ liệu, hồ kết nối đồng bộ và bất đồng bộ, kết nối plugin và máy khách khác.

MoviePilot đầy đủ chức năng dùng một API worker đơn. Đừng qua tăng lớn `API_WORKERS` giải quyết vấn đề đồng thời cơ sở dữ liệu, nếu không sẽ liên quan chạy trùng mặt điều khiển lên lịch, giám sát và plugin; chẩn đoán xem [Doctor](/vi/doctor).

# Redis

Khi cần bộ nhớ đệm bên ngoài, trước triển khai Redis mang xác thực và chiến lược bền vững, rồi cấu hình:

```env
CACHE_BACKEND_TYPE=redis
CACHE_BACKEND_URL=redis://:xin thay bằng mật khẩu Redis@redis:6379/0
```

- Trong cùng mạng Compose dùng tên dịch vụ, không cần phơi bày 6379 tới mạng công cộng.
- Khi mật khẩu trong URL chứa ký tự giữ như `@`, `:`, cần mã hóa URL đúng.
- Khi cùng Redischứa nhiều ứng dụng, trước đánh giá chiến lược bộ nhớ và quyền quản lý; đừng thực hiện `FLUSHALL` với phiên bản chia sẻ để dọn bộ nhớ đệm MoviePilot.
- Sao lưu cơ sở dữ liệu không tự động sao lưu dịch vụ Redis độc lập. Có cần giữ bộ nhớ đệm và sự thật chạy của nó không, nên theo công dụng thực tế sắp xếp.

Sau khi cấu hình khởi động lại và kiểm tra nhật ký, xác nhận dùng là phần phụ trợ bộ nhớ đệm dự kiến.

# Di chuyển dữ liệu

Sửa `DB_TYPE` chỉ đổi mục tiêu kết nối, **không sao chép dữ liệu cũ**. Di chuyển SQLite và PostgreSQL còn liên quan loại trường, JSON, ràng buộc, chuỗi tự tăng, dữ liệu độc lập plugin và revision Alembic hiện tại.

Quy trình kiến nghị:

1. Ghi lại phiên bản MoviePilot và loại cơ sở dữ liệu hiện tại, sao lưu đầy đủ.
2. Diễn tập trên mục tiêu cách ly, giữ phiên bản nguồn dừng ghi hoặc dùng ảnh chụp nhất quán.
3. Dùng phương án di chuyển khớp cấu trúc hiện tại, kiểm tra bảng, ràng buộc, chuỗi và dữ liệu nghiệp vụ.
4. Dùng cơ sở dữ liệu đích khởi động cùng phiên bản MoviePilot, quan sát di chuyển và trạng thái khỏe.
5. Kiểm chứng người dùng, đăng ký theo dõi, lịch sử, plugin và tác vụ mới, xác nhận rồi chuyển kết nối chính thức.

> Đừng sao chép giá trị `alembic_version` cố định trong tài liệu bản cũ, cũng đừng thủ công sửa số phiên bản vòng qua di chuyển. Nâng cấp bình thường V2 tới V3 tự nó không yêu cầu đổi cơ sở dữ liệu; giữ kết nối cơ sở dữ liệu gốc là được.
{.is-danger}

Khi gặp xung đột cấu trúc trước lưu lỗi và sao lưu, theo [Xử lý sự cố](/vi/troubleshooting) định vị, không trong kho sản xuất thực hiện lặp lại tập lệnh dọn bảng ghép trên mạng.
