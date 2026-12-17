---
title: Sắp xếp tập tin
description: Thư mục thư viện media và cách sắp xếp tập tin
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Sắp xếp, Tiếng Việt
editor: markdown
dateCreated: 2024-05-30T09:49:35.138Z
---

# Sắp xếp tự động {.tabset}

## Phiên bản V3

Trong `Cài đặt → Thư mục` chọn nguồn và đích, cách giám sát, cách sắp xếp, chế độ ghi đè cùng công tắc đổi tên/lấy thông tin. Giám sát trình tải dùng sắp xếp sau khi hoàn thành, giám sát thư mục dùng cho thay đổi tập tin; hỗ trợ sự kiện và tải quét của SMB, NFS hoặc ổ đĩa mạng nên đánh giá riêng.

Trước hết theo [Thư mục và đường dẫn](/vi/directories) xác nhận ánh xạ container, rồi trong quản lý tập tin dùng một mẫu nhỏ thực hiện xem trước thủ công. Kiểm tra danh tính media, mùa tập, tập tin nguồn, đường dẫn đích và kết quả ghi đè rồi mới gửi; hàng đợi sắp xếp tiếp nhận không đại diện đã hoàn thành, cuối cùng lấy lịch sử sắp xếp và tập tin thật làm chuẩn.

- Tập tin đã hoàn thành trong trình tải nhưng chưa sắp xếp: kiểm tra chuyển đổi đường dẫn, phạm vi thư mục, lựa chọn giám sát và bản ghi thất bại.
- Nhận diện hoặc số tập sai: trước hết chỉ định danh tính đúng và xem trước lại, không dùng thử lại tự động lặp đi lặp lại thay cho sửa chữa.
- Cần chia thư mục theo thể loại: duy trì [chiến lược phân loại tự động](/vi/classification) hiện tại, rồi đối chiếu thể loại của thư mục và công tắc thư mục con.
- Cần tiếp tục seed: đối chiếu chiến lược di chuyển, liên kết, sao chép và ghi đích, bảo vệ tập tin nguồn.

## Sắp xếp nhiều tài khoản V3

Nguồn và đích chọn tài khoản riêng, hỗ trợ phiên bản khác nhau của cùng loại. Sao chép, di chuyển xuyên tài khoản sẽ theo năng lực hai đầu và điều kiện trung chuyển thực hiện, không thể vì loại dịch vụ giống nhau mà dùng di chuyển cùng đĩa hoặc liên kết. Hai tập tin cùng đường dẫn nên đối chiếu riêng tên tài khoản, chọn hàng loạt và xóa cũng phân biệt bằng tài khoản cộng đường dẫn.

Tác vụ sắp xếp mới khi tiếp nhận cố định danh tính nguồn, đích; lưu trữ đổi tên hoặc sắp xếp lại không chuyển đổi tác vụ đã bắt đầu. Tham chiếu loại cũ tiếp tục tương thích theo phiên bản đầu tiên, lịch sử hiện có và tác vụ đóng băng không khi nâng cấp sửa viết hàng loạt. Khi tài khoản gốc bị xóa hoặc không dùng được, trước hết khôi phục cấu hình hoặc kiểm tra bản ghi thất bại, đừng trực tiếp đổi tác vụ chỉ sang tài khoản khác. Sắp xếp hoàn thành hay chưa vẫn lấy lịch sử, biên nhận và kết quả tập tin thật làm chuẩn.

## Sắp xếp âm nhạc V3

V3 lấy âm nhạc làm loại media song song với phim lẻ, phim bộ. Sau khi tải xuống hoàn thành, hệ thống sẽ đọc thẻ âm thanh và tham số âm thanh thực tế, và kết hợp tên torrent, tên tập tin, thư mục cùng thông tin media lưu khi tải xuống, theo định dạng đổi tên âm nhạc sắp xếp vào thư mục đích.

Trạng thái nhận diện và chức năng sửa theo album dưới đây cần phần phụ trợ và giao diện V3 đi kèm. Khi phần phụ trợ cũ chỉ trả về xem trước đường dẫn, cập nhật giao diện không tự động bổ sung căn cứ nhận diện hoặc bật sửa album.

