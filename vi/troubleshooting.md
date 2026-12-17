---
title: Xử lý sự cố
description: Định vị theo từng lớp khởi động, nhận diện, tìm kiếm, tải xuống, sắp xếp, thông báo và ứng dụng khách
published: 1
date: 2026-12-17T07:57:47.000Z
tags: Xử lý sự cố, Chẩn đoán, Tiếng Việt
editor: markdown
dateCreated: 2024-05-30T09:55:21.946Z
---

# Trước hết định vị khâu bị lỗi

Giữ lại thời gian lỗi và lỗi đầy đủ trước, rồi mới sửa cấu hình. Mỗi lần chỉ thay điều kiện kiểm chứng được, tránh đồng thời đổi cơ sở dữ liệu, xóa bộ nhớ đệm, đổi proxy và cài lại plugin rồi mất dấu vết.

| Hiện tượng | Kiểm tra trước | Chuyên đề |
| --- | --- | --- |
| Trang không mở được, khởi động mãi | Container/tiến trình, backend sẵn sàng, cơ sở dữ liệu, nhật ký khởi động | [Doctor](/vi/doctor), [Vận hành](/vi/operations) |
| Có trang nhưng giao diện lập trình (API) thất bại | Phiên bản frontend/backend, đích proxy, có lấy HTML làm JSON không | [Reverse proxy](/vi/reverse-proxy) |
| Không tìm thấy media hoặc nhận diện sai | Mạng nguồn, tiêu đề, năm, loại media và ID nguồn | [Tìm kiếm](/vi/search), [Cơ bản](/vi/basic) |
| Trang nguồn đăng nhập được nhưng không tìm thấy tài nguyên | Tư cách xác thực, thông tin đăng nhập trang, loại chỉ mục, sàng lọc và giới hạn lưu lượng | [Trang nguồn](/vi/site) |
| Đăng ký theo dõi không tải | Trạng thái, thư viện, số tập mục tiêu, quy tắc, hoạt động làm mới/tìm kiếm | [Đăng ký theo dõi](/vi/subscribe) |
| Trình tải xong mà không vào thư viện | Đường dẫn, truy cập tập tin, giám sát, lịch sử sắp xếp và chính sách ghi đè | [Thư mục](/vi/directories), [Sắp xếp](/vi/reorganize) |
| Thư viện không hiển thị tập tin mới | Tập tin đọc được, máy chủ quét, đồng bộ thư viện MoviePilot | [Máy chủ media](/vi/mediaserver) |
| Thông báo gửi được nhưng không tương tác được | Ủy quyền kênh, liên kết tài khoản và quyền tính năng | [Người dùng và bảo mật](/vi/security) |
| Điện thoại kết nối hoặc đẩy thông báo thất bại | Địa chỉ phiên bản, phiên bản tương thích, năng lực ký và liên kết thiết bị | [iOS và PWA](/vi/mobile) |

# Trang hoặc backend không khởi động được

CLI tại máy:

```shell
moviepilot status
moviepilot logs --stdio
moviepilot logs --frontend
moviepilot doctor
```

Docker Compose:

```shell
docker compose ps
docker compose logs --tail 100 moviepilot
docker compose exec moviepilot moviepilot doctor
```

Sửa theo tên dịch vụ thực tế. Khi container đã thoát, dùng cách chẩn đoán một lần trong [Doctor](/vi/doctor), tái sử dụng gắn kết và cài đặt kết nối gốc.

