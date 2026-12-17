---
title: Sao lưu và khôi phục
description: Sao lưu nhất quán trực tuyến cơ sở dữ liệu, lưu trữ cấu hình, khôi phục ngoại tuyến và nghiệm thu di chuyển
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Sao lưu, Vận hành, Nâng cấp, Tiếng Việt
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Cần sao lưu nội dung nào

| Nội dung | Gồm gì | Cách sao lưu |
| --- | --- | --- |
| Cơ sở dữ liệu chính MoviePilot | Người dùng, trang nguồn, đăng ký theo dõi, lịch sử, cấu hình hệ thống và plugin v.v. | Dùng sao lưu cơ sở dữ liệu tích hợp hoặc công cụ cơ sở dữ liệu tương ứng |
| Thư mục cấu hình đầy đủ | `app.env`, tập tin cấu hình như phân loại, dữ liệu tập tin plugin, khóa và dữ liệu chạy | Sau khi dừng ghi lưu trữ thư mục cấu hình thật |
| Cấu hình triển khai bên ngoài | Compose, biến môi trường, tập tin secret, proxy ngược, kết nối cơ sở dữ liệu bên ngoài | Sao lưu riêng, và bảo vệ thông tin xác thực |
| Cơ sở dữ liệu riêng plugin và dịch vụ bên ngoài | Dữ liệu độc lập plugin, trình tải, PostgreSQL, Server riêng v.v. | Theo định dạng và quy trình khôi phục riêng sao lưu |
| Tập tin media | Tập tin nguồn tải xuống, kết quả sắp xếp, phụ đề và tập tin lấy thông tin | Ảnh chụp hệ thống tập tin hoặc sao lưu tập tin độc lập |

Sao lưu cơ sở dữ liệu không gồm mọi tập tin media, cũng không bằng sao lưu cả NAS. `/config` của Docker là đường dẫn container, khi sao lưu nên trước tìm thư mục thật máy chủ tương ứng; cài đặt tại máy dùng `moviepilot config path` xác nhận.

# Tạo và kiểm tra sao lưu cơ sở dữ liệu

CLI tại máy:

```shell
moviepilot database backup
moviepilot database list
```

Từ danh sách sao chép tên tập tin thực tế, rồi kiểm tra:

```shell
moviepilot database verify <filename>
```

Triển khai Docker Compose, thực hiện trong thư mục tập tin Compose nằm, ví dụ tên dịch vụ là `moviepilot`:

```shell
docker compose exec moviepilot moviepilot database backup
docker compose exec moviepilot moviepilot database list
docker compose exec moviepilot moviepilot database verify <filename>
```

Tên dịch vụ `moviepilot` ở đây và `container_name` không nhất định giống nhau. Nội dung dấu ngoặc nhọn là chỗ giữ, đừng thực hiện nguyên văn. Lệnh sao lưu sẽ truy cập cơ sở dữ liệu cấu hình hiện tại chỉ tới, trước khi thực hiện xác nhận kết nối là phiên bản cần bảo vệ.

SQLite dùng API sao lưu trực tuyến; PostgreSQL dùng định dạng custom của `pg_dump`. Khi triển khai mã nguồn dùng PostgreSQL, cần trong môi trường chạy chuẩn bị `pg_dump`, `pg_restore`, và bảo đảm máy khách tương thích phiên bản cơ sở dữ liệu.

Sao lưu mặc định trong `database_backup/` của thư mục cấu hình, có thể dùng `DB_BACKUP_PATH` điều chỉnh. Cơ sở dữ liệu riêng plugin SQLite cũng có thư mục sao lưu độc lập; phạm vi khôi phục plugin và dịch vụ bên ngoài nên đối chiếu riêng, đừng coi khôi phục kho chính là mọi tập tin plugin đã khôi phục.

# Sao lưu tự động

