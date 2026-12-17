---
title: Nâng cấp
description: Tự động nâng cấp phiên bản mới
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Tiếng Việt
editor: markdown
dateCreated: 2024-05-30T09:56:06.097Z
---

> Trước nâng cấp trước làm [sao lưu cơ sở dữ liệu và cấu hình](/vi/backup). Khởi động lại thường, nâng cấp trong ứng dụng bản ổn định, dựng lại ảnh Docker và cập nhật chế độ phát triển là thao tác khác nhau; trước xác nhận cách triển khai hiện tại và phiên bản đích.
{.is-warning}

# Cập nhật hằng ngày V3

| Thao tác | Hành vi hiện tại |
| --- | --- |
| Khởi động hoặc khởi động lại thường | Khởi động phiên bản đã cài hiện tại, không đại diện đã kiểm tra và cài cập nhật |
| `MOVIEPILOT_AUTO_UPDATE=true` | Nền kiểm tra Release ổn định và nhắc, không tự động tải hoặc cài |
| `AUTO_UPDATE_RESOURCE=true` | Độc lập kiểm tra tài nguyên trang nguồn, sau khi có cập nhật theo xác nhận trang tải và khởi động lại cài |
| Trang xác nhận nâng cấp | Trước tải và kiểm tra, sau khi chuẩn bị xong xác nhận lại khởi động lại áp dụng |
| Kéo và dựng lại ảnh Docker | Đồng thời làm mới phụ thuộc hệ thống và môi trường đóng gói trong ảnh, giữ dữ liệu gắn |
| `moviepilot update` tại máy | Theo tham số và chế độ cập nhật phần phụ trợ, giao diện đi kèm và tài nguyên |

Chu kỳ kiểm tra phiên bản ổn định nền là sáu giờ. Khi chương trình chính và tài nguyên đều cần cập nhật, quy trình hiện tại sẽ chuẩn bị chương trình chính, giao diện đi kèm và tài nguyên, toàn bộ sẵn sàng rồi khởi động lại một lần; tải hoàn thành không đại diện đã cài.

`MOVIEPILOT_UPDATE_DEV` là công tắc boolean độc lập: khi Docker khởi động theo dõi nhánh phát triển, CLI tại máy thì ảnh hưởng chế độ mặc định cập nhật thủ công. Người dùng thường không cần bật; cấu hình `dev/release` cũ sẽ chuyển đổi tương thích, không còn theo liệt kê cũ điền.

## Giải thích chuyển V3

V3 là phiên bản chính độc lập, nhưng tương thích cấu hình và dữ liệu cơ sở dữ liệu V2; plugin chưa dùng hợp đồng thay đổi V3 có thể trực tiếp tái sử dụng, plugin cần thích ứng nên cài phiên bản chuyên dụng V3 nhà phát triển cung cấp. Từ V2 chuyển tới V3 không cần di chuyển dữ liệu người dùng, tiếp tục ánh xạ thư mục `/config` V2 gốc và tái sử dụng cơ sở dữ liệu gốc là được; trước khi chuyển xin trước sao lưu đầy đủ. Tương thích ở đây là **cơ sở dữ liệu V2 có thể do V3 nâng cấp về trước**: sau khi V3 lần đầu khởi động và hoàn thành nâng cấp cơ sở dữ liệu, không thể trực tiếp đổi về ảnh V2, bắt buộc trước theo dưới đây thực hiện hạ cấp cơ sở dữ liệu. Chi tiết xem [Giải thích phiên bản V3](/vi/v3) và [Di chuyển plugin V2 tới V3](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/V3_Plugin_Adaptation.md) của kho plugin.

> Khởi động lại nâng cấp tích hợp container V2 không trực tiếp xuyên phiên bản chính nâng cấp tới V3. Cần trước đổi ảnh thành ảnh V3, kéo lại ảnh mới nhất và dựng lại container. Sau khi V3 khởi động sẽ dùng tài nguyên trang nguồn `resources.v3` và `user.sites.v3.bin`.
{.is-danger}

### Ảnh Docker V3

V3 dùng kho ảnh độc lập. Khi dùng Docker Compose, trước đổi `image` dịch vụ `moviepilot` trong tập tin Compose thành `jxxghp/moviepilot-v3:latest`, rồi thực hiện:

Kiến nghị đồng thời đặt `stop_grace_period: 120s` cho dịch vụ MoviePilot, để quá trình dừng container trước dựng lại ảnh có đủ thời gian hoàn thành tác vụ nền và kết thúc mô-đun. Khi dùng `docker run` hoặc `docker create` triển khai đặt `--stop-timeout 120`.

```bash
docker compose pull moviepilot
docker compose up --force-recreate -d moviepilot
```

Khi dùng trình quản lý Docker khác, xin thủ công kéo `jxxghp/moviepilot-v3:latest` và dùng ảnh đó dựng lại container gốc. Khi cần cố định phiên bản, thay `latest` thành nhãn phiên bản tương ứng, ví dụ `3.0.0`. Cài mới có thể dùng tên container `moviepilot-v3` và thư mục dữ liệu `/moviepilot-v3/config`, `/moviepilot-v3/core`; khi từ V2 chuyển nên giữ ánh xạ dữ liệu hiện có.