- **Kết nối hoặc di chuyển cơ sở dữ liệu thất bại**: kiểm tra thư mục cấu hình thực tế, địa chỉ cơ sở dữ liệu, quyền, dung lượng còn lại và lỗi Alembic đầy đủ. Đừng xóa sạch cơ sở dữ liệu hoặc sửa thủ công revision.
- **Plugin gây khởi động thất bại**: tạm vào backend bằng chế độ an toàn, định vị plugin cụ thể rồi xử lý; đừng xóa trực tiếp toàn bộ cấu hình.
- **Cổng bị chiếm**: phân biệt cổng trong container, ánh xạ máy chủ và lắng nghe dịch vụ tại máy, xác nhận không khởi động phiên bản thứ hai cùng thư mục cấu hình.
- **Khởi động lại lặp lại**: kiểm tra supervisor, nguyên nhân container thoát và trạng thái sức khỏe; chính sách restart thông thường không sửa được lỗi mã hoặc phụ thuộc.

`/health/ready` của backend phản ánh khởi động cốt lõi hoàn thành hay chưa tốt hơn "cổng kết nối được", xem [Vận hành](/vi/operations).

# Nhận diện, tìm kiếm và đăng ký theo dõi

## Media tìm được, nhưng kết quả trang nguồn ít hơn

Tìm kiếm media chính xác sẽ khớp danh tính mục tiêu, loại, năm và mùa/tập, áp dụng quy tắc liên quan. Kết quả tìm kiếm gốc trên trang web của trang nguồn không đồng nghĩa tất cả đều phù hợp nhiệm vụ hiện tại của MoviePilot.

Xem nguyên nhân cụ thể ứng viên bị lọc trước, rồi mới cân nhắc điều chỉnh quy tắc; đừng vì số lượng mà tắt mọi kiểm tra. Khác biệt tìm trực tiếp trang nguồn và tìm media chính xác xem [Tìm kiếm](/vi/search).

## Xác thực người dùng thành công, nhưng một trang nguồn không tìm được

Tư cách xác thực, đăng nhập trang, giao diện tìm kiếm và quyền tải là các kiểm tra khác nhau. Kiểm tra thông tin đăng nhập thực tế, tên miền, hỗ trợ API/RSS, danh mục trang, mô phỏng trình duyệt và loại lỗi gần nhất của trang đó.

Chỉ một trang thất bại thì định vị trang đó trước, không vì vậy thay Cookie mọi trang. Hết thời gian xác thực, DNS, TLS, HTTP từ chối và lỗi thông tin đăng nhập xử lý riêng.

## Đăng ký theo dõi chờ mãi hoặc không có nhiệm vụ mới

Kiểm tra đăng ký có tạm dừng, chưa bắt đầu, đã thỏa thư viện hoặc đang nâng cấp bản tốt hơn không; rồi xem ứng viên, lọc, bản ghi làm mới/tìm kiếm, thời gian chờ trang nguồn và xếp hàng. Làm mới tự động hiện tại có khung thời gian ngày đêm, không thể theo giải thích cũ "ban đêm dừng hoàn toàn" mà phán đoán sự cố.

Chỉ định thủ công đăng ký đang tạm dừng vẫn bổ sung tìm một lần được, tạm dừng cũng không thu hồi nhiệm vụ đã giao trình tải. Ngữ nghĩa đầy đủ xem [Đăng ký theo dõi](/vi/subscribe).

# Tải xuống, sắp xếp và thư viện

## Trình tải kết nối thành công, nhưng không tìm thấy tập tin hoàn thành

Kiểm tra kết nối chỉ kiểm chứng giao diện. Chọn một tập tin hoàn thành thật, đối chiếu đường dẫn trình tải trả về và đường dẫn trong quản lý tập tin MoviePilot; khác container hoặc máy từ xa phải có truy cập tập tin thật và ánh xạ, chỉ thay chuỗi không truyền tập tin.

## Xem trước sắp xếp thành công, thực tế lại thất bại

Xem trước là kế hoạch, không khóa quyền tập tin, dung lượng, mạng và trạng thái đích sau đó. Kiểm tra lỗi thực thi thực tế và kết quả từng tập tin; nếu đích có kết quả một phần, kiểm tra nội dung trước rồi thử lại, tránh ghi đè trùng.

## Tập tin đã vào thư viện, trang vẫn hiển thị không tồn tại

