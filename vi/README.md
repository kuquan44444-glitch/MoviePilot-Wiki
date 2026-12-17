# MoviePilot Wiki — Bản tiếng Việt

Bản dịch tiếng Việt của tài liệu MoviePilot (dòng chính V3), dịch theo ngữ cảnh chức năng với thuật ngữ thống nhất: đăng ký theo dõi (订阅), thư viện media, máy chủ media, trang nguồn (站点), trình tải, sắp xếp/đổi tên vào thư viện (整理), nhận diện phim, metadata, lấy thông tin phim (刮削), nâng cấp bản tốt hơn (洗版), theo dõi tập mới (追更), bổ sung tập thiếu (补缺).

Giữ nguyên: tên riêng, lệnh, biến cấu hình, placeholder, đường dẫn, ảnh và khối mã. Chú thích trong khối mã và giá trị giữ chỗ (placeholder) đã dịch; khi sao chép lệnh cần thay giá trị giữ chỗ bằng giá trị thật của bạn.

## Cách tổ chức

- Wiki gốc là Wiki.js đồng bộ Git: trang gốc ở thư mục gốc kho mã, liên kết nội bộ dạng `/install`. Repo không có cơ chế đa ngôn ngữ sẵn; bản tiếng Anh nằm trong thư mục `en/`, đã dịch đủ 45/45 trang ở checkpoint 7 ngày 2026-12-17 (tiến độ xem `en/README.md`).
- Bản tiếng Việt nằm trong thư mục `vi/`, cùng tên tập tin với trang gốc. Liên kết `/vi/<trang>` trỏ trang tiếng Việt; đã dịch đủ 45/45 trang nên không còn liên kết nội bộ trỏ bản gốc tiếng Trung.
- Để xuất bản trên wiki.movie-pilot.org, quản trị trang Wiki.js cần bật ngôn ngữ tiếng Việt (vi) và không gian tên ngôn ngữ (locale namespace) trong cấu hình trang; phần này thuộc cấu hình máy chủ Wiki.js, không nằm trong kho mã. Trước khi bật, bản dịch đọc trực tiếp trên GitHub trong thư mục `vi/`.

## Đã dịch — checkpoint 1 (2026-12-17)

Ưu tiên cài đặt, cấu hình, sử dụng cơ bản, xử lý sự cố:

| Trang | Nội dung |
| --- | --- |
| [home.md](home.md) | Trang chủ / điều hướng toàn bộ tài liệu |
| [quickstart.md](quickstart.md) | Bắt đầu nhanh: từ triển khai đến phim đầu tiên vào thư viện |
| [ready.md](ready.md) | Chuẩn bị môi trường: mạng, lưu trữ, dịch vụ đi kèm |
| [install.md](install.md) | Hướng dẫn cài đặt: Docker, Windows, Synology, CLI tại máy |
| [basic.md](basic.md) | Cơ bản: mật khẩu ban đầu, API_TOKEN, xác thực, nhận diện, độ ưu tiên |
| [configuration.md](configuration.md) | Tham chiếu cấu hình: nguồn cấu hình, biến môi trường, secrets |
| [troubleshooting.md](troubleshooting.md) | Xử lý sự cố theo từng khâu |

## Đã dịch thêm — checkpoint 2 (2026-12-17)

Ưu tiên sử dụng lõi và tích hợp: trang nguồn → tìm kiếm → trình tải → tải xuống → đăng ký theo dõi → thư mục/đường dẫn → máy chủ media → tích hợp bên ngoài. Đồng thời cập nhật liên kết chéo trong các trang checkpoint 1 trỏ tới 8 trang này sang `/vi/...`.

| Trang | Nội dung |
| --- | --- |
| [site.md](site.md) | Trang nguồn: danh sách hỗ trợ, chỉ mục V3, AniBT, Cookie/CookieCloud, độ ưu tiên |
| [search.md](search.md) | Tìm kiếm: media, tài nguyên, âm nhạc, chính xác/mờ, dạng luồng, gợi ý AI |
| [downloaders.md](downloaders.md) | Kết nối trình tải: qBittorrent/Transmission/rTorrent, ánh xạ đường dẫn, sắp xếp tự động |
| [download.md](download.md) | Tải xuống: thư mục tải, tải thủ công/âm nhạc/từ xa, điều chỉnh tác vụ |
| [subscribe.md](subscribe.md) | Đăng ký theo dõi: theo dõi tập mới, bổ sung tập thiếu, nâng cấp bản tốt hơn, làm mới/tìm kiếm |
| [directories.md](directories.md) | Thư mục và đường dẫn: gắn container, ánh xạ, trình tải từ xa, hard link |
| [mediaserver.md](mediaserver.md) | Máy chủ media: kết nối, đồng bộ tồn kho, làm mới, phát, âm nhạc |
| [integrations.md](integrations.md) | Tích hợp bên ngoài: Seerr, Webhook, OCR, MoviePilot-Server/AppPush, API |

## Đã dịch thêm — checkpoint 3 (2026-12-17)

