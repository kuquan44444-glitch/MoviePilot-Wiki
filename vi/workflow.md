---
title: Quy trình công việc
description: Kết hợp hành động media, tài nguyên, tải xuống, tập tin và thông báo và cấu hình cách kích hoạt
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Quy trình công việc, Tự động hóa, Tiếng Việt
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Khi nào dùng quy trình công việc

Quy trình công việc kết hợp nhiều năng lực hiện có theo đường nối, phù hợp định kỳ sắp xếp thư mục chỉ định, đọc RSS rồi lọc tài nguyên, từ bảng xếp hạng media tạo đăng ký theo dõi, và sau khi hoàn thành gửi thông báo.

Nếu chỉ cần theo dõi phim bình thường, ưu tiên dùng [Đăng ký theo dõi](/vi/subscribe); chỉ cần sau khi tải xuống hoàn thành sắp xếp, trước cấu hình [giám sát thư mục](/vi/directories). Quy trình công việc phù hợp tình huống có nhu cầu kết hợp rõ ràng.

# Cách kích hoạt

Trong trang `Quy trình công việc` tạo mới quy trình, chọn tên và cách kích hoạt:

| Cách | Cách dùng | Chú ý |
| --- | --- | --- |
| Thủ công | Sau khi lưu do người dùng chủ động thực hiện | Lần đầu dựng kiến nghị dùng |
| Định giờ | Điền biểu thức Cron năm vị trí | Đối chiếu múi giờ phiên bản, tránh chạy quá dày |
| Sự kiện | Chọn loại sự kiện và điều kiện lọc | Trước xác nhận nguồn và trường thực tế của sự kiện |

Ví dụ `0 3 * * *` biểu thị mỗi ngày 03:00, `0 */6 * * *` biểu thị giờ tròn mỗi sáu giờ, đều giải thích theo múi giờ phiên bản cấu hình. Kích hoạt định giờ không biểu thị dịch vụ bên ngoài hạ nguồn bảo đảm hoàn thành tại thời điểm đó.

# Nhận biết hành động và dữ liệu

| Hành động | Công dụng chính |
| --- | --- |
| Lấy dữ liệu media | Từ nguồn đề xuất, bảng xếp hạng hoặc khám phá đã hỗ trợ lấy ứng viên media |
| Lọc dữ liệu media | Theo loại, năm, điểm đánh giá v.v. thu hẹp phạm vi media |
| Tìm kiếm tài nguyên trang nguồn | Trong trang nguồn chỉ định tìm kiếm tài nguyên, có thể chọn khớp media |
| Lấy tài nguyên RSS | Đọc địa chỉ RSS, có thể cấu hình hết thời gian, proxy và khớp media |
| Lọc tài nguyên | Áp dụng chất lượng, quy cách, kích thước, từ chứa/loại trừ hoặc nhóm quy tắc |
| Thêm đăng ký theo dõi | Thêm ứng viên media vào đăng ký theo dõi |
| Thêm tải xuống | Giao tài nguyên cho trình tải chỉ định, có thể đặt tùy chọn như chỉ bổ sung tập thiếu |
| Lấy tác vụ tải xuống | Đọc tác vụ tải xuống, theo nhu cầu chờ hoặc vòng lặp kiểm tra |
| Quét thư mục | Liệt kê tập tin của lưu trữ và thư mục chỉ định |
| Sắp xếp tập tin | Theo thư mục và cấu hình sắp xếp xử lý tập tin |
| Lấy thông tin tập tin | Bổ sung metadata media cho tập tin |
| Gửi tin nhắn | Gửi kết quả tới kênh thông báo và người dùng đã chọn |
| Gọi plugin | Dùng hành động quy trình công việc và tham số plugin cung cấp rõ ràng |
| Gửi sự kiện | Gửi sự kiện chỉ định tới máy chủ |
| Ghi chú | Thêm giải thích cho quy trình |

