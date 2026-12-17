# MoviePilot Wiki — Bản tiếng Việt

Bản dịch tiếng Việt của tài liệu MoviePilot (dòng chính V3), dịch theo ngữ cảnh chức năng với thuật ngữ thống nhất: đăng ký theo dõi (订阅), thư viện media, máy chủ media, trang nguồn (站点), trình tải, sắp xếp/đổi tên vào thư viện (整理), nhận diện phim, metadata, lấy thông tin phim (刮削), nâng cấp bản tốt hơn (洗版), theo dõi tập mới (追更), bổ sung tập thiếu (补缺).

Giữ nguyên: tên riêng, lệnh, biến cấu hình, placeholder, đường dẫn, ảnh và khối mã. Chú thích trong khối mã và giá trị giữ chỗ (placeholder) đã dịch; khi sao chép lệnh cần thay giá trị giữ chỗ bằng giá trị thật của bạn.

## Cách tổ chức

- Wiki gốc là Wiki.js đồng bộ Git: trang gốc ở thư mục gốc kho mã, liên kết nội bộ dạng `/install`. Repo không có cơ chế đa ngôn ngữ sẵn và không có bản tiếng Anh.
- Bản tiếng Việt nằm trong thư mục `vi/`, cùng tên tập tin với trang gốc. Liên kết `/vi/<trang>` trỏ trang đã dịch; liên kết `/<trang>` còn lại trỏ bản gốc tiếng Trung chưa dịch.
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

## Chưa dịch — danh sách còn lại

Các trang dưới đây vẫn là bản gốc tiếng Trung ở thư mục gốc, sẽ dịch ở checkpoint tiếp theo theo thứ tự người dùng cần (sử dụng → kết nối/mở rộng → bảo trì → nhà phát triển). Không dịch máy móc hàng loạt để giữ chất lượng thuật ngữ.

Sử dụng: `site`, `search`, `downloaders`, `download`, `subscribe`, `reorganize`, `directories`, `mediaserver`, `music`, `classification`, `storage`, `workflow`, `advanced`

Kết nối và mở rộng: `notification`, `security`, `plugin`, `agent`, `mcp`, `mobile`, `integrations`, `ecosystem`

Bảo trì và xử lý sự cố: `upgrade`, `backup`, `database`, `reverse-proxy`, `operations`, `doctor`, `release`, `cli`, `v3`, `tencent_cdn_qywx`

Nhà phát triển và khác: `projects`, `development`, `plugindev`, `themedev`, `documentation`, `configuration-reference` (chỉ mục sinh tự động từ mã nguồn), `community` (bảng vinh danh sinh tự động, không dịch thủ công)

Tổng: 45 trang gốc (không tính README kho mã); đã dịch 7, còn lại 38 (trong đó `configuration-reference` và `community` là trang sinh tự động).
