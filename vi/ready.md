---
title: Chuẩn bị môi trường
description: Trước khi cài đặt, xác nhận điều kiện mạng, lưu trữ, trình tải, máy chủ media và xác thực
published: 1
date: 2026-12-17T07:57:47.000Z
tags: Nhập môn, Cài đặt, Tiếng Việt
editor: markdown
dateCreated: 2024-05-30T06:48:30.890Z
---

# Mạng

MoviePilot tùy tính năng sẽ truy cập dịch vụ metadata, tài nguyên phát hành GitHub, trang nguồn, trình tải, máy chủ media, nền tảng thông báo và dịch vụ mô hình. **Trình duyệt truy cập được không có nghĩa container hoặc tiến trình backend truy cập được**, cần kiểm chứng từ môi trường chạy thực tế.

| Đích | Công dụng thường gặp | Ảnh hưởng khi thất bại |
| --- | --- | --- |
| Nguồn metadata như TMDB | Tìm kiếm, nhận diện, lấy thông tin phim | Có thể không nhận diện đúng hoặc không lấy được thông tin media |
| GitHub và tài sản phát hành | Cài đặt, cập nhật chương trình chính, frontend, plugin, tài nguyên trang nguồn | Cài đặt hoặc tải thất bại, không nên ngắt rồi khởi động lại nhiều lần |
| Trang nguồn | Tìm kiếm, RSS, liên kết tải, thông tin người dùng | Trang tương ứng thất bại, không có nghĩa mọi trang đều không dùng được |
| Trình tải và máy chủ media | Gửi tác vụ, đọc thư viện, làm mới và liên kết phát | Giai đoạn nghiệp vụ tương ứng thất bại |
| Thông báo, LLM, nguồn ảnh bìa và lời bài hát | Tính năng mở rộng tùy chọn | Cần kiểm tra riêng mạng và thông tin đăng nhập |

### Proxy riêng

Duy trì `PROXY_HOST` trong cấu hình triển khai thực tế hoặc cài đặt Web. Địa chỉ phải truy cập được từ MoviePilot; `127.0.0.1` trong container chỉ chính container. Khi cần xác thực hoặc giao thức đặc biệt, điền theo trường hiện tại và yêu cầu nền tảng triển khai.

### Proxy toàn cục

Khi phân luồng ở phía mạng, phân biệt metadata và GitHub, trang PT và dịch vụ mạng nội bộ. Đừng để trình tải, máy chủ media hoặc chia sẻ nội bộ đi nhầm proxy không tới được, cũng đừng mặc định mọi trang nguồn đều chấp nhận đầu ra proxy.

### Chống nhiễm tên miền và tăng tốc trung chuyển

Trước hết phân biệt DNS, hết thời gian kết nối, chứng chỉ TLS, trạng thái HTTP và phía máy chủ từ chối. Cấu hình DOH, tên miền metadata hoặc `GITHUB_PROXY` theo nhu cầu, mỗi lần chỉ điều chỉnh một lớp kiểm chứng được.

Trung chuyển bên thứ ba có thể tiếp xúc nội dung nó chuyển tiếp, nên chọn dịch vụ tin cậy; đừng giao Cookie trang nguồn, địa chỉ tải riêng tư hoặc đầu ủy quyền cho proxy không rõ nguồn gốc. Cấu hình cụ thể xem [Tham chiếu cấu hình](/vi/configuration).

# Hệ điều hành

- Đặt thư mục cấu hình và media trên lưu trữ tin cậy, lưu bền vững, chừa không gian cho cơ sở dữ liệu, sao lưu, nhật ký và thao tác tạm.
- Triển khai container kiểm tra gắn kết máy chủ, UID/GID người dùng và ACL của NAS; chỉ có quyền root máy chủ không có nghĩa danh tính container ghi được.
- V3 tại máy do trình cài đặt chuẩn bị môi trường Python 3.14+, uv, chi tiết xem [CLI tại máy](/vi/cli).
- Khi dùng giám sát sự kiện thư mục, Linux cần đủ hạn ngạch inotify. Chỉ khi nhật ký xuất hiện lỗi thiếu tương ứng mới điều chỉnh giới hạn máy chủ theo quy mô giám sát thực tế.

Linux có thể kiểm tra chỉ đọc trước:

```shell
sysctl fs.inotify.max_user_watches
sysctl fs.inotify.max_user_instances
```