### Tài nguyên có thẻ và không thẻ

- **Thẻ đầy đủ đáng tin**: thông tin cần thiết như tên bài, nghệ sĩ đầy đủ và không có xung đột rõ ràng, có thể trực tiếp theo thẻ sắp xếp; khi sắp xếp cả album còn đối chiếu thông tin album và phạm vi bài hát. Dịch vụ trực tuyến tạm không dùng được không có nghĩa loại tài nguyên này nhất định không sắp xếp được. MusicBrainz ID trong thẻ tự nó không đại diện đã xác nhận trực tuyến.
- **Thiếu thẻ hoặc thẻ không đầy đủ**: kết hợp tiêu đề chính phụ của torrent, thư mục album, tên tập tin âm thanh, số đĩa, thứ tự bài, số bài và thời lượng tìm khớp. Thẻ trong cùng album có thể hỗ trợ bổ sung thông tin album, nhưng không lấy tiêu đề cả gói làm tên mỗi bài hát.
- **Tồn tại nhiều phiên bản gần nhau hoặc bằng chứng xung đột**: cần đối chiếu ứng viên, phiên bản album hoặc tập tin tại máy. Không chỉ dựa sắp xếp tập tin mà lần lượt gán bài hát còn lại vào bảng bài hát.

Cố gắng giữ thư mục album gốc của tài nguyên PT, thư mục đĩa như `CD1`/`CD2` và tên torrent. Trải phẳng nhiều album trước vào một thư mục, xóa thông tin phiên bản, hoặc chỉ giữ tên tập tin như `01.flac`, sẽ giảm căn cứ nhận diện dùng được. Bổ sung trực tuyến phụ thuộc nguồn dữ liệu đã bật và phạm vi bao phủ của nó; nhận diện vân tay cũng là bằng chứng hỗ trợ, không bảo đảm mọi phiên bản phát hành đều có bản ghi tương ứng.

### Thư mục và tài nguyên nhiều đĩa

Cấu trúc đặt tên mặc định là:

```text
Nghệ sĩ album/Album (Năm)/Thứ tự bài - Bài hát.Phần mở rộng
Nghệ sĩ album/Album (Năm)/Disc Số đĩa/Thứ tự bài - Bài hát.Phần mở rộng  # Album nhiều đĩa đã biết
```

Trong `Cài đặt -> Thư mục -> Định dạng đổi tên âm nhạc` có thể dùng định dạng Jinja2 điều chỉnh thư mục và tên tập tin, trường thường dùng gồm `artist`, `album_artist`, `album`, `title`, `track`, `disc`, `disc_number`, `total_discs`, `year` và `fileExt`. Mặc định trước dùng nghệ sĩ album, khi không có dùng nghệ sĩ bài hát; tổng số đĩa lớn hơn 1 mới thêm thư mục đĩa. Nâng cấp không thay thế mẫu tùy chỉnh bạn đã lưu, khi cần xin tự thêm số đĩa, tránh bài hát cùng số thứ tự của đĩa khác trùng tên.

- **VA / tuyển tập / OST**: giữ ghi danh nghệ sĩ của mỗi bài hát, lưu trữ album dùng bằng chứng cả album như nghệ sĩ album, không yêu cầu mọi bài hát thuộc cùng một ca sĩ.
- **Toàn tập ca sĩ**: khi chọn thư mục toàn tập sắp xếp, có thể dùng `Âm nhạc -> Tuyển tập nghệ sĩ`, theo thư mục con album kiểm tra kết quả; đừng chỉ định thủ công cả toàn tập thành một album.
- **Âm thanh nguyên track và CUE**: đọc thông tin album và bài hát logic của CUE có hiệu lực, giữ âm thanh nguyên track và chỉ mục tương ứng, không tự động cắt track. Khi tham chiếu CUE xung đột hoặc âm thanh không đọc được, nên trước sửa tài nguyên nguồn.
- **Gói nén, ảnh đĩa như SACD**: không tự động giải nén, chuyển đổi hoặc cắt track; cần trước dùng công cụ tương ứng chuẩn bị âm thanh đọc được.
- **Lưu trữ từ xa**: khi không trực tiếp đọc được âm thanh sẽ hiển thị rõ chỉ thông tin tên tập tin, không thể coi là đã đọc được thẻ. Hiện tại đối chiếu từng bài theo phát hành cụ thể cần âm thanh tại máy đọc được, lối vào sửa liên quan sẽ tắt.

