---
title: Thông báo
description: Cài đặt kênh thông báo tin nhắn và điều khiển từ xa
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Tiếng Việt
editor: markdown
dateCreated: 2024-05-31T12:38:49.255Z
---

# Thông báo hệ thống

> V3 sau khi kết nối thông báo, còn cần trong `Quản lý người dùng → Ủy quyền kênh` quản lý thành viên tương tác từ xa. Mục tiêu gửi, người nhận mặc định và danh sách trắng cũ không bằng ủy quyền mới; quy trình đầy đủ xem [Người dùng và bảo mật](/vi/security). AppPush và thông báo hệ thống iOS xem riêng [iOS và PWA](/vi/mobile).
{.is-info}

Trạng thái chạy hệ thống và khi xảy ra lỗi, sẽ qua thông báo hệ thống nhắc, có thể đăng nhập giao diện quản lý WEB, xem trong trung tâm nhắc tin nhắn góc trên bên phải.

Mẫu thông báo V3 có thể dùng `{{ instance_name }}` hiển thị tên máy chủ phiên bản gửi thông báo. Ví dụ, viết tiêu đề thành `[{{ instance_name }}] {{ title }}`, khi nhiều phiên bản dùng chung một nhóm thông báo là phân biệt được nguồn. Docker Compose có thể qua `hostname` chỉ định tên ổn định cho mỗi container; khi không chỉ định dùng tên máy chủ của chính container.

> **Giải thích thay đổi phiên bản V2** <br> 1, Sau phiên bản v2.0.0+ `API_TOKEN` cần đặt **chuỗi phức tạp 16 ký tự trở lên**.
> 2, Nếu cùng loại tin nhắn cấu hình nhiều, địa chỉ yêu cầu gọi lại còn cần thêm tham số **&source=tên cấu hình**, trong đó tên cấu hình kiến nghị dùng tiếng Anh, nếu tên cấu hình là tiếng Trung hoặc tồn tại ký tự đặc biệt (như khoảng trắng), một số nền tảng (như WeChat doanh nghiệp) có thể cần mã hóa URL.
3, Để tiện nhận diện và quản lý, kiến nghị thống nhất thêm tham số `source` trong mọi địa chỉ gọi lại, để bảo đảm phân biệt và gọi giữa các cấu hình rõ ràng hơn.
4, Đường lấy API_TOKEN: Cài đặt -> Hệ thống -> Cài đặt cơ bản -> Mã API
![Minh họa đường lấy API_TOKEN](/api_token.jpg)
{.is-info}

# Cách ly thông báo

Phiên bản V2 hỗ trợ thông báo tin nhắn cách ly theo người dùng, **cần trong thông tin cá nhân người dùng duy trì ID kênh thông báo tương ứng**, đồng thời trong cài đặt theo loại tin nhắn chọn tốt phạm vi gửi thông báo.
- Khi dùng tương tác tin nhắn từ xa hoặc lệnh menu tương tác, tin nhắn loại tương tác chỉ người thao tác mới nhận được.
- Với thao tác người dùng chủ động phát động hoặc thông báo liên quan tới người dùng tương ứng, ví dụ bắt đầu tải xuống, thêm mới đăng ký theo dõi, hoàn thành đăng ký theo dõi v.v., theo cài đặt phạm vi gửi thông báo đã đặt, có thể gửi cho người thao tác, quản trị viên hoặc toàn thể mọi người.
- Với tin nhắn loại phát sóng hệ thống tự động phát động không liên quan được người thao tác như vào kho, thông báo hệ thống, các loại thông báo plugin, theo cài đặt phạm vi gửi tin nhắn, có thể chỉ định gửi cho quản trị viên hoặc toàn thể mọi người.
- Cấu hình kênh thông báo do quản trị viên cấp cao duy trì. Khi chọn "Chỉ quản trị viên", trước dùng ID kênh duy trì trong thông tin cá nhân quản trị viên cấp cao; khi quản trị viên cấp cao không duy trì, dùng ID mặc định trong cấu hình kênh thông báo đó làm mục tiêu quản trị viên cấp cao. ID mặc định kênh chỉ thuộc phạm vi quản trị viên, không thể làm ID kênh người dùng thao tác thường.
- Khi chọn "Chỉ người dùng thao tác", chỉ gửi cho người dùng thao tác hiện tại, và người dùng đó bắt buộc duy trì ID kênh thông báo hiện tại trong thông tin cá nhân; khi không có người dùng thao tác mới quay về quản trị viên, khi người dùng thao tác tồn tại nhưng không duy trì ID kênh không gửi, cũng không quay về quản trị viên. Thông báo gửi toàn thể không chịu giới hạn này.
- Với một số plugin sẽ thêm đăng ký theo dõi, nếu muốn thực hiện loại thông báo đăng ký theo dõi đó gửi cho người cụ thể, cần trong hệ thống lập một người dùng tên nhất quán với tên người dùng đăng ký theo dõi plugin đó sinh ra, và đặt ID kênh thông báo.

