---
title: Máy chủ media
description: Kết nối máy chủ media, đồng bộ tồn kho, làm mới vào thư viện và lối vào phát
published: 1
date: 2026-12-17T08:40:00.000Z
tags: Thư viện media, Kết nối, Tiếng Việt
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Mục đích kết nối máy chủ media

Máy chủ media phụ trách quét tập tin, hiển thị thư viện media và phát. MoviePilot qua kết nối đọc tồn kho, dùng cho kiểm tra trùng, bổ sung tập thiếu đăng ký theo dõi, thẻ trang chủ và chuyển hướng phát; sau khi sắp xếp xong còn có thể khởi tạo làm mới thư viện.

Loại tích hợp hiện tại gồm **Emby, Jellyfin, Plex, 极影视, 飞牛影视, 绿联影视, Navidrome, Vyo**. Năng lực tồn kho, âm nhạc, quét và phát các dịch vụ khác nhau hỗ trợ không hoàn toàn giống nhau, mục cấu hình thực tế lấy loại đã chọn làm chuẩn.

# Thêm kết nối

1. Trong `Cài đặt → Kết nối → Máy chủ media` thêm phiên bản và bật.
2. Theo loại điền địa chỉ, API Key, mã thông báo hoặc thông tin tài khoản, tên nên phân biệt được nhiều máy chủ.
3. Kiểm tra kết nối, đọc danh sách thư viện media, chọn thư viện cần đồng bộ.
4. Đối chiếu thư mục thư viện của máy chủ media tương ứng đích sắp xếp của MoviePilot.
5. Thực hiện một lần đồng bộ tồn kho, rồi kiểm tra trạng thái tồn tại của phim, phim truyền hình và từng tập đã biết.

Địa chỉ kết nối phía máy chủ phải để **MoviePilot** truy cập được; địa chỉ dùng cho chuyển hướng phát của người dùng còn cần để **thiết bị người dùng** truy cập được. Tên dịch vụ container có thể dùng cho liên lạc backend, nhưng điện thoại thường không trực tiếp phân giải được tên dịch vụ đó.

# Phân biệt đồng bộ, làm mới và phát

| Hành động | Hướng | Công dụng |
| --- | --- | --- |
| Đồng bộ tồn kho | Máy chủ media → MoviePilot | Cập nhật thông tin thư viện media MoviePilot lưu |
| Quét hoặc làm mới | MoviePilot → Máy chủ media | Yêu cầu máy chủ media phát hiện tập tin mới thêm hoặc thay đổi |
| Lối vào phát | MoviePilot → Trình phát hoặc trang web | Chuyển hướng tới mục đã có của máy chủ media, không thay máy chủ phát |
| Sắp xếp tập tin | Lưu trữ nguồn → Thư mục thư viện media | Sinh tập tin đích, không bảo đảm máy chủ đã quét xong |

Vì vậy khi "tập tin đã sắp xếp thành công, nhưng MoviePilot vẫn hiển thị chưa vào thư viện", nên trước hết xác nhận máy chủ đã quét tới tập tin đó, rồi cập nhật tồn kho; đừng trực tiếp tắt kiểm tra trùng.

# Phạm vi và khoảng đồng bộ

- Chỉ đồng bộ thư viện thực tế cần, trước đồng bộ lần đầu xác nhận tài khoản có quyền đọc các thư viện này.
- Cài đặt đồng bộ toàn cục và cấu hình đồng bộ máy chủ đơn lẻ cần đối chiếu cùng nhau; không cần vì một media xuất hiện ngay mà đồng bộ thường xuyên toàn bộ thư viện.
- Khi thư viện lớn, mạng từ xa chậm hoặc tải NAS cao, đồng bộ lần đầu có thể khá lâu. Xem tác vụ và nhật ký, tránh kích hoạt lặp lại liên tục.
- Đồng bộ thất bại hoặc dịch vụ không tới được biểu thị tồn kho chưa rõ, không thể trực tiếp suy luận thư viện trống. Trước hết sửa kết nối, rồi đồng bộ lại.

# Danh tính media và kiểm tra trùng

MoviePilot V3 lấy `media_source + media_id` biểu đạt danh tính media. Phim, phim truyền hình còn phải kết hợp thông tin loại, mùa tập v.v.; chỉ tên tương tự không đủ chứng minh là cùng một media.

Khi tập tin đã có không được nhận ra, kiểm tra ID nguồn, năm, loại, số mùa tập máy chủ media lấy thông tin ra có đúng không. Nhiều phiên bản, tập đặc biệt, số tập tích lũy anime hoặc mục nguồn khác nhau, cần trước hết xác nhận quan hệ tương ứng, rồi quyết định bổ sung tải hay sắp xếp lại.

Tạm dừng đăng ký theo dõi không tạm dừng tác vụ đã giao trình tải; tương tự, thư viện media tạm thời không tới được cũng không bằng cần tải lại toàn bộ nội dung. Hành vi đăng ký theo dõi xem [Đăng ký theo dõi](/vi/subscribe).

# Thư viện media âm nhạc

Tập tin âm nhạc sau khi MoviePilot sắp xếp và lấy thông tin, giao máy chủ media hỗ trợ âm nhạc quét. Navidrome là một trong loại máy chủ âm nhạc tích hợp hiện tại; đừng mặc định coi dịch vụ chỉ hỗ trợ phim/truyền hình là thư viện âm nhạc dùng.

Vui lòng kiểm chứng riêng album, bản nhạc, thông tin nghệ sĩ và đường dẫn tập tin. Phiên bản bài hát, phiên bản album và tính đầy đủ bản nhạc đã có sẽ ảnh hưởng kiểm tra trùng, không thể chỉ xem tiêu đề album. Phạm vi hỗ trợ âm nhạc xem [Âm nhạc](/vi/music).

# Webhook và thông báo

Khi cần nhận sự kiện phát hoặc thư viện, có thể theo năng lực plugin phía máy chủ cấu hình Webhook MoviePilot. Địa chỉ gọi lại và yêu cầu xác thực xem [Tích hợp bên ngoài](/vi/integrations).

Webhook là sự kiện máy chủ chủ động gửi cho MoviePilot, không cùng một việc với MoviePilot hẹn giờ đọc tồn kho; trước khi cấu hình gọi lại trước hết hoàn thành kết nối và đồng bộ cơ bản. Gọi lại nhiều phiên bản nên mang tên nguồn đúng.

# Thứ tự kiểm tra sự cố

1. **Tập tin**: trong đường dẫn đích có tồn tại tập tin đúng không, máy chủ media đọc được không.
2. **Phía máy chủ**: chính máy chủ media có tìm thấy và phát được không, danh tính và mùa tập có đúng không.
3. **Kết nối**: kiểm tra kết nối của MoviePilot có thành công không, tài khoản có đọc được thư viện đó không.
4. **Đồng bộ**: phạm vi đồng bộ, kết quả lần cuối và nhật ký lỗi có phù hợp kỳ vọng không.
5. **Phía người dùng**: điện thoại, trình duyệt có truy cập được địa chỉ phát không, có quyền tương ứng không.

Hợp đồng truy vấn tầng dưới và giới hạn từng dịch vụ xem [tài liệu truy vấn máy chủ media](https://github.com/jxxghp/MoviePilot/blob/v3/docs/media-server-query.md) của kho chính.
