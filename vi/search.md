---
title: Tìm kiếm
description: Cách tìm thông tin media và tài nguyên
published: 1
date: 2026-12-17T08:40:00.000Z
tags: Tìm kiếm, Tiếng Việt
editor: markdown
dateCreated: 2024-05-30T09:50:20.987Z
---

# Tìm thông tin media

Trang quản lý WEB bấm biểu tượng tìm kiếm hoặc nhấn `ctrl+K`/`command+k` bật cửa sổ tìm kiếm tổng hợp, nhập từ khóa xong có thể chọn tìm thông tin media hoặc nhân vật.

`Cài đặt -> Tìm kiếm -> Nguồn dữ liệu media` có thể đặt nguồn thông tin media hiển thị khi tìm kiếm, và sắp xếp theo thứ tự trước sau khi chọn trong cài đặt.

# Tìm tài nguyên

1. Qua `Cài đặt -> Tìm kiếm -> Trang nguồn tìm kiếm` đặt phạm vi trang nguồn dùng cho tìm kiếm phim/truyền hình và phụ đề, chọn càng nhiều trang tìm càng chậm.

2. Qua `Cài đặt -> Tìm kiếm -> Quy tắc lọc` đặt toàn cục loại tài nguyên cần lọc, tránh tìm thấy dữ liệu không muốn. Ví dụ tôi không có thiết bị phát Dolby, thì trong `Quy tắc lọc mặc định` có thể đặt loại trừ: `Dolby[\s.]+Vision|DOVI|[\s.]+DV[\s.]+|杜比视界`, như vậy trong mọi tình huống tìm kiếm đều không xuất hiện tài nguyên Dolby Vision. Có thể phối hợp dùng với độ ưu tiên tìm kiếm.

3. V3 ưu tiên dùng trang kết quả tìm kiếm dạng luồng: sau khi tìm kiếm bắt đầu, trang sẽ liên tục hiển thị tiến độ tìm kiếm, từ khóa hiện tại và xem trước kết quả theo thời gian thực, chứ không phải cả trang trắng chờ toàn bộ trang nguồn trả về.

## Tìm kiếm âm nhạc

V3 trong tìm kiếm tổng hợp thêm lối vào "Âm nhạc", hỗ trợ tìm metadata MusicBrainz theo bài hát, album hoặc nghệ sĩ. Sau khi chọn kết quả âm nhạc, có thể tiếp tục tìm tài nguyên trang nguồn, gửi tải xuống hoặc tạo đăng ký theo dõi âm nhạc.

Trang nguồn tìm kiếm âm nhạc có thể đặt riêng. Phía Web vào `Cài đặt → Tìm kiếm → Trang nguồn tìm kiếm âm nhạc`, App iOS, Android và HarmonyOS vào `Đăng ký theo dõi và tìm kiếm → Trang nguồn tìm kiếm âm nhạc`. Cần đồng thời cập nhật backend và ứng dụng khách tương ứng.

Khi không tích chọn, mặc định tìm mọi trang đã bật và hỗ trợ âm nhạc. Chỉ định tạm thời trang trước khi tìm chỉ có hiệu lực với lần tìm này. Sửa phạm vi tìm âm nhạc không thay đổi cài đặt trang của phim/truyền hình, phụ đề hay đăng ký theo dõi.

Tìm tài nguyên âm nhạc sẽ gửi danh mục âm nhạc tới trang đã chọn. Một số trang là trang tổng hợp phim, nhưng có nhánh âm nhạc lossless, đĩa nhạc hoặc buổi hòa nhạc, V3 sẽ theo danh mục âm nhạc trong chỉ mục trang chọn nhánh tương ứng; không cần bảo trì riêng trang thành trang chuyên âm nhạc.

Tìm âm nhạc dùng cùng cấu hình Cookie trang nguồn, User-Agent, proxy và giới hạn lưu lượng như phim, phim truyền hình. Cách cấu hình trang xem tại [Trang nguồn](/vi/site).

> Quy trình âm nhạc của MoviePilot phụ trách tìm kiếm, tải xuống và sắp xếp, không lập thư viện âm nhạc độc lập. App iOS có thể tìm và phát bài hát đơn đã được máy chủ media đã cấu hình lập chỉ mục; phát trên trang Web vui lòng dùng trình phát của chính máy chủ media.
{.is-info}