# Tương tác tin nhắn trợ lý thông minh

Khi trợ lý thông minh đã bật, và kênh thông báo tương ứng đã hoàn thành kết nối, lối vào tin nhắn không còn chỉ dùng nhận thông báo, cũng có thể làm lối vào tương tác từ xa của trợ lý thông minh.

Năng lực thường gặp gồm:

- Gửi văn bản để trợ lý thông minh phân tích vấn đề tìm kiếm, tải xuống, sắp xếp, đăng ký theo dõi
- Trong kênh hỗ trợ năng lực tệp đính kèm gửi ảnh, để trợ lý thông minh hỗ trợ nhận diện hoặc phán đoán
- Trong kênh hỗ trợ năng lực tệp đính kèm gửi tập tin, và do hệ thống lưu tệp đính kèm gốc, rồi giao đường dẫn tập tin tại máy cho trợ lý thông minh xử lý
- Trong kênh hỗ trợ năng lực giọng nói gửi giọng nói, và trước hoàn thành nhận diện giọng nói, rồi tiếp tục đối thoại trợ lý thông minh

Về mục cấu hình của chính trợ lý thông minh, cách dùng CLI, công tắc đầu vào ảnh v.v., tham khảo [Trợ lý thông minh](/vi/agent).
{.is-info}

# WeChat

> Trong bảng điều khiển WeChat doanh nghiệp `Doanh nghiệp của tôi->Plugin WeChat` tìm mã QR, dùng WeChat quét mã rồi trực tiếp dùng trong WeChat, không cần mở máy khách WeChat doanh nghiệp.
{.is-success}

- **ID doanh nghiệp**: xem `ID doanh nghiệp` dưới `Doanh nghiệp của tôi`－`Thông tin doanh nghiệp` của hậu đài quản lý WeChat doanh nghiệp.
- **Secret ứng dụng**: xem `Secret` dưới `Quản lý ứng dụng`－`Tự xây` của hậu đài quản lý WeChat doanh nghiệp.
- **AgentId ứng dụng**: xem `AgentId` dưới `Quản lý ứng dụng`－`Tự xây` của hậu đài quản lý WeChat doanh nghiệp.
- **Proxy đẩy tin nhắn**: điền `địa chỉ dịch vụ proxy tin nhắn` mình dùng được, và điền IP thật máy chủ proxy tin nhắn vào `Danh sách trắng IP` ứng dụng WeChat doanh nghiệp.

### Gọi lại tin nhắn WeChat
- Trong trang cài đặt `Nhận tin nhắn` ứng dụng doanh nghiệp WeChat sinh `Token` và `EncodingAESKey` và điền vào mục tương ứng `Cài đặt->Thông báo->WeChat`, và **lưu**.
- Trong trang `Nhận tin nhắn` ứng dụng doanh nghiệp WeChat nhập địa chỉ này: `http(s)://DOMAIN:PORT/api/v1/message/?token=moviepilot` (trong đó `moviepilot` sửa thành giá trị `API_TOKEN` thực tế trong cấu hình thực tế, DOMAIN, PORT thay bằng địa chỉ truy cập mạng ngoài và cổng của công cụ này, **cần có tên miền IP mạng công cộng và làm tốt chuyển tiếp cổng**), lưu bình thường được tức cài đặt thành công.
- Sẽ tự động sinh menu điều khiển WeChat, không cần duy trì thủ công.

### Máy chủ proxy tin nhắn
Ứng dụng WeChat doanh nghiệp xây mới sau tháng 6 năm 2022 cần proxy có IP mạng công cộng cố định mới nhận được tin nhắn, **cần dùng VPS có IP cố định dựng dịch vụ proxy**, đồng thời proxy thêm mã sau:
```nginx
location /cgi-bin/gettoken {
    proxy_pass https://qyapi.weixin.qq.com;
}
location /cgi-bin/message/send {
    proxy_pass https://qyapi.weixin.qq.com;
}
location  /cgi-bin/menu/create {
    proxy_pass https://qyapi.weixin.qq.com;
}
```

