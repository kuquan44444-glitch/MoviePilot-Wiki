---
title: Âm nhạc
description: Tìm kiếm, đăng ký theo dõi, tải xuống, sắp xếp bài hát và album V3, lời bài hát và kết nối thư viện media
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Âm nhạc, V3, Tiếng Việt
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Phạm vi hỗ trợ

V3 kết nối âm nhạc vào quy trình tìm kiếm, đăng ký theo dõi, tải xuống, sắp xếp và máy chủ media hiện có. Có thể tìm kiếm bài hát hoặc album, chọn tài nguyên trang nguồn tải xuống, sắp xếp tập tin âm thanh và bổ sung thẻ, bìa cùng lời bài hát.

MoviePilot không cung cấp trình phát âm nhạc độc lập, quản lý danh sách phát hoặc một bộ thư viện âm nhạc tại máy khác. Kết quả sắp xếp giao cho Navidrome hoặc máy chủ media khác hỗ trợ âm nhạc quét và phát; năng lực dùng được của mỗi nguồn và dịch vụ lấy phiên bản hiện tại làm chuẩn.

# Bật hoặc tắt âm nhạc

Chức năng âm nhạc mặc định bật. Duy trì công tắc "Chức năng âm nhạc" trong **Cài đặt → Cài đặt nâng cao → Media** của trang web, tương ứng mục cấu hình `MUSIC_ENABLE`.

Sau khi tắt, trang web và App gốc hỗ trợ công tắc này ẩn khám phá, tìm kiếm, đăng ký theo dõi, thư viện media âm nhạc và cài đặt liên quan âm nhạc. Phần phụ trợ dừng nghiệp vụ âm nhạc, tác vụ nền và dịch vụ, mặc định cũng dừng truy cập trang nguồn thuần âm nhạc; chức năng phim ảnh tiếp tục dùng. Khi nhóm mô-đun media trong cài đặt nâng cao không có mô-đun hiển thị được, tiêu đề cả nhóm cũng sẽ ẩn, công tắc tổng âm nhạc vẫn có thể dùng bật lại.

Nếu chỉ muốn tạm dừng nghiệp vụ âm nhạc, đồng thời tiếp tục điểm danh trang nguồn âm nhạc, làm mới trạng thái tài khoản, có thể trong cùng trang sau khi tắt âm nhạc bật **Giữ truy cập trang nguồn sau khi tắt âm nhạc**, tương ứng `MUSIC_SITE_ACCESS_ENABLE=true`. Tùy chọn này mặc định tắt, sau khi lưu lập tức có hiệu lực, không bật tìm kiếm, đăng ký theo dõi, tải xuống, sắp xếp âm nhạc hoặc đồng bộ thư viện âm nhạc; cần phần phụ trợ hỗ trợ cấu hình này, phần phụ trợ cũ không hiển thị tùy chọn đó.

Tắt không xóa đăng ký theo dõi âm nhạc, thư mục, thông tin xác thực máy chủ media hoặc cấu hình âm nhạc khác hiện có. Sau khi bật lại, chức năng liên quan khôi phục theo cấu hình gốc. App dùng cùng công tắc phía máy chủ; khi phần phụ trợ bản cũ chưa phát xuống mục này giữ mặc định bật.

# Chuẩn bị trước khi bắt đầu

1. Trong cài đặt thư mục thêm nguồn và thư mục thư viện media áp dụng cho âm nhạc, tránh dùng nhầm quy tắc phim lẻ hoặc phim bộ.
2. Xác nhận nguồn metadata, bìa và lời bài hát âm nhạc truy cập được trong mạng MoviePilot.
3. Khi cần tải xuống, xác nhận trang nguồn có phân loại âm nhạc hoặc lối vào chuyên dụng, và duy trì thông tin xác thực có hiệu lực. Trang nguồn thuần âm nhạc cần thêm thủ công, CookieCloud không tự động kết nối; khi âm nhạc tắt chỉ sau khi giữ truy cập trang nguồn mới duy trì trang nguồn âm nhạc đang hoạt động đã kết nối, không bật lại trang nguồn đã dừng.
4. Khi cần kiểm tra trùng và chuyển phát, kết nối máy chủ media hỗ trợ âm nhạc.

Có thể trước bắt đầu từ sắp xếp thủ công tập tin âm thanh hiện có, không cần trước bật đăng ký theo dõi âm nhạc.

# Tìm kiếm, tải xuống và đăng ký theo dõi

Trong trang tìm kiếm chọn lối vào liên quan âm nhạc, đối chiếu kết quả là **bài hát** hay **album**, rồi xem nghệ sĩ, album, thông tin phát hành và tài nguyên. Cùng tên có thể có người hát khác nhau, bản thu lại, bản đĩa đơn và bản album, không thể chỉ dựa tiêu đề phán đoán.

Đăng ký theo dõi âm nhạc có thể đặt riêng [trang nguồn đăng ký theo dõi](/vi/subscribe), không ảnh hưởng lẫn nhau với tìm kiếm âm nhạc và đăng ký theo dõi phim ảnh. Sau khi tạo đăng ký theo dõi bài hát hoặc album, kiểm tra mục tiêu và tiến độ của trang đăng ký theo dõi; nâng cấp bản tốt hơn còn cần đặt quy tắc phân biệt được chất lượng âm thanh và chiến lược ghi đè phù hợp.