Kiểm tra riêng tập tin đích, mục của chính máy chủ media, trạng thái quét và phạm vi đồng bộ thư viện của MoviePilot. Máy chủ truy vấn thất bại nghĩa là chưa biết, không đồng nghĩa thư viện trống. Xem [Máy chủ media](/vi/mediaserver).

## Âm nhạc sai album hoặc bản nhạc không đầy đủ

Kiểm tra thẻ, CUE, thư mục, số bản nhạc và phiên bản phát hành cụ thể; xem bằng chứng nhận diện trong xem trước trước, khi cần sửa theo album rồi xem trước lại. Ảnh bìa, lời bài hát và danh tính âm thanh kiểm tra riêng, xem [Âm nhạc](/vi/music) và [Sắp xếp âm nhạc](/vi/reorganize).

# Chuyển hard link xuất hiện lỗi "-1"

Nguyên nhân thường gặp là nguồn và đích khác hệ thống tập tin, bể lưu trữ hoặc gắn kết container riêng, không lập được hard link. Còn cần kiểm tra loại lưu trữ thực tế, quyền thư mục và xung đột đích.

Theo [Thư mục và đường dẫn](/vi/directories) kiểm tra gốc gắn kết chung và hệ thống tập tin thật trước, đừng đổi mọi lỗi liên kết thành "tự động sao chép" che giấu thay đổi dung lượng và chính sách. Hành vi tương thích tự động sao chép của V1 thời đầu chỉ áp dụng phiên bản lịch sử, xem [Ghi chú phát hành](/vi/release).

# Giám sát thư mục không tự động sắp xếp tập tin

1. Kiểm tra thư mục nguồn, cách giám sát, thư mục đích và bản ghi nhiệm vụ hiện tại.
2. Giám sát trình tải kiểm tra trạng thái hoàn thành thật và đường dẫn; giám sát thư mục kiểm tra hỗ trợ sự kiện tập tin của hệ điều hành.
3. Gắn kết SMB, NFS, ổ đĩa đám mây không cung cấp sự kiện đầy đủ thì đánh giá quét tương thích hoặc quy trình theo tình huống, chú ý tải.
4. Nhật ký ghi rõ hạn ngạch inotify không đủ mới kiểm tra và điều chỉnh trên máy chủ Linux, không sao chép lệnh trong container hoặc hệ không phải Linux.

Kiểm tra hạn ngạch chỉ đọc xem [Chuẩn bị môi trường](/vi/ready), đừng vô điều kiện viết lại tham số nhân hệ thống.

# Thông báo và AI

## Nhận được thông báo, nhưng lệnh bị từ chối

Nhận thông báo không đồng nghĩa có quyền thao tác. Thành viên V3 hiện tại cần nộp đơn và được quản trị hệ thống web phê duyệt trong ủy quyền kênh; liên kết tài khoản web không thay thế phê duyệt, người nhận mặc định cũ cũng không tự động cấp quyền.

## Trợ lý thông minh không phản hồi hoặc gọi thất bại

Kiểm tra theo từng lớp kết nối mô hình, giao thức nhà cung cấp, tên mô hình, Key, proxy, hết thời gian, kết quả công cụ và quyền tài khoản hiện tại. Mô hình văn bản bình thường không có nghĩa năng lực giọng nói hoặc hình ảnh cũng dùng được, âm thanh có tham số độc lập.

Đừng khi mô hình hết thời gian mà gửi lặp lại cùng yêu cầu tải hoặc xóa, kiểm tra kết quả nghiệp vụ thực tế trước. Cài đặt đầy đủ xem [Trợ lý thông minh](/vi/agent), [MCP](/vi/mcp).

# Trang không cuộn bình thường được

Tắt CSS bổ sung, giao diện bên thứ ba của web hoặc PWA trước, rồi làm mới kiểm chứng. Kiểu tùy chỉnh cũ có thể phụ thuộc cấu trúc đã thay đổi; lối vào giao diện gốc của App iOS chính thức khác web.

