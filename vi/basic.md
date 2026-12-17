---
title: Cơ bản
description: Mật khẩu ban đầu của người dùng, xác thực người dùng và nội dung cơ bản
published: 1
date: 2026-12-17T07:57:47.000Z
tags: Cơ bản, Tiếng Việt
editor: markdown
dateCreated: 2024-05-30T09:47:38.779Z
---

# Mật khẩu ban đầu của người dùng
Cài đặt mới V3 không khởi tạo tên người dùng hoặc mật khẩu quản trị ở giai đoạn khởi động, cũng không in mật khẩu ban đầu vào nhật ký. Khi truy cập địa chỉ Web lần đầu, hệ thống tự động vào trang khởi tạo; nhập tên người dùng quản trị, mật khẩu và xác nhận mật khẩu rồi lưu, lúc đó mới tạo tài khoản quản trị.

V1, V2 giữ hành vi gốc:

- Nếu khi cài đặt đã đặt `SUPERUSER_PASSWORD`, hoặc đã điền mật khẩu quản trị trong trình hướng dẫn cài đặt V2 / trình hướng dẫn khởi tạo CLI tại máy, giá trị đó chính là mật khẩu đăng nhập ban đầu.
- Nếu chưa đặt, hệ thống sinh mật khẩu phức tạp ngẫu nhiên theo quy tắc phiên bản tương ứng, **cần lấy mật khẩu ban đầu của người dùng quản trị từ tập tin nhật ký backend hoặc nhật ký terminal của lần khởi động đầu tiên mới đăng nhập được hệ thống**.

Sau khi đăng nhập có thể đổi mật khẩu trong `Cài đặt -> Người dùng`.

- Đường dẫn tập tin nhật ký của V1, V2 là tập tin `logs/moviepilot.log` dưới thư mục ánh xạ tương ứng `/config`.
- Có thể tìm từ khóa `超级管理员` (siêu quản trị viên) để định vị nhanh vị trí mật khẩu.

![Minh họa mật khẩu ban đầu của người dùng quản trị](/password.gif)
> Người dùng quản trị không dùng mật khẩu yếu! Không cần thiết thì đừng phơi ra mạng công cộng. Nếu bị đánh cắp quyền tài khoản quản lý sẽ dẫn đến rò rỉ dữ liệu nhạy cảm như Cookie trang nguồn!
{.is-danger}

# API_TOKEN
Cài đặt Web mới V3 sinh và lưu API Key tại trang khởi tạo, sau khi đăng nhập duy trì trong cài đặt cơ bản hệ thống. Đây là thông tin tích hợp cấp quản trị, tối thiểu 16 ký tự; đừng dựa vào nhật ký khởi động để tìm hoặc công khai in nguyên văn. Sau khi thay cần đồng bộ cập nhật các bên sử dụng như MCP, Webhook, gọi ngược tin nhắn. Quyền đầy đủ và hướng dẫn luân chuyển xem [Người dùng và bảo mật](/vi/security).

Dưới đây là hành vi lịch sử V2:

Để bảo đảm an toàn, V2 mỗi lần khởi động sẽ kiểm tra `API_TOKEN` có đáp ứng yêu cầu an toàn tối thiểu hay không (**chuỗi phức tạp 16 ký tự trở lên**). Nếu không đáp ứng, hệ thống tự động sinh một `API_TOKEN` ngẫu nhiên và ghi vào tập tin nhật ký. Bạn có thể xem chi tiết qua tập tin nhật ký backend, hoặc sau khi đăng nhập vào `Cài đặt-Hệ thống-Mã thông báo API` để sửa. Đặc biệt lưu ý, nếu trong biến môi trường đã đặt `API_TOKEN` mà giá trị đó chưa đáp ứng yêu cầu an toàn, mỗi lần hệ thống khởi động đều sinh `API_TOKEN` ngẫu nhiên mới, hãy sửa càng sớm càng tốt.