Khởi động lại tích hợp Web V3 do supervisor trong ảnh quản lý tiến trình Nginx và phần phụ trợ hoàn thành, không cần ánh xạ Docker Socket, cũng không phụ thuộc Docker
restart policy; Docker restart policy chỉ phụ trách khôi phục bất thường cấp container và kéo lên sau khi máy chủ khởi động lại.

### Từ V3 hạ cấp về V2

V3 sẽ thống nhất lưu danh tính media chung thành `media_source` và `media_id`, và khi nâng cấp cơ sở dữ liệu xóa trường chuyên nguồn V2 vẫn đọc:

| Bảng dữ liệu | Trường V2 cần khôi phục |
| --- | --- |
| `subscribe`, `subscribehistory` | `tmdbid`, `imdbid`, `tvdbid`, `doubanid`, `bangumiid`, `anilistid`, `mediaid` |
| `downloadhistory`, `transferhistory` | `tmdbid`, `imdbid`, `tvdbid`, `doubanid`, `bangumiid`, `anilistid` |
| `downloadfailure` | `tmdbid`, `doubanid`, `bangumiid`, `anilistid` |
| `mediaserveritem` | `tmdbid`, `imdbid`, `tvdbid` |

Vì vậy không thể chỉ đổi ảnh trong Compose về `jxxghp/moviepilot-v2:latest`. Thứ tự đúng là: dừng ghi V3, sao lưu, vẫn dùng ảnh V3 thực hiện hạ cấp cơ sở dữ liệu, cuối cùng rồi chuyển ảnh V2.

> Hạ cấp cơ sở dữ liệu sẽ xóa trường hoặc bảng dữ liệu chuyên dụng V3 như âm nhạc và Agent. ID nguồn hỗ trợ đã bị hợp nhất bỏ khi nâng cấp V3, lịch sử sắp xếp bị khử trùng xóa, và mẫu thông báo cũ bị V3 ghi đè, không thể chỉ từ cơ sở dữ liệu sau nâng cấp khôi phục đầy đủ. Khi cần quay lại không tổn thất, chỉ có thể khôi phục sao lưu đầy đủ trước nâng cấp V3.
{.is-danger}

#### 1. Dừng MoviePilot và sao lưu

Chỉ dừng dịch vụ MoviePilot, khi dùng PostgreSQL đừng dừng dịch vụ cơ sở dữ liệu:

```bash
docker compose stop moviepilot
```

Người dùng SQLite nên sao chép thư mục cấu hình thực tế ánh xạ máy chủ, ít nhất sao lưu `user.db` trong đó; người dùng PostgreSQL nên dùng `pg_dump` sao lưu cơ sở dữ liệu. Đồng thời sao lưu tập tin cấu hình trong thư mục `/config`. Đường dẫn, tên dịch vụ, tên cơ sở dữ liệu và tên người dùng sau nên theo triển khai thực tế sửa:

```bash
# SQLite
cp -a /thư-mục-cấu-hình-thực-tế/user.db /thư-mục-sao-lưu-thực-tế/user.db.v3-before-downgrade

# PostgreSQL
docker compose exec -T postgresql \
  pg_dump -U moviepilot -d moviepilot -Fc \
  > moviepilot-v3-before-downgrade.dump
```

Xác nhận tập tin sao lưu đọc được rồi tiếp tục.

#### 2. Dùng ảnh V3 thực hiện hạ cấp cơ sở dữ liệu

Giữ dịch vụ `moviepilot` trong tập tin Compose vẫn chỉ ảnh V3 hiện dùng, trong thư mục tập tin Compose nằm thực hiện:

```bash
docker compose run --rm --no-deps \
  --entrypoint /opt/venv/bin/python \
  moviepilot -c '
from configparser import ConfigParser

from alembic.command import downgrade
from alembic.config import Config

from app.runtime.config import settings

config = Config()
config.file_config = ConfigParser(interpolation=None)
config.set_main_option("script_location", str(settings.ROOT_PATH / "database"))
if settings.DB_TYPE.lower() == "postgresql":
    database_url = settings.DB_POSTGRESQL_URL()
else:
    database_path = settings.CONFIG_PATH / "user.db"
    database_url = f"sqlite:///{database_path}"
config.set_main_option("sqlalchemy.url", database_url)
downgrade(config, "a8c4e2f6b1d9")
'
```

`a8c4e2f6b1d9` là revision dùng chung cuối cùng chuỗi di chuyển cơ sở dữ liệu V2 và V3. Lệnh đó sẽ qua di chuyển hạ cấp V3 tự mang bổ sung trường V2 trên, và theo `media_source + media_id` điền lại ID nguồn chính hiện tại tới trường cũ tương ứng; ID hỗ trợ khác đã bỏ khi nâng cấp V3 sẽ giữ rỗng.

