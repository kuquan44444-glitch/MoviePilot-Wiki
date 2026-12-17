---
title: Bắt đầu nhanh
description: Từ triển khai lần đầu đến khi một phim tự động tải xuống và vào thư viện
published: 1
date: 2026-12-17T07:57:47.000Z
tags: Nhập môn, V3, Tiếng Việt
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Trước hết xác định cần hoàn thành gì

MoviePilot phụ trách nhận diện, tìm kiếm, đăng ký theo dõi, điều phối tải xuống và sắp xếp tập tin; trình tải phụ trách lấy tập tin, máy chủ media phụ trách quét, hiển thị và phát. Lần đầu sử dụng, hãy dùng một phim điện ảnh đã biết hoặc một tập phim truyền hình để chạy hết quy trình, xác nhận đường dẫn đúng rồi mới mở rộng phạm vi.

| Tình huống | Tối thiểu cần chuẩn bị |
| --- | --- |
| Chỉ sắp xếp tập tin đã có | MoviePilot, thư mục nguồn và thư mục thư viện truy cập được, mạng lấy metadata dùng được |
| Tìm kiếm và tải tài nguyên trên trang nguồn | Chuẩn bị thêm trang nguồn dùng được, xác thực người dùng, trình tải |
| Tự động theo dõi tập mới và tránh tải trùng | Kết nối thêm máy chủ media, kiểm tra thư viện và quy tắc đăng ký theo dõi |
| Dùng AI, ổ đĩa đám mây hoặc thông báo từ xa | Sau khi quy trình cơ bản chạy ổn mới thêm theo nhu cầu, kiểm tra riêng từng phần |

# 1. Cài đặt và khởi tạo

1. Đọc [Chuẩn bị môi trường](/vi/ready), xác nhận thiết bị chạy MoviePilot truy cập được metadata, trang nguồn và tài nguyên phát hành.
2. Người dùng mới nên ưu tiên ví dụ Compose một container V3 trong [Hướng dẫn cài đặt](/vi/install); không dùng Docker thì xem [CLI tại máy](/vi/cli). SQLite và bộ nhớ đệm tích hợp đã đủ để bắt đầu, không cần dựng PostgreSQL, Redis trước.
3. Mở `http://địa-chỉ-máy-chủ:3000`. Web V3 khi khởi tạo lần đầu sẽ tạo tên người dùng quản trị, mật khẩu và API Key, sau đó đăng nhập. Đừng theo ảnh chụp cũ của V1, V2 mà tìm mật khẩu quản trị ngẫu nhiên trong nhật ký.
4. Nếu truy cập qua tên miền, HTTPS hoặc điện thoại, kiểm tra [lối vào truy cập](/vi/reverse-proxy) trước, rồi mới bật các tính năng phụ thuộc địa chỉ như gọi ngược thông báo (callback), khóa truy cập (passkey).

> Phiên bản cũ tiếp tục dùng thư mục cấu hình gốc. Đừng vì nâng cấp mà tạo một `/config` trống mới rồi tưởng dữ liệu bị mất, cũng đừng để hai phiên bản MoviePilot cùng ghi một cơ sở dữ liệu.
{.is-warning}

# 2. Sắp xếp thư mục cho rõ trước

Một ví dụ cùng ổ đĩa dễ kiểm tra sự cố:

```text
/media/
├── downloads/     Trình tải lưu tập tin
└── library/       Tập tin sau khi MoviePilot sắp xếp
    ├── movies/
    └── tv/
```

- Cả MoviePilot và trình tải đều ánh xạ cùng một thư mục máy chủ thành `/media`.
- Trong `Cài đặt → Thư mục`, trỏ thư mục tải xuống và thư mục thư viện lần lượt tới đường dẫn thực tế trên, chọn loại media, cách sắp xếp và cách giám sát.
- Khi cần tiếp tục seed, ưu tiên cân nhắc hard link hoặc sao chép; di chuyển sẽ thay đổi vị trí tập tin nguồn.
- Hard link yêu cầu cùng hệ thống tập tin và giữ gốc gắn kết chung trong container. Khác máy hoặc ổ đĩa đám mây thì đánh giá theo phương án sao chép trước.

Ví dụ đầy đủ cùng máy, trình tải từ xa và khác đường dẫn xem [Thư mục và đường dẫn](/vi/directories).

# 3. Kết nối trình tải và máy chủ media

1. Trong `Cài đặt → Kết nối → Trình tải` thêm trình tải, bật, chọn mục mặc định, kiểm tra kết nối.
2. Địa chỉ tải xuống điền **địa chỉ mà môi trường chạy MoviePilot truy cập được**. `localhost` trong container chỉ chính container đó, không phải máy chủ hay container khác.
3. Kiểm tra đường dẫn lưu của trình tải; đường dẫn không khớp thì cấu hình ánh xạ theo [Kết nối trình tải](/vi/downloaders). Ánh xạ chỉ chuyển đổi đường dẫn, không truyền tập tin từ xa về máy này.
4. Trong cài đặt kết nối thêm máy chủ media, chọn thư viện cần đồng bộ, xác nhận đọc được thư viện. Thư mục thư viện trong máy chủ media phải nhìn thấy đích sắp xếp.

