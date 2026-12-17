---
title: Nâng cao
description: Cách dùng nâng cao như bảng từ nhận diện, chiến lược phân loại
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Nâng cao, Tiếng Việt
editor: markdown
dateCreated: 2024-05-30T09:47:08.061Z
---

# Quy tắc độ ưu tiên

Quy tắc độ ưu tiên gồm: độ ưu tiên đăng ký theo dõi, độ ưu tiên tìm kiếm, độ ưu tiên nâng cấp bản tốt hơn, áp dụng theo quy tắc sau:
1. Khi không đặt quy tắc độ ưu tiên, mặc định không dùng quy tắc độ ưu tiên để lọc.
2. Khớp lần lượt theo thứ tự quy tắc, dùng **quy tắc đầu tiên khớp đạt làm độ ưu tiên của tài nguyên đó**. **Nếu mọi quy tắc đều không khớp, tài nguyên đó sẽ bị lọc bỏ.**
3. Độ ưu tiên khớp của tài nguyên càng cao (số càng nhỏ), khi tìm kiếm và tải xuống càng xếp phía trước, càng có khả năng được tải.
4. Các mục quy tắc trong một quy tắc là quan hệ `và`, **mục quy tắc cùng loại không thể chọn đồng thời**, ví dụ `Độ phân giải: 1080P` và `Độ phân giải: 4K` không thể chọn cùng lúc, không thể đồng thời khớp đạt.
5. Khi cần loại trừ một mục quy tắc trên toàn cục, **mọi quy tắc độ ưu tiên đều cần loại trừ mục này**, nếu không sẽ không đạt mục đích loại trừ toàn cục.

## Ví dụ

**Ưu tiên phụ đề hiệu ứng đặc biệt, phụ đề tiếng Trung, loại trừ Dolby và Blu-ray nguyên đĩa, chỉ giới hạn 4K và 1080P, 1080P ưu tiên trước**:
```
 SPECSUB & !BLU & !DOLBY & 1080P > CNSUB & !BLU & !DOLBY & 1080P > SPECSUB & BLU & !DOLBY & 4K > CNSUB & !BLU & !DOLBY & 4K  
```

![Ví dụ cấu hình quy tắc độ ưu tiên đăng ký theo dõi](/subscribe_rule.png)

Trong đó quy tắc `phụ đề tiếng Trung` chỉ có hiệu lực với phim lẻ và phim bộ không phải của Trung Quốc.

## Chia sẻ
Bấm nút ở góc trên bên phải của độ ưu tiên, chọn `Chia sẻ`, có thể sao chép quy tắc độ ưu tiên vào bộ nhớ tạm, chọn `Nhập` có thể nhanh chóng nhập quy tắc độ ưu tiên người khác chia sẻ.

# Từ nhận diện tùy chỉnh
Với tài nguyên đặt tên không chuẩn, có thể viết từ nhận diện tùy chỉnh trong `Lối tắt -> Bảng từ`, dùng biểu thức chính quy hiệu chỉnh tên tài nguyên để MoviePilot nhận diện đúng.

Nội dung phái sinh như tập bổ sung của chương trình tạp kỹ, bản thuần thưởng thức, hậu trường, tập mở đầu và cảnh trứng phục sinh sẽ được nhận diện riêng thành biến thể nội dung, xử lý tách khỏi nội dung chính. Chuyên mục phái sinh riêng của chương trình có thể thêm quy tắc biểu thức chính quy trong `Từ nhận diện biến thể nội dung` của cài đặt hệ thống; quy tắc có thể viết dạng `biểu thức chính quy => nhãn`, ví dụ `跑男的料 => Extra`.

> Trong phiên bản V2 hỗ trợ đặt từ nhận diện riêng cho đăng ký theo dõi đó trong đăng ký theo dõi, đồng thời có thể chia sẻ đăng ký theo dõi đó ra để người dùng MP khác tham khảo. Sau khi điền từ nhận diện tùy chỉnh trong đăng ký theo dõi, mặc định ghi đè từ nhận diện tùy chỉnh toàn cục; nếu cần đồng thời giữ từ nhận diện toàn cục, có thể thêm riêng một dòng `@global` trong từ nhận diện tùy chỉnh của đăng ký theo dõi, hệ thống sẽ mở rộng từ nhận diện toàn cục tại vị trí dòng `@global`.
{.is-success}

**Từ nhận diện tùy chỉnh hỗ trợ các định dạng cấu hình sau (chú ý khoảng trắng hai bên ký hiệu nối):**
- Từ chặn
- Từ bị thay thế => Từ thay thế
- Từ định vị trước <> Từ định vị sau >> Độ lệch tập (EP)
- Từ bị thay thế => Từ thay thế && Từ định vị trước <> Từ định vị sau >> Độ lệch tập (EP)
  