- Đường dẫn tập tin nhật ký là tập tin `logs/moviepilot.log` dưới thư mục ánh xạ tương ứng `/config`.
- Có thể tìm từ khóa `API_TOKEN` để định vị nhanh nội dung nhật ký liên quan.
- Nếu bạn muốn nối MoviePilot trong công cụ Agent bên thứ ba như OpenClaw, Claude Code, cũng dùng cùng `API_TOKEN` làm khóa xác thực MCP, tham khảo [MCP Server](/vi/mcp).

# Xác thực người dùng
**Để kiểm soát số lượng người dùng, tránh lạm dụng quy mô lớn**, MoviePilot đưa vào cơ chế xác thực người dùng PT, bạn cần có tài khoản trong phạm vi trang xác thực mới dùng được tính năng tìm kiếm tài nguyên, đăng ký theo dõi và tải xuống của phần mềm; hạ sách này không liên quan lợi ích, là bất đắc dĩ rút kinh nghiệm thất bại trên chặng đường NAStool.

Hiện có ba cách cấu hình thường gặp:

- V1, V2 cài đặt lần đầu có thể hoàn thành xác thực trang người dùng ngay trong trình hướng dẫn khởi tạo
- Vào hệ thống rồi, bấm `Xác thực người dùng` trong menu ảnh đại diện góc trên phải
- Dùng biến môi trường cấu hình `AUTH_SITE` và tham số trang tương ứng

Nên ưu tiên hai cách đầu, vì hệ thống trực tiếp liệt kê động các trang xác thực được theo tình hình hỗ trợ tài nguyên hiện tại. Cách biến môi trường vẫn phù hợp tình huống triển khai tự động hoặc bảo trì hàng loạt, tham khảo giải thích `AUTH_SITE` trong [Tham chiếu cấu hình](/vi/configuration).

# Nhận diện media
`Nhận diện` là chương trình phải dựa vào tên tài nguyên ít ỏi mà biết đây là phim điện ảnh hay phim truyền hình nào, tìm metadata tương ứng, như vậy mới đạt mục đích tự động đăng ký theo dõi và sắp xếp, **đây cũng là đặc tính cốt lõi phân biệt MoviePilot với các công cụ quản lý tìm kiếm tải tài nguyên khác**.

Với con người, nhìn một tên tài nguyên rất dài ta dễ biết đó là gì, nhưng với chương trình không như vậy; chương trình muốn biết tài nguyên cụ thể là gì cần thỏa hai điều kiện:
1. Tài nguyên đặt tên theo định dạng ước định, như vậy chương trình mới trích được từ khóa cần từ tên.
2. Từ khóa tương ứng có metadata tương ứng được duy trì trên nền tảng quản lý media, như vậy chương trình mới tra được metadata và khớp.

MoviePilot phân tích tên tài nguyên theo quy tắc tích hợp, trích từ khóa tên, theo từ khóa đó tới `TheMovieDb` hoặc `豆瓣` (Douban) tìm metadata khớp; khớp đúng dữ liệu thì tài nguyên này nhận diện thành công, ngược lại nhận diện thất bại. **Với tài nguyên nhận diện thất bại, MoviePilot không thực hiện xử lý tiếp theo như tải xuống, sắp xếp.**

Trình hướng dẫn cài đặt lần đầu V1, V2 mặc định dùng `themoviedb` làm nguồn nhận diện, để giảm lệch nhận diện do chuyển nguồn khi dùng lần đầu. Khởi tạo lần đầu V3 chỉ phụ trách tạo quản trị viên và API Key, các cài đặt đầy đủ như nguồn nhận diện điều chỉnh theo nhu cầu sau khi đăng nhập.