# Trang hiển thị không bình thường, cuộn bất thường, tùy chọn không hiển thị và vấn đề UI khác

Kiểm tra phiên bản frontend đi kèm backend tuyên bố, theo lối vào xóa bộ nhớ đệm trong hộp thoại giới thiệu cập nhật tài nguyên trình duyệt. Reverse proxy đừng đệm dài trang chủ, Service Worker, API người dùng hoặc phản hồi đăng nhập.

Nếu chỉ xuất hiện ở trình duyệt, chiều rộng cửa sổ hoặc ứng dụng khách nào đó, ghi phiên bản cụ thể và ảnh chụp, giữ lỗi hiệu quả đầu tiên của bảng điều khiển nhà phát triển; đừng chỉ phản hồi "phiên bản mới nhất không bình thường".

# Khi khởi động tải lặp lại nhân trình duyệt

Kiểm tra thư mục nhân image thực tế dùng có lưu bền vững đúng không. Ví dụ V3 hiện tại là:

```text
/moviepilot-v3/core:/moviepilot/.cloakbrowser
```

Xác nhận gắn kết không bị thư mục trống khác thay thế, người dùng chạy đọc ghi được, kết hợp nhật ký khởi động kiểm tra nguyên nhân tải thất bại. Đường dẫn Playwright của V1 cũ không trực tiếp làm đường dẫn hiện tại V3 được.

# Khởi động lại nhật ký xuất `No module named 'app.helper.sites'`

Đây là lỗi lịch sử thường gặp ở cài đặt phiên bản cũ hoặc cập nhật không đầy đủ. Tài nguyên trang nguồn V3 hiện tại nằm ở `app/application/site/`, nhập plugin cũ xử lý qua lớp tương thích chính xác; đừng tạo thủ công `app/helper` rồi sao chép tập tin khác phiên bản.

Kiểm tra image, mã nguồn, môi trường Python và tài nguyên có từ phiên bản nhất quán không. Giữ ánh xạ dữ liệu rồi dựng lại image đúng, hoặc cài tài nguyên và phụ thuộc theo CLI hiện tại; sao lưu trước, không xóa `/config`.

# Tìm kiếm báo lỗi: `SitesHelper' object has no attribute 'async_get_indexers'`

Trong V2 cũ có thể là chương trình chính và phiên bản tài nguyên không khớp. V3 hiện tại cũng cần kiểm tra tổ hợp chương trình chính và tài nguyên V3, không sao chép phiên bản tài nguyên tối thiểu cũ hoặc trộn `resources.v2`; cách sửa xem [Nâng cấp](/vi/upgrade), [Trang nguồn](/vi/site).

# Gửi phản hồi hiệu quả

Vui lòng cung cấp:

- Thời gian cụ thể vấn đề xảy ra, lối vào thao tác, kết quả kỳ vọng và thực tế.
- Cách triển khai, phiên bản backend và frontend, phiên bản tài nguyên/plugin/App/hệ thống liên quan.
- Bước tối thiểu tái hiện được; vấn đề tập tin kèm tên tập tin và quan hệ đường dẫn đã che thông tin nhạy cảm.
- Lỗi đầy đủ và ngữ cảnh cần thiết trong cùng khoảng thời gian, khi cần kèm tóm tắt Doctor.
- Hành động đã thử, và có ảnh hưởng trang nguồn, tài khoản hoặc thiết bị khác không.

Đừng gửi cơ sở dữ liệu đầy đủ, `app.env`, Cookie, Authorization, Token, Passkey hoặc gói thu thập chưa che thông tin nhạy cảm. Lựa chọn kho phản hồi xem [Bản đồ dự án và tính năng](/vi/projects); cũng có thể tới [nhóm trao đổi](https://t.me/moviepilot_official) trao đổi.