Trong đó:
- `Từ chặn`: loại bỏ từ đó khỏi văn bản cần nhận diện.
- `Từ thay thế` hỗ trợ định dạng đặc biệt: `{[tmdbid=xxx;type=movie/tv;s=xxx;e=xxx]}`, cũng có thể theo nguồn dữ liệu dùng `doubanid`, `bangumiid` hoặc `anilistid`, trực tiếp chỉ định ID media tương ứng để nhận diện. Trong đó `s`, `e` là số mùa và số tập (tùy chọn). Khi dùng kiểu này, **chú ý đừng thay mất tiêu đề gốc của tài nguyên**.
- `Độ lệch tập`: định vị `vị trí số tập` trong văn bản cần nhận diện, và tính toán trên số tập nhận diện được, để giải quyết vấn đề số tập nhận diện được không khớp thực tế TMDB. Mọi con số giữa `từ định vị trước và sau` (gồm chữ Hán viết thường, không gồm chữ Hán viết hoa) được coi là số tập, `số tập lệch` hỗ trợ phép tính, ví dụ số tập cộng 1: `EP+1`; số tập nhân đôi: `2*EP`; số tập nhân đôi trừ 1: `2*EP-1` (`EP` đại diện số tập gốc).

## Ví dụ
Các liên kết sau có ví dụ liên quan, có thể qua plugin `Từ nhận diện chia sẻ` tự động cập nhật về máy để dùng:
- https://movie-pilot.org/etherpad/p/MoviePilot_TV_Words
- https://movie-pilot.org/etherpad/p/MoviePilot_Anime_Words

> Các liên kết trên do mọi người tự giác chia sẻ duy trì để dùng, xin đừng thêm nội dung chưa kiểm tra nhận diện đầy đủ, xin đừng phá hoại ác ý!
{.is-warning}

> Nếu bạn dùng từ nhận diện chia sẻ trên, đồng thời phát hiện MoviePilot nhận diện có vấn đề, một số nội dung vốn nên nhận diện được lại không nhận diện bình thường, có thể là do trong từ nhận diện chia sẻ xuất hiện nội dung sai nào đó gây ra.
{.is-success}

# Đổi tên tùy chỉnh

