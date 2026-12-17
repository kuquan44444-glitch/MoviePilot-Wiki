---
title: Tên miền và proxy ngược
description: Lối vào Web và API, HTTPS, phản hồi luồng, gọi lại và cấu hình khóa truy cập
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Mạng, HTTPS, Proxy ngược, Tiếng Việt
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Trước phân biệt địa chỉ truy cập

| Địa chỉ | Cổng mặc định | Tình huống sử dụng |
| --- | --- | --- |
| Lối vào Web | `3000` | Trang và `/api` cùng nguồn; Nginx tích hợp Docker hoặc dịch vụ giao diện CLI |
| API phần phụ trợ | `3001` | Giao diện phần phụ trợ, đầu dò sẵn sàng và kết nối trực tiếp được kiểm soát |
| Tên miền bên ngoài | Thường `443` | Lối vào thống nhất trình duyệt, điện thoại, gọi lại và tích hợp bên thứ ba dùng |

Triển khai thường chỉ proxy ngược tới **lối vào Web**, do proxy tích hợp xử lý `/api`, không cần vì trang ghép thêm địa chỉ API tên miền khác. Đừng chuyển mọi yêu cầu trang trực tiếp tới phần phụ trợ 3001.

Kiến nghị dùng tên miền con độc lập cho MoviePilot, ví dụ `mp.example.com`. `/api/v1` cho trước là tiền tố API, không bằng hệ thống đã hỗ trợ triển khai đường dẫn con bất kỳ; nhét cả trạm vào `/moviepilot/` cần thích ứng và kiểm chứng thêm.

# Ví dụ Nginx

Đoạn sau đặt vào một `server` đã cấu hình tốt tên miền, chứng chỉ TLS và cổng lắng nghe, thay `192.168.1.10:3000` thành lối vào Web thực tế:

```nginx
location / {
    proxy_pass http://192.168.1.10:3000;
    proxy_http_version 1.1;
    proxy_set_header Host $http_host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Connection "";

    proxy_buffering off;
    proxy_cache off;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}
```

Proxy lớp ngoài nên giữ đường dẫn yêu cầu gốc và tham số truy vấn, tránh xóa nhầm `/api/v1` hoặc `source`, `token` của gọi lại. Sau khi sửa trước kiểm tra cấu hình Nginx, rồi tải lại dịch vụ proxy thực tế.

Khi có nhu cầu tải ảnh, giọng nói hoặc tệp đính kèm, còn cần đối chiếu `client_max_body_size` lớp ngoài và `NGINX_CLIENT_MAX_BODY_SIZE` nội bộ MoviePilot; giới hạn cuối cùng lấy giá trị nhỏ nhất trong các lớp.

# Phản hồi luồng không thể bộ nhớ đệm

Tìm kiếm, tin nhắn, tiến độ, nhật ký và trợ lý thông minh dùng kết nối dài hoặc phản hồi luồng. CDN, proxy hoặc lớp nén lớp ngoài nếu gom đủ phản hồi rồi chuyển tiếp, có thể xuất hiện "trang lâu không động, rồi một lần hiển thị mọi kết quả".

- Tắt đệm proxy, bộ nhớ đệm chia sẻ và chuyển đổi không phù hợp truyền luồng của các giao diện này.
- Giữ hết thời gian đọc đủ, kiểm tra mọi lớp proxy, chứ không chỉ lớp gần container nhất.
- HTTP/2 có thể cải thiện trải nghiệm kết nối đồng thời trình duyệt, nhưng không thể thay tắt đệm, cũng không phải cách xác thực mọi giao diện luồng.
- Đừng bật bộ nhớ đệm trang công cộng với phản hồi đăng nhập, API, MCP, thông báo hoặc chứa dữ liệu người dùng.

Định tuyến và hết thời gian tích hợp có thể đối chiếu [Cấu hình Nginx Docker](https://github.com/jxxghp/MoviePilot/blob/v3/docker/nginx.common.conf).

# APP_DOMAIN, chứng chỉ và khóa truy cập

Trong cài đặt cơ bản cấu hình `APP_DOMAIN` thành lối vào người dùng thực tế truy cập, ví dụ `https://mp.example.com`. Nó dùng kiểm chứng địa chỉ như liên kết thông báo và khóa truy cập, không thay bạn tạo DNS, chứng chỉ hoặc proxy ngược.

Khóa truy cập yêu cầu kết nối an toàn, chứng chỉ có hiệu lực và tên miền nhất quán. Trước đăng ký kiểm chứng trên tên miền cuối cùng, rồi dùng App iOS đăng nhập; HTTP mạng cục bộ vẫn dùng được đăng nhập mật khẩu thường, nhưng không thể dựa vào đó phán đoán khóa truy cập cũng nhất định dùng được.

Docker cũng cung cấp cài đặt liên quan chứng chỉ tích hợp. Khi chọn proxy ngược lớp ngoài kết thúc TLS, rõ ràng chứng chỉ do lớp nào quản lý, tránh trong hai lớp điền riêng tên miền không nhất quán lẫn nhau. Trường liên quan xem [Tham chiếu cấu hình](/vi/configuration).

# Gọi lại và máy khách bên thứ ba

| Chức năng | Hướng cần kiểm tra |
| --- | --- |
| WeChat doanh nghiệp, Webhook | Dịch vụ bên ngoài truy cập được lối vào gọi lại MoviePilot không |
| Kênh kết nối chủ động như Telegram | MoviePilot truy cập được giao diện nền tảng tương ứng không |
| MCP | Máy khách có hỗ trợ HTTP MCP, tiêu đề xác thực tùy chỉnh và Schema hiện tại không |
| App iOS | Điện thoại truy cập được tên miền phiên bản và tin cậy chứng chỉ không |
| Web Push | Ngữ cảnh an toàn, quyền và tính tới được dịch vụ đẩy của trình duyệt hoặc trang web màn hình chính |

Không phải mọi kênh thông báo đều yêu cầu mở một lối vào MoviePilot mạng công cộng; theo chế độ kênh thực tế cấu hình. Kết nối chi tiết xem [Thông báo](/vi/notification), [MCP](/vi/mcp) và [Tích hợp bên ngoài](/vi/integrations).

# Thứ tự kiểm chứng

1. Kết nối trực tiếp mạng nội bộ lối vào Web đăng nhập, tìm kiếm và xem nhật ký được không.
2. Truy cập tên miền cùng chức năng có bình thường không, API trả về JSON chứ không phải HTML không.
3. Tìm kiếm và trợ lý có trả về từng bước không, tác vụ dài có ngắt giữa chừng không.
4. Đăng xuất, đăng nhập lại, kết nối App và gọi lại có bình thường không.
5. Kiểm tra có vô ý công khai cơ sở dữ liệu, Redis, bảng quản lý hoặc chi tiết chẩn đoán phần phụ trợ không.

API Key ưu tiên đặt tiêu đề yêu cầu; khi bắt buộc dùng thông tin xác thực gọi lại URL, tránh viết địa chỉ đầy đủ vào nhật ký công khai hoặc ảnh chụp màn hình.
