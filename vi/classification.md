---
title: Phân loại tự động
description: Danh mục phân loại, quy tắc, xem trước, phân tích ảnh hưởng và phát hành phiên bản V3
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Phân loại, Thư mục, V3, Tiếng Việt
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Phân loại giải quyết vấn đề gì

Phân loại tự động theo thông tin media nhận diện được, quyết định đường dẫn thể loại dùng khi tải xuống hoặc sắp xếp. Nó và lọc tài nguyên, nhãn trình tải, đổi tên tập tin là cài đặt khác nhau:

| Cài đặt | Quyết định gì |
| --- | --- |
| Quy tắc lọc và độ ưu tiên | Tài nguyên nào cho phép tải xuống, chất lượng nào ưu tiên hơn |
| Chiến lược phân loại tự động | Media thuộc thể loại nào và đường dẫn thư mục của nó |
| Cấu hình thư mục | Khớp quy tắc nguồn và đích nào, có thêm thư mục loại/thể loại không |
| Mẫu đổi tên | Tên cuối cùng của tập tin media và thư mục |

V3 trong cài đặt thư mục cung cấp lối vào quản lý `Chiến lược phân loại tự động`, dùng quy trình phân loại, quy tắc và phát hành duy trì. Cách sửa từng dòng `category.yaml` bản cũ xem giải thích lịch sử trong [Nâng cao](/vi/advanced), không nên làm cách cấu hình duy nhất của giao diện hiện tại.

# Trước tạo phân loại, rồi đặt quy tắc

1. Mở `Cài đặt → Thư mục → Chiến lược phân loại tự động`.
2. Trong phân loại duy trì tên, loại media và đường dẫn tương đối, ví dụ "Phim hoạt hình" dưới phim lẻ.
3. Trong quy tắc chọn điều kiện và phân loại đích, đặt quy tắc cụ thể hơn phía trước.
4. Đặt phân loại dự phòng hợp lý cho phim lẻ, phim bộ, âm nhạc không trúng quy tắc.
5. Vào quy trình xem trước và kiểm tra, xác nhận rồi phát hành.

Quy tắc theo thứ tự lấy kết quả khớp đầu tiên. Đừng đặt một quy tắc chung luôn khớp được trước mọi quy tắc đặc biệt.

# Điều kiện và khác biệt nguồn

Trường tùy chọn do danh mục trường hiện tại quyết định, gồm loại media, năm, ngôn ngữ, quốc gia khu vực, loại, thông tin sản xuất hoặc phát sóng, và thông tin liên quan âm nhạc v.v. Plugin còn có thể mở rộng trường và nguồn.

Nguồn nhận diện khác nhau sự thật cung cấp được khác nhau. Nếu quy tắc phụ thuộc trường nguồn nào đó không có, không thể hiểu "không có dữ liệu" thành rõ ràng "không thuộc loại đó". Xem gợi ý hỗ trợ nguồn của giao diện, khi cần điều chỉnh quy tắc hoặc dùng chế độ bổ sung thông tin thiếu.

Bổ sung thông tin thiếu sẽ tăng truy vấn bên ngoài, không bảo đảm mỗi media đều lấy được kết quả bổ sung. Trước dùng mẫu thật kiểm chứng, rồi quyết định có bật không.

# Xem trước, phân tích ảnh hưởng và phát hành

| Giai đoạn | Xem gì | Không làm gì |
| --- | --- | --- |
| Xem trước kết quả | Media đã chọn trúng quy tắc nào, xếp vào thể loại nào | Không sắp xếp tập tin |
| Kiểm chứng quy tắc | Điều kiện, trường, phân loại đích và cấu trúc có hiệu lực không | Không chứng minh mọi media thực tế đều phù hợp dự kiến |
| Phân tích ảnh hưởng | Khác biệt mẫu lịch sử gần đây dưới chiến lược mới cũ | Không bằng hoàn thành kiểm tra với mọi tập tin kho |
| Phát hành phiên bản mới | Lấy bản nháp đã xét duyệt làm chiến lược hoạt động | Không tự động di chuyển thư viện media hiện có |

Trước phát hành, kiểm chứng và phân tích ảnh hưởng đều cần tương ứng bản nháp hiện tại; sau khi sửa bản nháp thực hiện lại. Khi mẫu không đủ, thông tin không đầy đủ hoặc kết quả không xác định được, trước bổ sung kiểm chứng xem trước, đừng chỉ xem "số lượng thay đổi bằng không".

Khi nhiều người đồng thời điều chỉnh, nếu xuất hiện xung đột phiên bản, xin đọc lại chiến lược hiện tại, xét duyệt khác biệt rồi phát hành, tránh ghi đè sửa đổi của người khác.

# Phối hợp với cài đặt thư mục

- Đường dẫn phân loại tự động chỉ khi thư mục tương ứng bật tùy chọn như "Phân loại theo thể loại" mới thêm vào thư mục đích.
- Thư mục có thể liên kết phân loại cố định, dùng ID phân loại ổn định; đường dẫn hiển thị chỉ là kết quả đọc được.
- Sau khi phân loại dừng dùng, xóa, loại media thay đổi, tham chiếu thư mục hiện có có thể mất hiệu lực. Theo gợi ý giao diện chọn lại, đừng chỉ sửa tên hiển thị vòng qua kiểm chứng.
- Sửa đường dẫn phân loại ảnh hưởng tác vụ tiếp theo; tập tin đã tải xuống, sắp xếp không vì vậy tự động di chuyển toàn bộ.

Ví dụ thư mục gốc đích đã là `/media/library/movies`, thì trước xác nhận chiến lược và công tắc thư mục con loại có còn thêm "Phim lẻ" không, tránh xuất hiện cấp trùng lặp.

# Quay lại và di chuyển

Lịch sử chiến lược có thể dùng xét duyệt và quay lại phiên bản đã phát hành; quay lại chiến lược không bằng quay lại hệ thống tập tin. Nếu đã theo đường dẫn mới sắp xếp tập tin, nên riêng lên kế hoạch điều chỉnh tập tin và trước xem trước.

Sau khi nâng cấp từ bản cũ, trước kiểm tra phân loại di chuyển tự động và tham chiếu thư mục. Khi đường dẫn cũ tồn tại mơ hồ, không tìm thấy thể loại hoặc loại không nhất quán, cần xác nhận thủ công; đừng đồng thời duy trì nhiều bộ quy tắc YAML và giao diện xung đột lẫn nhau.

Thực hiện và hợp đồng trường xem [API phân loại](https://github.com/jxxghp/MoviePilot/blob/v3/app/api/endpoints/classification.py) và [Mô hình phân loại](https://github.com/jxxghp/MoviePilot/blob/v3/app/schemas/category.py).