MoviePilot không lập thư viện media âm nhạc độc lập, cũng không phụ trách đồng bộ danh sách phát hoặc thư viện ca sĩ. Sau khi sắp xếp hoàn thành do máy chủ media đã cấu hình quét thư mục đích; App iOS có thể tìm kiếm và phát âm thanh máy chủ media đã lập chỉ mục, trang Web dùng trình phát của chính máy chủ media.

### Quan hệ sắp xếp với lấy thông tin, giữ seed

Sắp xếp âm nhạc sẽ xử lý CUE khớp và `.lrc`, `.txt` cùng `.lyricsfile.yaml` cùng thư mục, cùng tên gốc với track âm thanh. Sau khi bật lấy thông tin âm nhạc có thể ghi thẻ và bìa của tập tin đích, và theo chiến lược "nâng cấp chất lượng" đọc lời bài hát nhúng, truy vấn nguồn trực tuyến và sinh lời bài hát treo kèm; lời bài hát đồng bộ hiện có không bị văn bản thuần hạ cấp ghi đè.

> Ghi thẻ/bìa âm nhạc bản mới sẽ bảo vệ âm thanh nguồn liên kết chỉ tới: khi đích là liên kết cứng hoặc liên kết mềm, trước hoàn thành sửa đổi trong bản sao độc lập, thành công rồi thay lối vào đích trong thư viện media. Nội dung tập tin nguồn trong thư mục tải xuống giữ không đổi; sau khi xảy ra ghi thực tế, tập tin thư viện media sẽ chiếm không gian độc lập. Khi không có thay đổi thẻ hoặc bìa giữ liên kết gốc. Sao chép thất bại, không đủ không gian hoặc ghi thất bại sẽ giữ liên kết gốc và báo lỗi. Bảo vệ này nhắm vào quy trình ghi âm nhạc của MoviePilot; phần mềm khác trực tiếp sửa nội dung liên kết cứng vẫn ảnh hưởng tập tin seed.
{.is-info}

Khi vẫn đang seed ưu tiên dùng cách liên kết hoặc sao chép phù hợp; `Di chuyển` sẽ thay đổi vị trí tập tin nguồn. Chỉ muốn sắp xếp tên tập tin và thư mục có thể tắt `Lấy thông tin metadata`.

### Xem trước căn cứ nhận diện và sửa phiên bản

1. Trong `Quản lý tập tin` chọn thư mục album hoặc tập tin âm thanh, mở sắp xếp; cũng có thể từ lịch sử sắp xếp thất bại vào sắp xếp lại. Bấm `Xem trước`, trước đối chiếu đường dẫn đích và mỗi nhóm tập tin.
2. Trạng thái nhận diện và kết quả tập tin xem riêng. `Thẻ tại máy`, `Thông tin CUE` biểu thị dùng bằng chứng tại máy; `Khớp trực tuyến` biểu thị đã kiểm chứng danh tính trực tuyến; `Chọn thủ công` biểu thị đã dùng danh tính chỉ định. `Thông tin media hiện có` không tương đương xác nhận trực tuyến. Cho dù thông tin nhận diện dùng được, cũng có thể vì phân loại đích, chiến lược ghi đè hoặc thao tác tập tin thất bại mà không vào kho được, nên đồng thời xem lỗi từng mục.
3. Với album `Ứng viên chờ xác nhận`, `Thông tin xung đột` hoặc phiên bản không đúng, bấm `Sửa album / phiên bản` của nhóm đó. Chọn nguồn dữ liệu âm nhạc và tìm kiếm album, đối chiếu nghệ sĩ và bảng bài hát.
4. Khi dùng MusicBrainz, trong `Phiên bản phát hành cụ thể` đối chiếu ngày, khu vực, phương tiện và số bài. Khi danh sách không có phiên bản đích, mở rộng `Không tìm thấy bản phát hành cần?`, dán **Release UUID** cụ thể và đọc bài hát. Release, Release Group và Recording là danh tính khác nhau, không thể thay thế lẫn nhau; bản phát hành không đọc được hoặc không thuộc album đó không thể áp dụng.
5. Bấm `Áp dụng và xem trước lại`, kiểm tra đối vị từng bài và đường dẫn đích. Xác nhận rồi `Sắp xếp ngay` hoặc `Thêm vào hàng đợi sắp xếp`; vào hàng đợi biểu thị yêu cầu đã nhận, kết quả thực tế lấy hàng đợi và lịch sử sắp xếp làm chuẩn.

