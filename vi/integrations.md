---
title: Tích hợp bên ngoài
description: Ranh giới kết nối quản lý yêu cầu Seerr, Webhook, MCP, OCR và trung tâm tin nhắn App
published: 1
date: 2026-12-17T08:40:00.000Z
tags: Tích hợp, API, OCR, Thông báo, Tiếng Việt
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Chọn lối vào thích hợp

| Nhu cầu | Cách kết nối | Tài liệu |
| --- | --- | --- |
| Nhiều người dùng chọn phim, xin và phê duyệt | Dự án loại Seerr, qua giao diện tương thích Radarr/Sonarr | Trang này |
| Máy chủ media gửi sự kiện cho MoviePilot | Webhook | Trang này và cấu hình phía máy chủ |
| Tương tác từ ứng dụng khách tin nhắn | Kênh thông báo và ủy quyền kênh | [Thông báo](/vi/notification), [Người dùng và bảo mật](/vi/security) |
| AI bên thứ ba quản lý phiên bản | HTTP MCP | [MCP](/vi/mcp) |
| Nhận diện mã xác minh trang nguồn | MoviePilot-OCR | Trang này |
| Chuyển tiếp thông báo hệ thống iOS | AppPush và MoviePilot-Server | [iOS và PWA](/vi/mobile) và trang này |

# Quản lý yêu cầu loại Seerr

MoviePilot cung cấp một phần giao diện tương thích Radarr/Sonarr, để công cụ quản lý yêu cầu như Overseerr, Jellyseerr phụ trách chọn phim, người dùng và phê duyệt, MoviePilot phụ trách chuyển yêu cầu đã phê duyệt thành đăng ký theo dõi và tiếp tục tìm kiếm, tải xuống và sắp xếp.

Khi cấu hình, trong công cụ quản lý yêu cầu thêm riêng dịch vụ phim và phim truyền hình, chọn loại Radarr/Sonarr tương ứng, điền địa chỉ tới được, cổng và API Key của MoviePilot, và dùng kiểm tra kết nối của nó đọc thông tin như cấu hình chất lượng, thư mục gốc.

Đây là giao diện tương thích đặc định, không phải đã chạy Radarr hoặc Sonarr đầy đủ. Đừng căn cứ đó suy luận mọi plugin bên thứ ba và mỗi Arr API đều dùng được; khi khác biệt phiên bản dẫn đến thất bại, nên giữ đường dẫn yêu cầu, trạng thái HTTP và nhật ký đã che thông tin nhạy cảm.

Trước hết trong MoviePilot chạy thông một đăng ký theo dõi thông thường, rồi kiểm tra một yêu cầu phê duyệt bên ngoài. Kiểm tra loại media, danh tính nguồn, mùa tập, thuộc về ai và yêu cầu trùng, tránh coi "phê duyệt thông qua" là tải xuống đã hoàn thành.

