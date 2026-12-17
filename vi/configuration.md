---
title: Tham chiếu cấu hình
description: Nguồn cấu hình V3, lối vào giao diện, biến triển khai và cài đặt thường dùng
published: 1
date: 2026-12-17T07:57:47.000Z
tags: Cấu hình, V3, Tiếng Việt
editor: markdown
dateCreated: 2024-05-30T09:48:02.073Z
---

# Chọn cách cấu hình đúng trước

| Nội dung | Lối vào khuyến nghị | Lưu ở đâu |
| --- | --- | --- |
| Cài đặt vô hướng thường dùng, như proxy, nhận diện, LLM, công tắc cập nhật | Cài đặt hệ thống Web hoặc `moviepilot config` | Thường ghi vào `app.env` trong thư mục cấu hình thực tế |
| Trình tải, máy chủ media, kênh thông báo, thư mục, quy tắc lọc, quy trình | Trang cài đặt tương ứng | Cấu hình có cấu trúc trong cơ sở dữ liệu chính |
| Cổng, danh tính chạy container, gắn kết, kết nối cơ sở dữ liệu lần đầu | Compose, môi trường container hoặc tiến trình | Cấu hình triển khai |
| Bí mật triển khai như API Key, mật khẩu cơ sở dữ liệu | Tập tin secret hoặc cấu hình triển khai tin cậy | Gắn kết secret hoặc nguồn cấu hình tương ứng |
| Xác thực trang nguồn | Xác thực người dùng trong menu ảnh đại diện | Lưu theo yêu cầu tài nguyên hiện tại |

Trường cấu hình chương trình chính đầy đủ, kiểu và giá trị mặc định xem [Chỉ mục mục cấu hình](/vi/configuration-reference). Chỉ mục đó sinh từ mô hình cấu hình backend và danh mục; biến chuyên của script container vẫn giải thích ở trang này và [Hướng dẫn cài đặt](/vi/install).

> Độ ưu tiên cấu hình chạy là: **tham số cấu tạo tường minh > biến môi trường tiến trình > `<CONFIG_DIR>/app.env` > tập tin secret > giá trị mặc định**. Triển khai hằng ngày chủ yếu quan tâm bốn mục sau. Giao diện lưu thành công không có nghĩa nó ghi đè được biến môi trường cùng tên; ưu tiên dùng một nguồn quản lý rõ ràng.
{.is-warning}

Khởi tạo Web mới V3 chỉ tạo quản trị viên và API Key; đăng nhập rồi mới cấu hình kết nối và nghiệp vụ. **`setup --wizard` của CLI tại máy là một lối vào cài đặt khác**, vẫn cấu hình tương tác được cơ sở dữ liệu, thư mục, trang nguồn, kết nối và AI...

# Docker / Kubernetes Secrets

V3 đọc cấu hình triển khai chương trình chính từ `/run/secrets/<tên-mục-cấu-hình>`. Nó không đọc cấu hình trong cơ sở dữ liệu plugin, cũng không xuất nội dung tập tin thành biến môi trường hoặc sao chép tới `app.env`.

- Chữ hoa thường tên tập tin phải nhất quán mục cấu hình, ví dụ `API_TOKEN`, `DB_POSTGRESQL_PASSWORD`.
- Tập tin dùng giá trị trần UTF-8, không sao chép dấu ngoặc ngoài của dotenv; khoảng trắng đầu cuối bị loại bỏ.
- Danh sách và từ điển dùng JSON, ví dụ `["https://mp.example.com"]`.
- Tập tin trống, mã hóa không hợp lệ, lỗi ràng buộc kiểu... sẽ cảnh báo theo mục và bỏ qua, không in nguyên văn bí mật.
- Mục secret cùng tên do bên ngoài quản lý, Web/CLI không ghi ngược `app.env` cho nó, kể cả khi nó bị nguồn độ ưu tiên cao hơn che.
- Luân chuyển rồi phải khởi động lại. Khi di chuyển nên xóa giá trị cũ cùng tên khỏi biến môi trường và `app.env`, nếu không chúng tiếp tục ưu tiên.
- Công tắc thư mục `MOVIEPILOT_SECRETS_DIR` phải đặt trong môi trường tiến trình, tương thích `SECRETS_DIR`; cái trước ưu tiên. Giá trị trống tường minh, `false`, `off`, `0` tắt đọc được.
- Không hỗ trợ quy ước đặt tên `XXX_FILE` thông dụng; thực hiện bằng gắn kết thành tập tin cùng tên mục cấu hình.

