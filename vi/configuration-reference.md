---
title: Chỉ mục mục cấu hình
description: Kiểu, giá trị mặc định và giải thích cấu hình triển khai sinh từ mã nguồn V3
published: 1
date: 2026-12-17T09:40:00.000Z
tags: Cấu hình, Tham chiếu, V3, Tiếng Việt
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Cách đọc

Trang này tổng cộng **290** mục cấu hình, liệt kê theo **36** nhóm. Cách cấu hình xem trước [Tham chiếu cấu hình](/vi/configuration).
Cài đặt có cấu trúc như trình tải, máy chủ media, thư mục, kênh thông báo không thuộc danh sách cấu hình vô hướng này, nên bảo trì ở giao diện tương ứng.

Màn hình hẹp có thể cuộn ngang bảng xem giá trị mặc định và giải thích, cũng có thể dùng tìm kiếm trình duyệt định vị tên cấu hình.

> Giá trị mặc định là khai báo mã nguồn, không đại diện giá trị có hiệu lực của phiên bản hiện tại; biến môi trường, app.env, secret, chuyển đổi tương thích và môi trường chạy sẽ ảnh hưởng kết quả cuối. Giá trị rỗng và khóa tích hợp sẽ không mở rộng ở trang này.
{.is-info}

Mã nguồn:[MoviePilot `3565af151a6f`](https://github.com/jxxghp/MoviePilot/tree/3565af151a6fc25e82770609c9326ededd6549d2)。
Trang này do `scripts/docs/generate_configuration.py` sinh tĩnh, không nhập phần phụ trợ, không đọc app.env, cũng không truy cập cơ sở dữ liệu thật. Bản tiếng Việt dịch từ bản gốc sinh tự động đó; khi mã nguồn thay đổi cần sinh lại bản gốc rồi đối chiếu cập nhật bản dịch.

## Điều hướng nhóm

- [Ứng dụng cơ bản](#ứng-dụng-cơ-bản)
- [Xác thực an toàn](#xác-thực-an-toàn)
- [An toàn truy cập](#an-toàn-truy-cập)
- [Cơ sở dữ liệu](#cơ-sở-dữ-liệu)
- [Sao lưu cơ sở dữ liệu](#sao-lưu-cơ-sở-dữ-liệu)
- [Bộ nhớ đệm](#bộ-nhớ-đệm)
- [Proxy mạng](#proxy-mạng)
- [Cập nhật](#cập-nhật)
- [Nhật ký](#nhật-ký)
- [Trang nguồn](#trang-nguồn)
- [CookieCloud](#cookiecloud)
- [Tìm kiếm](#tìm-kiếm)
- [Tải xuống](#tải-xuống)
- [Đăng ký theo dõi](#đăng-ký-theo-dõi)
- [Máy chủ media](#máy-chủ-media)
- [Sắp xếp media](#sắp-xếp-media)
- [Giám sát thư mục](#giám-sát-thư-mục)
- [Lưu trữ](#lưu-trữ)
- [Ổ đĩa đám mây](#ổ-đĩa-đám-mây)
- [Metadata media](#metadata-media)
- [Định dạng media](#định-dạng-media)
- [TMDB](#tmdb)
- [Bangumi](#bangumi)
- [TVDB](#tvdb)
- [Fanart](#fanart)
- [Âm nhạc](#âm-nhạc)
- [Plugin](#plugin)
- [Quy trình công việc](#quy-trình-công-việc)
- [Kỹ năng](#kỹ-năng)
- [Trợ lý thông minh](#trợ-lý-thông-minh)
- [Feishu](#feishu)
- [Cá nhân hóa](#cá-nhân-hóa)
- [Hiệu năng](#hiệu-năng)
- [Dịch vụ nền](#dịch-vụ-nền)
- [Dịch vụ đi kèm](#dịch-vụ-đi-kèm)
- [Dọn dữ liệu](#dọn-dữ-liệu)

# Ứng dụng cơ bản

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `API_V1_STR` | `str` | `"/api/v1"` | Đường dẫn API |
| `APP_DOMAIN` | `str` | chuỗi rỗng | Định dạng tên miền; https://movie-pilot.org |
| `BTRFS_FSID_DEDUP` | `bool` | `false` | Bật khử trùng lặp dung lượng subvolume Btrfs FSID hay không (chỉ Linux amd64/arm64) |
| `CONFIG_DIR` | `Optional[str]` | chưa đặt | Thư mục tập tin cấu hình |
| `DEBUG` | `bool` | `false` | Chế độ gỡ lỗi hay không |
| `DEV` | `bool` | `false` | Chế độ phát triển hay không |
| `FRONTEND_PATH` | `str` | `"/public"` | Đường dẫn tài nguyên giao diện |
| `HOST` | `str` | `"0.0.0.0"` | Địa chỉ lắng nghe API |
| `MOVIEPILOT_SAFE_MODE` | `bool` | `false` | Chế độ an toàn, chỉ giữ API lõi, bỏ qua các mục khởi động mở rộng như plugin, bộ lập lịch, giám sát, lệnh và quy trình công việc |
| `NGINX_PORT` | `int` | `3000` | Cổng lắng nghe giao diện |
| `PORT` | `int` | `3001` | Cổng lắng nghe API |
| `PROJECT_NAME` | `str` | `"MoviePilot"` | Tên dự án |
| `TZ` | `str` | `"Asia/Shanghai"` | Múi giờ |

# Xác thực an toàn

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `int` | `11520` | Thời gian hết hạn TOKEN |
| `ALLOWED_HOSTS` | `list[str]` | `["*"]` | Nguồn cross-origin được phép; khi là "*" yêu cầu cross-origin của trình duyệt không kèm thông tin xác thực, cần cross-origin kèm Cookie thì liệt kê nguồn rõ ràng |
| `API_TOKEN` | `Optional[str]` | chưa đặt | Khóa API, cần thay đổi |
| `AUTH_SITE` | `str` | chuỗi rỗng | Trang nguồn xác thực người dùng |
| `AUXILIARY_AUTH_ENABLE` | `bool` | `false` | Xác thực phụ trợ, cho phép xác thực qua dịch vụ bên ngoài, đăng nhập một lần và tự động tạo người dùng |
| `RESOURCE_ACCESS_TOKEN_EXPIRE_SECONDS` | `int` | `1800` | Thời gian hết hạn RESOURCE_TOKEN |
| `RESOURCE_SECRET_KEY` | `str` | sinh khi khởi động (xem mã nguồn) | Khóa RESOURCE |
| `SECRET_KEY` | `str` | sinh khi khởi động (xem mã nguồn) | Khóa bí mật |
| `SUPERUSER` | `str` | chuỗi rỗng | Tên người dùng siêu quản trị viên; khi V3 khởi động lần đầu để trống, đặt ở trang khởi tạo |
| `SUPERUSER_PASSWORD` | `str` | chuỗi rỗng | Mật khẩu siêu quản trị viên không còn khởi tạo qua cấu hình triển khai, luôn lưu bản băm trong cơ sở dữ liệu |

# An toàn truy cập

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `API_DOCS_ENABLE` | `bool` | `false` | Mở tài liệu API hay không; mở /docs, /redoc và /api/v1/openapi.json, sau lần sinh đầu tiên tài liệu thường trú khoảng 20–30MB bộ nhớ, sửa xong có hiệu lực ngay |
| `IMAGE_PROXY_ALLOWED_PRIVATE_RANGES` | `list[str]` | `[]` | IP/CIDR không công cộng mà proxy ảnh được phép truy cập, mặc định không cho phép bất kỳ kết quả phân giải không công cộng nào |
| `PASSKEY_NATIVE_ANDROID_ORIGIN` | `str` | `"android:apk-key-hash:EMhXiAVptikj1He-2TWXkQOJ0ODMwVzfYSDteTSTSgw"` | Origin android:apk-key-hash mà máy khách Android Passkey gốc được phép; phân tách bằng dấu phẩy để luân chuyển danh tính ký |
| `PASSKEY_NATIVE_HARMONY_ORIGIN` | `str` | `"https://movie-pilot.org"` | Origin WebAuthn mà máy khách HarmonyOS Passkey gốc được phép; phân tách bằng dấu phẩy để luân chuyển danh tính ký |
| `PASSKEY_NATIVE_INSTANCE_URLS` | `str` | chuỗi rỗng | Lối vào phiên bản mà Passkey gốc được phép, phân tách bằng dấu phẩy; APP_DOMAIN tự động thêm vào, điền thêm địa chỉ mạng nội bộ hoặc đường dẫn con proxy ngược |
| `PASSKEY_NATIVE_IOS_ORIGIN` | `str` | `"https://movie-pilot.org"` | Origin WebAuthn mà máy khách iOS Passkey gốc được phép; phân tách bằng dấu phẩy để luân chuyển danh tính ký |
| `PASSKEY_REQUIRE_UV` | `bool` | `true` | PassKey có bắt buộc xác minh người dùng hay không (sinh trắc học v.v.) |
| `SECURITY_IMAGE_DOMAINS` | `list[str]` | `["image.tmdb.org", "images.tmdb.org", "static-mdb.v.geilijiasu.com", "bing.com", "doubanio.com", "lain.bgm.tv", "bgm.tv", "bangumi.tv", "bangumi.lol", "raw.githubusercontent.com", "github.com", "avatars.githubusercontent.com", "thetvdb.com", "cctvpic.com", "iqiyipic.com", "hdslb.com", "cmvideo.cn", "ykimg.com", "qpic.cn", "anilist.co", "coverartarchive.org", "archive.org", "theaudiodb.com", "commons.wikimedia.org", "upload.wikimedia.org"]` | Tên miền bộ nhớ đệm ảnh được phép |
| `SECURITY_IMAGE_SUFFIXES` | `list[str]` | `[".jpg", ".jpeg", ".png", ".webp", ".gif", ".svg", ".avif"]` | Định dạng hậu tố tập tin ảnh được phép |
| `VAPID_PRIVATE_KEY` | `Optional[str]` | chưa đặt | Khóa riêng Web Push VAPID (khóa riêng P-256 mã hóa base64url), để trống thì dùng giá trị mặc định tích hợp lúc chạy; cần cấu hình theo cặp với VAPID_PUBLIC_KEY |
| `VAPID_PUBLIC_KEY` | `Optional[str]` | chưa đặt | Khóa công khai Web Push VAPID (khóa công khai P-256 chưa nén mã hóa base64url), để trống thì dùng giá trị mặc định tích hợp lúc chạy; cần cấu hình theo cặp với VAPID_PRIVATE_KEY |
| `VAPID_SUBJECT` | `Optional[str]` | chưa đặt | Chủ thể liên hệ Web Push VAPID (địa chỉ mailto: hoặc https://), để trống mặc định dùng địa chỉ email siêu quản trị viên |

# Cơ sở dữ liệu

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `API_WORKERS` | `int` | `1` | Số lượng API worker; phiên bản đầy đủ chức năng hiện tại chỉ hỗ trợ 1, tránh plugin, lập lịch, giám sát và quy trình công việc chạy trùng. |
| `DB_ASYNC_FALLBACK_LIMIT` | `int` | `10` | Hạn mức kết nối đồng thời toàn cục dùng chung cho các vòng lặp sự kiện không được đưa vào hồ (vòng lặp tạm). Đường dẫn qua hồ do chính hồ kết nối giới hạn lưu lượng, ở đây chỉ bổ sung áp lực ngược cho đường dự phòng NullPool, tránh đồng thời bùng phát trên vòng lặp tạm lại tăng không giới hạn. Đo thực tế vòng lặp thường trú feishu/discord không truy cập cơ sở dữ liệu, đi đường này chỉ có vài lời gọi lẻ của nhánh dự phòng plugin và bộ lập lịch, nên giá trị không cần lớn — nó tính trực tiếp vào tổng hạn mức kết nối |
| `DB_ASYNC_MAX_OVERFLOW` | `int` | `10` | Số lượng tràn hồ kết nối bất đồng bộ (mỗi vòng lặp sự kiện được đưa vào hồ) |
| `DB_ASYNC_POOL_SIZE` | `int` | `5` | Kích thước hồ kết nối bất đồng bộ (mỗi vòng lặp sự kiện được đưa vào hồ) |
| `DB_ASYNC_POOL_TYPE` | `str` | `"QueuePool"` | Loại hồ kết nối bất đồng bộ: QueuePool / NullPool. Dưới NullPool mỗi phiên bất đồng bộ độc chiếm một kết nối vật lý, không tái sử dụng và không giới hạn, đồng thời bùng phát sẽ trực tiếp xuyên thủng max_connections của PostgreSQL (biểu hiện TooManyConnectionsError), trên SQLite biểu hiện là kẹt lâu do tranh chấp ghi WAL. Mặc định QueuePool: chỉ đưa vòng lặp sự kiện chính thường trú vào hồ, các vòng lặp sự kiện còn lại tự động quay về NullPool, tránh tái sử dụng kết nối xuyên vòng lặp. Gặp vấn đề tương thích có thể đặt NullPool để về hành vi cũ. |
| `DB_CONNECT_ARGS` | `dict[str, Any]` | `{}` | Tham số kết nối cấp trình điều khiển, truyền thẳng cho connect_args của create_engine/create_async_engine. Ví dụ khi kết nối qua chế độ giao dịch PgBouncer, asyncpg cần {"statement_cache_size": 0} |
| `DB_ECHO` | `bool` | `false` | Xuất câu lệnh SQL ra bảng điều khiển hay không, mặc định tắt |
| `DB_POOL_PRE_PING` | `bool` | `true` | Có thực hiện ping trước khi lấy kết nối hay không |
| `DB_POOL_RECYCLE` | `int` | `300` | Thời gian thu hồi kết nối cơ sở dữ liệu (giây) |
| `DB_POOL_TIMEOUT` | `int` | `30` | Thời gian chờ lấy kết nối từ hồ kết nối cơ sở dữ liệu (giây) |
| `DB_POOL_TYPE` | `str` | `"QueuePool"` | Loại hồ kết nối cơ sở dữ liệu, QueuePool, NullPool |
| `DB_POSTGRESQL_DATABASE` | `str` | `"moviepilot"` | Tên cơ sở dữ liệu PostgreSQL |
| `DB_POSTGRESQL_HOST` | `str` | `"localhost"` | Địa chỉ máy chủ PostgreSQL |
| `DB_POSTGRESQL_MAX_OVERFLOW` | `int` | `50` | Số lượng tràn hồ kết nối PostgreSQL |
| `DB_POSTGRESQL_PASSWORD` | `str` | giá trị tích hợp (không hiển thị) | Mật khẩu PostgreSQL |
| `DB_POSTGRESQL_POOL_SIZE` | `int` | `10` | Kích thước hồ kết nối PostgreSQL |
| `DB_POSTGRESQL_PORT` | `str` | `"5432"` | Cổng PostgreSQL; khi dùng Unix Socket có thể để trống |
| `DB_POSTGRESQL_USERNAME` | `str` | `"moviepilot"` | Tên người dùng PostgreSQL |
| `DB_SQLITE_MAX_OVERFLOW` | `int` | `50` | Số lượng tràn hồ kết nối SQLite |
| `DB_SQLITE_POOL_SIZE` | `int` | `10` | Kích thước hồ kết nối SQLite |
| `DB_TIMEOUT` | `int` | `60` | Thời gian chờ kết nối cơ sở dữ liệu (giây), mặc định 60 giây |
| `DB_TYPE` | `str` | `"sqlite"` | Loại cơ sở dữ liệu, hỗ trợ sqlite và postgresql, mặc định dùng sqlite |
| `DB_WAL_ENABLE` | `bool` | `true` | Bật chế độ WAL hay không, chỉ áp dụng SQLite, mặc định bật |

# Sao lưu cơ sở dữ liệu

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `DB_BACKUP_CRON` | `str` | `"0 3 * * *"` | Biểu thức Cron sao lưu định kỳ, để trống thì không đăng ký tác vụ định kỳ |
| `DB_BACKUP_ENABLE` | `bool` | `false` | Bật sao lưu tự động cơ sở dữ liệu chương trình chính hay không |
| `DB_BACKUP_MAX_COUNT` | `int` | `30` | Số bản sao lưu tại máy giữ tối đa, 0 nghĩa là không dọn theo số lượng |
| `DB_BACKUP_ON_UPGRADE` | `bool` | `true` | Khi phát hiện cơ sở dữ liệu hiện có cần di chuyển, tạo điểm khôi phục trước khi thay đổi cấu trúc |
| `DB_BACKUP_PATH` | `Optional[str]` | chưa đặt | Thư mục gốc sao lưu; chưa cấu hình thì dùng CONFIG_PATH/database_backup |
| `DB_BACKUP_RETENTION_DAYS` | `int` | `30` | Số ngày giữ sao lưu tại máy, 0 nghĩa là không dọn theo thời gian |

# Bộ nhớ đệm

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `CACHE_BACKEND_TYPE` | `str` | `"cachetools"` | Loại bộ nhớ đệm, hỗ trợ cachetools và redis, mặc định dùng cachetools |
| `CACHE_BACKEND_URL` | `Optional[str]` | `"redis://localhost:6379"` | Chuỗi kết nối bộ nhớ đệm, chỉ bộ nhớ đệm bên ngoài (như Redis, Memcached) cần, hỗ trợ Redis Unix Socket URL |
| `CACHE_REDIS_MAXMEMORY` | `Optional[str]` | chưa đặt | Giới hạn bộ nhớ tối đa bộ nhớ đệm Redis, chưa cấu hình thì khi bật chế độ bộ nhớ lớn là "1024mb", chưa bật là "256mb" |
| `CACHE_REDIS_MAX_CONNECTIONS` | `int` | `512` | Số kết nối tối đa một hồ kết nối Redis; hồ kết nối bất đồng bộ áp dụng giới hạn này riêng theo vòng lặp sự kiện |
| `CACHE_REDIS_POOL_TIMEOUT` | `int` | `10` | Thời gian chờ kết nối khả dụng khi hồ kết nối Redis cạn (giây) |
| `GLOBAL_IMAGE_CACHE` | `bool` | `false` | Bộ nhớ đệm ảnh toàn cục, đệm ảnh media vào máy tại chỗ |
| `GLOBAL_IMAGE_CACHE_DAYS` | `int` | `7` | Số ngày giữ bộ nhớ đệm ảnh toàn cục |
| `META_CACHE_EXPIRE` | `int` | `0` | Thời hạn bộ nhớ đệm nhận diện một metadata (giờ), 0 là tự động |
| `PACKAGE_CACHE_DAYS` | `int` | `90` | Số ngày giữ bộ nhớ đệm tải gói pip/uv |
| `PACKAGE_CACHE_ROOT` | `Optional[str]` | chưa đặt | Thư mục gốc bộ nhớ đệm tải gói pip/uv, để trống thì dùng .cache dưới thư mục cấu hình |
| `TEMP_FILE_DAYS` | `int` | `3` | Số ngày giữ tập tin tạm |

# Proxy mạng

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `DOH_DOMAINS` | `str` | `"api.themoviedb.org,api.tmdb.org,webservice.fanart.tv,api.github.com,github.com,raw.githubusercontent.com,codeload.github.com,api.telegram.org"` | Danh sách tên miền dùng DOH phân giải |
| `DOH_ENABLE` | `bool` | `false` | Bật phân giải tên miền DOH hay không |
| `DOH_RESOLVERS` | `str` | `"1.0.0.1,1.1.1.1,9.9.9.9,149.112.112.112"` | Danh sách máy chủ phân giải DOH |
| `PROXY_HOST` | `Optional[str]` | chưa đặt | Địa chỉ máy chủ proxy mạng |

# Cập nhật

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `AUTO_UPDATE_RESOURCE` | `bool` | `true` | Kiểm tra gói tài nguyên trang nguồn ở nền, sau xác nhận do trình khởi chạy áp dụng trước khi tiến trình kéo lên |
| `MOVIEPILOT_AUTO_UPDATE` | `bool` | `false` | Tự động kiểm tra phiên bản ổn định và nhắc nâng cấp, không tự động tải hoặc cài đặt. |
| `MOVIEPILOT_UPDATE_DEV` | `bool` | `false` | Khi Docker khởi động theo dõi nhánh phát triển; CLI tại máy chỉ khi update thủ công mới mặc định dùng chế độ DEV. |

# Nhật ký

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `ASYNC_FILE_QUEUE_SIZE` | `int` | `1000` | Dung lượng hàng đợi nhật ký tập tin bất đồng bộ |
| `ASYNC_FILE_WORKERS` | `int` | `2` | Giữ tương thích phân tích cấu hình lịch sử; nhật ký tập tin môi trường coroutine đã thống nhất do một writer hàng đợi có giới hạn thực hiện. |
| `BATCH_WRITE_SIZE` | `int` | `50` | Số dòng ghi tối đa một lô nhật ký tập tin |
| `LOG_BACKUP_COUNT` | `int` | `10` | Số tập tin sao lưu luân chuyển giữ cho mỗi loại nhật ký |
| `LOG_CONSOLE_FORMAT` | `str` | `"%(leveltext)s[%(name)s] %(asctime)s [%(correlation_id)s] %(message)s"` | Định dạng nhật ký bảng điều khiển |
| `LOG_FILE_FORMAT` | `str` | `"【%(levelname)s】%(asctime)s [%(correlation_id)s] - %(message)s"` | Định dạng nhật ký tập tin |
| `LOG_LEVEL` | `str` | `"INFO"` | Cấp nhật ký toàn cục |
| `LOG_MAX_FILE_SIZE` | `int` | `5` | Kích thước tối đa một tập tin nhật ký, đơn vị MB |
| `WRITE_TIMEOUT` | `float` | `3.0` | Thời gian chờ ghi nhật ký, đơn vị giây |

# Trang nguồn

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `BROWSER_EMULATION` | `str` | `"cloakbrowser"` | Loại giả lập: cloakbrowser hoặc flaresolverr, giá trị khác xử lý theo cloakbrowser |
| `CLOAKBROWSER_CLOSE_TIMEOUT` | `int` | `5` | Số giây ân hạn đóng CloakBrowser, quá giờ cưỡng chế thu hồi cây tiến trình lần này, mặc định 5 giây |
| `CLOAKBROWSER_HUMANIZE` | `bool` | `true` | CloakBrowser bật nhập liệu nhân hóa hay không |
| `CLOAKBROWSER_HUMAN_PRESET` | `str` | `"default"` | Preset nhập liệu nhân hóa CloakBrowser: default hoặc careful |
| `CLOAKBROWSER_MAX_CONCURRENCY` | `int` | `3` | Giới hạn trên số phiên bản CloakBrowser sống đồng thời, mặc định 3; trước khi tăng cần xác nhận hạn mức đồng thời được cấp phép |
| `CLOAKBROWSER_OPERATION_TIMEOUT` | `int` | `120` | Số giây tối đa khởi động CloakBrowser và một thao tác gốc, quá giờ thu hồi phiên bản, mặc định 120 giây |
| `CLOAKBROWSER_QUEUE_TIMEOUT` | `int` | `60` | Số giây tối đa chờ suất phiên bản CloakBrowser, mặc định 60 giây |
| `FLARESOLVERR_URL` | `Optional[str]` | chưa đặt | Địa chỉ dịch vụ FlareSolverr, ví dụ http://127.0.0.1:8191 |
| `NO_CACHE_SITE_KEY` | `str` | chuỗi rỗng | Từ khóa tên miền không đệm tài nguyên trang nguồn, nhiều mục phân tách bằng dấu phẩy; để trống thì mọi trang nguồn dùng bộ nhớ đệm |
| `OCR_HOST` | `str` | `"https://movie-pilot.org"` | Địa chỉ máy chủ OCR, dùng nhận diện mã xác thực trang nguồn |
| `SITEDATA_REFRESH_INTERVAL` | `int` | `6` | Khoảng làm mới dữ liệu trang nguồn (giờ) |
| `SITE_MESSAGE` | `bool` | `true` | Đọc và gửi tin nhắn trang nguồn |
| `SITE_USER_AGENT` | `Optional[str]` | chưa đặt | User-Agent mặc định trang nguồn, dùng khi trang nguồn chưa cấu hình riêng; để trống thì dùng User-Agent mặc định toàn cục |

# CookieCloud

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `COOKIECLOUD_AUTH_HEADER` | `Optional[str]` | chưa đặt | Giá trị kỳ vọng X-CookieCloud-Auth của giao diện tải lên tại máy CookieCloud, để trống nghĩa là không kiểm tra |
| `COOKIECLOUD_BLACKLIST` | `Optional[str]` | chưa đặt | Danh sách đen đồng bộ CookieCloud, nhiều tên miền phân tách bằng dấu phẩy |
| `COOKIECLOUD_ENABLE_LOCAL` | `Optional[bool]` | `false` | CookieCloud có khởi động dịch vụ tại máy hay không |
| `COOKIECLOUD_HOST` | `str` | `"https://movie-pilot.org/cookiecloud"` | Địa chỉ máy chủ CookieCloud |
| `COOKIECLOUD_INTERVAL` | `Optional[int]` | `1440` | Khoảng đồng bộ CookieCloud (phút) |
| `COOKIECLOUD_KEY` | `Optional[str]` | chưa đặt | KEY người dùng CookieCloud |
| `COOKIECLOUD_PASSWORD` | `Optional[str]` | chưa đặt | Mật khẩu mã hóa đầu-cuối CookieCloud |

# Tìm kiếm

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `APP_RESOURCE_SEARCH_ENABLE` | `bool` | `true` | APP có bật tìm kiếm tài nguyên và chức năng liên quan trang nguồn hay không; tắt xong máy khách ẩn trang nguồn, tìm kiếm tài nguyên, cài đặt tìm kiếm và lối vào tải xuống trang thêm |
| `MAX_SEARCH_NAME_LIMIT` | `int` | `3` | Số tên tìm kiếm tối đa |
| `SEARCH_MULTIPLE_NAME` | `bool` | `false` | Tìm kiếm nhiều tên |
| `SEARCH_RESOURCE_PAGES` | `int` | `1` | Số trang lấy tài nguyên tìm kiếm |

# Tải xuống

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `DOWNLOAD_SUBTITLE` | `bool` | `true` | Tải phụ đề trang nguồn |
| `DOWNLOAD_TMPEXT` | `list[str]` | `[".!qb", ".part"]` | Hậu tố tập tin tạm trình tải |
| `TORRENT_TAG` | `str` | `"MOVIEPILOT"` | Nhãn torrent |

# Đăng ký theo dõi

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `LOCAL_EXISTS_SEARCH` | `bool` | `true` | Công tắc kiểm tra thư viện media tại máy có tài nguyên hay không |
| `SUBSCRIBE_MODE` | `str` | `"spider"` | Chế độ đăng ký theo dõi |
| `SUBSCRIBE_RSS_INTERVAL` | `int` | `30` | Khoảng thời gian làm mới chế độ đăng ký RSS (phút) |
| `SUBSCRIBE_SEARCH` | `bool` | `false` | Công tắc tìm kiếm đăng ký theo dõi |
| `SUBSCRIBE_SEARCH_INTERVAL` | `int` | `24` | Khoảng thời gian tìm kiếm đăng ký theo dõi (giờ) |
| `SUBSCRIBE_STATISTIC_SHARE` | `bool` | `true` | Chia sẻ dữ liệu đăng ký theo dõi |

# Máy chủ media

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `MEDIASERVER_SYNC_INTERVAL` | `int` | `6` | Khoảng đồng bộ máy chủ media (giờ) |

# Sắp xếp media

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `DEFAULT_SUB` | `Optional[str]` | `"zh-cn"` | Thêm hậu tố .default cho phụ đề mặc định chỉ định |
| `FS_PROXY_ENABLED` | `bool` | `true` | Thao tác tập tin tại máy có đi qua proxy tiến trình con có thể giết cứng hay không. Khi gắn FUSE/mạng vào trạng thái «yêu cầu không bao giờ trả về», lời gọi kiểu stat/listdir sẽ treo vĩnh viễn, mà Python vừa không thể ngắt lời gọi hệ thống đã phát, cũng không thể giết cứng luồng, luồng chặn trên đó không thu hồi được. Đi tiến trình con xong quá giờ có thể SIGKILL thu hồi thật, lỗi kiểu block được chuyển thành lỗi kiểu crash các tầng đã xử lý được (OSError). Xuất hiện vấn đề tương thích có thể tắt để về gọi trực tiếp. |
| `FS_PROXY_STALL_TIMEOUT` | `int` | `120` | Số giây khoảng tối đa giữa hai lần báo tiến độ khi sao chép tập tin lớn. Proxy mỗi giây báo tiến độ một lần làm nhịp tim, vì vậy ngưỡng này phán đoán là «truyền hoàn toàn không tiến triển» chứ không phải «truyền rất chậm», sao chép tập tin lớn mấy giờ cũng không bị giết nhầm |
| `FS_PROXY_TIMEOUT` | `int` | `30` | Số giây chờ một thao tác nhanh tại máy (stat/listdir/xóa/đổi tên), quá giờ tức phán đoán gắn không phản hồi và thu hồi tiến trình proxy |
| `MEDIA_RECOGNIZE_SHARE` | `bool` | `true` | Chia sẻ dùng dữ liệu nhận diện media |
| `MOVIE_RENAME_FORMAT` | `str` | `"{{title}}{% if year %} ({{year}}){% endif %}/{{title}}{% if year %} ({{year}}){% endif %}{% if part %}-{{part}}{% endif %}{% if videoFormat %} - {{videoFormat}}{% endif %}{{fileExt}}"` | Định dạng đổi tên phim |
| `MUSIC_RENAME_FORMAT` | `str` | `"{{album_artist or artist or 'Unknown Artist'}}/{{album or 'Unknown Album'}}{% if year %} ({{year}}){% endif %}{% if total_discs and total_discs > 1 %}/Disc {{disc_number or 1}}{% endif %}/{% if track %}{{track}} - {% endif %}{{title}}{{fileExt}}"` | Định dạng đổi tên âm nhạc |
| `RECOGNIZE_PLUGIN_FIRST` | `bool` | `false` | Ưu tiên dùng nhận diện phụ trợ |
| `RENAME_FORMAT_S0_NAMES` | `list[str]` | `["Specials", "SPs"]` | Biệt danh S0 hỗ trợ khi đổi tên |
| `SCRAP_FOLLOW_TMDB` | `bool` | `true` | Media mới vào thư viện có theo thay đổi thông tin TMDB hay không |
| `TRANSFER_COPY_TRY_REFLINK` | `bool` | `true` | Khi sao chép tập tin tại máy, cùng một đĩa và hỗ trợ sao chép khi ghi thì ưu tiên thử liên kết tham chiếu (reflink / nhân bản). Nếu biết rõ hệ thống tập tin tầng dưới không hỗ trợ CoW, có thể tắt tùy chọn này bỏ qua dò tìm trực tiếp sao chép toàn lượng để nâng hiệu năng. |
| `TRANSFER_MAX_FAILED_RETRIES` | `int` | `3` | Sắp xếp tự động (giám sát thư mục, trình tải kiểm tra định kỳ) gặp bản ghi sắp xếp thất bại, cùng một đường dẫn nguồn cho phép tự động thử lại tối đa bao nhiêu lần. Một lỗi thoáng qua (mạng chập chờn, TMDB đứt thoáng, di chuyển thất bại) không nên để tập tin vĩnh viễn sót sắp xếp, vì vậy phải thử lại; nhưng tập tin vĩnh viễn không nhận diện ra thử lại nữa cũng không thành công, chỉ lặp lại đẩy thông báo thất bại, nhập hàng loạt càng làm ngập thông báo, vì vậy phải có giới hạn. Khoảng giá trị 1-10, ngoài khoảng hoặc giá trị không hợp lệ sẽ bị kẹp về biên và ghi warn: vừa không hỗ trợ tắt thử lại, cũng không hỗ trợ thử lại vô hạn. Sắp xếp thành công hoặc xóa bản ghi sắp xếp thì đếm về không. Không liên quan mục này là phiên bản mới cùng đường dẫn: kích thước nguồn tập tin đã sắp xếp thành công thay đổi thì luôn cho qua, do overwrite_mode của chuỗi sắp xếp quyết định có ghi đè hay không |
| `TRANSFER_TASK_TIMEOUT` | `int` | `120` | Số phút chờ quá giờ nhịp tim trạng thái tác vụ sắp xếp đang chạy do bên ngoài tiếp quản, 0 nghĩa là vô hiệu |
| `TRANSFER_THREADS` | `int` | `1` | Số luồng sắp xếp tập tin |
| `TV_RENAME_FORMAT` | `str` | `"{{title}}{% if year %} ({{year}}){% endif %}/Season {{season}}/{{title}} - {{season_episode}}{% if part %}-{{part}}{% endif %}{% if episode %} - 第 {{episode}} 集{% endif %}{{fileExt}}"` | Định dạng đổi tên phim truyền hình |

# Giám sát thư mục

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `MONITOR_NETWORK_FAST_MODE` | `bool` | `false` | Cho phép hệ thống tập tin mạng dùng chế độ nhanh (inotify). Một số triển khai FUSE (như CloudDrive2) sẽ phát thông báo nhân bình thường, chế độ nhanh dùng được, và nhẹ hơn nhiều so với kiểm tra định kỳ mỗi N giây stat toàn bộ thư mục đối với đầu sau gắn, do người dùng xác nhận xong bật |
| `MONITOR_POLL_DELAY_NETWORK` | `int` | `0` | Khoảng quét định kỳ hệ thống tập tin mạng (mili giây), 0 nghĩa là dùng giá trị mặc định tích hợp |
| `MONITOR_RESCAN_DELAYS` | `str` | `"30,120,600,1800"` | Số giây trễ vòng quét lại khi thêm thư mục mới, nhiều mục phân tách bằng dấu phẩy, như "30,120,600,1800". Trên gắn FUSE (như CloudDrive2) cây thư mục siêu lớn trình bày nội dung hoàn chỉnh có thể vượt cấp phút, giá trị mặc định sau cửa sổ 30/120 giây thường gặp bổ sung hai vòng trễ dài chi phí cực thấp dự phòng; phân tích thất bại (như định dạng không hợp lệ, chứa số nguyên không dương) thì quay về giá trị mặc định và ghi nhật ký warn |

# Lưu trữ

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `ALIPAN_SNAPSHOT_CHECK_FOLDER_MODTIME` | `bool` | `false` | Khi đối chiếu ảnh chụp Aliyun Drive, có kiểm tra thời gian sửa thư mục hay không (mặc định tắt, vì thời gian thư mục Aliyun Drive không theo thay đổi tập tin con mà cập nhật) |
| `OPENLIST_SNAPSHOT_CHECK_FOLDER_MODTIME` | `bool` | `true` | Khi đối chiếu ảnh chụp OpenList, có kiểm tra thời gian sửa thư mục hay không |
| `PLAYWRIGHT_BROWSER_TYPE` | `str` | `"chromium"` | Loại trình duyệt Playwright, cung cấp cho công cụ trình duyệt trợ lý và plugin trực tiếp dùng Playwright đọc |
| `RCLONE_SNAPSHOT_CHECK_FOLDER_MODTIME` | `bool` | `true` | Khi đối chiếu ảnh chụp rclone, có kiểm tra thời gian sửa thư mục hay không |

# Ổ đĩa đám mây

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `ALIPAN_APP_ID` | `str` | `"ac1bf04dc9fd4d9aaabb65b4a668d403"` | Định danh ứng dụng nền tảng mở Aliyun Drive |
| `U115_APP_ID` | `str` | `"100197847"` | Định danh ứng dụng nền tảng mở 115 Cloud Drive |
| `U115_AUTH_SERVER` | `str` | `"https://movie-pilot.org"` | Địa chỉ 115 OAuth2 Server |

# Metadata media

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `ANIME_GENREIDS` | `List[int]` | `[16]` | genre_ids phân loại phim truyền hình anime |
| `MODULE_ENABLE` | `Dict[str, bool]` | `{}` | Công tắc mô-đun tích hợp không có mục cấu hình độc lập; mô-đun chưa liệt kê mặc định bật. |
| `RECOGNIZE_SOURCE` | `str` | `"themoviedb"` | Nguồn nhận diện media themoviedb/douban/bangumi/anilist/imdb/musicbrainz/theaudiodb/doubanmusic |
| `SCRAP_4K_BACKGROUND` | `bool` | `true` | Lấy ảnh show4kbackground và movie4kbackground của Fanart hay không |
| `SCRAP_IMAGE_ALIAS` | `bool` | `true` | Có ghi tập tin biệt danh tương thích cho ảnh nền và ảnh thu nhỏ hay không; tắt xong mỗi ảnh chỉ ghi tên nguồn |
| `SCRAP_SEASON_IMAGE_TO_ROOT` | `bool` | `true` | Ảnh mùa có đồng thời ghi vào thư mục gốc phim hay không; tắt xong chỉ ghi thư mục mùa, không dọn ảnh đã có |
| `SCRAP_SOURCE` | `str` | `"themoviedb"` | Nguồn lấy thông tin phim themoviedb/douban/bangumi/anilist/imdb/musicbrainz/theaudiodb/doubanmusic |
| `SEARCH_SOURCE` | `str` | `"themoviedb"` | Nguồn tìm kiếm media themoviedb/douban/bangumi/anilist/imdb/musicbrainz/theaudiodb/doubanmusic, nhiều mục phân tách bằng dấu phẩy |

# Định dạng media

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `RMT_AUDIOEXT` | `list[str]` | `[".aac", ".ac3", ".amr", ".caf", ".cda", ".dsf", ".dff", ".kar", ".m4a", ".mp1", ".mp2", ".mp3", ".mid", ".mod", ".mka", ".mpc", ".nsf", ".ogg", ".pcm", ".rmi", ".s3m", ".snd", ".spx", ".tak", ".tta", ".vqf", ".wav", ".wma", ".aifc", ".aiff", ".alac", ".adif", ".adts", ".ape", ".flac", ".midi", ".opus", ".sfalc"]` | Định dạng hậu tố tập tin rãnh âm thanh hỗ trợ |
| `RMT_LYRICSEXT` | `list[str]` | `[".lrc"]` | Định dạng hậu tố tập tin lời bài hát hỗ trợ |
| `RMT_MEDIAEXT` | `list[str]` | `[".mp4", ".mkv", ".ts", ".iso", ".rmvb", ".avi", ".mov", ".mpeg", ".mpg", ".wmv", ".3gp", ".asf", ".m4v", ".flv", ".m2ts", ".strm", ".tp", ".f4v"]` | Định dạng hậu tố tập tin video hỗ trợ |
| `RMT_SUBEXT` | `list[str]` | `[".srt", ".ass", ".ssa", ".sup"]` | Định dạng hậu tố tập tin phụ đề hỗ trợ |

# TMDB

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `EMPTY_RESULT_CACHE_TTL` | `int` | `7200` | Thời gian hết hạn độc lập bộ nhớ đệm kết quả rỗng TMDB (giây), cần dài hơn khoảng làm mới đăng ký RSS để tránh mỗi vòng làm mới đều xác nhận lại cùng một lô chưa trúng, đồng thời để phản hồi rỗng sinh trong thời gian sự cố tự khôi phục trong vài giờ |
| `TMDB_API_DOMAIN` | `str` | `"api.themoviedb.org"` | Địa chỉ API TMDB |
| `TMDB_API_KEY` | `str` | giá trị tích hợp (không hiển thị) | Khóa truy cập giao diện TMDB |
| `TMDB_IMAGE_DOMAIN` | `str` | `"image.tmdb.org"` | Địa chỉ ảnh TMDB |
| `TMDB_LOCALE` | `str` | `"zh"` | Ngôn ngữ metadata TMDB |
| `TMDB_SCRAP_ORIGINAL_IMAGE` | `bool` | `false` | Lấy thông tin phim dùng ảnh ngôn ngữ gốc TMDB |

# Bangumi

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `BANGUMI_API_DOMAIN` | `str` | chuỗi rỗng | Địa chỉ proxy API Bangumi, để trống dùng địa chỉ chính thức |
| `BANGUMI_IMAGE_DOMAIN` | `str` | chuỗi rỗng | Địa chỉ proxy ảnh Bangumi, không rỗng thì thay tên miền ảnh chính thức trong phản hồi bằng địa chỉ này, để trống thì do điểm cuối proxy phần phụ trợ trực tiếp kéo ảnh gốc |
| `BANGUMI_PROXY_ENABLE` | `bool` | `false` | Bật proxy dữ liệu và ảnh Bangumi hay không |

# TVDB

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `TVDB_V4_API_KEY` | `str` | giá trị tích hợp (không hiển thị) | Khóa truy cập giao diện TVDB |
| `TVDB_V4_API_PIN` | `str` | chuỗi rỗng | PIN đăng ký TVDB V4 |

# Fanart

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `FANART_API_KEY` | `str` | giá trị tích hợp (không hiển thị) | Khóa truy cập giao diện Fanart |
| `FANART_ENABLE` | `bool` | `true` | Công tắc Fanart |
| `FANART_LANG` | `str` | `"zh,en"` | Ngôn ngữ Fanart |

# Âm nhạc

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `ACOUSTID_API_KEY` | `str` | giá trị tích hợp (không hiển thị) | API Key ứng dụng AcoustID, dùng truy vấn vân tay Chromaprint âm thanh tại máy |
| `AMLL_BASE_URL` | `str` | `"https://api.amll.dev"` | Địa chỉ API lời bài hát AMLL TTML, có thể trỏ tới phiên bản tự dựng tương thích giao diện gốc |
| `LRCLIB_BASE_URL` | `str` | `"https://lrclib.net"` | Địa chỉ dịch vụ LRCLIB, có thể trỏ tới phiên bản tự dựng tương thích API chính thức |
| `LYRICS_BATCH_TIMEOUT` | `int` | `120` | Tổng ngân sách dùng cho truy vấn lời bài hát trực tuyến của một lô lấy thông tin âm nhạc (giây) |
| `LYRICS_PROVIDER_RETRY_MAX_WAIT` | `int` | `5` | Chờ thử lại nhà cung cấp yêu cầu vượt giá trị này thì vào làm nguội, không chặn toàn bộ lô |
| `MUSIC_ARTIST_CANONICAL_NAME` | `bool` | `false` | Trước sắp xếp âm nhạc có theo tên nghệ sĩ chuẩn MusicBrainz thống nhất nghệ sĩ và nghệ sĩ album hay không |
| `MUSIC_ARTIST_NAME_FALLBACK` | `Literal['none', 'zh_then_latin', 'latin_then_zh']` | `"zh_then_latin"` | Chiến lược hiển thị biệt danh khi tên chuẩn MusicBrainz là chữ không phải chữ Hán, không phải chữ Latinh: zh_then_latin tiếng Trung trước, latin_then_zh Latinh trước, none giữ tên chuẩn |
| `MUSIC_COVER_FILE_PATTERNS` | `str` | `"cover.jpg,cover.jpeg,cover.png,folder.jpg,folder.jpeg,folder.png,front.jpg,front.jpeg,front.png,*.png"` | Quy tắc khớp bìa âm nhạc cùng thư mục, chọn theo thứ tự, phân tách bằng dấu phẩy, không phân biệt hoa thường; để trống vô hiệu bìa tại máy |
| `MUSIC_COVER_PROXY` | `str` | chuỗi rỗng | Địa chỉ proxy bìa âm nhạc (dùng giải quyết vấn đề coverartarchive.org không truy cập được dẫn tới bìa không hiển thị, để trống thì dùng địa chỉ chính thức) |
| `MUSIC_CUE_ENABLE` | `bool` | `true` | Đọc CUE liên kết hay không; âm thanh đã tách rãnh có thể tắt để bỏ qua chỉ mục sai, album nguyên rãnh nên giữ bật |
| `MUSIC_ENABLE` | `bool` | `true` | Bật chức năng âm nhạc; tắt xong ẩn lối vào và cài đặt âm nhạc đồng thời dừng nghiệp vụ âm nhạc, truy cập trang nguồn thuần âm nhạc do MUSIC_SITE_ACCESS_ENABLE kiểm soát, giữ cấu hình và dữ liệu đã có |
| `MUSIC_LOCAL_COVER_ENABLE` | `bool` | `true` | Đồng bộ sắp xếp bìa âm nhạc cùng thư mục hay không, và khi bìa trực tuyến không khả dụng dùng làm dự phòng nhúng |
| `MUSIC_LYRICS_TO_SIMPLIFIED` | `bool` | `false` | Chuyển nội dung lời bài hát ghi vào LRC/TXT thành tiếng Trung giản thể hay không; giữ trục thời gian, nhãn LRC và Lyricsfile nguồn |
| `MUSIC_METADATA_TO_SIMPLIFIED` | `bool` | `true` | Chuyển metadata chuẩn tiêu đề âm nhạc, nghệ sĩ, album v.v. đã nhận diện thành tiếng Trung giản thể hay không |
| `MUSIC_RELEASE_REGION_PRIORITY` | `str` | `"CN,TW,HK"` | Độ ưu tiên khu vực phát hành MusicBrainz, xếp từ cao xuống thấp theo mã hai chữ ISO 3166-1 |
| `MUSIC_RELEASE_SCRIPT_PRIORITY` | `str` | `"Hans,Hant,Latn"` | Độ ưu tiên hình chữ văn tự phát hành MusicBrainz, xếp từ cao xuống thấp theo mã bốn chữ ISO 15924 |
| `MUSIC_SITE_ACCESS_ENABLE` | `bool` | `false` | Sau khi tắt chức năng âm nhạc có giữ truy cập trang nguồn thuần âm nhạc hay không, dùng cho bảo trì trang nguồn như điểm danh, làm mới trạng thái tài khoản; mặc định tắt, không bật tìm kiếm, đăng ký, tải xuống hoặc sắp xếp âm nhạc |
| `MUSIC_TRACK_MATCH` | `str` | `"strict"` | Cách căn chỉnh rãnh khi tự động sắp xếp album âm nhạc: strict kiểm tra nghiêm ngặt, fallback_ignore_duration kiểm tra nghiêm ngặt thất bại thì quay về bỏ qua thời lượng, ignore_duration bỏ qua kiểm tra thời lượng |
| `THEAUDIODB_API_KEY` | `str` | giá trị tích hợp (không hiển thị) | API Key TheAudioDB, mặc định dùng Key V1 miễn phí công khai chính thức, có thể ghi đè qua biến môi trường |

# Plugin

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `DEPRECATION_ENABLED` | `Optional[str]` | chưa đặt | Định danh đã lỗi thời tạm thời cho qua, nhiều mục phân tách bằng dấu phẩy; chỉ có hiệu lực đối với giao diện đã vào giai đoạn ngừng dùng, dùng quan sát bên phụ thuộc thật |
| `PLUGIN_AUTO_RELOAD` | `bool` | `false` | Bật tải nóng plugin hay không |
| `PLUGIN_INSTALL_FROM_RELEASE` | `bool` | `true` | Plugin mặc định ưu tiên cài tài sản Release; false trực tiếp cài tập tin chỉ mục hiện tại, chọn phiên bản rõ ràng không bị ảnh hưởng |
| `PLUGIN_LOCAL_REPO_PATHS` | `Optional[str]` | chưa đặt | Thư mục kho plugin tại máy, nhiều địa chỉ phân tách bằng dấu phẩy |
| `PLUGIN_MARKET` | `str` | `"https://github.com/jxxghp/MoviePilot-Plugins"` | Địa chỉ kho chợ plugin, nhiều địa chỉ phân tách bằng dấu phẩy, địa chỉ kết thúc bằng / |
| `PLUGIN_RELEASE_TIMEOUT` | `int` | `30` | Số giây chờ yêu cầu mỗi lối ra metadata và tài sản Release plugin, mặc định 30, khoảng 1 tới 300 |
| `PLUGIN_STATISTIC_SHARE` | `bool` | `true` | Chia sẻ dữ liệu cài đặt plugin |
| `USAGE_STATISTIC_SHARE` | `bool` | `true` | Báo cáo thống kê phiên bản cài đặt |

# Quy trình công việc

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `WORKFLOW_STATISTIC_SHARE` | `bool` | `true` | Chia sẻ dữ liệu quy trình công việc |

# Kỹ năng

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `SKILL_MARKET` | `str` | `"https://clawhub.ai,https://github.com/openai/skills,https://github.com/anthropics/skills,https://github.com/vercel-labs/agent-skills"` | Địa chỉ kho chợ kỹ năng, nhiều địa chỉ phân tách bằng dấu phẩy |

# Trợ lý thông minh

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `AGENT_BACKGROUND_DEFER_SECONDS` | `int` | `30` | Khi tương tác đang hoạt động dịch vụ nền không then chốt tránh nhường tối đa bao nhiêu giây, 0 là không tránh nhường; không tạm dừng tác vụ đã bắt đầu |
| `AGENT_INTERACTIVE_PRIORITY` | `bool` | `true` | Dành riêng dung lượng thực thi cho trợ lý thông minh tương tác, và để dịch vụ nền không then chốt mới khởi động tránh nhường có hạn |
| `AGENT_LLM_TIMEOUT` | `int` | `180` | Tổng số giây chờ một yêu cầu mô hình Agent, gồm thử lại nhà cung cấp; 0 là không giới hạn |
| `AI_AGENT_ENABLE` | `bool` | `false` | Công tắc trợ lý AI |
| `AI_AGENT_GLOBAL` | `bool` | `false` | Trợ lý AI toàn cục |
| `AI_AGENT_HIDE_ENTRY` | `bool` | `false` | Ẩn lối vào trợ lý toàn cục giao diện hay không |
| `AI_AGENT_JOB_INTERVAL` | `int` | `0` | Khoảng kiểm tra tác vụ định kỳ trợ lý AI (giờ), 0 là không bật |
| `AI_AGENT_KNOWLEDGE_ENABLE` | `bool` | `true` | Cho phép Agent dùng công cụ tri thức trung tâm MoviePilot Server hay không |
| `AI_AGENT_OUTPUT_LANGUAGE` | `str` | `"zh-CN"` | Ngôn ngữ đầu ra trợ lý thông minh tích hợp, mặc định dùng tiếng Trung giản thể |
| `AI_AGENT_PET` | `str` | chuỗi rỗng | Hình tượng trợ lý mặc định, định dạng ID plugin:key hình tượng, để trống dùng robot tích hợp; lựa chọn cá nhân người dùng ưu tiên |
| `AI_AGENT_RETRY_TRANSFER` | `bool` | `false` | Công tắc trợ lý AI tự động thử lại bản ghi sắp xếp thất bại |
| `AI_AGENT_VERBOSE` | `bool` | `false` | Chế độ lắm lời trợ lý AI, bật xong sẽ trả lời quá trình gọi công cụ |
| `AI_RECOMMEND_ENABLED` | `bool` | `false` | Bật đề xuất AI hay không |
| `AI_RECOMMEND_MAX_ITEMS` | `int` | `50` | Giới hạn số mục đề xuất AI |
| `AI_RECOMMEND_USER_PREFERENCE` | `str` | chuỗi rỗng | Sở thích người dùng đề xuất AI |
| `AUDIO_INPUT_API_KEY` | `Optional[str]` | chưa đặt | Khóa API đầu vào âm thanh |
| `AUDIO_INPUT_BASE_URL` | `Optional[str]` | chưa đặt | URL cơ sở đầu vào âm thanh |
| `AUDIO_INPUT_LANGUAGE` | `str` | `"zh"` | Ngôn ngữ nhận diện đầu vào âm thanh |
| `AUDIO_INPUT_MODEL` | `str` | `"gpt-4o-mini-transcribe"` | Mô hình đầu vào âm thanh |
| `AUDIO_INPUT_PROVIDER` | `str` | `"openai"` | Nhà cung cấp đầu vào âm thanh: openai/openai_chat_audio/mimo/minimax |
| `AUDIO_OUTPUT_API_KEY` | `Optional[str]` | chưa đặt | Khóa API đầu ra âm thanh |
| `AUDIO_OUTPUT_BASE_URL` | `Optional[str]` | chưa đặt | URL cơ sở đầu ra âm thanh |
| `AUDIO_OUTPUT_INCLUDE_TEXT` | `bool` | `false` | Khi trả lời giọng nói có đồng thời kèm giải thích văn bản hay không |
| `AUDIO_OUTPUT_MODEL` | `str` | `"gpt-4o-mini-tts"` | Mô hình đầu ra âm thanh |
| `AUDIO_OUTPUT_PROVIDER` | `str` | `"openai"` | Nhà cung cấp đầu ra âm thanh: openai/openai_chat_audio/mimo/minimax |
| `AUDIO_OUTPUT_VOICE` | `str` | `"alloy"` | Âm sắc/người phát âm đầu ra âm thanh |
| `LLM_API_KEY` | `Optional[str]` | chưa đặt | Khóa API LLM |
| `LLM_API_PROTOCOL` | `str` | `"auto"` | Giao thức API giao diện tương thích OpenAI: auto (tự động) / chat_completions / responses |
| `LLM_BASE_URL` | `Optional[str]` | `"https://api.deepseek.com"` | URL cơ sở LLM (dùng cho điểm cuối API tùy chỉnh) |
| `LLM_BASE_URL_PRESET` | `Optional[str]` | chưa đặt | Định danh preset Base URL LLM, dùng phân biệt danh mục mô hình khác nhau dưới cùng một Base URL |
| `LLM_MAX_CONTEXT_TOKENS` | `int` | `256` | Số lượng Token ngữ cảnh tối đa LLM (K), dùng cho dự phòng thiếu danh mục và giới hạn trên người dùng điểm cuối tương thích chưa khớp |
| `LLM_MAX_ITERATIONS` | `int` | `512` | Số lần lặp tối đa LLM |
| `LLM_MAX_TOOLS` | `int` | `0` | Số công cụ tối đa phần mềm trung gian chọn công cụ LLM, 0 là không bật phần mềm trung gian chọn công cụ |
| `LLM_MEMORY_RETENTION_DAYS` | `int` | `1` | Số ngày giữ bộ nhớ trong bộ nhớ |
| `LLM_MODEL` | `str` | `"deepseek-v4-flash"` | Tên mô hình LLM |
| `LLM_PROVIDER` | `str` | `"deepseek"` | Nhà cung cấp LLM (hỗ trợ hãng chính tích hợp và lối vào tương thích OpenAI / Anthropic thông dụng) |
| `LLM_SUPPORT_AUDIO_INPUT` | `bool` | `false` | Bật đầu vào âm thanh hay không, bật xong giọng nói người dùng sẽ chuyển thành văn bản trước rồi vào Agent |
| `LLM_SUPPORT_AUDIO_OUTPUT` | `bool` | `false` | Bật đầu ra âm thanh hay không, bật xong Agent có thể gửi trả lời giọng nói ở kênh hỗ trợ |
| `LLM_SUPPORT_IMAGE_INPUT` | `bool` | `true` | LLM hỗ trợ đầu vào ảnh hay không, bật xong ảnh tin nhắn sẽ gửi cho mô hình theo đầu vào đa phương thức |
| `LLM_TEMPERATURE` | `Optional[float]` | chưa đặt | Tham số nhiệt độ LLM, để trống không ghi đè giá trị mặc định nhà cung cấp |
| `LLM_THINKING_LEVEL` | `Optional[str]` | `"off"` | Cấu hình chế độ/độ sâu suy nghĩ: off/auto/minimal/low/medium/high/max/xhigh; giao diện tương thích OpenAI giữ max/xhigh, chỉ hạ cấp theo năng lực mô hình đã biết |
| `LLM_TOOL_TIMEOUT` | `int` | `300` | Thời gian chờ gọi công cụ LLM (giây) |
| `LLM_USER_AGENT` | `Optional[str]` | chưa đặt | User-Agent yêu cầu giao diện tương thích OpenAI LLM |
| `LLM_USE_PROXY` | `bool` | `true` | Lời gọi LLM dùng proxy hệ thống hay không |
| `LLM_VERBOSE` | `bool` | `false` | Bật nhật ký chi tiết hay không |
| `LLM_WEB_SEARCH_MODE` | `str` | `"local"` | Chế độ tìm kiếm mạng: local (tại máy) / builtin (phía máy chủ mô hình) / auto (tự động) / disabled (tắt) |
| `SCHEDULER_JOB_TIMEOUT` | `int` | `3600` | Số giây chờ thực thi mặc định tác vụ lập lịch coroutine, 0 là không giới hạn; không cưỡng chế chấm dứt luồng đồng bộ |
| `TRANSFER_FAILURE_NOTIFICATION_AGGREGATION` | `bool` | `true` | Gộp thông báo sắp xếp thất bại theo media hay không, tắt thì giữ gửi từng mục |
| `TRANSFER_SUCCESS_NOTIFICATION_AGGREGATION` | `bool` | `true` | Gộp thông báo sắp xếp thành công phim, phim truyền hình và âm nhạc theo lô hay không |

# Feishu

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `FEISHU_ADMINS` | `Optional[str]` | chưa đặt | Danh sách Open ID quản trị viên Feishu, nhiều mục phân tách bằng dấu phẩy |
| `FEISHU_APP_ID` | `Optional[str]` | chưa đặt | App ID ứng dụng Feishu |
| `FEISHU_APP_SECRET` | `Optional[str]` | chưa đặt | App Secret ứng dụng Feishu |
| `FEISHU_CHAT_ID` | `Optional[str]` | chưa đặt | Chat ID nhóm trò chuyện nhận mặc định Feishu |
| `FEISHU_ENCRYPT_KEY` | `Optional[str]` | chưa đặt | Khóa mã hóa sự kiện Feishu |
| `FEISHU_OPEN_ID` | `Optional[str]` | chưa đặt | Open ID người dùng nhận mặc định Feishu |
| `FEISHU_VERIFICATION_TOKEN` | `Optional[str]` | chưa đặt | Token kiểm tra sự kiện Feishu |

# Cá nhân hóa

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `CUSTOMIZE_WALLPAPER_API_URL` | `Optional[str]` | chưa đặt | Địa chỉ api hình nền tùy chỉnh |
| `WALLPAPER` | `str` | `"tmdb"` | Nguồn hình nền: mặc định tmdb (dùng cho trang đăng nhập và giao diện chính kính tối), chuỗi rỗng nghĩa là không hình nền, còn hỗ trợ bing/mediaserver/customize/static |
| `WALLPAPER_IMAGE_URL` | `Optional[str]` | chưa đặt | Địa chỉ hình nền tĩnh, có thể dùng đường dẫn tại máy giao diện truy cập được hoặc URL |
| `WALLPAPER_ROTATION_INTERVAL` | `int` | `60` | Khoảng luân chuyển hình nền (giây), mặc định 60, 0 nghĩa là không luân chuyển |

# Hiệu năng

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `BIG_MEMORY_MODE` | `bool` | `false` | Chế độ bộ nhớ lớn |
| `ENCODING_DETECTION_MIN_CONFIDENCE` | `float` | `0.8` | Ngưỡng độ tin cậy tối thiểu dò mã hóa |
| `ENCODING_DETECTION_PERFORMANCE_MODE` | `bool` | `true` | Bật chế độ hiệu năng dò mã hóa hay không |
| `MEMORY_GC_INTERVAL` | `int` | `30` | Khoảng thời gian chủ động thu hồi bộ nhớ (phút), 0 là không bật |
| `RUST_ACCEL` | `bool` | `true` | Công tắc tổng tăng tốc Rust, môi trường chạy free-threaded cố định bật |

# Dịch vụ nền

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `MEDIA_RECOGNIZE_SHARE_API` | `Optional[str]` | chưa đặt | Địa chỉ API nhận diện media chia sẻ, để trống mặc định ghép thành MP_SERVER_HOST + /recognize/share |
| `MP_SERVER_HOST` | `str` | `"https://movie-pilot.org"` | Địa chỉ máy chủ, tương ứng dự án https://github.com/jxxghp/MoviePilot-Server |

# Dịch vụ đi kèm

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `COMMUNITY_MEDALS_ENABLE` | `bool` | `true` | Huy chương cộng đồng: tắt xong không truy vấn công tắc phía máy chủ, không kéo danh sách huy chương; khi bật vẫn cần máy chủ MoviePilot mở chức năng này |
| `GITHUB_PROXY` | `Optional[str]` | chuỗi rỗng | Máy chủ proxy Github, định dạng: https://mirror.ghproxy.com/ |
| `GITHUB_TOKEN` | `Optional[str]` | chưa đặt | GitHub Token cung cấp Agent gửi Issue/PR và truy cập API; nguyên văn chỉ giữ trong cấu hình chạy phía máy chủ |
| `PIP_PROXY` | `Optional[str]` | chuỗi rỗng | Trang nguồn gương pip, định dạng: https://mirrors.tuna.tsinghua.edu.cn/pypi/web/simple |
| `REPO_GITHUB_TOKEN` | `Optional[str]` | chưa đặt | Token Github kho chỉ định, nhiều kho phân tách bằng dấu phẩy, định dạng: {user1}/{repo1}:ghp_****,{user2}/{repo2}:github_pat_**** |

# Dọn dữ liệu

| Mục cấu hình | Kiểu | Giá trị mặc định | Giải thích |
| --- | --- | --- | --- |
| `DATA_CLEANUP_AGENT_CHAT_DAYS` | `int` | `180` | Số ngày giữ lịch sử phiên Agent, 0 là không dọn |
| `DATA_CLEANUP_AGENT_TASK_RUN_DAYS` | `int` | `180` | Số ngày giữ lịch sử chạy tác vụ định kỳ Agent, 0 là không dọn |
| `DATA_CLEANUP_DOWNLOAD_FAILURE_DAYS` | `int` | `7` | Số ngày giữ bản ghi làm nguội tải xuống thất bại, 0 là không dọn |
| `DATA_CLEANUP_DOWNLOAD_HISTORY_DAYS` | `int` | `180` | Số ngày giữ bảng lịch sử tải xuống, 0 là không dọn |
| `DATA_CLEANUP_ENABLE` | `bool` | `false` | Bật dọn bảng dữ liệu định kỳ hay không |
| `DATA_CLEANUP_MESSAGE_DAYS` | `int` | `90` | Số ngày giữ bảng tin nhắn, 0 là không dọn |
| `DATA_CLEANUP_OUTBOX_COMPLETED_DAYS` | `int` | `30` | Số ngày giữ bản ghi Outbox đã hoàn thành, 0 là không dọn |
| `DATA_CLEANUP_OUTBOX_DEAD_DAYS` | `int` | `90` | Số ngày giữ bản ghi thư chết Outbox, 0 là không dọn |
| `DATA_CLEANUP_SITE_USERDATA_DAYS` | `int` | `180` | Số ngày giữ bảng dữ liệu người dùng trang nguồn, 0 là không dọn |
| `DATA_CLEANUP_SUBSCRIBE_ACTIVITY_DAYS` | `int` | `90` | Số ngày giữ vòng đăng ký trạng thái cuối khác, 0 là không dọn |
| `DATA_CLEANUP_SUBSCRIBE_ACTIVITY_EMPTY_DAYS` | `int` | `14` | Số ngày giữ vòng đăng ký chạy rỗng, 0 là không dọn |
| `DATA_CLEANUP_SUBSCRIBE_HISTORY_DAYS` | `int` | `1095` | Số ngày giữ lịch sử đăng ký hoàn thành, 0 là không dọn |
| `DATA_CLEANUP_TRANSFER_HISTORY_DAYS` | `int` | `1095` | Số ngày giữ bảng lịch sử sắp xếp, 0 là không dọn |

# Kiểm chứng nguồn

Tóm tắt dưới đây dùng xác nhận đầu vào sinh, không chứa bất kỳ cấu hình chạy nào.

| Tập tin nguồn | SHA-256 |
| --- | --- |
| `app/application/settings/resources/system_settings_catalog.json` | `d81d66703a13cacd7ef9f248845d643b7ef18d21cf3a1f479f995e2fa9403068` |
| `app/runtime/config.py` | `86716e989c5f35b82f643303f7905dd4341229a0deec0d95837c9bfef330a2c7` |
| `app/runtime/log.py` | `3ce169afd4a29f264ec638cd9faa47b3a3c30a33879733715a9cf8335159935c` |