Chương trình nhận diện tích hợp của MoviePilot tối ưu cho tài nguyên trang PT, nhưng thực tế không phải mọi tài nguyên đều đặt tên quy chuẩn, đặc biệt tài nguyên **ổ đĩa đám mây, BT và anime**; ngoài dùng quy tắc nhận diện tích hợp, hiện còn các cách sau nâng tỷ lệ nhận diện:
- `Từ nhận diện tùy chỉnh`: đặt quy tắc thủ công tiền xử lý tiêu đề tài nguyên để đạt yêu cầu định dạng nhận diện, cụ thể tham khảo giải thích liên quan chương [Nâng cao](/vi/advanced).
- `Tăng cường nhận diện`: ví dụ plugin `ChatGPT` bật nhận diện tăng cường rồi, có thể dùng năng lực AI của ChatGPT hỗ trợ MoviePilot phân tích tên tài nguyên, bổ sung thông tin nhận diện, cụ thể tham khảo giải thích liên quan chương [Plugin](/vi/plugin).
- `Hoàn thiện metadata`: đăng nhập trang http://www.themoviedb.org, thêm metadata, thêm tên khác, tên dịch, tiện cho mình cũng tiện cho người khác.

> Góc trên phải giao diện quản lý WEB `Lối tắt -> Nhận diện` mở được cửa sổ kiểm tra nhận diện, xác định nhanh tình hình nhận diện tên tài nguyên.
{.is-success}

# Khớp tìm kiếm

So với tìm được nhiều tài nguyên hơn, **MoviePilot thiên về tìm tài nguyên chính xác hơn**; mục đích công cụ này là tự động đăng ký theo dõi và sắp xếp, có tự động tìm đúng tài nguyên chính xác nhất mà không khớp nhầm hay không quan trọng hơn.

Vì vậy tìm kiếm và đăng ký theo dõi ở chế độ mặc định của MoviePilot đều khớp; quá trình khớp là dựa vào metadata xác định tài nguyên này có phải phim điện ảnh hay phim truyền hình đó không, **nếu không phải hoặc đáng ngờ, tài nguyên đều bị lọc không dùng**; đây cũng là lý do nhiều người dùng MoviePilot tìm tài nguyên kết quả ít hơn tìm trực tiếp trên trang nguồn.

Đương nhiên, MoviePilot cũng cung cấp cách không khớp mà tìm trực tiếp trang nguồn làm bổ sung tìm kiếm thủ công, cụ thể tham khảo giải thích chương [Tìm kiếm](/vi/search).

# Độ ưu tiên
`Độ ưu tiên` là khái niệm cốt lõi trong MoviePilot, nhiều tình huống có cài đặt độ ưu tiên, ví dụ `độ ưu tiên trang nguồn`, `độ ưu tiên thư mục`, `độ ưu tiên quy tắc lọc`, `độ ưu tiên chiến lược phân loại`...

Cần hiểu độ ưu tiên theo ngữ nghĩa từng cài đặt: cấu hình có thứ tự như thư mục thường ưu tiên dùng mục phía trước, giao diện hỗ trợ thì kéo thả điều chỉnh được. Quy tắc lọc tài nguyên khớp trước và điểm chất lượng lưu khi nâng cấp bản tốt hơn không cùng một loại số thứ tự, đừng so trực tiếp giá trị các trang khác nhau.

- `Độ ưu tiên trang nguồn`: ở chế độ ưu tiên trang nguồn, ưu tiên tải tài nguyên của trang xếp phía trước, chi tiết tham khảo giải thích chương [Trang nguồn](/vi/site).
- `Độ ưu tiên thư mục`: ưu tiên khớp thư mục tải xuống và thư mục thư viện xếp phía trước, khớp là dùng, chi tiết tham khảo giải thích chương [Tải xuống](/vi/download) và [Sắp xếp tập tin](/vi/reorganize).
- `Độ ưu tiên quy tắc lọc`: khớp lần lượt theo thứ tự ưu tiên quy tắc, lấy độ ưu tiên của quy tắc đầu tiên khớp đạt làm độ ưu tiên của tài nguyên này, tất cả không khớp thì tài nguyên bị lọc, chi tiết tham khảo giải thích chương [Đăng ký theo dõi](/vi/subscribe).
- `Độ ưu tiên chiến lược phân loại`: khớp từ trên xuống theo thứ tự cấu hình, khớp là dùng danh mục đó, chi tiết tham khảo giải thích chương [Nâng cao](/vi/advanced).