## Tìm kiếm thư viện media trên App iOS

Trong tìm kiếm toàn cục của App iOS thêm danh mục "Thư viện media". Nhập từ khóa xong chọn danh mục này, lớp phủ tìm kiếm sẽ đóng và mở trang kết quả thư viện media, từ khóa sẽ được mang vào ô tìm kiếm của trang kết quả; điều khiển lọc có thể chuyển toàn bộ, phim truyền hình hoặc âm nhạc. Sau khi chọn phim truyền hình, trước hết chọn mùa và tập đã vào thư viện trong máy chủ media, sau đó sẽ phát trong trình phát gốc của App; phim và bài hát đơn có thể phát trực tiếp. Tính năng này phụ thuộc phiên bản backend đi kèm cung cấp giao diện tìm kiếm thư viện media và luồng media.

### Tìm kiếm chính xác
Sau khi tìm thông tin media, bấm biểu tượng tìm kiếm trong thẻ, hoặc vào trang chi tiết media rồi bấm tìm kiếm, lúc này là tìm kiếm `khớp chính xác`, kết quả chỉ gồm tài nguyên của thông tin media tương ứng.

Trước tìm kiếm chính xác cần nhận diện thông tin media trước, nếu nguồn nhận diện thông tin media hiện đặt không nhất quán với nguồn hiển thị thông tin media hiện đang duyệt, sẽ có quá trình chuyển đổi khớp, **đôi khi vì dữ liệu tên, năm v.v. của TheMoiveDb với Douban, Bangumi và các kênh khác không nhất quán, chuyển đổi có thể không nhất quán dẫn đến không tìm được.** Nếu gặp tình huống này, khuyến nghị tìm lại thông tin media, chọn nguồn dữ liệu nhất quán với nguồn nhận diện để duyệt.


### Tìm kiếm mờ
Trong cửa sổ tìm kiếm tổng hợp, chọn tìm `tài nguyên trang nguồn`, lúc này là kết quả `tìm kiếm mờ`, hiển thị trực tiếp dữ liệu tìm kiếm trang trả về, không qua xử lý quy tắc lọc, quy tắc ưu tiên v.v.

# Trải nghiệm tìm kiếm dạng luồng

Trang tìm tài nguyên của V3 trong quá trình tìm kiếm sẽ giữ trang tương tác được, và cập nhật trạng thái tìm kiếm theo thời gian thực:

- Phía trên sẽ hiển thị văn bản tiến độ hiện tại, chứ không chỉ một khung tải trống
- Khi đang tìm, sẽ hiển thị trước kết quả xem trước và số lượng theo thời gian thực
- Sau khi tìm xong, lại chuyển về kết quả đầy đủ, thanh lọc và thống kê kết quả
- Nếu môi trường trình duyệt hoặc proxy không hỗ trợ kết nối dạng luồng, sẽ tự động quay lui về tìm kiếm yêu cầu thông thường

> Nếu bạn bật reverse proxy, khuyến nghị dành cho kết nối proxy thời gian chờ dài hơn, và bật `http2`, tránh yêu cầu tìm kiếm dạng luồng hoặc nhật ký bị proxy ngắt sớm.
{.is-info}

# Gợi ý thông minh AI

Khi hệ thống đã cấu hình trợ lý thông minh, và bật `AI_RECOMMEND_ENABLED`, trang kết quả tìm tài nguyên hỗ trợ `Gợi ý thông minh AI`.

Cách dùng:

- Trước hết hoàn thành một lần tìm tài nguyên thông thường
- Theo nhu cầu dùng bộ lọc thu hẹp phạm vi
- Rồi thực hiện `Gợi ý thông minh AI`, để trợ lý thông minh lọc và sắp xếp thêm kết quả hiện tại

Đặc điểm hành vi hiện tại:

- Gợi ý dựa trên kết quả tìm kiếm hiện tại, không thay thế tìm kiếm trang gốc
- Khi chuyển từ `Kết quả gốc` sang `Kết quả gợi ý AI`, sẽ tự động lưu điều kiện lọc hiện tại
- Lại chuyển về `Kết quả gốc`, sẽ tự động khôi phục điều kiện lọc ban đầu

Cách cấu hình trợ lý thông minh xem tại [Trợ lý thông minh](/vi/agent) và [Tham chiếu cấu hình](/vi/configuration).