Ưu tiên cấu hình nâng cao, sắp xếp, nhạc, workflow, bảo mật, di động, sao lưu, xử lý sự cố và phát triển plugin, đồng thời dịch nốt gần hết các trang còn lại. Đồng thời cập nhật liên kết chéo trong mọi trang đã dịch trước đó trỏ tới các trang này sang `/vi/...` (113 dòng).

Sử dụng và cấu hình nâng cao:

| Trang | Nội dung |
| --- | --- |
| [advanced.md](advanced.md) | Nâng cao: độ ưu tiên, từ nhận diện, đổi tên, nhiều thư mục/phân loại cấp hai, sắp xếp hàng loạt |
| [reorganize.md](reorganize.md) | Sắp xếp tập tin: tự động, nhiều tài khoản, âm nhạc, cách sắp xếp/ghi đè, thủ công, lịch sử |
| [music.md](music.md) | Âm nhạc: bật/tắt, tìm kiếm/tải/đăng ký, sắp xếp, bìa/lời bài hát, lệnh từ xa |
| [classification.md](classification.md) | Phân loại tự động: danh mục, quy tắc, xem trước, phân tích ảnh hưởng, phát hành |
| [storage.md](storage.md) | Lưu trữ và quản lý tập tin: tại máy/SMB/Rclone/ổ đĩa mạng, nhiều tài khoản, xuyên lưu trữ |
| [workflow.md](workflow.md) | Quy trình công việc: kích hoạt, hành động, ví dụ, chia sẻ, xử lý sự cố |

Kết nối, bảo mật và mở rộng:

| Trang | Nội dung |
| --- | --- |
| [notification.md](notification.md) | Thông báo: cách ly theo người dùng, WeChat/Telegram/QQ/Slack/Discord/WebPush |
| [security.md](security.md) | Người dùng và bảo mật: xác thực, quyền, OTP/khóa truy cập, ủy quyền kênh, API Key |
| [mobile.md](mobile.md) | App di động và PWA: cài iOS, kết nối, thông báo, tiện ích nhỏ |
| [plugin.md](plugin.md) | Plugin: chợ, cài/nâng cấp, Release, dữ liệu/bảng điều khiển, xử lý sự cố |
| [mcp.md](mcp.md) | MCP Server: kết nối Agent bên thứ ba, xác thực, công cụ, vấn đề thường gặp |
| [ecosystem.md](ecosystem.md) | Dự án xung quanh: Windows, di động, Apple TV, phần mở rộng trình duyệt |

Bảo trì và xử lý sự cố:

| Trang | Nội dung |
| --- | --- |
| [backup.md](backup.md) | Sao lưu và khôi phục: cơ sở dữ liệu, thư mục cấu hình, khôi phục ngoại tuyến, nghiệm thu |
| [upgrade.md](upgrade.md) | Nâng cấp: cập nhật V3, chuyển V2→V3, hạ cấp V3→V2, theo nền tảng |
| [database.md](database.md) | Cơ sở dữ liệu và bộ nhớ đệm: SQLite, PostgreSQL, Redis, di chuyển |
| [reverse-proxy.md](reverse-proxy.md) | Tên miền và proxy ngược: Nginx, luồng, APP_DOMAIN/khóa truy cập, gọi lại |
| [operations.md](operations.md) | Vận hành bảo trì: đầu dò sức khỏe, nhật ký, tác vụ nền, không gian |
| [doctor.md](doctor.md) | Doctor: chẩn đoán ngoại tuyến, tự cứu, chế độ an toàn |
| [release.md](release.md) | Giải thích phát hành: thay đổi lớn v3.0.0 và các bản lịch sử |
| [cli.md](cli.md) | CLI tại máy: cài đặt, khởi tạo, dịch vụ, cập nhật, sao lưu, công cụ |
| [v3.md](v3.md) | Giải thích phiên bản V3: ranh giới, khởi tạo, âm nhạc, App iOS |
| [tencent_cdn_qywx.md](tencent_cdn_qywx.md) | Hướng dẫn lịch sử CDN đám mây Tencent cho WeChat doanh nghiệp |

Nhà phát triển và khác:

| Trang | Nội dung |
| --- | --- |
| [projects.md](projects.md) | Bản đồ dự án và chức năng: trách nhiệm từng kho, phản hồi vấn đề |
| [development.md](development.md) | Nhập môn phát triển: phần phụ trợ, giao diện, plugin, tài nguyên, Rust/App |
| [plugindev.md](plugindev.md) | Phát triển plugin: lối vào hợp đồng V3, chuyên đề, phát hành |
| [themedev.md](themedev.md) | Phong cách chủ đề: CSS tùy chỉnh |
| [documentation.md](documentation.md) | Cùng xây tài liệu: định dạng Wiki.js, kiểm chứng mã nguồn, kiểm tra tại máy |

## Đã dịch thêm — checkpoint 4 (2026-12-17)

Dịch nốt 3 trang còn lại, đồng thời cập nhật liên kết chéo trong các trang đã dịch trước đó trỏ tới 3 trang này sang `/vi/...`.