| Mục cấu hình | Giá trị mặc định | Ý nghĩa |
| --- | --- | --- |
| `DB_BACKUP_ENABLE` | `false` | Bật sao lưu định giờ cơ sở dữ liệu |
| `DB_BACKUP_CRON` | `0 3 * * *` | Theo múi giờ phiên bản mỗi ngày 03:00, để trống không đăng ký tác vụ định giờ |
| `DB_BACKUP_ON_UPGRADE` | `true` | Khi phát hiện cơ sở dữ liệu cần di chuyển trước tạo điểm khôi phục |
| `DB_BACKUP_RETENTION_DAYS` | `30` | Số ngày giữ tại máy, `0` biểu thị không dọn theo thời gian |
| `DB_BACKUP_MAX_COUNT` | `30` | Số bản tối đa giữ tại máy, `0` biểu thị không dọn theo số lượng |

Chi tiết cấu hình xem [Chỉ mục mục cấu hình](/vi/configuration-reference). Sao lưu tự động và điểm khôi phục trước nâng cấp không thể thay thế sao lưu khác máy; khi đĩa cấu hình hư hỏng, sao lưu trong cùng thư mục cũng có thể cùng mất.

# Lưu trữ thư mục cấu hình

Trước nâng cấp, di chuyển hoặc điều chỉnh lưu trữ, kiến nghị ngoài sao lưu cơ sở dữ liệu, lưu thêm thư mục cấu hình đầy đủ và cấu hình triển khai:

1. Ghi lại phiên bản phần phụ trợ, giao diện, ảnh và thư mục cấu hình hiện tại.
2. Tạo và kiểm tra sao lưu cơ sở dữ liệu.
3. Dừng MoviePilot, chờ tác vụ nền thoát.
4. Dùng công cụ sao lưu hệ thống sao chép thư mục cấu hình, tập tin secret và tập tin Compose, giữ quyền và thời gian.
5. Triển khai PostgreSQL giữ riêng sao lưu cơ sở dữ liệu; đừng trực tiếp đóng gói thư mục dữ liệu PostgreSQL đang chạy làm sao lưu nhất quán.
6. Sao chép sao lưu tới vị trí đáng tin khác, và kiểm chứng đọc được.

Với SQLite bật WAL, đừng trong lúc chạy chỉ sao chép `user.db` mà bỏ qua ghi chưa hợp nhất. Ưu tiên dùng sao lưu trực tuyến; lưu trữ thư mục đầy đủ nên thực hiện sau khi dừng ghi.

# Khôi phục ngoại tuyến

> Khôi phục sẽ ghi đè cơ sở dữ liệu hiện tại. Trước giữ sao lưu trạng thái hiện tại, đối chiếu phiên bản đích và thời gian sao lưu, dừng MoviePilot rồi thao tác. API Web đang chạy không cung cấp lối vào khôi phục cơ sở dữ liệu.
{.is-danger}

CLI tại máy:

```shell
moviepilot stop
moviepilot database restore <filename> --confirm
moviepilot start
```

Docker Compose:

```shell
docker compose stop moviepilot
docker compose run --rm --no-deps --entrypoint moviepilot moviepilot database restore <filename> --confirm
docker compose start moviepilot
```

Container một lần bắt buộc tái sử dụng thư mục cấu hình, kết nối cơ sở dữ liệu và gắn secret của dịch vụ gốc. Dịch vụ cơ sở dữ liệu PostgreSQL nên giữ truy cập được, dừng là tiến trình ghi của MoviePilot.

Khi khôi phục tập tin, cấu hình bản cũ và cơ sở dữ liệu nên dùng cùng điểm khôi phục. Cấu trúc cơ sở dữ liệu xuyên V2/V3 không thể chỉ dựa đổi ảnh quay lại, xem [Nâng cấp](/vi/upgrade).

# Nghiệm thu sau di chuyển

- Quản trị viên gốc đăng nhập được, quyền người dùng thường đúng.
- Số lượng trang nguồn, đăng ký theo dõi, lịch sử tải xuống và sắp xếp phù hợp dự kiến.
- Cấu hình plugin và dữ liệu tập tin cần thiết dùng được.
- Đường dẫn tải xuống, thư viện media, chia sẻ và quyền tập tin của máy mới đã tương ứng lại.
- Hoàn thành được một tác vụ kiểm tra mới, thông báo gửi tới tài khoản đúng.
- Sao lưu tự động tạo lại được trong môi trường mới và qua kiểm tra.

Sao lưu chứa Cookie, Token và dữ liệu cá nhân, đừng tải lên kho công khai hoặc trực tiếp đính kèm trong Issue.