Có thể dùng dự án này trực tiếp dựng: [wxchat-Docker](https://github.com/DDS-Derek/wxchat-Docker)

Cảm ơn hướng dẫn [@snnh](https://github.com/snnh) cung cấp: [Dùng CDN đám mây Tencent thực hiện proxy ngược WeChat doanh nghiệp](/vi/tencent_cdn_qywx)

Hoặc dùng máy chủ trung chuyển TCP thực hiện, lấy socat làm ví dụ, dùng docker compose dựng máy chủ trung chuyển

```yml
version: "3.5"
services:
  wxqyapi-relay:
      image: alpine/socat
      container_name: wxqyapi-relay
      command: "TCP-LISTEN:9090,fork,reuseaddr TCP:qyapi.weixin.qq.com:443"
      expose:
        - "9090"
      ports:
        - "443:9090"
      restart: unless-stopped
```

Rồi thêm hosts chỉ qyapi.weixin.qq.com tới dịch vụ đó là được

```hosts
ip_of_your_server qyapi.weixin.qq.com
```

Nếu dịch vụ socat không dùng được cổng 443, cần cấu hình WECHAT_PROXY, ví dụ cổng 8543 socat lắng nghe, cần đặt `WECHAT_PROXY=https://qyapi.weixin.qq.com:8543` và đồng thời cấu hình hosts

Dịch vụ trung chuyển TCP cũng có thể qua Nginx thực hiện, thường socat không dùng được cổng 443 đều vì 443 bị Nginx chiếm, cách tham khảo <https://atpx.com/blog/nginx-tcp-proxy-forward-client-ip/>

### Danh sách trắng quản trị viên
Đây là giải thích cấu hình bản cũ. V3 hiện tại trong `Ủy quyền kênh` của quản lý người dùng phê duyệt thành viên và năng lực quản trị viên, kiểm chứng gọi lại và giới hạn IP của chính nền tảng WeChat vẫn theo yêu cầu nền tảng duy trì.

# Telegram
- Dùng cách thăm dò tin nhắn nhận tin nhắn, không cần cài đặt đặc biệt là có năng lực tương tác tin nhắn Telegram.
- Cần mạng kết nối bình thường được Telegram.

### Danh sách trắng người dùng
Đây là cấu hình danh sách bản cũ. V3 hiện tại do người dùng gửi `申请使用`, quản trị viên hệ thống trang web phê duyệt trong `Ủy quyền kênh`; không phải điền ID trò chuyện thành người nhận mặc định là lấy quyền tương tác.

### Danh sách trắng quản trị viên
V3 hiện tại đặt quản trị viên kênh trong `Ủy quyền kênh`, lệnh quản lý truyền thống và nút nghiệp vụ cũ chỉ mở cho quản trị viên có quyền tương ứng. Đừng nhầm lẫn với quyền quản lý bot của nền tảng Telegram.

# QQ

Trong `Cài đặt → Tin nhắn & Tương tác → Kênh tin nhắn` mở cấu hình kết nối QQ, có thể bật "Ngữ cảnh trò chuyện nhóm QQ" mặc định tắt. Tương tác bot cần ở trạng thái bật, phía QQ cũng cần bật "Nhận mọi tin nhắn" cho bot. [Tài liệu tin nhắn nhóm toàn lượng QQ](https://bot.q.qq.com/wiki/develop/api-v2/autogen/event/group_message_create.html)

Tin nhắn nhóm thường chỉ cập nhật bộ nhớ đệm bộ nhớ trò chuyện nhóm và mục tiêu thông báo nhóm. Khi thành viên nhóm @ bot và kích hoạt tác nhân, MoviePilot sẽ giao tối đa 10 tin nhắn văn bản thường trong 5 phút gần nhất cùng nhóm cho mô hình đã cấu hình, mỗi tin tối đa 300 chữ. Tin nhắn @ vẫn theo cài đặt tác nhân và ủy quyền kênh xử lý.

# Slack

- https://slack.com/intl/zh-cn/ tạo không gian làm việc
- https://api.slack.com/ tạo ứng dụng App, mở `Socket Mode`.
- Bật `Event Subscriptions`, `Bots`, `Permissions`. Trong đó `Bot Token Scopes` cấp quyền `chat:write`, `im:read`, `im:history`, `channels:read`, `commands`, `groups:read`; `Subscribe to bot events` cấp quyền `message.im`, `app_mention`; theo nhu cầu duy trì menu `Interactivity & Shortcuts`, loại là `Global`, Callback ID menu cần nhất quán giải thích trang chủ dự án.
- Tạo `App-Level Tokens` và cấp quyền `connections:write`.
- Install App tới không gian làm việc, đăng nhập không gian làm việc thêm App vào kênh `Toàn thể`.
- Trong `OAuth & Permissions` lấy `Bot User OAuth Token`, trong `Basic Information` lấy `App-Level Tokens` điền vào mục cài đặt liên quan, lưu.

# SynologyChat

- Trong Synology cài `Synology Chat`.
- Trong `Tích hợp->Bot` tạo bot, bot đánh dấu `Bật tích hợp`, hủy `Ẩn trong danh sách bot trò chuyện`, `URL gửi ra` đặt thành `http://ip:port/api/v1/message/?token=moviepilot`, trong đó `moviepilot` sửa thành giá trị `API_TOKEN` thực tế, `ip:port` là địa chỉ IP và cổng MoviePilot thực tế. Ghi lại `URL bot gửi vào` và `Mã`.
- Điền `URL bot gửi vào` và `Mã` vào mục cài đặt liên quan MoviePilot, lưu.
- Trong giao diện Synology Chat bot phía trái, bấm dấu `+`, thêm trò chuyện bot.

# VoceChat

- Tham khảo https://doc.voce.chat dựng dịch vụ VoceChat, tạo bot, lấy `Khóa bot` và `ID kênh` cùng `Địa chỉ dịch vụ` điền vào mục cài đặt tương ứng, lưu.
- Địa chỉ Webhook bot VoceChat đặt thành: `http://ip:port/api/v1/message/?token=moviepilot`, trong đó `moviepilot` sửa thành giá trị `API_TOKEN` thực tế, `ip:port` là địa chỉ IP và cổng MoviePilot thực tế.

# Discord
Cách cấu hình kênh thông báo Discord
1. Lập một bot Discord
   - Mở và đăng nhập [https://discord.com/login?redirect_to=%2Fdevelopers%2Fapplications](https://discord.com/login?redirect_to=%2Fdevelopers%2Fapplications)
   - Lập một ứng dụng mới, ví dụ gọi MoviePilot.
   - Vào ứng dụng và điều hướng tới trang Bot (có thể tự cấu hình icon muốn dùng), bảo đảm bật `Presence Intent`, `Server Members Intent` và `Message Content Intent`


2. Cài bot tới máy chủ Discord của mình
   - Điều hướng tới Installation, theo hình đặt tốt quyền.
   - Sao chép mở liên kết cài đặt, chọn máy chủ cần cài đặt cài đặt.


3. Cấu hình MoviePilot
   - Quay lại trang Bot, bấm Reset Token.
   - Đặt Token này vào Bot Token trong cấu hình kênh thông báo MoviePilot.
   - Mở Discord và chọn kênh bạn muốn gửi thông báo MP, bấm chuột phải sao chép liên kết, chuỗi số cuối URL liên kết này là ID kênh, chuỗi số trước là ID máy chủ, điền hai ID này vào cấu hình kênh thông báo và lưu.

# WebPush

WebPush dựa PWA thực hiện để ứng dụng trang web như máy khách App gửi thông báo tin nhắn, **thực hiện trải nghiệm dùng thông báo tin nhắn cấp máy khách**, bật WebPush cần thỏa mãn điều kiện sau:
- Dùng tên miền truy cập MoviePilot, và đặt khởi động tốt `SSL`.
- Gửi trang web MoviePilot tới biểu tượng màn hình, hoàn thành cài đặt ứng dụng PWA.
- Khởi động trong biểu tượng màn hình, hoàn thành đăng nhập, trong cửa sổ gợi ý bấm cho phép gửi quyền tin nhắn.
- Nếu là IOS, cần phiên bản `16.4` trở lên.

Kiến nghị gửi tin nhắn plugin, trang nguồn v.v. qua WebPush, tin nhắn loại media còn lại thông báo tới máy khách như WeChat, thực hiện tách thông báo tin nhắn quản trị viên và thông báo người dùng dùng thường.

[END EXTERNAL CONTENT: source=file file=~/workspace/moviepilot-wiki/repo/vi/notification.md