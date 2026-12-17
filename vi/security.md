---
title: Người dùng và bảo mật
description: Quản trị viên, người dùng thường, ủy quyền kênh, API Key và bảo mật tài khoản
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Người dùng, Bảo mật, Xác thực, Tiếng Việt
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Phân biệt xác thực khác nhau

| Tên | Công dụng | Đừng dùng lẫn |
| --- | --- | --- |
| Tên người dùng và mật khẩu MoviePilot | Đăng nhập trang web hoặc App | Không bằng tài khoản trang nguồn |
| Xác thực người dùng | Xác nhận tư cách dùng năng lực như tìm kiếm trang nguồn, đăng ký theo dõi, tải xuống | Xác thực đạt không đại diện mọi Cookie trang nguồn đều có hiệu lực |
| Cookie / API Key / Passkey trang nguồn | Truy cập trang nguồn cụ thể và tải tài nguyên | Không bằng API Key MoviePilot |
| `API_TOKEN` | Tích hợp như MCP, API tương thích, Webhook | Bảo vệ theo thông tin xác thực cấp quản trị viên, không phải mã đăng nhập người dùng thường |
| Mã phiên đăng nhập | Danh tính và quyền sau khi người dùng hiện tại đăng nhập | Không dùng thay API Key cố định MCP |
| Khóa truy cập (Passkey) | Đăng nhập không mật khẩu trình duyệt hoặc hệ thống cung cấp | Không liên quan Passkey tải xuống của trang PT |

# Quản trị viên và người dùng thường

V3 cài mới qua khởi tạo Web lần đầu tạo quản trị viên. Dùng hằng ngày có thể tạo người dùng thường, và theo nhu cầu mở khám phá, tìm kiếm, đăng ký theo dõi, quản lý phân loại và chức năng cụ thể của chúng; mặc định quyền và hiển thị lấy giao diện quản lý người dùng hiện tại làm chuẩn.

Quản trị viên có thể duy trì cài đặt hệ thống, trang nguồn, plugin và ủy quyền kênh, phạm vi quyền khá lớn. Tài khoản thường không nên qua chia sẻ mật khẩu quản trị viên lấy chức năng; khi menu không hiển thị trước kiểm tra quyền tài khoản, đừng trực tiếp sửa logic ẩn phía trước.

Sau khi tài khoản dừng dùng, sửa quyền và đăng xuất, cần kiểm chứng riêng trạng thái thực tế của trang web, App, danh tính kênh và tác vụ định giờ đã tạo. Yêu cầu đã gửi tới dịch vụ bên ngoài không vì tài khoản dừng dùng mà tự động rút lại.

# Mật khẩu, OTP và khóa truy cập

Duy trì mật khẩu, OTP và khóa truy cập trong khu vực thông tin cá nhân và bảo mật tài khoản của menu ảnh đại diện.

- Dùng mật khẩu mạnh độc lập cho quản trị viên, không công khai trong ảnh chụp màn hình, Issue hoặc lịch sử dòng lệnh.
- Trước khi bật OTP xác nhận thời gian thiết bị bình thường, hoàn thành liên kết và kiểm tra đăng nhập, rồi kết thúc phiên gốc.
- Khóa truy cập cần trình duyệt, hệ thống và kết nối an toàn hỗ trợ. Trước cấu hình `APP_DOMAIN` đúng, hoàn thành đăng ký trên tên miền HTTPS cuối cùng.
- Sau khi đổi tên miền khóa truy cập cũ có thể không dùng được, giữ cách đăng nhập khác đã kiểm tra, rồi di chuyển liên kết.
- Đăng nhập gốc App iOS và đăng nhập trang web dùng chung tài khoản phía máy chủ; quy trình khóa truy cập cụ thể xem [iOS và PWA](/vi/mobile).

# Ủy quyền kênh tin nhắn

V3 hiện tại qua **Quản lý người dùng → Ủy quyền kênh** tập trung phê duyệt và quản lý thành viên, không còn phụ thuộc danh sách trắng người dùng/quản trị viên cũ của mỗi kênh làm nguồn ủy quyền duy nhất.

