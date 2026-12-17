---
title: Lưu trữ và quản lý tập tin
description: Kết nối và ranh giới sử dụng lưu trữ tại máy, SMB, Rclone, lưu trữ tổng hợp và ổ đĩa mạng
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Lưu trữ, Quản lý tập tin, Tiếng Việt
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Quan hệ lưu trữ, thư mục và trình tải

**Lưu trữ** quyết định truy cập tập tin thế nào; **cấu hình thư mục** quyết định tập tin nào vào thư viện media nào và sắp xếp thế nào; **trình tải** quyết định tài nguyên thực tế lưu ở đâu. Ba cái cần tương ứng, nhưng không thể thay thế lẫn nhau.

Duy trì lưu trữ và thư mục sắp xếp trong `Cài đặt → Thư mục`. Trước dùng quản lý tập tin xác nhận lưu trữ dùng được, rồi dùng nó cho chuỗi tải xuống hoặc sắp xếp.

# Lưu trữ tích hợp hiện tại

| Loại | Chuẩn bị trước kết nối | Cần đối chiếu đặc biệt |
| --- | --- | --- |
| Lưu trữ tại máy | Thư mục máy này hoặc gắn container | Đường dẫn, danh tính chạy, quyền, không gian và hệ thống tập tin |
| SMB | Dịch vụ chia sẻ, địa chỉ và tài khoản | Tên chia sẻ, quyền thư mục và tính dùng được mạng |
| Rclone | Dịch vụ Rclone truy cập được và cấu hình từ xa | Kết nối dịch vụ, tên từ xa và tương ứng đường dẫn |
| Alist / AlistGo | Dịch vụ tổng hợp và thông tin đăng nhập hoặc ủy quyền | Năng lực đọc ghi, sao chép và di chuyển trình điều khiển phần phụ trợ thực tế |
| Ổ đĩa đám mây Alibaba | Ủy quyền tài khoản biểu mẫu hiện tại yêu cầu | Trạng thái ủy quyền, thư mục và giới hạn nền tảng |
| Ổ đĩa mạng 115 | Ủy quyền tài khoản biểu mẫu hiện tại yêu cầu | Trạng thái ủy quyền, thư mục và giới hạn nền tảng |

Plugin có thể thêm lưu trữ tùy chỉnh. Đừng chỉ theo tên hiển thị suy đoán năng lực của nó giống loại tích hợp nào đó; trường cấu hình và thao tác dùng được lấy cài đặt thư mục phiên bản, quản lý tập tin và tài liệu plugin làm chuẩn.

# Nhiều tài khoản cùng loại

Phần phụ trợ, giao diện và App đi kèm hỗ trợ nhiều phiên bản có thể đồng thời cấu hình nhiều tài khoản SMB, 115, ổ đĩa đám mây Alibaba, Rclone, lưu trữ tổng hợp hoặc loại tùy chỉnh; lưu trữ tại máy giữ một mục. Sau khi thêm lưu trữ cùng loại điền riêng tham số kết nối và ủy quyền, tên tùy chỉnh dùng phân biệt tài khoản, ví dụ "SMB gia đình" và "SMB sao lưu". Đổi tên không thay đổi danh tính tài khoản, cũng không di chuyển tập tin thật.

Quản lý tập tin, nguồn và đích thư mục, sắp xếp thủ công và quy trình công việc đều nên chọn tài khoản cụ thể. Hai tài khoản cho dù đường dẫn hoặc số tập tin từ xa giống nhau, cũng thuộc tập tin khác nhau; đừng chỉ dựa đường dẫn như `/downloads` phán đoán đối tượng thao tác. Ủy quyền, làm mới và xóa nhắm vào tài khoản đã chọn, không thể dùng trạng thái ủy quyền tài khoản anh em thay thế.