Sửa chỉ xử lý tập tin nguồn nhóm đó đã xem trước, tập tin đi kèm cùng giữ lại. Sau khi lưu sửa, toàn bộ phạm vi thực hiện lần này cố định là tập tin trong xem trước, không quét lại thư mục cha và mang vào album mới thêm sau. Sửa tùy chọn toàn cục hoặc lựa chọn tập tin nguồn sẽ làm sửa mất hiệu lực, cần xem trước và đối chiếu lại; thu gọn bảng xem trước không mất lựa chọn. Khi vẫn có tập tin chưa qua xem trước, xin hoàn thành xử lý rồi thực hiện.

| Gợi ý xem trước | Xử lý kiến nghị |
| --- | --- |
| Không tìm thấy khớp / Ứng viên chờ xác nhận | Giữ phạm vi album và thông tin phiên bản đầy đủ, kiểm tra thẻ, thứ tự bài và số bài, khi cần chọn thủ công album và bản phát hành |
| Thông tin xung đột | Đối chiếu thẻ, torrent hoặc tên thư mục có chỉ tới album khác không, kiểm tra có lẫn bài hát của bản phát hành khác không |
| Dịch vụ nhận diện tạm không dùng được / Hạn mức truy vấn lần này đã dùng hết | Kiểm tra tính kết nối nguồn, sau thử lại; điều này không đại diện tài nguyên vĩnh viễn không nhận diện được, không cần gửi hàng loạt lặp lại |
| Âm thanh không đọc được | Xác nhận tải xuống hoàn thành, nội dung tập tin khớp phần mở rộng, tập tin không hư hỏng, và MoviePilot có quyền đọc |
| Chỉ thông tin tên tập tin / Nhóm này tạm không sửa được | Kiểm tra lưu trữ từ xa hoặc phạm vi xem trước, khi cần tải xuống máy rồi xem trước lại; dịch vụ cũ cũng có thể thiếu phạm vi tập tin đầy đủ |
| Tạm chưa hỗ trợ sắp xếp | Trước giải nén hoặc chuyển thành tài nguyên âm thanh hỗ trợ, rồi chọn lại tập tin |


## Phiên bản V2
Phiên bản MoviePilot V2 hỗ trợ theo cài đặt thư mục có qua giám sát trình tải sắp xếp hoặc giám sát thư mục sắp xếp hay không, tích hợp sẵn chức năng giám sát thư mục, không cần cài plugin bên thứ ba.
- Khoảng cách sắp xếp tự động giám sát trình tải là `5 phút`, mọi trình tải đã bật trong cài đặt và đã đặt thư mục tương ứng đều sẽ tự động sắp xếp.
- Giám sát thư mục là thời gian thực. Xin tránh dùng giám sát thư mục với thư mục ổ đĩa mạng, dễ kích hoạt lượng lớn yêu cầu API dẫn tới bị giới hạn luồng.

## Phiên bản V1