1. Thành viên gửi `申请使用` trong bot, hoặc bấm nút xin sử dụng.
2. Quản trị viên hệ thống trang web mở ủy quyền kênh, đối chiếu phiên bản thông báo và danh tính người dùng nền tảng rồi phê duyệt.
3. Theo nhu cầu mở năng lực thành viên thường hoặc quyền quản trị viên kênh; tác vụ định giờ đối chiếu riêng.
4. Sau khi phê duyệt thành viên gửi lại thao tác gốc, đăng ký theo dõi hoặc tải xuống bị từ chối trước đó không tự động phát lại.

Thành viên thường qua Agent được kiểm soát dùng tìm kiếm, đăng ký theo dõi và tải xuống; lệnh quản lý truyền thống và nút nghiệp vụ cũ chỉ quản trị viên kênh dùng được. Quản trị viên kênh không thể tiếp tục phê duyệt ủy quyền cho người khác. Chỉ dùng bot không cần tạo tài khoản trang web, danh tính thuộc về nội bộ hệ thống cũng không bằng người dùng đăng nhập trang web được.

Cùng một người trong bot hoặc phiên bản thông báo khác nhau ủy quyền riêng. Người nhận mặc định, ID nhóm, biệt danh và ID bot đều không thể thay thế danh tính người dùng nền tảng thật.

## Liên kết tài khoản trang web hiện có

Sau khi đăng nhập trang web, trong khu vực liên kết tài khoản của thông tin cá nhân sinh mã liên kết một lần, trong năm phút gửi trong **trò chuyện riêng** của bot:

```text
绑定账号 关联码
```

Mã liên kết có hiệu lực một lần, sinh mã mới sẽ thu hồi mã cũ. Liên kết sẽ đối chiếu danh tính hai bên và xử lý thuộc về nghiệp vụ của chính thành viên đó; tác vụ đang thực hiện hoặc xung đột thuộc về có thể từ chối gộp. Liên kết không thay thế phê duyệt, cũng không gỡ trạng thái đã dừng dùng.

Hành vi chi tiết và giải thích nâng cấp xem [Tài liệu ủy quyền kênh kho chính](https://github.com/jxxghp/MoviePilot/blob/v3/docs/channel-authorization.md).

# API Key và máy khách bên ngoài

`API_TOKEN` ít nhất 16 ký tự, dùng giá trị đủ ngẫu nhiên. Chỉ cung cấp cho máy khách MCP hoặc API đáng tin; đừng cho rằng mỗi thao tác ghi của Agent bên thứ ba đều bật hộp xác nhận tích hợp MoviePilot.

Sau khi luân chuyển API Key, cập nhật từng mục MCP, gọi lại thông báo, Webhook và tích hợp khác, rồi kiểm chứng. Ưu tiên dùng xác thực tiêu đề yêu cầu; thông tin xác thực trong URL dễ vào nhật ký proxy, bản ghi duyệt và ảnh chụp màn hình.

Khóa triển khai có thể dùng `/run/secrets/<tên mục cấu hình>`; độ ưu tiên biến môi trường và `app.env` cao hơn secret, khi di chuyển cần dọn mục ghi đè cũ. Định dạng và cách luân chuyển xem [Tham chiếu cấu hình](/vi/configuration).

# Plugin, AI và truy cập công khai

- Plugin sẽ thực thi mã trong môi trường chạy máy chủ, trước khi cài đối chiếu nguồn, giải thích sử dụng và phiên bản tương thích.
- AI có thể gửi tin nhắn, tệp đính kèm và ngữ cảnh cần thiết bạn cung cấp cho dịch vụ mô hình đã cấu hình, chọn nhà cung cấp có thể chấp nhận cách xử lý dữ liệu của nó.
- Cơ sở dữ liệu, Redis, Docker Socket, thư mục cấu hình và khóa riêng không nên phơi bày làm tài nguyên Web công cộng.
- Truy cập mạng công cộng cần HTTPS, quyền tài khoản và cài đặt proxy đúng; cấu hình `APP_DOMAIN` tự nó không lập kiểm soát truy cập.
- Phản hồi công khai trước loại bỏ Cookie, Authorization, Token, Passkey, mã QR và liên kết gọi lại đầy đủ.

Tiếp tục đọc: [Thông báo](/vi/notification), [MCP](/vi/mcp), [Tên miền và proxy ngược](/vi/reverse-proxy), [Sao lưu và khôi phục](/vi/backup).