Chỉ sắp xếp tập tin thì có thể bỏ qua trình tải trước; chưa triển khai máy chủ media thì có thể kiểm chứng tập tin đã ghi xuống đĩa trước, nhưng không thể dựa vào đó xác nhận khâu chống trùng thư viện và phát phim.

# 4. Hoàn thành xác thực trang nguồn và duy trì thông tin đăng nhập

Trong menu ảnh đại diện, mục `Xác thực người dùng`, chọn trang xác thực hiện được hỗ trợ và điền tham số theo hướng dẫn. Phạm vi trang xác thực dùng được lấy theo tài nguyên và giao diện hiện tại.

Sau đó trong quản lý trang nguồn, thêm trang dùng để tìm kiếm, đăng ký theo dõi, duy trì Cookie, API Key hoặc tham số khác trang đó cần, rồi kiểm tra kết nối. **Xác thực người dùng đạt** và **một trang nguồn nào đó tìm được, tải được** là hai kiểm tra khác nhau; một bên thành công không có nghĩa bên kia đã cấu hình xong.

Cách đồng bộ Cookie từ trình duyệt xem [Trang nguồn](/vi/site). Đừng dán Cookie, Passkey hoặc liên kết tải đầy đủ vào phản hồi công khai.

# 5. Thủ công hoàn thành một lần vào thư viện

1. Trong tìm kiếm media tìm mục tiêu, xác nhận năm, loại, nguồn và mùa/tập.
2. Mở tìm kiếm tài nguyên, chọn một tài nguyên dung lượng phù hợp, danh tính rõ ràng, bắt đầu tải.
3. Trong trình tải xác nhận tác vụ thật sự đã tạo, đường dẫn lưu đúng, chờ tải xong.
4. Xem lịch sử sắp xếp của MoviePilot. Khi cần, dùng sắp xếp thủ công và xem trước trong quản lý tập tin để kiểm chứng thư mục đích, cách đặt tên và chính sách ghi đè trước.
5. Trong hệ thống tập tin xác nhận tập tin đích, rồi xác nhận máy chủ media đã quét và xuất hiện mục tương ứng.

Năm bước này kiểm chứng các khâu khác nhau. "Gửi tải thành công" không phải tải xong, "sắp xếp đã xếp hàng" không phải đã vào thư viện, "sắp xếp thành công" cũng không có nghĩa máy chủ media đã quét xong.

# 6. Rồi mới bật tự động hóa

| Hiệu quả cần | Tiếp theo cấu hình | Cách xác nhận |
| --- | --- | --- |
| Tải xong thì sắp xếp | Giám sát trình tải của thư mục, hoặc giám sát thư mục phù hợp | Một lần tải xong xuất hiện bản ghi sắp xếp thành công |
| Liên tục theo dõi tập mới, bổ sung tập thiếu | [Đăng ký theo dõi](/vi/subscribe) và quy tắc lọc | Xem tiến độ đăng ký, hoạt động làm mới và bản ghi tải |
| Chia thư mục theo phim điện ảnh, phim truyền hình, âm nhạc | [Phân loại tự động](/vi/classification) | Xem trước phân loại và kiểm tra thư mục đích |
| Nhận tin nhắn sau khi tải, vào thư viện | [Thông báo](/vi/notification) | Cả tin kiểm tra và tin nghiệp vụ thật đều nhận được |
| Nhiều hành động chạy theo thứ tự | [Quy trình](/vi/workflow) | Chạy thủ công một quy trình phạm vi nhỏ trước |
| Quản lý bằng điện thoại và thông tin màn hình chính | [iOS và PWA](/vi/mobile) | Kiểm tra riêng kết nối máy thật, quyền và thông báo |

# Danh sách nghiệm thu lần đầu

- Thư mục cấu hình, tập tin media, dữ liệu trình tải đều có vị trí lưu bền vững.
- Khởi động lại vẫn đăng nhập được, cài đặt thư mục, trang nguồn, kết nối vẫn còn.
- Danh tính media, năm và mùa/tập nhận diện đúng.
- Đường dẫn trình tải và MoviePilot dùng cho cùng một tập tin đối ứng được với nhau.
- Chế độ sắp xếp phù hợp nhu cầu seed, không dùng nhầm di chuyển hoặc ghi đè.
- Đã làm ít nhất một lần [sao lưu và kiểm tra cơ sở dữ liệu](/vi/backup).

Gặp vấn đề thì từ [Xử lý sự cố](/vi/troubleshooting) kiểm tra theo khâu bị lỗi, giữ nhật ký và bản ghi trước, rồi mới điều chỉnh cấu hình.