Tài nguyên tìm kiếm trực tiếp của trang nguồn là ứng viên, không tương đương đã hoàn thành khớp danh tính âm nhạc. Loại tài nguyên, phạm vi bài hát và tính đầy đủ album đều ảnh hưởng xử lý tiếp theo.

# Sắp xếp và xem trước

1. Trong quản lý tập tin chọn một âm thanh hoặc thư mục nhỏ, vào sắp xếp thủ công.
2. Đối chiếu nghệ sĩ, bài hát, album, số bài và số đĩa nhận diện được; khi cần chọn rõ danh tính âm nhạc.
3. Nếu giao diện cung cấp lựa chọn thư mục cuối cùng, xác nhận đó là thư mục đầu ra âm nhạc lần này, và phù hợp lưu trữ đích cùng quyền dự kiến.
4. Trước xem trước đường dẫn đích và tên tập tin, xác nhận rồi thực hiện thực tế.
5. Quét trong máy chủ media, kiểm tra gộp album, thứ tự bài và phát.

Ghi thẻ và bìa âm nhạc của MoviePilot hiện tại sẽ bảo vệ nguồn liên kết: khi có sửa đổi thực tế trước ghi bản sao độc lập, rồi thay đích thư viện media; âm thanh nguồn giữ không đổi, đích vì vậy có thể chiếm không gian độc lập. Khi không thay đổi giữ liên kết gốc. Phần mềm khác trực tiếp viết lại nội dung liên kết cứng vẫn ảnh hưởng tập tin nguồn, không thể mở rộng bảo vệ này tới mọi phần mềm bên ngoài. Quy trình chi tiết xem [Sắp xếp tập tin](/vi/reorganize).

# Bìa, lời bài hát và thông tin âm thanh

| Mục | Cài đặt liên quan hoặc kiểm tra |
| --- | --- |
| Mạng bìa | `MUSIC_COVER_PROXY`, và tính tới được của nguồn bìa |
| Bìa cùng thư mục | `MUSIC_LOCAL_COVER_ENABLE`, `MUSIC_COVER_FILE_PATTERNS` |
| Thông tin CUE | `MUSIC_CUE_ENABLE`; CUE liên quan sai có thể ảnh hưởng nhận diện chia track |
| Giản thể hóa metadata tiêu chuẩn | `MUSIC_METADATA_TO_SIMPLIFIED` |
| Giản thể hóa nội dung lời bài hát | `MUSIC_LYRICS_TO_SIMPLIFIED`, độc lập với công tắc metadata |
| Ưu tiên phát hành | `MUSIC_RELEASE_REGION_PRIORITY`, `MUSIC_RELEASE_SCRIPT_PRIORITY` |
| Lời bài hát trực tuyến | `LRCLIB_BASE_URL`, `AMLL_BASE_URL` và plugin lời bài hát đã cài |

Giá trị mặc định và giải thích xem [Chỉ mục mục cấu hình](/vi/configuration-reference). Lời bài hát, bìa thiếu không nhất định có nghĩa nhận diện âm thanh thất bại, nên kiểm tra riêng nguồn và nhật ký.

Công tắc CUE biểu thị có đọc thông tin liên quan hay không, không nên dựa vào đó cho rằng mọi định dạng nguyên track đều tự động chia thành bài hát độc lập. Lấy xem trước sắp xếp, định dạng âm thanh hỗ trợ và kết quả thực tế làm chuẩn.

# Tin nhắn từ xa

Khi chưa bật trợ lý thông minh, kênh tin nhắn đã kết nối và được ủy quyền có thể dùng lệnh âm nhạc, ví dụ (gửi nguyên văn tiếng Trung):

```text
音乐 搜索 周杰伦 晴天
音乐 下载 周杰伦 晴天
音乐 订阅 周杰伦 晴天
音乐 洗版 周杰伦 晴天
```

Theo số thứ tự hoặc nút trong trả lời tiếp tục chọn bài hát, album và tài nguyên. Sau khi bật trợ lý thông minh, cũng có thể dùng ngôn ngữ tự nhiên, nhưng tải xuống và sắp xếp vẫn cần tuân thủ quyền tài khoản và cấu hình thực tế.

# Vấn đề thường gặp

| Hiện tượng | Hướng kiểm tra |
| --- | --- |
| Tìm được bài hát nhưng không có tài nguyên trang nguồn | Phân loại âm nhạc trang nguồn, từ khóa, thông tin xác thực và hỗ trợ chỉ mục |
| Sai album, sai nghệ sĩ | Thẻ âm thanh, tên tập tin, danh tính nguồn, lần phát hành và CUE |
| Sắp xếp album không đầy đủ | Bài hát tài nguyên chứa, hậu tố hỗ trợ, số bài, nhận diện và bản ghi thất bại |
| Bìa hoặc lời bài hát không ghi vào | Kiểm tra riêng công tắc, mạng nguồn và định dạng tập tin hiện tại |
| Thư viện âm nhạc không cập nhật | Đường dẫn đích, phạm vi thư viện âm nhạc máy chủ, quét và đồng bộ tồn kho |

Tiếp tục đọc: [Tìm kiếm](/vi/search), [Đăng ký theo dõi](/vi/subscribe), [Sắp xếp tập tin](/vi/reorganize), [Máy chủ media](/vi/mediaserver).