### Giám sát trình tải
MoviePilot V1 qua **giám sát trạng thái tác vụ tải xuống trong trình tải** thực hiện sắp xếp tự động tập tin đã tải xuống, qua `Cài đặt -> Kết nối -> Trình tải` mở công tắc `Sắp xếp tự động tập tin tải xuống` bật chức năng sắp xếp tự động.
- **Khoảng cách kiểm tra định giờ sắp xếp tự động là `5 phút`**.
- Nếu bật nhiều trình tải, **mặc định chỉ giám sát sắp xếp tác vụ tải xuống của trình tải thứ 1**.
- Nếu đặt `Nhãn torrent trình tải`, thì chỉ tác vụ tải xuống trong trình tải có nhãn tương ứng mới được sắp xếp tự động.

### Giám sát thư mục
Với tác vụ tải xuống không phải MoviePilot thêm, trong chợ plugin cung cấp plugin như `Giám sát thư mục` thực hiện tự động giám sát và sắp xếp, loại plugin này qua giám sát thay đổi tập tin thực hiện sắp xếp tự động, **chú ý tham chiếu giải thích chương hệ điều hành trong [Chuẩn bị môi trường](/vi/ready) điều chỉnh tham số hệ thống tập tin, đồng thời cần mở tùy chọn `Thêm phần mở rộng cho tập tin chưa hoàn thành` của trình tải, để tránh tập tin đang tải xuống đã bị chuyển tự động.**

> Kiến nghị nội dung tải xuống qua MoviePilot ưu tiên dùng **sắp xếp tự động tập tin tải xuống** tích hợp thực hiện sắp xếp tự động, sắp xếp dựa trên giám sát thư mục v.v. chỉ là chức năng plugin cung cấp, không phải cách sắp xếp kiến nghị.
{.is-warning}


# Cách sắp xếp tập tin

Theo cấu trúc đĩa, kích thước không gian, nhu cầu giữ seed v.v. tổng hợp quyết định dùng cách sắp xếp tập tin nào, điều chỉnh trong `Cài đặt -> Thư mục -> Chế độ sắp xếp`.

- **Liên kết cứng**: một tập tin sinh nhiều lối vào tập tin, nhưng chỉ chiếm một phần không gian lưu trữ, chỉ khi mọi lối vào đều xóa mới giải phóng không gian tập tin chiếm; có thể sửa tên tập tin sau liên kết cứng mà không ảnh hưởng seed tập tin gốc (không thể sửa nội dung tập tin); **yêu cầu trong cùng đĩa/không gian lưu trữ/đường dẫn ánh xạ mới liên kết cứng được.**
- **Liên kết mềm**: tương tự lối tắt, sau khi tập tin gốc xóa liên kết mềm sẽ mất hiệu lực; đường dẫn tập tin gốc khi dùng liên kết mềm cần giữ nhất quán với đường dẫn tập tin gốc khi sinh liên kết mềm, nếu không không dùng được, tức trong môi trường docker, đường dẫn thư mục trước và sau ánh xạ cần nhất quán.
- **Sao chép**: sao chép một bản sao, chiếm thêm một phần không gian.
- **Di chuyển**: di chuyển vị trí lưu trữ tập tin, sẽ ảnh hưởng seed tập tin gốc.
- **Sao chép Rclone**: dùng Rclone sao chép tập tin tại máy lên ổ đĩa mạng, cần tự ánh xạ thư mục cấu hình rclone vào container (`/moviepilot/.config/rclone`) hoặc trong container dùng `rclone config` hoàn thành cấu hình rclone, tên cấu hình ổ đĩa mạng bắt buộc là: `MP`, có thể tự qua Docker thêm biến môi trường truyền tham số tối ưu truyền tải, tham khảo: https://rclone.org/docs/#environment-variables .
- **Di chuyển Rclone**: dùng Rclone di chuyển tập tin tại máy lên ổ đĩa mạng, còn lại nhất quán với sao chép Rclone.


# Cách ghi đè tập tin

Điều chỉnh trong `Cài đặt -> Thư mục -> Chế độ sắp xếp` chiến lược xử lý tương ứng khi thư viện media đã tồn tại tập tin cùng tên (hậu tố cũng giống):