```yaml
services:
  moviepilot:
    image: jxxghp/moviepilot-v3:latest
    volumes:
      - ./config:/config
    secrets:
      - source: moviepilot_api_token
        target: API_TOKEN

secrets:
  moviepilot_api_token:
    file: ./private/api_token
```

Đây là đoạn gắn kết secret, mẫu container đầy đủ xem [Hướng dẫn cài đặt](/vi/install). Loại tập tin bí mật thực tế khỏi quản lý phiên bản, bảo đảm người dùng chạy đọc được. Quy tắc đầy đủ xem [tài liệu secrets kho chính](https://github.com/jxxghp/MoviePilot/blob/v3/docs/secrets.md).

# Biến môi trường

Biến môi trường phù hợp cài đặt phải xác định trước khi khởi động. Sửa Compose rồi cần tạo lại container mới áp dụng môi trường mới, không phải chỉ sửa tập tin trong container hoặc bấm khởi động lại thông thường.

## Xác thực trang nguồn

`AUTH_SITE` và tham số chuyên trang do tài nguyên xác thực hiện tại quyết định. Ưu tiên dùng giao diện `Xác thực người dùng`, giao diện hiển thị động trang dùng được và tham số bắt buộc; đừng theo bảng trang cố định nhiều năm trước phán đoán hiện có hỗ trợ hay không.

Cách biến môi trường vẫn áp dụng triển khai tự động, tên tham số và ý nghĩa lấy giao diện xác thực hiện tại và giải thích tài nguyên làm chuẩn. Tư cách xác thực và hiệu lực Cookie/API Key của một trang kiểm tra riêng, chi tiết xem [Cơ bản](/vi/basic), [Trang nguồn](/vi/site).

## Cài đặt cơ bản

| Biến | Công dụng và lưu ý |
| --- | --- |
| `NGINX_PORT` / `PORT` | Mặc định Web 3000, API 3001; không được xung đột. Cổng trong container và ánh xạ cổng máy chủ duy trì riêng |
| `HOST` | Địa chỉ lắng nghe backend, mặc định `0.0.0.0`, không phải URL truy cập trình duyệt |
| `CONFIG_DIR` | Thư mục cấu hình; Docker thường là `/config`, thư mục ngoài mặc định CLI xem dưới |
| `TZ` | Múi giờ phiên bản, mặc định `Asia/Shanghai`, ảnh hưởng giải thích thời gian như Cron |
| `PUID` / `PGID` / `UMASK` | Danh tính chạy Docker và quyền tập tin mới, cần phối hợp quyền thư mục máy chủ và ACL |
| `START_NOGOSU` | Container không chuyển người dùng chạy, áp dụng tình huống hiểu rõ quyền container không root; lúc này `PUID/PGID` không hiệu lực |
| `NGINX_CLIENT_MAX_BODY_SIZE` | Giới hạn dung lượng thân yêu cầu của proxy tích hợp Docker, cần kiểm tra cùng proxy lớp ngoài |

V3 không qua biến triển khai `SUPERUSER_PASSWORD` khởi tạo mật khẩu quản trị. Phiên bản Web mới tạo theo trang khởi tạo; tự động hóa CLI dùng tham số tường minh của riêng nó. Đừng lấy mật khẩu quản trị nguyên văn làm cấu hình môi trường dài hạn.

## Truy cập HTTPS

Có thể do reverse proxy lớp ngoài quản lý HTTPS, cũng có thể cấu hình theo tính năng chứng chỉ tích hợp Docker:

| Biến | Công dụng |
| --- | --- |
| `ENABLE_SSL` | Công tắc HTTPS tích hợp Docker |
| `SSL_DOMAIN` / `SSL_NGINX_PORT` | Tên miền chứng chỉ và cổng lắng nghe HTTPS |
| `SSL_EMAIL` | Hộp thư xin chứng chỉ |
| `AUTO_ISSUE_CERT` | Công tắc tự động cấp chứng chỉ, khi bật cần chuẩn bị xác minh DNS |
| `DNS_PROVIDER` / `ACME_ENV_*` | Nhà cung cấp DNS acme.sh và tham số ủy quyền của nó |

Chứng chỉ thủ công dùng `/config/certs/latest/fullchain.pem` và `privkey.pem`. Năng lực xin chứng chỉ chỉ giải quyết chứng chỉ và lắng nghe, không thay thế phân giải tên miền, chuyển tiếp cổng hoặc kiểm soát truy cập. Yêu cầu reverse proxy, phản hồi trực tuyến và khóa truy cập xem [Tên miền và reverse proxy](/vi/reverse-proxy).

# Tập tin cấu hình

`app.env` trong thư mục cấu hình thực tế dùng định dạng dotenv. Đừng tạo tập tin cùng tên trong một thư mục trống khác rồi tưởng nó tự động hiệu lực, cũng đừng lấy mẫu nhánh `main` cũ làm bảng tham số đầy đủ V3.

```env
APP_DOMAIN=https://mp.example.com
PROXY_HOST=http://192.168.1.2:7890
AI_AGENT_ENABLE=false
```

Trên chỉ minh họa định dạng, đừng thêm địa chỉ không hiệu quả cho tính năng không cần. Sửa tập tin thủ công rồi khởi động lại theo yêu cầu cấu hình tương ứng; mục cập nhật nóng được ưu tiên lưu trong giao diện và đọc lại.

Vị trí mặc định thư mục cấu hình tại máy:

- macOS: `~/Library/Application Support/MoviePilot`
- Linux: `${XDG_CONFIG_HOME:-~/.config}/moviepilot`

```shell
moviepilot config path
moviepilot config keys
moviepilot config describe API_TOKEN
moviepilot config get PORT
```

Tham số danh sách hoặc từ điển dùng JSON hợp lệ. Đừng công khai trực tiếp đầu ra `config list` chứa bí mật đầy đủ.

## Lối vào cấu hình frontend

| Lối vào | Nội dung thường gặp |
| --- | --- |
| `Cài đặt → Hệ thống` | Nhóm cơ bản, nâng cao, mạng, tìm kiếm, đăng ký theo dõi, trang nguồn, trợ lý thông minh và phòng thí nghiệm... |
| `Cài đặt → Cài đặt nâng cao → Media` | Công tắc tổng [tính năng âm nhạc](/vi/music), mặc định bật; khi tắt ẩn tính năng và cài đặt âm nhạc, dừng nhánh âm nhạc nền, giữ riêng truy cập trang âm nhạc được |
| `Cài đặt → Kết nối` | Trình tải và máy chủ media |
| `Cài đặt → Thư mục` | Lưu trữ, thư mục nguồn và đích, sắp xếp, lấy thông tin phim và phân loại tự động |
| `Cài đặt → Thông báo` | Kênh thông báo, loại tin nhắn và phạm vi gửi |
| Quản lý người dùng và thông tin cá nhân | Quyền người dùng, ủy quyền kênh, OTP, khóa truy cập và liên kết tài khoản |
| Cài đặt plugin và chợ plugin | Plugin đã cài, cấu hình, địa chỉ chợ plugin |
| Quy trình | Quy trình, hành động và cách kích hoạt |

Nhóm cụ thể điều chỉnh theo frontend tương thích, tên lấy phiên bản hiện tại làm chuẩn; cài đặt có cấu trúc không chỉ dựa thêm biến môi trường cùng tên mà tạo được.

## Cấu hình cơ bản

`APP_DOMAIN` là địa chỉ gốc tên miền người dùng truy cập thực tế; `API_V1_STR` mặc định `/api/v1`, thường không cần sửa; `FRONTEND_PATH` do quy trình cài đặt image hoặc CLI quản lý. Khác biệt quản trị viên, người dùng thường và API Key xem [Người dùng và bảo mật](/vi/security).

## Mạng & proxy

`PROXY_HOST`, `DOH_ENABLE`, `DOH_DOMAINS`, `DOH_RESOLVERS` xử lý vấn đề các lớp khác nhau. Phán đoán là DNS, TLS, trạng thái HTTP hay dịch vụ đích từ chối trước, đừng thay mọi tham số một lần.

`GITHUB_PROXY` dùng trung chuyển tải GitHub, `GITHUB_TOKEN` dùng xác thực truy cập GitHub tương ứng, hai cái không cùng tính năng. Đừng giao URL chứa Token riêng tư cho dịch vụ trung chuyển không tin cậy. Phụ thuộc mạng xem [Chuẩn bị môi trường](/vi/ready).

## Khởi động lại & cập nhật hệ thống

- `MOVIEPILOT_AUTO_UPDATE`: giá trị boolean, mặc định `false`, bật kiểm tra phiên bản ổn định và nhắc, không tự động tải hoặc cài.
- `AUTO_UPDATE_RESOURCE`: kiểm soát độc lập kiểm tra tài nguyên trang nguồn; cài tài nguyên vẫn cần xác nhận và áp dụng khi khởi động lại.
- `MOVIEPILOT_UPDATE_DEV`: công tắc chế độ phát triển độc lập; Docker khởi động theo dõi nhánh phát triển, CLI tại máy ảnh hưởng chế độ mặc định của `update` thủ công.

Khởi động lại thông thường, nâng cấp ổn định và dựng lại image giải thích riêng trong [Nâng cấp](/vi/upgrade). Chuyển đổi tương thích giá trị cũ `dev/release` không làm cách điền hiện tại được.

## Bộ nhớ đệm

Mặc định `CACHE_BACKEND_TYPE=cachetools`. Redis kết nối qua `CACHE_BACKEND_URL`, không thay thế cơ sở dữ liệu chính. Bộ nhớ đệm hình ảnh, gói và tập tin tạm còn cấu hình dung lượng hoặc giữ lại riêng, xem [Cơ sở dữ liệu và bộ nhớ đệm](/vi/database) và [Vận hành](/vi/operations).

## Cấu hình cơ sở dữ liệu

Mặc định SQLite; dùng PostgreSQL cấu hình `DB_TYPE` và `DB_POSTGRESQL_*`. Chuyển kết nối không di chuyển dữ liệu cũ, đừng sửa thủ công `alembic_version` vòng qua di chuyển cấu trúc. Ranh giới triển khai và di chuyển xem [Cơ sở dữ liệu và bộ nhớ đệm](/vi/database), cấu hình sao lưu tự động xem [Sao lưu và khôi phục](/vi/backup).

## Cấu hình xác thực bảo mật

`API_TOKEN` tối thiểu 16 ký tự, bảo vệ theo khóa tích hợp cấp quản trị. `ALLOWED_HOSTS` trong cấu hình hiện tại biểu thị nguồn liên miền được phép, không phải tường lửa NAS hoặc danh sách trắng IP ứng dụng khách. `API_DOCS_ENABLE` kiểm soát lối vào tài liệu API phiên bản, mặc định tắt.

## Cấu hình nhật ký

Cấp nhật ký, dung lượng luân chuyển và số bản giữ do `LOG_LEVEL`, `LOG_MAX_FILE_SIZE`, `LOG_BACKUP_COUNT`... kiểm soát. Định dạng nhật ký và mục tương thích ghi bất đồng bộ xem [Chỉ mục mục cấu hình](/vi/configuration-reference), đọc và che thông tin nhạy cảm xem [Vận hành](/vi/operations).

## Bảo mật

Cấu hình tên miền proxy hình ảnh và cho qua mạng riêng ảnh hưởng phòng hộ SSRF; chỉ cấu hình cho nguồn cần rõ ràng, không dùng cách ký tự đại diện loại trừ mọi kiểm tra. Phạm vi dữ liệu mã plugin, khóa MCP và đính kèm AI xem [Người dùng và bảo mật](/vi/security).

## Trợ lý thông minh

Cấu hình tối thiểu là bật `AI_AGENT_ENABLE`, chọn `LLM_PROVIDER`, `LLM_MODEL`, `LLM_API_KEY` dùng được và `LLM_BASE_URL` cần thiết. Danh mục mô hình thay đổi, lấy tải giao diện và kiểm tra kết nối làm chuẩn.

- `LLM_API_PROTOCOL`: `auto`, `chat_completions` hoặc `responses`, chọn theo năng lực điểm cuối tương thích.
- `LLM_WEB_SEARCH_MODE`: `local`, `builtin`, `auto`, `disabled`; tìm kiếm phía máy chủ còn phụ thuộc tuyên bố danh mục mô hình và năng lực nhà cung cấp thực tế.
- `LLM_TEMPERATURE`: để trống không ghi đè giá trị mặc định nhà cung cấp, `0` tường minh khác để trống.
- Nhập hình ảnh, nhập giọng nói, xuất giọng nói công tắc riêng; âm thanh còn điền độc lập `AUDIO_INPUT_*`, `AUDIO_OUTPUT_*`.
- Tham số hết thời gian, ngữ cảnh, công cụ và tác vụ hẹn giờ xem chỉ mục cấu hình, không vì theo đuổi tốc độ mà thả tùy tiện mọi giới hạn tài nguyên.

Tình huống sử dụng và giải thích kênh xem [Trợ lý thông minh](/vi/agent).

## Sắp xếp media

Trang thư mục duy trì nguồn, đích, cách giám sát, cách sắp xếp và chế độ ghi đè. `MOVIE_RENAME_FORMAT`, `TV_RENAME_FORMAT`, `MUSIC_RENAME_FORMAT` ảnh hưởng đặt tên; luồng sắp xếp, hết thời gian nhiệm vụ, thử lại khi thất bại có tham số độc lập khác. Xem trước rồi thực thi, xem [Thư mục và đường dẫn](/vi/directories), [Sắp xếp tập tin](/vi/reorganize).

## Nhận diện media

`RECOGNIZE_SOURCE`, `SEARCH_SOURCE`, `SCRAP_SOURCE` lần lượt ảnh hưởng nhận diện, tìm kiếm và lấy thông tin phim, không hiểu thành chuyển một mục là thay mọi nguồn. Danh tính phim truyền hình điện ảnh và âm nhạc trong V3 biểu thị bằng cặp nguồn và ID gốc. Tham số nâng cao nguồn TMDB, TVDB, Bangumi, Fanart và âm nhạc xem chỉ mục.

## Máy chủ media

Tham số kết nối cấu hình ở trang kết nối, `MEDIASERVER_SYNC_INTERVAL` là mục liên quan khoảng đồng bộ toàn cục. Đồng bộ thư viện, yêu cầu quét và chuyển phát kiểm tra riêng, xem [Máy chủ media](/vi/mediaserver).

## Đăng ký theo dõi

`SUBSCRIBE_MODE` chọn chế độ tự động lấy hoặc RSS, `SUBSCRIBE_SEARCH` và `SUBSCRIBE_SEARCH_INTERVAL` kiểm soát tìm kiếm chủ động, `LOCAL_EXISTS_SEARCH` liên quan kiểm tra media đã có. Làm mới và tìm kiếm không cùng chu kỳ, chi tiết xem [Đăng ký theo dõi](/vi/subscribe).

## Trang nguồn

Chi tiết trang duy trì thông tin đăng nhập, RSS, độ ưu tiên và tham số kết nối. Mô phỏng trình duyệt, FlareSolverr... là năng lực tình huống đặc biệt, không đồng nghĩa mọi trang đều phải bật. Xem hỗ trợ tài nguyên hiện tại và loại lỗi, xem [Trang nguồn](/vi/site).

## Tìm kiếm & tải xuống

Nguồn tìm kiếm toàn cục, quy tắc lọc và điều kiện đăng ký cụ thể cùng ảnh hưởng kết quả. Trình tải và thư mục duy trì qua trang tương ứng; kiểu thực tế và giá trị mặc định mục nâng cao như `SEARCH_RESOURCE_PAGES` xem chỉ mục. Lựa chọn thư mục hiện tại của tải thủ công xem [Tải xuống](/vi/download).

## CookieCloud

Giao diện duy trì địa chỉ dịch vụ, khóa người dùng, mật khẩu mã hóa đầu-cuối và khoảng đồng bộ; dịch vụ tích hợp do `COOKIECLOUD_ENABLE_LOCAL` kiểm soát. CookieCloud dùng đồng bộ Cookie trình duyệt, không thay thế xác thực trang nguồn, tài khoản trình tải hoặc máy chủ media.

## Dịch vụ nền

ID nhiệm vụ lấy danh sách điều phối hiện tại làm chuẩn, xem qua `moviepilot scheduler list`. `MP_SERVER_HOST` chỉ dịch vụ trung tâm ngoại vi, không phải địa chỉ API backend máy này, ranh giới liên quan xem [Tích hợp bên ngoài](/vi/integrations).

## Plugin

Chợ plugin và cấu hình từng plugin duy trì riêng. `PLUGIN_INSTALL_FROM_RELEASE`, `PLUGIN_RELEASE_TIMEOUT`, `PLUGIN_AUTO_RELOAD`... kiểm soát hành vi cài đặt máy chủ và phát triển; yêu cầu phụ thuộc và tương thích V3 xem [Plugin](/vi/plugin), [Phát triển plugin](/vi/plugindev).

## Chia sẻ

Thống kê sử dụng, thống kê plugin, đăng ký theo dõi và chia sẻ quy trình có công tắc riêng. Trước khi bật tìm hiểu phạm vi gửi, không chia sẻ thông tin đăng nhập, RSS riêng tư hoặc quy trình chưa che thông tin nhạy cảm. Trách nhiệm dịch vụ trung tâm xem [Bản đồ dự án và tính năng](/vi/projects).

## Ổ đĩa đám mây

Ổ đĩa đám mây Alibaba, 115 và lưu trữ gộp hoàn thành ủy quyền và kiểm chứng truy cập ở trang thư mục trước. Định danh nền tảng mở chương trình chính không phải thông tin đăng nhập của chính người dùng; đừng chỉ sửa định danh toàn cục thay thế ủy quyền tài khoản thực tế. Xem [Lưu trữ và quản lý tập tin](/vi/storage).

## Cá nhân hóa

Cài đặt giao diện, hình nền, màu chính... nằm trong phạm vi áp dụng người dùng hoặc ứng dụng khách, mục điều chỉnh được của App và web thông thường cũng khác. Xác nhận đang điều chỉnh tài khoản hiện tại và lối vào hiện tại trước, xem [iOS và PWA](/vi/mobile) và [Phong cách giao diện](/vi/themedev).

## Hiệu năng

`RUST_ACCEL`, `BIG_MEMORY_MODE`, dò mã hóa và đồng thời nền ảnh hưởng khâu khác nhau. Xem tải và nút thắt trước, rồi điều chỉnh từng mục; đừng qua nâng `API_WORKERS` tăng số tiến trình nền của phiên bản đầy đủ tính năng. Xem [Vận hành](/vi/operations).

## Dọn dữ liệu

`DATA_CLEANUP_ENABLE` và các loại `*_DAYS` kiểm soát giữ bản ghi lịch sử; sao lưu cơ sở dữ liệu chính dùng `DB_BACKUP_*` độc lập. Dọn bản ghi, dọn bộ nhớ đệm và xóa tập tin media không cùng hành động, sao lưu và kiểm tra phạm vi đích trước.

Sau khi bật dọn dữ liệu hẹn giờ, vòng đăng ký theo dõi sinh từ tìm kiếm và làm mới dọn theo lô theo thời gian kết thúc.

- `DATA_CLEANUP_SUBSCRIBE_ACTIVITY_EMPTY_DAYS` mặc định giữ vòng chạy trống 14 ngày.
- `DATA_CLEANUP_SUBSCRIBE_ACTIVITY_DAYS` mặc định giữ vòng trạng thái cuối khác 90 ngày.

Một mục đặt `0` tắt dọn theo thời gian của loại vòng đó. Vòng đang tiến hành, chờ thử lại và sự kiện vòng đời đăng ký sẽ giữ.
Khi cần giải phóng không gian đĩa cơ sở dữ liệu chính SQLite chiếm, có thể sắp xếp nén khi dừng máy. Xem [Cơ sở dữ liệu và bộ nhớ đệm](/vi/database#sqlite).

# Bảng đối chiếu mục cài đặt và biến

Trường tĩnh đầy đủ, kiểu, giá trị mặc định và commit nguồn xem [Chỉ mục mục cấu hình](/vi/configuration-reference). Khi cần xác nhận tham số cụ thể phiên bản hiện tại:

```shell
moviepilot config keys
moviepilot config describe <tên-mục-cấu-hình>
```

Chỉ mục không hiển thị giá trị chạy thật. Quản lý bên ngoài, di chuyển tương thích và khác biệt môi trường có thể ảnh hưởng kết quả cuối, lấy giải thích phiên bản hiện tại và đọc lại sau lưu làm chuẩn.

# Cài Redis

Triển khai lần đầu không bắt buộc. Khi cần bộ nhớ đệm bên ngoài, đặt xác thực, mạng, lưu bền vững và URL kết nối theo [Cơ sở dữ liệu và bộ nhớ đệm](/vi/database); triển khai tổ hợp đầy đủ xem [Hướng dẫn cài đặt](/vi/install). Đừng phán đoán nhầm `PING` ẩn danh của Redis có mật khẩu thất bại là dịch vụ chưa khởi động.

# Cài Postgresql

Triển khai lần đầu không bắt buộc. Khác biệt triển khai mới và thư mục phiên bản xem [Cơ sở dữ liệu và bộ nhớ đệm](/vi/database); trước di chuyển dùng [Sao lưu và khôi phục](/vi/backup) tạo sao lưu nhất quán, không sao chép revision cố định cũ hoặc script xóa bảng.

# Đường dẫn dịch vụ đối ngoại

Đường dẫn gọi ngược thường dùng:

- Nhận tin nhắn: `/api/v1/message/?token=<API_TOKEN>&source=<tên-cấu-hình>`.
- Webhook: `/api/v1/webhook?token=<API_TOKEN>&source=<tên-cấu-hình>`.
- HTTP MCP: `/api/v1/mcp`, ưu tiên dùng đầu yêu cầu `X-API-KEY`.

Kênh thông báo khác nhau không nhất định đều dùng cùng gọi ngược HTTP. Xác thực đầy đủ và phạm vi áp dụng xem [Tích hợp bên ngoài](/vi/integrations), [Thông báo](/vi/notification), [MCP](/vi/mcp).