Nếu đã trước đổi thành ảnh V2 và xuất hiện lỗi `no such column`, `UndefinedColumn` hoặc không nhận diện revision V3, xin trước dừng dịch vụ, tạm đổi ảnh về phiên bản V3 dùng trước nâng cấp, thực hiện bước này thành công rồi tiếp tục. Đừng trực tiếp sửa `alembic_version`, chỉ đổi số phiên bản không khôi phục trường và ràng buộc đã xóa.

Cách cài CLI tại máy nên trước dừng MoviePilot, trong thư mục gốc dự án phần phụ trợ V3 dùng môi trường ảo dự án thực hiện cùng đoạn mã Python; thay lối vào container trong lệnh trên thành `.venv/bin/python`, và bảo đảm `CONFIG_DIR` chỉ thư mục cấu hình thực tế.

#### 3. Chuyển tới ảnh V2

Sau khi lệnh hạ cấp cơ sở dữ liệu thành công kết thúc, đổi ảnh trong tập tin Compose thành:

```yaml
image: jxxghp/moviepilot-v2:latest
```

Rồi kéo và dựng lại dịch vụ MoviePilot:

```bash
docker compose pull moviepilot
docker compose up --force-recreate -d moviepilot
docker compose logs -f moviepilot
```

Xác nhận trong nhật ký không có lỗi trường cơ sở dữ liệu hoặc revision Alembic, và kiểm tra đăng ký theo dõi, lịch sử tải xuống, lịch sử sắp xếp và dữ liệu máy chủ media rồi, lại xóa container V3 hoặc sao lưu cũ.


# Cách nâng cấp

Theo nền tảng triển khai bạn dùng xem cách nâng cấp.

## Platforms {.tabset}

### Docker <i class="mdi mdi-docker"></i>



#### Nâng cấp trong ứng dụng V3

Sau khi bật kiểm tra bản ổn định, trong trang xác nhận tải, chờ tải và kiểm tra hoàn thành, lại xác nhận khởi động lại. Khởi động lại tích hợp Web V3 do supervisor trong container hoàn thành, không yêu cầu ánh xạ Docker Socket.

Nếu đường cơ sở hệ thống ảnh quá cũ, phụ thuộc hệ thống cần cập nhật, hoặc môi trường container đã không đầy đủ, xin trực tiếp kéo và dựng lại ảnh V3. Gói cài trong ứng dụng không thể thay mọi cập nhật ảnh tầng dưới.

#### Nâng cấp thủ công

Thực hiện trong thư mục tập tin Compose nằm, `moviepilot` là tên dịch vụ:

```bash
docker compose pull moviepilot
docker compose up --force-recreate -d moviepilot
docker compose logs --tail 100 moviepilot
```

Trước xác nhận `image` chỉ ảnh V3 cần thiết, và gắn `/config`, nhân trình duyệt và media giữ. Trình quản lý khác dùng chức năng kéo và dựng lại của nó; riêng `docker pull` không thay thế container đang chạy.

#### Hành vi lịch sử V1, V2

Quy ước tự động cập nhật và Docker Socket bản cũ không làm căn cứ thao tác V3. V1 nâng tới V2 không thể tái sử dụng toàn bộ cấu hình và cơ sở dữ liệu; V2 chuyển V3 xin theo quy trình phía trên trang này. Đừng vì nâng cấp xuyên phiên bản chính bấm lặp lại khởi động lại thường.

### CLI tại máy <i class="mdi mdi-console"></i>

Trước sao lưu, rồi dừng và cập nhật rõ ràng:

```shell
moviepilot stop
moviepilot update all
moviepilot start
```

Chế độ ổn định mặc định theo tuyên bố phần phụ trợ chọn giao diện đi kèm. Khi cần rõ ràng ghi đè chế độ phát triển có thể dùng `moviepilot update all --no-dev`; chỉ cập nhật một phần dùng `update backend` hoặc `update frontend`.

`MOVIEPILOT_UPDATE_DEV`, dựng lại giao diện cùng phiên bản, xác nhận sửa đổi mã nguồn và tham số cố định phiên bản xem [CLI tại máy](/vi/cli). Trước khi xác nhận dọn sửa đổi mã nguồn đã theo dõi, trước lưu công việc của mình.

### Gói Synology <i class="mdi mdi-linux"></i>

Cài phiên bản mới trong nguồn phần mềm là được.

### Windows <i class="mdi mdi-microsoft-windows"></i>
- Dùng phiên bản tập tin thực thi, xóa `tập tin thực thi exe` phiên bản cũ và thư mục `nginx` (thư mục `config` không thể xóa), truy cập [tại đây](https://github.com/jxxghp/MoviePilot/releases) tải tập tin thực thi phiên bản mới nhất tới thư mục chạy gốc, bấm đúp chạy là được.

- Dùng phiên bản cài đặt [Windows-MoviePilot](https://github.com/developer-wlj/Windows-MoviePilot), tham khảo giải thích dự án nâng cấp.