Cấu hình cũ sẽ giữ tham số kết nối, trường mở rộng, thư mục và lịch sử. Máy khách cũ hoặc plugin chưa thích ứng nếu vẫn theo loại như `smb` tìm kiếm, chỉ khớp mục đầu trong thứ tự cấu hình; điều chỉnh thứ tự sẽ thay đổi tài khoản yêu cầu cũ lần sau dùng. Tác vụ mới đã bắt đầu và cố định danh tính tiếp tục dùng tài khoản gốc, xóa tài khoản cũng không làm nó tự động đổi dùng mục tiếp theo.

Lưu trữ tùy chỉnh vẫn phụ thuộc plugin cung cấp năng lực đọc ghi thực tế. Plugin chưa thích ứng nhiều phiên bản chỉ phục vụ mục đầu; thêm mục thứ hai không bằng plugin đó đã hỗ trợ tài khoản thứ hai. Quy ước tương thích và giới hạn xem [Hướng dẫn phát triển lưu trữ nhiều phiên bản](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/storage-instances.md).

# Bước kết nối

1. Trong cài đặt thư mục thêm lưu trữ loại cần thiết, đặt tên cho tài khoản và điền tham số kết nối; tài khoản khác cùng loại thêm và ủy quyền từng mục.
2. Sau khi lưu trong quản lý tập tin chọn lưu trữ đó, từng cấp vào thư mục đích.
3. Kiểm tra tên tập tin, kích thước, cấp thư mục có đúng không; khi cần ghi, dùng thư mục kiểm tra riêng kiểm chứng.
4. Lập cấu hình thư mục, chọn riêng lưu trữ nguồn, thư mục nguồn, lưu trữ đích và thư mục thư viện media.
5. Trước xem trước và sắp xếp một mẫu, rồi cấu hình giám sát, quy trình công việc hoặc tác vụ hàng loạt.

Ủy quyền ổ đĩa mạng thành công chỉ chứng minh kết nối tài khoản hoàn thành, không đại diện mọi tập tin đều trực tiếp tải xuống, sao chép, di chuyển hoặc được máy chủ media đọc.

# Quản lý tập tin làm được gì

Quản lý tập tin dùng duyệt lưu trữ đã cấu hình, và khi quyền và năng lực lưu trữ cho phép thực hiện thao tác như tạo thư mục, đổi tên, xóa, tải xuống, sắp xếp và lấy thông tin.

- Trong "Lọc thư mục hiện tại" của trang web hoặc App nhập tên đầy đủ hoặc từ khóa, là tìm được mọi tập tin và thư mục dưới thư mục hiện tại, không cần trước bấm "Tải thêm". Lọc hỗ trợ ký tự đại diện như `*.mkv`, `S01E??.mkv`, không tìm kiếm nội dung trong thư mục con. Xóa trống đầu vào là khôi phục danh sách gốc.
- Sắp xếp phía trang web chỉ tác dụng mục đã tải. Khi kết quả khớp khá nhiều, có thể tiếp tục tải trang tiếp theo.
- Trong danh sách không thấy tập tin: trước kiểm tra lưu trữ đã chọn và đường dẫn hiện tại, tránh thao tác trong thư mục cùng tên khác.
- Xóa, di chuyển và đổi tên sẽ tác dụng tập tin thật; trước thao tác hàng loạt lớn trước xác nhận phạm vi lọc.
- Xử lý đệ quy thư mục sẽ liên quan thư mục con. Kiểm tra lần đầu nên dùng dữ liệu ít, khôi phục được.
- Lấy thông tin chủ yếu bổ sung nội dung như metadata, áp phích, thẻ; sắp xếp còn liên quan đường dẫn và đặt tên, hai cái không phải cùng hành động.

# Sắp xếp xuyên lưu trữ

Xuyên lưu trữ sẽ chịu ảnh hưởng đọc nguồn, ghi đích, kích thước tập tin, tốc độ mạng và giới hạn luồng API nền tảng. Sao chép gốc trong cùng dịch vụ lưu trữ, cũng không thể trực tiếp suy đoán thành liên kết cứng tại máy.

Khi lên kế hoạch sắp xếp xuyên tại máy, ổ đĩa mạng hoặc SMB:

