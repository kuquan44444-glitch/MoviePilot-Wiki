---
title: Tải xuống
description: Thư mục tải và tải thủ công
published: 1
date: 2026-12-17T08:40:00.000Z
tags: Tải xuống, Tiếng Việt
editor: markdown
dateCreated: 2024-05-30T09:48:22.298Z
---

# Thư mục tải

Thêm cấu hình thư mục tải trong `Cài đặt`. Nếu bạn dùng môi trường docker triển khai, thư mục gốc tương ứng thư mục tải cần ánh xạ vào container, nếu không tập tin tải sẽ lưu vào trong container dẫn đến container bất thường.

Đường dẫn tải nên tương ứng góc nhìn thực tế của trình tải; cùng máy ưu tiên dùng đường dẫn nhất quán, không nhất quán hoặc trình tải từ xa qua ánh xạ đường dẫn chuyển đổi. Ánh xạ không phụ trách gắn hoặc truyền tập tin, ví dụ đầy đủ xem [Thư mục và đường dẫn](/vi/directories), [Kết nối trình tải](/vi/downloaders).

Xem thêm chương hỗ trợ nhiều thư mục và phân loại tại [Nâng cao](/vi/advanced).

# Tải thủ công
- Trong hộp thoại tải V3 có thể chọn trình tải hiện dùng được và thư mục lưu đã cấu hình, mục mặc định do ngữ cảnh nghiệp vụ và cấu hình thư mục quyết định.
- Tùy chọn nâng cao có thể đối chiếu loại media, nguồn và ID trong nguồn; đừng dùng lẫn ID số của các nguồn khác nhau. Âm nhạc còn cần phân biệt bài hát và album.
- Khi ứng viên thư mục không đủ hoặc không có thư mục phù hợp phạm vi, trước hết tới cài đặt thư mục sửa, đừng vì gửi thành công mà tùy tiện điền đường dẫn trình tải không truy cập được.
- Sau khi gửi trước hết xem tác vụ và đường dẫn trong trình tải, rồi xem lịch sử sắp xếp sau khi hoàn thành; yêu cầu được chấp nhận không bằng đã tải hoặc đã vào thư viện.

## Tải âm nhạc V3

Tải âm nhạc V3 dùng lại trình tải hiện có và quy trình tác vụ tải: trong kết quả tìm âm nhạc chọn tài nguyên trang nguồn rồi gửi tải, sau khi tải xong quy trình sắp xếp tập tin nhận diện âm thanh và sắp xếp theo quy tắc thư mục âm nhạc.

Tải âm nhạc không tạo thư viện âm nhạc tích hợp của MoviePilot. Vui lòng trước hết trong `Cài đặt -> Thư mục` cấu hình thư mục đích âm nhạc, và xác nhận đường dẫn trình tải nhất quán với ánh xạ thư mục của MoviePilot; tập tin sau sắp xếp do máy chủ media bên ngoài phụ trách quét và phát.


# Tải từ xa

Sau khi kênh tin nhắn kết nối và lấy được ủy quyền kênh tương ứng, có thể qua ứng dụng khách tin nhắn hoặc trợ lý thông minh có kiểm soát tìm kiếm và tải xuống. Ranh giới xin, phê duyệt, thành viên thường và quản trị viên của V3 hiện tại xem [Người dùng và bảo mật](/vi/security). Khi chưa bật trợ lý thông minh, cũng có thể dùng định dạng sau khởi tạo tương tác âm nhạc (lệnh giữ nguyên tiếng Trung):

- `音乐 搜索 周杰伦 晴天` (âm nhạc tìm kiếm Châu Kiệt Luân Ngày nắng) hoặc `搜歌 周杰伦 晴天` (tìm bài hát): sau khi chọn bài đơn hoặc album tìm tài nguyên trang nguồn tương ứng.
- `音乐 下载 周杰伦 晴天` (âm nhạc tải xuống): ngay cả khi âm nhạc đã trong thư viện media, cũng có thể chọn kết quả âm nhạc tiếp tục tìm tài nguyên.

Ứng viên âm nhạc sẽ ghi rõ bài đơn hay album, nghệ sĩ và thông tin album; theo nhắc nhở trả lời số thứ tự, hoặc dùng nút kênh cung cấp tiếp tục chọn.

Phiên bản V1 qua bảo trì biến `AUTO_DOWNLOAD_USER` đặt khi tìm từ xa là tự động chọn tốt nhất tải xuống hay gửi danh sách tài nguyên để người dùng chọn, phiên bản V2 có thể trực tiếp trong giao diện chỉnh cài đặt.

Nếu đồng thời đã bật trợ lý thông minh, các lối vào tin nhắn này còn có thể tiếp tục đảm nhận năng lực tương tác từ xa của trợ lý thông minh, ví dụ gửi văn bản, hình ảnh, tập tin hoặc tin nhắn thoại phân tích thêm vấn đề. Xem [Thông báo](/vi/notification) và [Trợ lý thông minh](/vi/agent).

# Điều chỉnh tác vụ tải

Cài đặt tác vụ của V3 theo năng lực trình tải cung cấp tùy chọn như nhãn, Tracker, đường dẫn lưu, danh mục và giới hạn tốc độ; trình tải khác nhau hỗ trợ mục khác nhau. Sau khi sửa kiểm tra kết quả từng mục và trạng thái trình tải thực tế. Di chuyển đường dẫn lưu liên quan tập tin thật, trước thao tác xác nhận phụ thuộc seed và sắp xếp; khi xóa phân biệt chỉ xóa tác vụ với đồng thời xóa tập tin.

Tải thất bại nên trước hết kiểm tra quyền tải của trang nguồn, liên kết tải, kết nối trình tải, thư mục và dung lượng đĩa, không gửi lặp lại để che giấu thất bại. Xem [Xử lý sự cố](/vi/troubleshooting).
