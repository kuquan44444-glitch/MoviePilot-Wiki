---
title: Thư mục và đường dẫn
description: Thư mục tải, đích sắp xếp, gắn container, ánh xạ đường dẫn từ xa và hard link
published: 1
date: 2026-12-17T08:40:00.000Z
tags: Thư mục, Tải xuống, Sắp xếp, Tiếng Việt
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Trước hết phân biệt ba loại đường dẫn

| Đường dẫn | Ai dùng | Công dụng |
| --- | --- | --- |
| Đường dẫn máy chủ | Hệ thống tập tin NAS, Linux, macOS | Vị trí lưu trữ thật, ví dụ `/mnt/media` |
| Đường dẫn trình tải | qBittorrent, Transmission, rTorrent | Vị trí lưu tác vụ, ví dụ `/downloads` |
| Đường dẫn lưu trữ MoviePilot | Container MoviePilot hoặc tiến trình tại máy | Đọc tập tin nguồn và ghi thư viện media, ví dụ `/media/downloads` |

Ánh xạ container `thư mục máy chủ:thư mục container` quyết định tiến trình thấy được gì. Đường dẫn tại máy trong cài đặt MoviePilot nên điền theo **góc nhìn bên trong MoviePilot**; đường dẫn trình tải thực tế nhận phải phù hợp góc nhìn trình tải. Hai bên khác nhau, có thể qua ánh xạ đường dẫn trình tải lập quan hệ tương ứng.

# Gắn cùng máy khuyến nghị

Giả sử thư mục thật của máy chủ như sau:

```text
/mnt/media/downloads
/mnt/media/library/movies
/mnt/media/library/tv
```

Để MoviePilot và trình tải đều gắn cùng một thư mục gốc chung:

```yaml
# Thêm riêng vào cấu hình dịch vụ của MoviePilot và trình tải
volumes:
  - /mnt/media:/media
```

Hai bên đều dùng `/media/downloads` làm vị trí tải, đích thư viện media của MoviePilot dùng `/media/library/movies`, `/media/library/tv`. Cấu hình loại này thường không cần ánh xạ đường dẫn thêm.

> Thư mục chung chỉ là điều kiện tầng đường dẫn. Hard link còn yêu cầu tập tin nguồn và thư mục đích cùng một hệ thống tập tin, và người dùng chạy có quyền; đĩa khác nhau, bể lưu trữ khác nhau, giao thức chia sẻ hoặc điểm gắn khác nhau không thể chỉ dựa viết lại đường dẫn giải quyết.
{.is-warning}

# Ánh xạ khi đường dẫn không nhất quán

Giả sử trong trình tải cùng một tập tin là `/downloads/Example.mkv`, trong MoviePilot là `/media/downloads/Example.mkv`:

| Trường trong cấu hình trình tải | Giá trị điền |
| --- | --- |
| Đường dẫn lưu trữ | `/media/downloads` |
| Đường dẫn tải | `/downloads` |

Điền trong `Cài đặt → Kết nối → Trình tải → Ánh xạ đường dẫn`. MoviePilot qua đó chuyển đổi giữa đường dẫn lưu trữ và đường dẫn trình tải, tiền tố hậu tố nên chỉ cùng một lô tập tin.

Khi kiểm tra chọn một tập tin hoàn thành thật: đường dẫn trình tải trả về sau chuyển đổi, phải tìm được tập tin đó trong quản lý tập tin của MoviePilot, chứ không chỉ thấy một thư mục trống cùng tên. Nhiều ánh xạ nên mỗi cái bao phủ phạm vi thư mục rõ ràng, tránh xung đột lẫn nhau.

# Trình tải từ xa

Khi trình tải không cùng một máy với MoviePilot, còn cần để MoviePilot truy cập được tập tin của nó:

1. Giữa hai thiết bị cung cấp lưu trữ chia sẻ, hoặc cấu hình lưu trữ từ xa MoviePilot đã hỗ trợ.
2. Trong MoviePilot kiểm chứng thư mục nguồn liệt kê được, đọc được tập tin.
3. Rồi cấu hình cho trình tải ánh xạ từ lưu trữ nguồn tới đường dẫn lưu tải.
4. Dùng một tập tin nhỏ kiểm chứng sắp xếp vào thư viện media, xác nhận cách truyền thực tế, thời gian tốn và quyền.

Ánh xạ đường dẫn không gắn chia sẻ, không đồng bộ tập tin, cũng không để hai máy có năng lực hard link xuyên máy. Tình huống cần đọc ghi qua mạng xem [Lưu trữ và quản lý tập tin](/vi/storage).

# Cấu hình thư mục chọn thế nào

Cấu hình thư mục có thể đồng thời gồm thư mục tải, loại media, phân loại cố định, cách theo dõi, cách sắp xếp, chế độ ghi đè, lưu trữ thư viện media và thư mục thư viện media.