Nguồn giao diện xem [tuyến Servarr kho chính](https://github.com/jxxghp/MoviePilot/blob/v3/app/api/servarr.py).

# Webhook và gọi lại tin nhắn

Đường dẫn thường gặp:

| Công dụng | Ví dụ đường dẫn |
| --- | --- |
| Webhook máy chủ media | `/api/v1/webhook?token=<API_TOKEN>&source=<tên cấu hình>` |
| Kênh tin nhắn cần gọi lại HTTP | `/api/v1/message/?token=<API_TOKEN>&source=<tên cấu hình>` |

Bảng trên là mẫu đường dẫn, nội dung trong ngoặc nhọn cần thay thế; khi tên chứa tiếng Trung, khoảng trắng hoặc ký tự đặc biệt cần mã hóa URL. Nhiều phiên bản cùng loại nên dùng `source` đúng phân biệt, tên cấu hình và nguồn gọi lại giữ nhất quán.

Gọi lại có sinh hành động kỳ vọng hay không còn phụ thuộc sự kiện máy chủ media, kênh thông báo, plugin lắng nghe và quyền người dùng. Dịch vụ bên ngoài phải truy cập được địa chỉ gọi lại; chính MoviePilot truy cập được URL đó không đủ chứng minh gọi lại bên ngoài thành công.

Cố gắng dùng HTTPS, và phòng ngừa URL Token đầy đủ vào nhật ký công khai. Cấu hình proxy xem [Tên miền và reverse proxy](/vi/reverse-proxy).

# OCR tự dựng

[MoviePilot-OCR](https://github.com/jxxghp/MoviePilot-OCR) cung cấp dịch vụ nhận diện mã xác minh trang nguồn, image Docker là `jxxghp/moviepilot-ocr:latest`, cổng mặc định 9899.

Sau khi triển khai trong mạng MoviePilot tới được, đặt `OCR_HOST` thành địa chỉ gốc dịch vụ, ví dụ:

```env
OCR_HOST=http://moviepilot-ocr:9899
```

Chỉ điền địa chỉ gốc, đừng nối thêm `/captcha/base64`. Cùng mạng Compose có thể dùng tên dịch vụ, nếu không dùng địa chỉ mạng cục bộ thực tế.

- `GET /` dùng cho kiểm tra cơ bản.
- `POST /captcha/base64` nhận trường `base64_img`.
- `POST /captcha/image` nhận byte hình ảnh, phản hồi tương tự lấy `result` trả văn bản nhận diện.

Thực hiện hiện tại hướng tới mã xác minh sáu vị chữ cái tiếng Anh viết hoa và số, không bao phủ trượt, bấm chọn, tiếng Trung và mọi kiểu trang nguồn. Nhận diện thất bại nên kiểm tra loại hình ảnh gốc, trạng thái dịch vụ và đầu ra, đừng lấy thành tích hồi quy mẫu nhỏ làm độ chính xác dùng chung.

Giao thức, giới hạn hình ảnh và lệnh triển khai lấy [hướng dẫn dự án OCR](https://github.com/jxxghp/MoviePilot-OCR/blob/main/README.md) làm chuẩn. Đừng mở dịch vụ mã xác minh không bảo vệ cho mạng không đáng tin.

# MoviePilot-Server và AppPush

MoviePilot-Server là dịch vụ trung tâm ngoại vi, không phải vật thay thế backend tại máy của MoviePilot. Nó đảm nhận năng lực như chia sẻ, thống kê, quan hệ tương ứng nhận diện và chuyển tiếp tin nhắn App tùy chọn; người dùng thông thường không cần vì dùng MoviePilot mà triển khai thêm một bộ Server.

Khi dùng AppPush, kênh của MoviePilot và App phải dùng cùng một trung tâm. Kết nối tự động do phiên bản sinh thông tin đăng nhập độc lập, người dùng nhận thông thường không cần đăng ký tài khoản ở Server hoặc xin khóa riêng.

Người vận hành tự dựng cần bảo trì HTTPS, cơ sở dữ liệu, Redis, khóa riêng VAPID bền vững và khóa APNs tùy chọn. Trung tâm có thể tiếp xúc nội dung tin nhắn chờ chuyển tiếp và địa chỉ thiết bị, phương án hiện tại không cung cấp mã hóa đầu cuối đối với người vận hành; chọn trung tâm đáng tin, và bảo vệ bản sao lưu.

Quy tắc triển khai và luân chuyển đầy đủ xem [tài liệu đẩy riêng Server](https://github.com/jxxghp/MoviePilot-Server/blob/main/docs/PUSH.md). Đừng lấy cơ sở dữ liệu, cổng hoặc biến khóa của Server áp trực tiếp cho chương trình chính MoviePilot, hợp đồng cấu hình hai bên khác nhau.

# Phát triển API và xử lý sự cố

REST API thông thường của chương trình chính và MCP dùng bao gói khác nhau: REST thường trả `success`, `message`, `data`; MCP dùng JSON-RPC và kết quả công cụ. API động plugin còn có thể giữ định dạng phản hồi riêng của nó.

Khi gỡ lỗi kiểm tra riêng trạng thái truyền, kết quả nghiệp vụ và trạng thái cuối cùng của tác vụ. Xác nhận thao tác ghi như tải xuống, sắp xếp đã sinh kết quả chưa, rồi quyết định có thử lại không. Thêm lối vào xem [Nhập môn phát triển](/vi/development).