Đường nối không chỉ biểu thị thứ tự, cũng liên quan dữ liệu hạ nguồn lấy được. Danh sách media, tài nguyên trang nguồn, tác vụ tải xuống, danh sách tập tin không phải cùng một loại dữ liệu; không thể chỉ nối hành động tên tương tự lại.

# Ví dụ một: sắp xếp thủ công một thư mục kiểm tra

1. Trong quản lý tập tin chuẩn bị một thư mục chỉ có ít mẫu, và trước kiểm chứng sắp xếp thủ công thành công.
2. Tạo mới quy trình công việc **kích hoạt thủ công**.
3. Thêm "Quét thư mục", chọn lưu trữ và thư mục kiểm tra.
4. Nối "Sắp xếp tập tin", theo tùy chọn giao diện đối chiếu nguồn và hành vi sắp xếp.
5. Có thể nối thêm "Gửi tin nhắn", chọn kênh thông báo đã kiểm chứng.
6. Lưu và chạy thủ công, kiểm tra kết quả mỗi hành động, lịch sử sắp xếp và tập tin thực tế.

Sau khi xác nhận đường dẫn và quy tắc không sai, rồi sao chép quy trình mở rộng phạm vi hoặc đổi thành kích hoạt định giờ. Đừng vòng đầu đã quét cả thư mục gốc lưu trữ.

# Ví dụ hai: lọc RSS rồi tải xuống

Kết hợp **Lấy tài nguyên RSS → Lọc tài nguyên → Thêm tải xuống**, khi cần thêm thông báo.

- Liên kết RSS có thể chứa Passkey cá nhân, lưu theo thông tin xác thực, đừng chia sẻ công khai.
- Nếu tiếp theo phụ thuộc danh tính media, bật và kiểm chứng khớp nhận diện, kiểm tra tài nguyên không nhận diện được xử lý thế nào.
- Trình tải, thư mục lưu và quy tắc lọc trước kiểm tra riêng.
- "Thêm tải xuống" thành công biểu thị yêu cầu được tiếp nhận, tải xuống hoàn thành và sắp xếp cần tiếp tục xem bản ghi riêng.

# Chia sẻ và tái sử dụng

Trang quy trình công việc cung cấp lối vào duyệt và tái sử dụng quy trình chia sẻ. Sau khi tái sử dụng trước kiểm tra mọi trang nguồn, trình tải, lưu trữ, thư mục, plugin, người nhận thông báo và cài đặt Cron, rồi kiểm tra thủ công.

Tên và đường dẫn trong môi trường người khác không nhất định tồn tại ở máy này. Trước khi chia sẻ ra ngoài loại bỏ URL RSS mang thông tin danh tính, địa chỉ mạng nội bộ, Token và thông tin xác thực khác.

# Chạy thất bại kiểm tra thế nào

| Hiện tượng | Hướng xử lý sự cố |
| --- | --- |
| Không kích hoạt | Có bật không, loại kích hoạt, Cron/múi giờ, điều kiện sự kiện, chế độ an toàn |
| Hành động nào đó không có dữ liệu | Loại đầu ra thượng nguồn, điều kiện lọc, kết quả thực tế lưu trữ hoặc trang nguồn |
| Tải xuống hoặc sắp xếp thất bại | Xem nhật ký nghiệp vụ và lịch sử tương ứng, không chỉ xem trạng thái quy trình |
| Luôn chờ | Điều kiện vòng lặp, trạng thái dịch vụ bên ngoài, hết thời gian và tác vụ đang chạy |
| Gọi plugin thất bại | Plugin có cài đặt bật không, ID hành động và tham số còn được hỗ trợ không |

Thử lại có thể gửi lại tải xuống, gửi thông báo hoặc sửa tập tin, nên trước xác nhận kết quả thực tế vòng trước. Trạng thái thực hiện của V3 giữ tiến độ và kết quả nút, nhưng không thể dựa vào đó giả định mọi tác dụng phụ bên ngoài đều hoàn tác được.

Mở rộng phát triển xem [Chuyên đề quy trình công việc plugin](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/faq/13-integrate-workflow.md).
