---
title: Trang nguồn
description: Cách bảo trì thông tin trang nguồn đúng cách
published: 1
date: 2026-12-17T08:40:00.000Z
tags: Trang nguồn, Tiếng Việt
editor: markdown
dateCreated: 2024-05-30T09:53:35.779Z
---

# Danh sách trang nguồn được hỗ trợ

> Lưu ý: nếu chưa qua xác thực người dùng, cả trang nguồn riêng tư lẫn công khai đều không bảo trì được vào hệ thống, trang đã bảo trì thực tế cũng không dùng được. Xác thực người dùng xem hướng dẫn đặt tham số môi trường tại [Tham chiếu cấu hình](/vi/configuration).
{.is-warning}

## Chỉ mục tài nguyên V3

> Không còn cập nhật liên tục, vui lòng xem trang nguồn được hỗ trợ mới nhất trong MoviePilot tại `Cài đặt` -> `Giới thiệu`.
{.is-info}

V3 dùng thư mục tài nguyên trang nguồn và gói chỉ mục độc lập:

- Thư mục tài nguyên: `resources.v3`
- Gói chỉ mục trang nguồn: `user.sites.v3.bin`
- Phiên bản chỉ mục: `3.0.0`

V3 không quay lui về tài nguyên trang nguồn của V2. Khi gặp danh mục trang nguồn không nhận diện được, trước hết xác nhận phiên bản đang chạy đã nạp tài nguyên V3, rồi kiểm tra Cookie và trang của trang nguồn có thay đổi hay không.

### Nhánh âm nhạc

Ngoài trang nguồn chuyên âm nhạc, V3 còn hỗ trợ nhánh âm nhạc trong các trang tổng hợp phim/âm nhạc. Chỉ mục hiện tại đã bao phủ danh mục âm nhạc của các trang như 憨憨、观众、听听歌、春天、家园、天空、NovaHD、学校、麒麟、天雪、烧包乐园、自由农场、CARPT、红豆饭、冬樱、UBits、蟹黄堡、库非、PTLGS、AGSVPT、浦园 PT、彩虹岛、咖啡、下水道 và 我的 PT; trang thực tế dùng được lấy theo tài nguyên phiên bản hiện tại đã nạp và trạng thái đăng nhập trang nguồn làm chuẩn.

Tìm kiếm âm nhạc sẽ dùng danh mục `music` trong chỉ mục trang nguồn. Với trang nguồn dùng tham số danh mục cha hoặc trang tìm kiếm riêng, tham số do chỉ mục V3 tự sinh, người dùng không cần ghép URL danh mục thủ công.

- **Trang nguồn riêng tư:**
`北邮人`、`萝莉`、`白兔`、`我堡`、`GTK`、`海棠`、`梓喵`、`聆音`、`库非`、`杏坛`、`红叶PT`、`UBits`、`高清杜比`、`PTFans`、`朋友`、`柠檬`、`雨`、`蟹黄堡`、`大青虫`、`铂金家`、`HDFun`、`艾薇`、`铂金学院`、`AFUN`、`红豆包`、`猪猪`、`小蚂蚁`、`织梦`、`花梨月下`、`OshenPT`、`冬樱`、`憨憨`、`CARPT`、`鲨鱼`、`HDVBits`、`丐帮`、`青蛙`、`熊猫高清`、`咖啡`、`iHDBits`、`百川`、`蝶粉`、`FileList`、`回声PT`、`好多油`、`PT时间`、`ultrahd`、`唐门`、`HDVIDEO`、`AGSVPT`、`ToSky`、`朱雀`、`北洋园`、`明教`、`兽站`、`JPTV`、`彩虹岛`、`PTzone`、`Sunny`、`老师`、`家园`、`莫妮卡`、`麒麟`、`1PTBA`、`听听歌`、`学校`、`CinemaGeddon`、`TorrentLeech`、`象站`、`HDClone`、`天空`、`星空`、`52pt`、`财神`、`星陨阁`、`IPT`、`城市`、`葡萄`、`海胆之家`、`红豆饭`、`南洋`、`Uploads`、`伊甸园`、`备胎`、`PTLSP`、`打胶`、`馒头`、`下水道`、`吐鲁番`、`高清时间`、`2xFree`、`春天`、`观众`、`皇后`、`龙之家`、`瓷器`、`蝴蝶`、`PTLGS`、`幼儿园`、`浦园PT`、`YemaPT`、`阿童木`、`自由农场`、`高清视界`、`开心`、`他吹吹风`、`冰淇淋`、`天雪`、`烧包乐园`、`Rousi`、`OKPT`、`猫站`、`PlayLet`、`我的PT`、`13City` 、`NovaHD`


