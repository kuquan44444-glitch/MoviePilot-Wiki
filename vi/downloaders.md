---
title: Kết nối trình tải
description: Kết nối trình tải, phiên bản mặc định, ánh xạ đường dẫn, sắp xếp tự động và kiểm tra sự cố kết nối
published: 1
date: 2026-12-17T08:40:00.000Z
tags: Trình tải, Kết nối, Tiếng Việt
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Trình tải phụ trách gì

MoviePilot gửi tài nguyên cho trình tải và truy vấn tiến độ, tải mạng thực tế và seed do trình tải hoàn thành. Loại trình tải tích hợp hiện tại gồm **qBittorrent, Transmission, rTorrent**; plugin còn có thể mở rộng loại khác, tùy chọn thực tế lấy giao diện phiên bản làm chuẩn.

Bảo trì kết nối trong `Cài đặt → Kết nối → Trình tải`. Trước hết kết nối một phiên bản và kiểm chứng toàn bộ quá trình tải xuống, hoàn thành, sắp xếp, rồi mới thêm nhiều trình tải chia luồng.

# Kiểm tra trước kết nối

| Mục | Cách kiểm tra |
| --- | --- |
| Trình tải đã bật giao diện quản lý từ xa | Theo hướng dẫn của chính trình tải bật Web API hoặc RPC |
| Địa chỉ MoviePilot tới được | Theo mạng container, mạng cục bộ hoặc VPN chọn địa chỉ |
| Thông tin xác thực đúng | Dùng tài khoản giao diện của trình tải, không phải tài khoản đăng nhập MoviePilot |
| Thư mục tải đã bền vững | Sau khi container trình tải dựng lại tập tin vẫn còn |
| Tập tin nguồn MoviePilot đọc được | Đối chiếu trong quản lý tập tin, khi cần trước hết cấu hình lưu trữ và ánh xạ |

Trong cùng mạng Compose có thể dùng tên dịch vụ, ví dụ `http://qbittorrent:8080`. Khi trình tải triển khai ở thiết bị khác, điền địa chỉ thiết bị đó tới được; đừng sao chép nguyên `127.0.0.1` trong container.

# Thêm và kiểm tra

1. Chọn đúng loại, điền tên dễ phân biệt và bật.
2. Điền địa chỉ và tham số xác thực. rTorrent dùng cấu hình giao diện XML-RPC của nó, không thể lấy lối vào trang web thông thường làm qBittorrent API dùng.
3. Sau khi lưu kiểm tra kết nối, xác nhận dữ liệu như phiên bản, tốc độ, dung lượng còn lại hoặc danh sách tác vụ đọc bình thường được.
4. Đặt trình tải mặc định; khi có nhiều phiên bản, đối chiếu tải thủ công, đăng ký theo dõi và quy trình thực tế chọn cái nào.
5. Theo tình hình đường dẫn điền ánh xạ, rồi kiểm tra một tác vụ tải thật.

Tùy chọn như danh mục, tải theo thứ tự của qBittorrent, và tùy chọn như đặt tên tập tin chưa hoàn thành của Transmission, sẽ hiển thị theo loại. Chỉ cấu hình trường loại tương ứng hỗ trợ; "kết nối thành công" không chứng minh được thư mục lưu và cấu hình sắp xếp cũng đúng.

# Thư mục lưu và ánh xạ đường dẫn

Thư mục tải của MoviePilot đến từ cấu hình thư mục và lựa chọn nghiệp vụ cụ thể, đường dẫn cuối cùng gửi cho trình tải phải phù hợp góc nhìn trình tải.

- Cùng máy và hai bên cùng gắn `/media`: ưu tiên dùng đường dẫn nhất quán.
- Hai bên đường dẫn khác nhau: trong ánh xạ đường dẫn của trình tải điền **đường dẫn lưu trữ ↔ đường dẫn tải**.
- Trình tải từ xa: trước hết để MoviePilot qua chia sẻ hoặc lưu trữ từ xa đọc được tập tin, bản thân ánh xạ không phụ trách truyền tập tin.
- Nhiều trình tải: kiểm tra riêng ánh xạ của từng cái, đừng lấy đường dẫn container của A áp trực tiếp cho B.

Ví dụ chi tiết xem [Thư mục và đường dẫn](/vi/directories).

# Sau khi tải xong tự động sắp xếp

Sau khi cấu hình thư mục chọn theo dõi trình tải, MoviePilot sẽ kiểm tra tác vụ đã hoàn thành và vào quy trình sắp xếp. Vui lòng đồng thời đối chiếu:

- Tác vụ hiện tại có do trình tải kỳ vọng quản lý hay không, trạng thái đã hoàn thành chưa.
- Đường dẫn tác vụ có nằm trong phạm vi thư mục tải đã cấu hình hay không.
- Tập tin có phải loại media được hỗ trợ, danh tính media có nhận diện được không.
- Cách sắp xếp, lưu trữ đích, thư mục thư viện media và chính sách ghi đè có phù hợp kỳ vọng không.
- Lịch sử sắp xếp đã có ghi chép thành công, thất bại hay chờ xử lý chưa.

Khi trình tải đã hoàn thành nhưng mãi không sắp xếp, trước hết kiểm tra các điều kiện này, rồi xem [Xử lý sự cố](/vi/troubleshooting). Đừng dùng cách thêm lặp lại cùng một tác vụ tải để kích hoạt sắp xếp.

# Nhiều phiên bản và quản lý tác vụ

Dùng tên rõ ràng cho trình tải các công dụng khác nhau, ví dụ "Tải tại máy" và "Tải từ xa". Sau khi thêm phiên bản mới kiểm tra mục mặc định, khi kiểm tra ghi rõ phiên bản đã dùng.

Các hành động bắt đầu, tạm dừng, xóa, kiểm chứng, di chuyển thư mục lưu v.v. sẽ tác động thật lên trình tải. Khi xóa đặc biệt phải phân biệt "chỉ xóa tác vụ" với "đồng thời xóa tập tin"; tác vụ vẫn đang seed đừng tùy tiện di chuyển tập tin nguồn. Khi cần xóa kết quả sắp xếp, kiểm tra thêm tập tin thư viện media và quan hệ hard link.

# Vấn đề thường gặp

| Hiện tượng | Ưu tiên kiểm tra |
| --- | --- |
| Trang web mở được, MoviePilot kết nối thất bại | Mạng hai bên ở, đường dẫn API, xác thực và chứng chỉ HTTPS có nhất quán không |
| Trả về chưa ủy quyền hoặc cấm truy cập | Tài khoản trình tải, quyền RPC/Web API, giới hạn nguồn và reverse proxy |
| Có tác vụ nhưng tập tin không ở vị trí kỳ vọng | Thư mục lưu thực tế của trình tải, quy tắc danh mục, chuyển đổi đường dẫn MoviePilot |
| Sau khi tải xong không tìm thấy tập tin | Hai bên có thật chỉ cùng một lô tập tin, chia sẻ từ xa đã gắn chưa |
| Có nhiều trình tải, tác vụ đi sang máy khác | Phiên bản mặc định, mục chỉ định của đăng ký theo dõi/quy trình và tùy chọn tải lần này |
| Sắp xếp thành công nhưng không seed tiếp được | Có dùng di chuyển, viết lại tập tin nguồn, hoặc đường dẫn trình tải hết hiệu lực không |

Đọc tiếp: [Tải xuống](/vi/download), [Sắp xếp tập tin](/vi/reorganize), [Máy chủ media](/vi/mediaserver).