| Trang | Nội dung |
| --- | --- |
| [agent.md](agent.md) | Trợ lý thông minh: năng lực, cài đặt WEB/LLM/âm thanh, công cụ, kỹ năng, quyền, hình tượng, tình huống thường gặp |
| [configuration-reference.md](configuration-reference.md) | Chỉ mục mục cấu hình: 290 mục, 36 nhóm, kiểu/giá trị mặc định/giải thích (dịch từ bản gốc sinh tự động từ mã nguồn; mã nguồn đổi thì sinh lại bản gốc rồi đối chiếu cập nhật) |
| [community.md](community.md) | Vinh danh cộng đồng: quy tắc huy chương và bảng vinh danh (dịch từ bản gốc sinh tự động ngày 2026-12-17; danh sách đổi theo lần sinh sau, cần đối chiếu cập nhật) |

Tổng: 45 trang gốc (không tính README kho mã); đã dịch 45/45 (checkpoint 1: 7, checkpoint 2: 8, checkpoint 3: 27, checkpoint 4: 3), không còn trang chưa dịch.

## Bổ sung checkpoint 4 — rà soát độc lập (2026-12-17)

- **Alt text ảnh:** rà toàn bộ 10 ảnh trong `vi/`; sửa 9 alt còn tiếng Trung, dạng tên tập tin hoặc quá chung chung sang tiếng Việt đúng ngữ cảnh (1 alt trong khối mã ví dụ ở `documentation.md` đã là tiếng Việt, giữ nguyên). Không đổi đường dẫn ảnh nào.
- **Liên kết chéo:** rà 1.173 liên kết trong `vi/`; 320 liên kết nội bộ đã trỏ `/vi/...` và 45 liên kết tập tin tương đối trong trang chỉ mục này đều trỏ trang tiếng Việt, không còn liên kết nội dung trỏ bản gốc tiếng Trung. Loại trừ có chủ đích: 4 liên kết dạng `/install`, `/directories`, `/quickstart`, `/troubleshooting` nằm trong khối mã ví dụ ở `documentation.md` (minh họa định dạng liên kết gốc của Wiki), cùng các liên kết ngoài tới kho mã/script/issue của MoviePilot-Wiki.
- **Tiếng Trung còn sót:** quét chữ Hán trong `vi/` còn 32 dòng sau đợt bổ sung này, đều thuộc loại giữ nguyên có chủ đích: thuật ngữ gốc đối chiếu trong ngoặc, tên riêng trang nguồn/dịch vụ, lệnh và từ khóa thật phải gõ nguyên văn, ví dụ tên tập tin/tên phim, giá trị định dạng đổi tên mặc định và đường dẫn tập tin ảnh gốc. Không còn đoạn văn tiếng Trung chưa dịch.
- **Bản tiếng Anh:** kiểm chứng ngày 2026-12-17, repo chưa có cây `en/` và chưa có cơ chế đa ngôn ngữ sẵn; bản gốc tiếng Trung ở thư mục gốc là bản duy nhất ngoài `vi/`. Phạm vi nếu làm tiếng Anh: 45 trang gốc (không tính README kho mã), khoảng 433 KB Markdown, trong đó lớn nhất là `community.md`, `configuration-reference.md` và `agent.md`; cần tạo cây `en/` cùng tên tập tin, đổi liên kết chéo sang `/en/...`, giữ nguyên ảnh/lệnh/biến cấu hình và bật ngôn ngữ tiếng Anh trên Wiki.js khi xuất bản. Đợt bổ sung này không dịch tiếng Anh; đây là việc riêng cần quyết định phạm vi và checkpoint riêng.

## Checkpoint 5 — bản tiếng Anh (2026-12-17)

- Tiếng Việt xác nhận đủ 45/45 trang, không dịch lại phần đã xong.
- Bắt đầu cây `en/` cùng tên tập tin: đã dịch 7 trang ưu tiên `home`, `quickstart`, `ready`, `install`, `basic`, `configuration`, `troubleshooting` kèm chỉ mục tiến độ `en/README.md`; còn 38 trang chưa dịch, liên kết trong trang tiếng Anh trỏ các trang đó vẫn về bản gốc tiếng Trung và sẽ đổi sang `/en/...` khi dịch xong.
- Hai trang sinh tự động `configuration-reference.md` và `community.md` khi dịch tiếng Anh phải bản địa hóa ở nguồn/bộ sinh, không sửa tay bị ghi đè.

## Checkpoint 7 — bản tiếng Anh đủ 45/45 (2026-12-17)

- Dịch nốt 38 trang tiếng Anh còn lại (sau 7 trang ưu tiên của checkpoint 5), tiếng Anh đủ 45/45 trang kèm chỉ mục tiến độ `en/README.md`; liên kết nội bộ trong trang tiếng Anh đã đổi sang `/en/...`.
- Hai trang sinh tự động `configuration-reference.md` và `community.md`: bản tiếng Anh dịch từ bản gốc sinh tự động ngày 2026-12-17; bản địa hóa bền vững phải làm ở nguồn/bộ sinh (`scripts/docs/generate_configuration.py`, `scripts/community_medals/`), không sửa tay bị ghi đè khi sinh lại.