- `Không bao giờ ghi đè`: khi trong thư viện media tồn tại tập tin cùng tên gián đoạn sắp xếp, trong bản ghi lịch sử sẽ sinh bản ghi sắp xếp lỗi.
- `Ghi đè theo kích thước`: khi tập tin tải xuống lớn hơn tập tin hiện có trong thư viện media ghi đè tập tin hiện có, nếu không gián đoạn sắp xếp và trong bản ghi lịch sử sẽ sinh bản ghi sắp xếp lỗi.
- `Luôn ghi đè`: trực tiếp dùng tập tin tải xuống ghi đè tập tin cùng tên trong thư viện media.
- `Chỉ giữ phiên bản mới nhất`: cùng một phim lẻ hoặc tập phim bộ, **xóa tập tin phiên bản khác trong thư viện media (gồm tên tập tin không nhất quán)**, chỉ giữ phiên bản mới nhất tải xuống sắp xếp.

# Sắp xếp thủ công tập tin

- Khi sắp xếp tự động tập tin thất bại, sẽ sinh bản ghi thất bại, có thể trong `Bản ghi lịch sử` sắp xếp thủ công.
- Qua chức năng `Quản lý tập tin` duyệt hệ thống tập tin, sắp xếp thủ công cả thư mục hoặc tập tin nào đó.
- Khi sắp xếp cả album âm nhạc, có thể trong `Quản lý tập tin` trực tiếp bấm sắp xếp với thư mục album, hoặc vào chế độ chọn nhiều đánh dấu thư mục đó; sau khi loại chọn `Âm nhạc` sẽ mặc định dùng thực thể `Album`, tập tin âm thanh đơn lẻ thì mặc định dùng thực thể `Đĩa đơn`.

Nếu liên quan cần đồng thời sắp xếp nhiều tập tin tương tự (ví dụ một phim bộ có nhiều tập), tham khảo chương sắp xếp thủ công hàng loạt trong [Nâng cao](/vi/advanced).

# Sắp xếp lại trong bản ghi lịch sử

Bản ghi đơn lẻ trong `Bản ghi lịch sử -> Lịch sử sắp xếp` hiện thường có hai loại cách xử lý lại:

- `Sắp xếp lại`
  - Phù hợp tình huống bạn đã biết thông tin media đúng, thư mục đích hoặc vị trí lưu trữ
  - Bản chất vẫn là sửa thủ công rồi thực hiện sắp xếp lần nữa
- `Trợ lý thông minh sắp xếp`
  - Phù hợp tình huống nguyên nhân thất bại khá phức tạp, cần kết hợp ngữ cảnh phán đoán lại
  - Sẽ gọi trợ lý thông minh và công cụ hệ thống phân tích lại bản ghi sắp xếp đó

## Trợ lý thông minh sắp xếp

Điều kiện tiên quyết sử dụng:

- Đã cấu hình đúng trợ lý thông minh
- Đã mở `AI_AGENT_ENABLE`

Đặc điểm thực hiện:

- Nhắm vào bản ghi sắp xếp đơn lẻ phát động tác vụ
- Quá trình xử lý qua văn bản cuộn thời gian thực hiển thị tiến độ
- Sau khi hoàn thành sẽ tự động làm mới danh sách bản ghi lịch sử
- Nếu trợ lý thông minh chưa bật, lối vào đó sẽ bị tắt

> `Trợ lý thông minh sắp xếp` là giao diện phần phụ trợ độc lập, không phải đóng gói đơn giản lệnh `/redo` truyền thống.
{.is-success}

## Lệnh /redo

Với người dùng quen cách lệnh xử lý vấn đề, vẫn có thể qua kênh tin nhắn dùng:

```text
/redo [id]
/redo [id] [media_source]|[media_id]|[loại]
```

Phù hợp:

- Bạn đã biết nguồn media đúng và ID gốc của nguồn đó
- Muốn trực tiếp chỉ định loại phim lẻ / phim bộ
- Cần trong kênh tin nhắn từ xa nhanh chóng xử lý bản ghi thất bại đơn lẻ

Nếu không chắc nên sửa thế nào, ưu tiên thử `Trợ lý thông minh sắp xếp` thường đỡ việc hơn.