- **Trang nguồn công khai:**
`Nyaa`、`TorrentGalaxy`、`ACG.RIP`、`MiKan`、`动漫花园`、`AniBT`

### AniBT

Giao diện công khai của AniBT không cần Cookie trang nguồn hay API Key; yêu cầu xác thực người dùng của chính MoviePilot vẫn áp dụng.
Trong quản lý trang nguồn, thêm `https://anibt.net/`, bật tìm kiếm và đăng ký theo dõi là có thể tham gia khớp tài nguyên và tải xuống.

Chỉ mục trang web cũ của AniBT đã hết hiệu lực. Từ tài nguyên chỉ mục trang nguồn V3 `3.0.17`, hệ thống chuyển sang truy vấn từ khóa qua RSS công khai, đồng thời giữ lối vào tìm kiếm âm nhạc. Backend cần chứa [bản sửa tương thích chỉ mục RSS](https://github.com/jxxghp/MoviePilot/pull/6872) để bộ phân tích chỉ mục hỗ trợ khai báo mã hóa XML của RSS.
Kiểm tra phiên bản tài nguyên trang nguồn đã nạp tại `Cài đặt -> Giới thiệu`; chỉ cập nhật tài nguyên mà chưa cập nhật backend thì vẫn có thể tìm kiếm thất bại.

Khi dùng chế độ đăng ký theo dõi "RSS trang nguồn", có thể điền vào địa chỉ RSS của trang đó:

- Anime mới nhất toàn trang: `https://anibt.net/rss/magnets.xml`
- Anime chỉ định: `https://anibt.net/rss/anime.xml?bgmId=<ID mục Bangumi>`
- Anime và nhóm phụ đề chỉ định: nối thêm `&groupSlug=<slug nhóm phụ đề>` vào địa chỉ trên

RSS theo anime hoặc nhóm phụ đề chỉ định sẽ giới hạn phạm vi tài nguyên trang này thấy được khi làm mới. Cài đặt đăng ký theo dõi vẫn cần chọn AniBT, kết quả tải xuống tiếp tục tuân theo quy tắc nhận diện media, tập thiếu và lọc của MoviePilot. Đừng coi `bgmId` là TMDB ID.
RSS trả tối đa 100 tài nguyên, khuyến nghị bật tìm kiếm đăng ký theo dõi để bổ sung chỗ sót; số người đang seed mà giao diện không cung cấp không dùng để phán đoán độ sôi động của tài nguyên.

Giao diện công khai và tham số lọc xem [tài liệu RSS AniBT](https://wiki.anibt.net/docs/open-api/rss-magnets) và [tài liệu RSS anime](https://wiki.anibt.net/docs/open-api/rss-anime).

## Xác thực người dùng

Xem hướng dẫn tại [Trang xác thực](/vi/configuration).


# Thêm/sửa trang nguồn thủ công

Nếu trang nguồn của bạn ít, có thể thêm từng trang vào hệ thống bằng cách thêm thủ công, bấm biểu tượng `+` ở góc dưới phải của `Quản lý trang nguồn` để thêm trang.
- `Địa chỉ trang nguồn`: địa chỉ tên miền truy cập trang nguồn, cần nằm trong danh sách trang được hỗ trợ.
- `Độ ưu tiên`: độ ưu tiên trang nguồn dùng để sắp xếp trang khi tìm kiếm, số càng nhỏ ưu tiên càng cao, cũng có thể kéo thẻ sau khi thêm trang để chỉnh thứ tự ưu tiên.
- `Địa chỉ RSS`: bấm nút `RSS` của trang, chọn danh mục liên quan phim/truyền hình, số lượng chọn tối đa, sao chép **địa chỉ liên kết RSS dùng cho trình tải BT** được sinh ra rồi điền vào. **Khi chế độ đăng ký theo dõi bạn đặt là "RSS trang nguồn", hệ thống sẽ lấy tài nguyên trang nguồn qua địa chỉ này.**
- `Thời gian chờ`: khi tìm tài nguyên trên trang nguồn, thời gian tối đa chờ trang trả về. Nếu kết nối tới trang tốt, khuyến nghị đặt giá trị nhỏ, ví dụ `10`; nếu trang thường ngày phản hồi chậm, khuyến nghị đặt giá trị lớn hơn, ví dụ `30`. Khi giá trị này lớn mà trang không kết nối được, sẽ làm tăng thời gian tìm kiếm.
- `Cookie trang nguồn`: sau khi đăng nhập trang nguồn, mở `Công cụ nhà phát triển` của trình duyệt, trong thẻ mạng chọn yêu cầu trang chính, tìm giá trị `Cookie` trong tiêu đề yêu cầu rồi điền vào.
- `Tiêu đề yêu cầu (Authorization)`: một số trang không dùng Cookie, cần lấy giá trị `Authorization` trong tiêu đề yêu cầu khi truy cập trang rồi điền vào, cách lấy giống Cookie trang nguồn, trang đã biết: `馒头`.
- `Mã thông báo (API Key)`: một số trang kiểm soát truy cập qua API Key, cần sinh mã thông báo trong trung tâm cá nhân của trang rồi điền vào, trang đã biết: `馒头`.
- `User-Agent trang nguồn`: định danh trình duyệt dùng khi lấy `Cookie trang nguồn`, khi lấy Cookie đồng thời tìm `User-Agent` điền vào, **điền User-Agent đi kèm Cookie giúp chương trình vượt qua xác minh người máy Cloudflare của trang, tăng tỉ lệ kết nối thành công**, khuyến nghị điền. Cũng có thể cấu hình `User-Agent mặc định của trang nguồn` dùng chung tại `Cài đặt -> Trang nguồn -> Tùy chọn trang nguồn` (biến môi trường `SITE_USER_AGENT`), khi truy cập trang sẽ có hiệu lực theo thứ tự "cấu hình trang > cấu hình dùng chung > giá trị mặc định hệ thống".
- `Giới hạn lưu lượng trang nguồn`: bằng cách đặt số lần truy cập trang trong chu kỳ đơn vị và khoảng cách truy cập để kiểm soát tần suất truy cập trang, tránh gây áp lực quá lớn cho trang, cấu hình theo nhu cầu thực tế của trang.
- `Proxy`: trang có dùng máy chủ proxy đã cấu hình để kết nối hay không, sau khi bật sẽ có biểu tượng hiển thị, cần cấu hình máy chủ proxy `PROXY_HOST`, xem hướng dẫn tại [Tham chiếu cấu hình](/vi/configuration).
- `Giả lập trình duyệt`: trang có dùng giả lập trình duyệt để truy cập hay không, áp dụng cho trang có cơ chế xác minh người máy nghiêm ngặt, sẽ làm chậm tốc độ truy cập trang, đồng thời chiếm nhiều tài nguyên hệ thống hơn. **Cần tải bình thường môi trường nhân trình duyệt xong mới dùng được.**

# Thêm trang nguồn nhanh

Khuyến nghị hơn dùng CookieCloud đồng bộ hàng loạt Cookie trong trình duyệt dùng hằng ngày vào MoviePilot, đồng thời cập nhật hẹn giờ để bảo đảm trang truy cập bình thường.
1. Cài đặt và thiết lập xong tiện ích CookieCloud trong trình duyệt, sau khi đăng nhập trang nguồn, qua tiện ích đồng bộ dữ liệu Cookie trình duyệt lên phía máy chủ CookieCloud.
2. Trong MoviePilot tại `Cài đặt -> Trang nguồn` bảo trì tốt các tham số liên quan và bật đồng bộ CookieCloud, trong đó máy chủ CookieCloud có thể dùng dịch vụ tại máy hoặc dịch vụ từ xa, giữ nhất quán với địa chỉ trong tiện ích trình duyệt là được.
3. Trong `Cài đặt -> Dịch vụ` chạy một lần dịch vụ `Đồng bộ trang nguồn CookieCloud`, lúc này sẽ tự động thêm trang nguồn, sinh liên kết RSS trang nguồn và biểu tượng trang nguồn.

Trang nguồn thuần âm nhạc cần thêm thủ công, CookieCloud không tự động dò tìm hay kết nối; trang đã ngừng dùng cũng không vì đồng bộ mà bật lại. Sau khi tắt [tính năng âm nhạc](/music#开启或关闭音乐), hệ thống mặc định ngừng truy cập trang nguồn thuần âm nhạc, thông tin đăng nhập và cấu hình đã lưu sẽ được giữ lại; nếu cần tiếp tục điểm danh và làm mới trạng thái tài khoản, có thể bật "Giữ truy cập trang nguồn sau khi tắt âm nhạc". Trang hỗn hợp kiêm tài nguyên phim vẫn dùng được cho nghiệp vụ phim.

# Cập nhật Cookie trang nguồn

Bấm nút `Cập nhật` trên thẻ trang nguồn, có thể bằng cách nhập `tên người dùng` và `mật khẩu` của trang, để hệ thống tự động giả lập đăng nhập trang lấy Cookie, từ đó bớt thao tác thủ công. Tương tự cần môi trường tải bình thường nhân trình duyệt, đồng thời đã cấu hình máy chủ OCR mới dùng được.

Thực tế do xác minh người máy của trang, nhận diện mã xác minh đăng nhập và các nguyên nhân khác, không phải thành công 100%, nếu thử lại nhiều lần không lấy được, vẫn cần đăng nhập thủ công lấy Cookie.

# Trạng thái kết nối trang nguồn

Biểu tượng ở góc trên phải thẻ trang nguồn đại diện trạng thái kết nối gần đây của trang:
- `Xanh lá`: trang kết nối bình thường, và phản hồi khá nhanh
- `Vàng`: trang kết nối được, nhưng thời gian trung bình lớn hơn 5 giây, phản hồi khá chậm
- `Đỏ`: trang không kết nối được, hoặc kết nối quá thời gian chờ

# Độ ưu tiên trang nguồn

Thứ tự hiển thị của trang đồng thời đại diện độ ưu tiên trang nguồn.

**Phiên bản V1:** khi trong `Cài đặt -> Trang nguồn -> Quy tắc ưu tiên tải xuống` đặt là `Ưu tiên trang nguồn`, độ ưu tiên trang nguồn sẽ ảnh hưởng sắp xếp kết quả tìm kiếm và tải xuống, số càng nhỏ ưu tiên càng cao, có thể kéo thẻ để chỉnh thứ tự ưu tiên.

**Phiên bản V2:** khi trong `Cài đặt -> Quy hoạch -> Quy tắc tải xuống` chọn `Độ ưu tiên trang nguồn`, thứ tự ưu tiên của trang sẽ ảnh hưởng chiến lược chọn tài nguyên tải xuống

**Phiên bản V3:** độ ưu tiên trang nguồn tiếp tục tham gia chọn tài nguyên, đồng thời danh mục trang âm nhạc cũng tham gia lọc loại media. Khi tìm âm nhạc, chỉ trang mà chỉ mục tuyên bố có danh mục âm nhạc hoặc loại chuyên âm nhạc mới trả tài nguyên âm nhạc.