Khi dùng nhiều tài khoản cùng loại, lưu trữ nguồn và lưu trữ thư viện media chọn riêng tài khoản cụ thể, sau đó dùng bộ chọn thư mục định vị đường dẫn. Cùng đường dẫn không đại diện cùng tài khoản; giữa các phiên bản khác nhau không thể dùng hard link hoặc liên kết mềm, cũng không thể xử lý theo di chuyển cùng đĩa. Tham chiếu loại trong thư mục cũ tiếp tục chỉ phiên bản đầu tiên, khi sửa cấu hình mới sẽ giữ danh tính tài khoản đã chọn. Trước khi sắp xếp lại lưu trữ nên kiểm tra thư mục cũ, ứng dụng khách và plugin phụ thuộc mục đầu tiên.

ID phiên bản do hệ thống bảo trì, đừng thủ công thay thành tên hiển thị hoặc theo loại viết lại hàng loạt. Giữ ánh xạ đường dẫn trình tải đã có, chỉ khi vị trí tải thực tế thay đổi mới điều chỉnh.

- Nhiều thư mục phù hợp điều kiện xử lý theo độ ưu tiên, giá trị nhỏ hơn ưu tiên; đặt quy tắc phạm vi rõ ràng trước quy tắc dự phòng dùng chung.
- Khi phim, phim truyền hình, âm nhạc cấu hình riêng, trước hết kiểm tra loại media có nhất quán kết quả nhận diện không.
- Phân loại cố định tham chiếu phân loại trong [chính sách phân loại tự động](/vi/classification) hiện tại; xuất hiện nhắc nhở hết hiệu lực hoặc không khớp, nên chọn lại phân loại hiệu lực rồi lưu.
- "Phân loại theo loại" và "Phân loại theo hạng mục" sẽ thêm đường dẫn tương ứng dưới thư mục gốc. Đừng trong đường dẫn gốc và công tắc thư mục con thêm lặp lại cùng một tầng.
- "Danh mục/nhãn" của trình tải dùng cho quản lý tác vụ tải, không bằng hạng mục media của MoviePilot.

Trước cấu hình phức tạp trước hết lập phim, phim truyền hình mỗi loại một thư mục chạy được, rồi dần tách anime, lưu trữ khác nhau và thư mục âm nhạc.

# Chọn cách sắp xếp

| Cách | Tập tin nguồn | Dung lượng và điều kiện | Tình huống áp dụng |
| --- | --- | --- | --- |
| Di chuyển | Sau thành công rời vị trí gốc | Không thích hợp tác vụ vẫn phụ thuộc đường dẫn gốc seed | Không cần giữ tập tin nguồn |
| Sao chép | Giữ lại | Thường chiếm thêm một phần dung lượng tập tin | Xuyên đĩa, xuyên thiết bị hoặc muốn giữ độc lập |
| Hard link | Giữ lại | Cùng một hệ thống tập tin; chia sẻ cùng nội dung tập tin | Giữ vị trí tải tiếp tục seed |
| Liên kết mềm | Giữ lại | Đích tham chiếu đường dẫn nguồn, trình phát cũng phải phân giải được | Tình huống hiểu rõ đường dẫn và vòng đời |
| Reflink | Giữ lại | Cần hệ thống tập tin và lưu trữ thực tế hỗ trợ | Lưu trữ tại máy muốn sao chép khi ghi |

Hai tên của hard link chỉ cùng một nội dung, trực tiếp viết lại nội dung một tập tin sẽ ảnh hưởng tập tin kia; xóa một tên không tự động xóa tên kia. Đừng hiểu hard link thành hai bản sao lưu độc lập.

# Theo dõi và quyền

- Theo dõi trình tải thích hợp "sau khi tải xong sắp xếp"; theo dõi thư mục thích hợp nguồn thay đổi như sao chép bên ngoài, đặt thủ công vào.
- Theo dõi sự kiện tại máy phụ thuộc sự kiện hệ thống tập tin. Khi sự kiện gắn SMB, NFS hoặc ổ đĩa đám mây không đầy đủ, rồi đánh giá chế độ tương thích, chú ý tải quét.
- `PUID`, `PGID`, quyền thư mục chia sẻ và ACL NAS đều có thể ảnh hưởng đọc ghi. Nên đối chiếu dưới danh tính chạy MoviePilot, không lấy quản trị viên máy chủ mở được tập tin làm căn cứ duy nhất.
- Tránh theo dõi lặp lại trên thư mục lồng nhau, cũng tránh lấy đích sắp xếp lại làm nguồn mới xử lý lặp lại.

# Nghiệm thu thế nào

Trong quản lý tập tin tìm một mẫu, vào sắp xếp thủ công, trước hết xem đường dẫn nguồn, đường dẫn đích, danh tính media và tên tập tin trong xem trước. Sau xác nhận sắp xếp thực tế, rồi kiểm tra riêng tập tin nguồn, tập tin đích, lịch sử sắp xếp và quét máy chủ media.

Xem trước kiểm chứng là kế hoạch; thay đổi quyền, sự cố mạng, dung lượng đĩa hoặc đích cùng tên đều có thể ảnh hưởng thực thi thực tế. Hướng dẫn đầy đủ xem [Sắp xếp tập tin](/vi/reorganize).