Đừng sao chép lệnh tinh chỉnh nhân máy chủ vào hệ không phải Linux hoặc trong container, cũng đừng vô điều kiện nâng giới hạn lên cực lớn. Hỗ trợ sự kiện của SMB, NFS, gắn kết ổ đĩa đám mây xem thêm [Thư mục và đường dẫn](/vi/directories).

# Trang nguồn

Chỉ sắp xếp tập tin đã có thì có thể chuẩn bị trước tập tin nguồn nhận diện được và thư mục thư viện. Khi dùng tìm kiếm tài nguyên trang nguồn, đăng ký theo dõi và tải xuống, còn cần tài khoản trang nguồn dùng được và xác thực người dùng tương ứng.

Phạm vi xác thực thay đổi theo cập nhật tài nguyên, lấy các mục chọn được trong `Xác thực người dùng` của hệ thống làm chuẩn; thông tin đăng nhập tìm kiếm trang nguồn duy trì riêng. Đừng vì kiểm tra xác thực mà công khai Cookie, Passkey hoặc liên kết tải cá nhân đầy đủ.

# Phần mềm đi kèm

### Trình tải

Kết nối tích hợp gồm qBittorrent, Transmission và rTorrent. Bật Web API / RPC tương ứng trước, đặt tài khoản, thư mục tải lưu bền vững, rồi kiểm tra kết nối từ MoviePilot. Trường cụ thể và ánh xạ đường dẫn xem [Kết nối trình tải](/vi/downloaders).

### Máy chủ media

Dùng để hiển thị phát, chống trùng thư viện và làm mới sau khi vào thư viện, có thể chọn theo nhu cầu các loại phiên bản hỗ trợ như Emby, Jellyfin, Plex, 极影视, 飞牛影视, 绿联影视, Navidrome, Vyo. Năng lực từng dịch vụ khác nhau, âm nhạc cần chọn dịch vụ hỗ trợ âm nhạc, xem [Máy chủ media](/vi/mediaserver).

### CookieCloud

Dùng để đồng bộ Cookie trang nguồn từ trình duyệt, có thể dùng dịch vụ từ xa được hỗ trợ hoặc dịch vụ tích hợp của MoviePilot. Phía trình duyệt vẫn cần cài [tiện ích CookieCloud](https://github.com/easychen/CookieCloud), duy trì địa chỉ dịch vụ, khóa người dùng và mật khẩu mã hóa đầu-cuối tương ứng. Đồng bộ không thay thế tài khoản trang nguồn và xác thực người dùng, xem [Trang nguồn](/vi/site).

### Trình quản lý Docker

Sửa được Compose, xem nhật ký, kéo image và dựng lại container là dùng được, không cần vì MoviePilot mà phơi thêm một bảng quản lý container. Trước thao tác chính thức xác nhận thư mục cấu hình, ổ dữ liệu và biến môi trường giữ được.

Container đơn V3 dùng SQLite và bộ nhớ đệm trong tiến trình là bắt đầu được; PostgreSQL, Redis là tùy chọn, xem [Cơ sở dữ liệu và bộ nhớ đệm](/vi/database).

### Overseerr/Jellyseerr

Khi cần nhiều người chọn phim, yêu cầu và phê duyệt, có thể đánh giá loại công cụ quản lý yêu cầu này, MoviePilot nối đăng ký theo dõi qua một phần giao diện tương thích Radarr/Sonarr. Kiểm chứng quy trình đầy đủ của chính MoviePilot trước, rồi mới nối phê duyệt bên ngoài, xem [Tích hợp bên ngoài](/vi/integrations).

![Giao diện Overseerr/Jellyseerr](/seerr.png)

# Danh sách trước khi cài đặt

1. Xác nhận cách triển khai, chuẩn bị thư mục cấu hình và thư mục gốc chung của media.
2. Xác nhận mạng metadata và GitHub tới được, truy cập trang nguồn kiểm tra độc lập.
3. Xác nhận địa chỉ trình tải, máy chủ media tới được đối với backend.
4. Nếu dùng lưu trữ từ xa hoặc ổ đĩa đám mây, kiểm chứng đọc ghi tập tin và quan hệ đường dẫn trước.
5. Chuẩn bị một mẫu nhỏ, nghiệm thu từng bước theo [Bắt đầu nhanh](/vi/quickstart).