1. Rõ ràng cần giữ tập tin nguồn hay di chuyển.
2. Xác nhận cách sắp xếp đã chọn được hai đầu thực tế hỗ trợ.
3. Xác nhận không gian tạm và không gian còn lại đích đủ.
4. Giữ lịch sử sắp xếp, khi thất bại trước kiểm tra đích có kết quả một phần không, rồi quyết định thử lại.

MoviePilot kết nối ổ đĩa mạng, không đại diện Emby, Plex hoặc trình phát khác tự động lấy năng lực truy cập cùng ổ đĩa mạng. Phát vẫn cần máy chủ media có đường dẫn tự đọc được hoặc cách kết nối tương ứng.

# Lựa chọn giám sát

Đĩa tại máy thường dùng được giám sát sự kiện. Chia sẻ mạng, gắn ổ đĩa mạng và dịch vụ tổng hợp chưa chắc cung cấp sự kiện tập tin đầy đủ, có thể theo tình huống chọn quét tương thích, giám sát trình tải hoặc quy trình công việc định giờ.

Thời gian sửa thư mục không luôn theo thay đổi tập tin con cập nhật, vì vậy cài đặt ảnh chụp không thể áp cùng giá trị tới mọi lưu trữ. Mục nâng cao liên quan hiện tại gồm `RCLONE_SNAPSHOT_CHECK_FOLDER_MODTIME`, `OPENLIST_SNAPSHOT_CHECK_FOLDER_MODTIME` và `ALIPAN_SNAPSHOT_CHECK_FOLDER_MODTIME`, giá trị mặc định xem [Chỉ mục mục cấu hình](/vi/configuration-reference).

# Nâng cấp và quay lại

Trước nâng cấp dừng máy sao lưu thư mục cấu hình đầy đủ nhất quán (`CONFIG_DIR`) và cơ sở dữ liệu, và giữ thông tin phiên bản gốc. Trước đối chiếu tài khoản, thư mục và lịch sử hiện có, rồi thêm tài khoản mới; chức năng nhiều phiên bản cần phiên bản đi kèm, riêng cập nhật trang không thể làm phần phụ trợ cũ lấy năng lực đó.

Phiên bản đơn phiên bản cũ không bảo đảm hiểu ID và tác vụ tài khoản mới thêm. Khi cần hạ cấp, trước dừng tiếp nhận và thực hiện tác vụ, xử lý sắp xếp đang tiến hành, rồi khôi phục sao lưu đầy đủ trước nâng cấp khớp; đừng sửa hàng loạt mọi ID tài khoản thành loại, cũng đừng chỉ khôi phục một danh sách lưu trữ. Quay lại cơ sở dữ liệu không hoàn tác sao chép, di chuyển hoặc xóa tập tin thật, vẫn cần đối chiếu kết quả tập tin.

# Vấn đề thường gặp

| Vấn đề | Trước kiểm tra |
| --- | --- |
| Duyệt được nhưng không ghi được | Quyền tài khoản, trạng thái chỉ đọc chia sẻ, không gian đích, năng lực phía máy chủ |
| Giám sát thư mục không phát hiện tập tin mới | Hỗ trợ sự kiện tập tin, phạm vi giám sát, chế độ tương thích và chu kỳ quét |
| Tải xuống từ xa hoàn thành nhưng sắp xếp không tìm thấy tập tin | Lưu trữ nguồn có thật đọc được không, ánh xạ trình tải có đúng không |
| Sắp xếp thành công nhưng trình phát không thấy | Truy cập tập tin của chính trình phát, thư mục kho và trạng thái quét |
| Sau khi ủy quyền hết hạn thao tác thất bại | Ủy quyền lại và lưu, kiểm tra lựa chọn tác vụ và thư mục mới cũ |

Tiếp tục đọc: [Thư mục và đường dẫn](/vi/directories), [Sắp xếp tập tin](/vi/reorganize), [Quy trình công việc](/vi/workflow).