Định dạng đổi tên tập tin của MoviePilot dựa trên cú pháp `jinja2`, nội dung về cú pháp có thể tham khảo [Giới thiệu cú pháp công cụ mẫu Jinja2](https://wsgzao.github.io/post/jinja/).

**Có thể theo phần giải thích mục cấu hình dưới đây, tham khảo cấu hình định dạng mặc định, điều chỉnh định dạng đặt tên:**
- Dùng `/` phân tách thư mục nhiều cấp, có thể điều chỉnh định dạng tên thư mục và tên tập tin.
- Trước khi dùng một biến, kiến nghị thêm câu phán đoán `if`, **biến không rỗng mới ghép**.

> Trong phiên bản V2 có thể trực tiếp đặt trong giao diện phía trước
{.is-success}

**Mục cấu hình chung mà định dạng đổi tên hỗ trợ:**

| Mục cấu hình | Giải thích |
| --- | --- |
| `title` | Tiêu đề trong TMDB/Douban |
| `en_title` | Tiêu đề tiếng Anh trong TMDB (tạm chưa hỗ trợ Douban) |
| `original_title` | Tiêu đề ngôn ngữ gốc trong TMDB/Douban |
| `name` | Tên nhận diện từ tên tập tin (khi đồng thời có tiếng Trung và tiếng Anh, ưu tiên dùng tiếng Trung) |
| `en_name` | Tên tiếng Anh nhận diện từ tên tập tin (có thể rỗng) |
| `original_name` | Tên tập tin gốc (gồm hậu tố tập tin) |
| `year` | Năm |
| `title_year` | Tiêu đề và năm, như `Tên phim (2024)` |
| `type` | Loại media, như phim lẻ, phim bộ |
| `category` | Phân loại media |
| `vote_average` | Điểm đánh giá |
| `poster` | Địa chỉ ảnh áp phích |
| `backdrop` | Địa chỉ ảnh nền |
| `actors` | Diễn viên, tối đa lấy 5 vị trí đầu |
| `overview` | Giới thiệu |
| `resourceType` | Loại tài nguyên |
| `effect` | Hiệu ứng đặc biệt |
| `edition` | Phiên bản (loại tài nguyên + hiệu ứng đặc biệt) |
| `videoFormat` | Độ phân giải |
| `resource_term` | Chất lượng (loại tài nguyên + hiệu ứng đặc biệt + độ phân giải) |
| `releaseGroup` | Nhóm sản xuất/nhóm phụ đề |
| `videoCodec` | Mã hóa video |
| `videoBit` | Độ sâu bit video, như `8bit`, `10bit` |
| `audioCodec` | Mã hóa âm thanh |
| `fps` | Tốc độ khung hình |
| `webSource` | Nền tảng phát trực tuyến |
| `tmdbid` | TMDB ID (khi không phải nguồn nhận diện TMDB thì rỗng) |
| `imdbid` | IMDB ID (có thể rỗng) |
| `doubanid` | Douban ID (khi không phải nguồn nhận diện Douban thì rỗng) |
| `part` | Đoạn/phần |
| `variant` | Biến thể nội dung, như `Plus`, `Pure`, `Extra`; có thể dùng phân biệt nội dung chính và nội dung phái sinh của chương trình tạp kỹ |
| `fileExt` | Phần mở rộng tập tin, như `.mkv` |
| `customization` | Chỗ giữ tùy chỉnh |

Ví dụ cần thêm mã hóa video và độ sâu bit vào tên tập tin, có thể viết thành:

```jinja2
{{title}}{% if year %} ({{year}}){% endif %}/{{title}}{% if year %} ({{year}}){% endif %}{% if videoCodec %} - {{videoCodec}}{% endif %}{% if videoBit %} {{videoBit}}{% endif %}{{fileExt}}
```

Nếu muốn nội dung chính và nội dung phái sinh cùng mùa cùng số tập đồng thời giữ lại, có thể trong mẫu đặt tên phim bộ thêm nhãn biến thể:

```jinja2
{{title}}/Season {{season}}/{{title}} - {{season_episode}}{% if variant %} - {{variant}}{% endif %}{{fileExt}}
```
  
**Mục cấu hình `TV_RENAME_FORMAT` hỗ trợ thêm:**

| Mục cấu hình | Giải thích |
| --- | --- |
| `season` | Số mùa |
| `season_fmt` | Định dạng số mùa, như `S01` |
| `season_year` | Năm của mùa |
| `episode` | Số tập hoặc phạm vi số tập |
| `season_episode` | Mùa tập, như `S01E02` |
| `episode_title` | Tiêu đề tập |
| `episode_date` | Ngày phát sóng tập |

**Âm nhạc (`MUSIC_RENAME_FORMAT`)**

Âm nhạc là loại media độc lập có định dạng đổi tên riêng, cấu hình trong `Cài đặt -> Thư mục -> Định dạng đổi tên âm nhạc`, không ảnh hưởng lẫn nhau với định dạng phim lẻ, phim bộ. Đổi tên âm nhạc **ưu tiên đọc thẻ tập tin âm thanh** (tiêu đề, nghệ sĩ, album, năm, số đĩa, số bài, ISRC, tham số kỹ thuật v.v.), và kết hợp metadata âm nhạc lưu khi đăng ký theo dõi hoặc tìm kiếm, trường thiếu thẻ sẽ quay về dùng metadata âm nhạc, vì vậy không cần dựa vào quy chuẩn đặt tên tài nguyên phim ảnh.

Định dạng đổi tên âm nhạc mặc định là:

```
{{album_artist or artist or 'Unknown Artist'}}
/{{album or 'Unknown Album'}}{% if year %} ({{year}}){% endif %}
{% if total_discs and total_discs > 1 %}/Disc {{disc_number or 1}}{% endif %}
/{% if track %}{{track}} - {% endif %}{{title}}{{fileExt}}
```

Cấu trúc thư mục định dạng mặc định sinh ra là: `Nghệ sĩ (nghệ sĩ album)/Album (Năm)/Số bài - Tên bài.Phần mở rộng`, album nhiều đĩa sẽ dưới thư mục album thêm thư mục `Disc N`. Người dùng có thể tham khảo định dạng này kết hợp bảng dưới tùy chỉnh:

**Mục cấu hình `MUSIC_RENAME_FORMAT` hỗ trợ (trên cơ sở mục cấu hình chung hỗ trợ thêm):**

| Mục cấu hình | Giải thích |
| --- | --- |
| `artist` | Nghệ sĩ, nhiều nghệ sĩ phân tách bằng ` / ` |
| `artists` | Danh sách nghệ sĩ |
| `album_artist` | Nghệ sĩ album |
| `album` | Tên album |
| `track` | Số bài, hiển thị bù số 0 hai chữ số, như `01` |
| `track_number` | Số thứ tự bài |
| `total_tracks` | Tổng số bài trong album |
| `disc_number` | Số đĩa |
| `total_discs` | Tổng số đĩa của album |
| `audio_format` | Định dạng âm thanh, như `FLAC`, `MP3` |
| `bit_depth` | Độ sâu bit âm thanh, như `8bit`, `24bit` |
| `sample_rate` | Tần số lấy mẫu |
| `bitrate` | Tốc độ bit |
| `duration` | Thời lượng (giây) |
| `isrc` | Mã ghi âm tiêu chuẩn quốc tế ISRC |
| `version` | Phiên bản, như `đĩa đơn`, `bản remaster` v.v. |

> Âm nhạc không có khái niệm mùa tập, biến phim bộ như `season`, `episode` không áp dụng cho âm nhạc; âm nhạc hiện cũng không áp dụng từ nhận diện tùy chỉnh phim ảnh.
{.is-info}

# Hỗ trợ nhiều thư mục và phân loại

Khớp đường dẫn và kết nối lưu trữ của V3 xem [Thư mục và đường dẫn](/vi/directories), [Lưu trữ và quản lý tập tin](/vi/storage). Phân loại tự động hiện tại dùng quy trình phân loại, quy tắc, xem trước, phân tích ảnh hưởng và phát hành của giao diện, giải thích đầy đủ xem [Phân loại tự động](/vi/classification). YAML cũ và ví dụ viết quy tắc theo trường gốc TMDB dưới đây để tham khảo phiên bản lịch sử tương ứng, không thay thế danh mục trường V3.


Trong `Cài đặt` có thể thống nhất đặt thư mục tải xuống và thư viện media, có thể thêm nhiều mục cấu hình thư mục, hệ thống khớp lần lượt theo thứ tự, **thư mục đầu tiên khớp điều kiện làm thư mục sử dụng**. Kéo thẻ để điều chỉnh thứ tự ưu tiên của mục thư mục, thông thường thư mục cần chi tiết hóa cần điều chỉnh lên phía trước mới có hiệu lực.

**Thư mục tải xuống và thư mục thư viện media đều hỗ trợ hệ thống phân loại hai cấp:**
- Phân loại cấp một là `Loại media`, cố định chia thành: `Phim lẻ`, `Phim bộ`.
- Phân loại cấp hai là `Thể loại media`, qua chiến lược phân loại kết hợp metadata của TheMovieDb xác định phân loại.

**Khi đặt thư mục xin chú ý các đặc tính sau:**
- `Loại media` và `Thể loại media` là điều kiện phán đoán dùng thư mục này, khớp theo metadata của media, `Tất cả` đại diện khớp đạt.
- `Phân loại tự động` chỉ khi `Loại media` và `Thể loại media` ít nhất một trong hai là `Tất cả` mới có hiệu lực.
- Khi `Phân loại tự động` là `Tắt`, thư mục lấy đường dẫn đã đặt làm chuẩn, không tự động tạo thư mục con.
- Khi `Phân loại tự động` là `Bật`:
   1. Nếu `Loại media` là `Tất cả`, `Thể loại media` là `Tất cả`, sẽ tự động dưới đường dẫn đã đặt sinh thư mục phân loại cấp một và thư mục phân loại cấp hai;
   2. Nếu `Loại media` **không** là `Tất cả`, `Thể loại media` là `Tất cả`, sẽ tự động dưới đường dẫn đã đặt tạo thư mục phân loại cấp hai;
   3. Nếu `Loại media` **không** là `Tất cả`, `Thể loại media` **không** là `Tất cả`, lấy đường dẫn đã đặt làm chuẩn không tự động tạo thư mục con.

## Chiến lược phân loại cấp hai

V3 duy trì phân loại trong "Cài đặt → Lưu trữ & Thư mục → Chiến lược phân loại tự động", không cần sửa YAML:

1. Trong "Danh mục phân loại" đặt tên và đường dẫn tương đối, và chọn phân loại mặc định khi không khớp cho phim lẻ, phim bộ, âm nhạc. Thư mục gốc tải xuống hoặc thư viện media thực tế vẫn cấu hình trong cài đặt thư mục.
2. Trong "Quy tắc phân loại" đặt điều kiện và phân loại xếp vào. Quy tắc khớp từ trên xuống dưới, điều đầu tiên trúng thì có hiệu lực; có thể chọn đồng thời thỏa mãn hoặc thỏa mãn bất kỳ điều kiện nào. Quy tắc mới mặc định tắt, cấu hình xong rồi bật.
3. Trong "Kiểm tra và lưu" tìm kiếm và chọn media, hệ thống đọc chi tiết đầy đủ rồi hiển thị kết quả phân loại. Bấm quy tắc khớp có thể quay lại sửa; khi gợi ý thông tin không đủ, nên kiểm tra trường thiếu hoặc cách bổ sung thông tin trong cài đặt nâng cao.
4. Bấm "Kiểm tra quy tắc hiện tại", xác nhận thay đổi phân loại của bản ghi gần đây rồi lưu. Khi không có mẫu hoặc không đọc được chi tiết sẽ gợi ý rõ ràng. Lưu chỉ cập nhật cấu hình phân loại, không di chuyển tập tin hiện có.

Cài đặt nâng cao cung cấp nguồn thông tin, chi tiết khớp, khôi phục mặc định và quay lại phiên bản. Khi quy tắc bị trang khác cập nhật, có thể tải lại, cũng có thể giữ sửa đổi lần này rồi kiểm tra lại.

Mẫu mặc định bản mới giữ "Chưa phân loại" cho phim lẻ thiếu thông tin ngôn ngữ, đặt tên phim bộ bao phủ nhiều quốc gia châu Á là "Phim châu Á", và bổ sung phim hoạt hình khác cùng khu vực như Canada. Phân loại hiện có không tự động viết lại; sau khi khôi phục mặc định cần kiểm tra và lưu mới có hiệu lực.

Trong mẫu mặc định, phim bộ có loại chứa "Trẻ em" ưu tiên xếp vào "Trẻ em", hoạt hình còn lại rồi lần lượt khớp "Hoạt hình Trung Quốc", "Anime Nhật" và "Hoạt hình khác". Chiến lược đã lưu có thể kéo "Trẻ em" đến trước "Hoạt hình Trung Quốc", kiểm tra và lưu; khi không cần giữ quy tắc tùy chỉnh, cũng có thể khôi phục mặc định rồi kiểm tra và lưu.

Dưới đây là giải thích cấu hình YAML của phiên bản cũ. V3 khi di chuyển lần đầu giữ kết quả phân loại của quy tắc cũ, sửa đổi sau khi di chuyển xong xin dùng giao diện.

Có thể qua sửa tập tin `/config/category.yaml` tùy chỉnh chiến lược phân loại cấp hai, cũng có thể qua plugin `Chiến lược phân loại cấp hai` sửa.

Dưới đây là tập tin cấu hình chiến lược phân loại cấp hai mặc định, kết hợp giải thích có thể tùy chỉnh phân loại cấp hai:
```yaml
# Cấu hình chiến lược phân loại phim lẻ
movie:
  # Tên phân loại đồng thời cũng là tên thư mục
  Phim hoạt hình:
    # Khớp loại nội dung genre_ids, 16 là hoạt hình
    genre_ids: '16'
  Phim Hoa ngữ:
    # Khớp ngôn ngữ
    original_language: 'zh,cn,bo,za'
  # Khi không khớp điều kiện trên, phân loại là phim ngoại ngữ
  Phim ngoại ngữ:

# Cấu hình chiến lược phân loại phim bộ
tv:
  # Tên phân loại đồng thời cũng là tên thư mục
  Hoạt hình Trung Quốc:
    # Khớp loại nội dung genre_ids, 16 là hoạt hình
    genre_ids: '16'
    # Khớp quốc gia origin_country, CN là Trung Quốc đại lục, TW là Đài Loan Trung Quốc, HK là Hồng Kông Trung Quốc
    origin_country: 'CN,TW,HK'
  Anime Nhật:
    # Khớp loại nội dung genre_ids, 16 là hoạt hình
    genre_ids: '16'
    # Khớp quốc gia origin_country, JP là Nhật Bản
    origin_country: 'JP'
  Phim tài liệu:
     # Khớp loại nội dung genre_ids, 99 là phim tài liệu
    genre_ids: '99'
  Trẻ em:
    # Khớp loại nội dung genre_ids, 10762 là trẻ em
    genre_ids: '10762'
  Tạp kỹ:
    # Khớp loại nội dung genre_ids, 10764 10767 đều là tạp kỹ
    genre_ids: '10764,10767'
  Phim Trung Quốc:
    # Khớp quốc gia origin_country, CN là Trung Quốc đại lục, TW là Đài Loan Trung Quốc, HK là Hồng Kông Trung Quốc
    origin_country: 'CN,TW,HK'
  Phim Âu Mỹ:
    # Khớp quốc gia origin_country, danh sách quốc gia Âu Mỹ chính
    origin_country: 'US,FR,GB,DE,ES,IT,NL,PT,RU,UK'
  Phim Nhật Hàn:
    # Khớp quốc gia origin_country, danh sách quốc gia châu Á chính
    origin_country: 'JP,KP,KR,TH,IN,SG'
  # Không khớp phân loại trên, thì đặt tên là chưa phân loại
  Chưa phân loại:
```

**Giải thích cấu hình chiến lược phân loại cấp hai:**
1. Tập tin cấu hình này dùng cấu hình chiến lược phân loại phim lẻ và phim bộ, sau khi cấu hình chương trình sẽ theo tên chiến lược phân loại đã cấu hình **khớp lần lượt từ trên xuống dưới** xác định phân loại, tập tin cấu hình dùng định dạng `yaml`, cần nghiêm ngặt phù hợp quy tắc cú pháp.
2. Tên phân loại cấp một trong tập tin cấu hình: `movie`, `tv` là tên cố định không thể sửa, **tên cấp hai đồng thời cũng là tên thư mục**, sẽ theo thứ tự khớp được chương trình **theo tên này lập thư mục cấp hai**.
3. Nhiều điều kiện phán đoán dưới cùng một tên phân loại là quan hệ `và`, nhiều giá trị trong một điều kiện phán đoán là quan hệ `hoặc`, nối bằng `,`. Điều kiện phán đoán hỗ trợ có:
   - `original_language` ngôn ngữ, ý nghĩa cụ thể tham khảo từ điển dưới đây.
   - `production_countries` quốc gia hoặc khu vực (phim lẻ), `origin_country` quốc gia hoặc khu vực (phim bộ), ý nghĩa cụ thể tham khảo từ điển dưới đây.
   - `genre_ids` loại nội dung, ý nghĩa cụ thể tham khảo từ điển dưới đây.
   - `release_year` năm phát hành, định dạng: YYYY, phim lẻ thực tế tương ứng trường `release_date`, phim bộ thực tế tương ứng trường `first_air_date`, hỗ trợ đặt phạm vi, như: `YYYY-YYYY`
   - Trường cấp một khác API chi tiết themoviedb trả về, tham khảo API: [Phim lẻ](https://developer.themoviedb.org/reference/movie-details), [Phim bộ](https://developer.themoviedb.org/reference/tv-series-details).
4. Giá trị điều kiện ! biểu thị loại trừ giá trị đó, thông thường dùng cho tình huống phân loại riêng một tiểu loại trong phân loại, đồng thời không cần xét thứ tự phân loại

**Từ điển loại nội dung `genre_ids`:**
```
# Chú ý một số tiếng Trung và tiếng Anh không giống nhau
#	28	Action
#	12	Adventure
#	16	Animation
#	35	Comedy
#	80	Crime
#	99	Documentary
#	18	Drama
#	10751	Family
#	14	Fantasy
#	36	History
#	27	Horror
#	10402	Music
#	9648	Mystery
#	10749	Romance
#	878  Science Fiction
#	10770	TV Movie
#	53	Thriller
#	10752	War
#	37	Western
#	28	Hành động
#	12	Phiêu lưu
#	16	Hoạt hình
#	35	Hài
#	80	Tội phạm
#	99	Tài liệu
#	18	Chính kịch
#	10751	Gia đình
#	14	Kỳ ảo
#	36	Lịch sử
#	27	Kinh dị
#	10402	Âm nhạc
#	9648	Bí ẩn
#	10749	Lãng mạn
#	878	Khoa học viễn tưởng
#	10770	Phim truyền hình
#	53	Gây cấn
#	10752	Chiến tranh
#	37	Miền Tây
```

**Từ điển ngôn ngữ `original_language`:**
```
#	af	Tiếng Afrikaans
#	ar	Tiếng Ả Rập
#	az	Tiếng Azerbaijan
#	be	Tiếng Bỉ
#	bg	Tiếng Bulgaria
#	ca	Tiếng Catalan
#	cs	Tiếng Séc
#	cy	Tiếng Wales
#	da	Tiếng Đan Mạch
#	de	Tiếng Đức
#	dv	Tiếng Divehi
#	el	Tiếng Hy Lạp
#	en	Tiếng Anh
#	eo	Quốc tế ngữ
#	es	Tiếng Tây Ban Nha
#	et	Tiếng Estonia
#	eu	Tiếng Basque
#	fa	Tiếng Ba Tư
#	fi	Tiếng Phần Lan
#	fo	Tiếng Faroe
#	fr	Tiếng Pháp
#	gl	Tiếng Galicia
#	gu	Tiếng Gujarati
#	he	Tiếng Hebrew
#	hi	Tiếng Hindi
#	hr	Tiếng Croatia
#	hu	Tiếng Hungary
#	hy	Tiếng Armenia
#	id	Tiếng Indonesia
#	is	Tiếng Iceland
#	it	Tiếng Ý
#	ja	Tiếng Nhật
#	ka	Tiếng Gruzia
#	kk	Tiếng Kazakh
#	kn	Tiếng Kannada
#	ko	Tiếng Triều Tiên
#	kok	Tiếng Konkani
#	ky	Tiếng Kyrgyz
#	lt	Tiếng Litva
#	lv	Tiếng Latvia
#	mi	Tiếng Maori
#	mk	Tiếng Macedonia
#	mn	Tiếng Mông Cổ
#	mr	Tiếng Marathi
#	ms	Tiếng Mã Lai
#	mt	Tiếng Malta
#	nb	Tiếng Na Uy (Bokmål)
#	nl	Tiếng Hà Lan
#	ns	Tiếng Sotho Bắc
#	pa	Tiếng Punjab
#	pl	Tiếng Ba Lan
#	pt	Tiếng Bồ Đào Nha
#	qu	Tiếng Quechua
#	ro	Tiếng Romania
#	ru	Tiếng Nga
#	sa	Tiếng Phạn
#	se	Tiếng Sami Bắc
#	sk	Tiếng Slovak
#	sl	Tiếng Slovenia
#	sq	Tiếng Albania
#	sv	Tiếng Thụy Điển
#	sw	Tiếng Swahili
#	syr	Tiếng Syria
#	ta	Tiếng Tamil
#	te	Tiếng Telugu
#	th	Tiếng Thái
#	tl	Tiếng Tagalog
#	tn	Tiếng Tswana
#	tr	Tiếng Thổ Nhĩ Kỳ
#	ts	Tiếng Tsonga
#	tt	Tiếng Tatar
#	uk	Tiếng Ukraina
#	ur	Tiếng Urdu
#	uz	Tiếng Uzbek
#	vi	Tiếng Việt
#	xh	Tiếng Xhosa
#	zh	Tiếng Trung
#	cn	Tiếng Trung
#	zu	Tiếng Zulu
```

**Từ điển quốc gia khu vực `origin_country`/`production_countries`:**
```
#	AR	Argentina
#	AU	Úc
#	BE	Bỉ
#	BR	Brazil
#	CA	Canada
#	CH	Thụy Sĩ
#	CL	Chile
#	CO	Colombia
#	CZ	Séc
#	DE	Đức
#	DK	Đan Mạch
#	EG	Ai Cập
#	ES	Tây Ban Nha
#	FR	Pháp
#	GR	Hy Lạp
#	HK	Hồng Kông
#	IL	Israel
#	IN	Ấn Độ
#	IQ	Iraq
#	IR	Iran
#	IT	Ý
#	JP	Nhật Bản
#	MM	Myanmar
#	MO	Ma Cao
#	MX	Mexico
#	MY	Malaysia
#	NL	Hà Lan
#	NO	Na Uy
#	PH	Philippines
#	PK	Pakistan
#	PL	Ba Lan
#	RU	Nga
#	SE	Thụy Điển
#	SG	Singapore
#	TH	Thái Lan
#	TR	Thổ Nhĩ Kỳ
#	US	Mỹ
#	VN	Việt Nam
#	CN	Trung Quốc đại lục
#	GB	Anh
#	TW	Đài Loan Trung Quốc
#	NZ	New Zealand
#	SA	Ả Rập Xê Út
#	LA	Lào
#	KP	Triều Tiên Bắc Triều Tiên
#	KR	Hàn Quốc Nam Triều Tiên
#	PT	Bồ Đào Nha
#	MN	Mông Cổ
```

## Ví dụ cấu hình thư mục

**Ví dụ các tình huống phân loại:**

```
* Giả sử thư mục gốc là: /video

1, Cần phân loại tự động cấp một và cấp hai

- Đường dẫn: /video
  Loại: Tất cả
  Thể loại: Tất cả
  Phân loại tự động: Bật
  
2, Phân loại cấp một thủ công, phân loại cấp hai tự động

- Đường dẫn: /video/Phim lẻ
  Loại: Phim lẻ
  Thể loại: Tất cả
  Phân loại tự động: Bật

- Đường dẫn: /video/Phim bộ
  Loại: Phim bộ
  Thể loại: Tất cả
  Phân loại tự động: Bật
  

3, Phân loại cấp một thủ công, cấp hai không phân loại

- Đường dẫn: /video/Phim lẻ
  Loại: Phim lẻ
  Thể loại: Tất cả
  Phân loại tự động: Tắt

- Đường dẫn: /video/Phim bộ
  Loại: Phim bộ
  Thể loại: Tất cả
  Phân loại tự động: Tắt


4, Không cần phân loại

- Đường dẫn: /video/Khác
  Loại: Tất cả
  Thể loại: Tất cả
  Phân loại tự động: Tắt


5, Cấp một không phân loại, cấp hai phân loại tự động

- Đường dẫn: /video
  Loại: Phim lẻ
  Thể loại: Tất cả
  Phân loại tự động: Bật

- Đường dẫn: /video
  Loại: Phim bộ
  Thể loại: Tất cả
  Phân loại tự động: Bật
```

**Ví dụ thư mục cấp một riêng cho hoạt hình:**
```

1. Chỉ áp dụng v1.9.1-1+

2. Trong tập tin cấu hình chiến lược phân loại dưới movie/tv cấu hình tốt phân loại cấp hai hoạt hình, mục cấu hình anime đã bị loại bỏ

3. Trong cài đặt thư mục theo định dạng sau thêm thư mục, và nâng cao độ ưu tiên, chỉ là ví dụ, nguyên lý tương tự tên và đường dẫn đều có thể tự linh hoạt điều chỉnh, cũng có thể không thêm (lúc này ở dưới thư mục cấp hai phim lẻ/phim bộ)

- Đường dẫn: /video/Hoạt hình
   Loại: Phim lẻ
   Thể loại: Phim hoạt hình

- Đường dẫn: /video/Hoạt hình
   Loại: Phim bộ
   Thể loại: Hoạt hình Trung Quốc
```

# Sắp xếp thủ công hàng loạt

Khi có nhiều tập tin đặt tên tương tự không nhận diện được (ví dụ phim bộ có nhiều tập), thường cần sắp xếp thủ công hàng loạt, MoviePilot cung cấp cách xử lý hàng loạt để nhanh chóng sắp xếp thủ công tập tin:
- Trong chức năng `Quản lý tập tin` chọn cả một thư mục để sắp xếp.
- Trong `Bản ghi lịch sử` theo từ khóa truy vấn ra bản ghi liên quan đến phim bộ nào đó, chọn tất cả rồi chọn `Sắp xếp lại`.

**Sau khi bật hộp thoại sắp xếp, qua việc dùng các trường sau thực hiện chức năng sắp xếp hàng loạt:**
- **Tự động sắp xếp lại**: mọi tùy chọn đều không điền, lúc này dùng nhận diện tích hợp sắp xếp lại mọi tập tin.
- **Chỉ định số tập**: khi không nhận diện được số tập trực tiếp chỉ định số tập, ví dụ `1` biểu thị tập 1, `1-2` biểu thị tập 1-2 (hai tập gộp thành một tập tin), `1,3` biểu thị chỉ xử lý tập tin từ tập 1 đến tập 3.
- **Chỉ định Part**: khi không nhận diện được Part trực tiếp chỉ định Part, cần phù hợp cách viết biểu thức chính quy `(PART[0-9ABCI]{0,2}|^CD[0-9]{0,2}|^DVD[0-9]{0,2}|^DISK[0-9]{0,2}|^DISC[0-9]{0,2})`, ví dụ `Part1`, `PartC`, `PartIII`, `Cd1`, `Dvd2`, `Disk10`, `Disc12`.
  
- **Định vị số tập**: dùng biểu thức xác định vị trí số tập, chỗ giữ `{ep}` đại diện số tập. Ví dụ: `(BD)十二国記 第45話「東の海神 西の滄海 五章」(1440x1080 x264-10bpp flac).mkv`, `(BD)十二国記 第32話「風の万里 黎明の空　九章」(1440x1080 x264-10bpp flac).mkv` tổng 3 tập tin cần sắp xếp hàng loạt, ở đây có thể điền `(BD)十二国記 第{ep}話{a}(1440x1080 x264-10bpp flac).mkv`, `{ep}` biểu thị tập, `{a}` biểu thị tùy ý dùng một biến thay thế phần không cần nhưng lại không nhất quán, nếu ngoài số tập ra không có nội dung khác không giống, thì chỉ đánh dấu `{ep}` là được.
- **Độ lệch số tập**: tính toán trên số tập nhận diện, để giải quyết tình huống số tập trong tập tin không khớp số tập trong metadata media. Ví dụ `{ep}` định vị ra số tập là 11, thực tế là tập 1, ở đây điền `-10`, để ứng phó tình huống tuyển tập nhiều mùa. Với khi cần phép tính phức tạp, có thể dùng `EP` đại diện số tập nhận diện được để tính toán, như: `EP*2-1`.
