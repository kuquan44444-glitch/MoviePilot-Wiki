---
title: Trợ lý thông minh
description: Cấu hình và dùng trợ lý thông minh MoviePilot
published: 1
date: 2026-12-17T09:40:00.000Z
tags: Tiếng Việt
editor: markdown
dateCreated: 2026-04-20T12:01:10.386Z
---

# Tổng quan chức năng

MoviePilot V2 đã tích hợp năng lực trợ lý thông minh, có thể dùng để:

- Qua trang cài đặt `WEB` hoặc trình hướng dẫn khởi tạo hoàn thành cấu hình AI
- Qua `moviepilot agent ...` trong CLI tại máy trực tiếp phát khởi một yêu cầu trợ lý
- Trong kênh tin nhắn đã kết nối năng lực tương ứng, bằng văn bản, hình ảnh, tập tin, giọng nói v.v. tương tác với trợ lý thông minh
- Ở trang kết quả tìm kiếm tài nguyên thực hiện `Đề xuất thông minh AI`
- Trong lịch sử sắp xếp đối với một bản ghi thất bại hoặc đáng ngờ thực hiện `Trợ lý thông minh sắp xếp`

> Trợ lý thông minh không phải dịch vụ thứ ba triển khai độc lập, mà là một phần chương trình chính MoviePilot. Bật xong tức có thể dùng trong trang hiện có, CLI và kênh tin nhắn.
{.is-info}

# Trợ lý thông minh rốt cuộc làm được gì

Lõi của trợ lý thông minh không phải "trò chuyện cùng", mà là "đọc ngữ cảnh hiện tại + gọi công cụ MoviePilot + theo quy trình kỹ năng thực hiện".

Nói cách khác, nó không chỉ trả lời một câu gợi ý, mà có thể trong phạm vi quyền cho phép, thật sự đi truy vấn, phán đoán, sàng lọc, kích hoạt thao tác, thậm chí gửi kết quả lại cho bạn.

Nguồn năng lực trong mã hiện tại chủ yếu có ba tầng:

- **Công cụ tích hợp:** MoviePilot khi khởi động sẽ nạp cho trợ lý thông minh một bộ công cụ tích hợp, bao phủ năng lực hệ thống như media, đăng ký theo dõi, tải xuống, sắp xếp, trang nguồn, thư mục, quy trình công việc, plugin
- **Hệ thống kỹ năng:** Đối với quy trình phức tạp, trợ lý thông minh có thể đọc `SKILL.md` tích hợp hoặc tùy chỉnh, theo bước định sẵn tổ hợp công cụ thực hiện, chứ không phải mỗi lần đều thử loạn từ đầu
- **Mở rộng plugin:** Plugin đã cài không chỉ có thể cung cấp `/lệnh`, cũng có thể trực tiếp đăng ký công cụ Agent mới cho trợ lý thông minh

## 1. Truy xuất, nhận diện và đề xuất media

Trợ lý thông minh có thể:

- Tìm kiếm phim, phim truyền hình, anime, lấy chi tiết TMDB, thông tin mùa tập, thông tin diễn viên đoàn phim
- Theo tiêu đề tài nguyên, đường dẫn tập tin, nội dung tải xuống nhận diện thông tin media
- Truy vấn kế hoạch phát sóng phim truyền hình, hỗ trợ phán đoán "thiếu là mùa nào/tập nào"
- Lấy đề xuất hot, bảng xếp hạng xu hướng, và tham gia sàng lọc lần hai của `Đề xuất thông minh AI`

Câu hỏi điển hình:

- `Giúp tôi tìm mùa 2 The Last of Us`
- `Tiêu đề torrent này rốt cuộc là phim nào`
- `Phim này bây giờ cập nhật tới tập mấy rồi`

## 2. Tìm kiếm tài nguyên, sàng lọc kết quả và phát khởi tải xuống

Trợ lý thông minh không chỉ có thể "gợi ý tìm gì", còn có thể trực tiếp đi chuỗi tìm kiếm tải xuống:

- Trước tìm kiếm media, lấy `TMDB / ID Douban` chính xác
- Lại gọi công cụ tìm kiếm trang nguồn tra tài nguyên
- Theo điều kiện miễn phí, độ phân giải, nhóm sản xuất, số seed v.v. tiếp tục sàng lọc kết quả
- Xác nhận xong trực tiếp thêm tác vụ tải xuống
- Truy vấn cấu hình trình tải hiện tại, tác vụ tải xuống, tiến độ, nhãn, lịch sử tải xuống
- Đối với tác vụ tải xuống thực hiện thao tác truy vấn, xóa, sửa v.v.

Câu hỏi điển hình:

- `Giúp tôi tìm tài nguyên Dune 2, ưu tiên 2160p và miễn phí`
- `Xem bây giờ những tải xuống nào kẹt rồi`
- `Xóa tác vụ tải xuống này và dọn tập tin`

## 3. Quản lý đăng ký theo dõi và xử lý thiếu tập

Trợ lý thông minh có thể trực tiếp tham gia vòng đời đăng ký theo dõi:

- Thêm mới, truy vấn, cập nhật, xóa đăng ký theo dõi
- Kích hoạt một đăng ký theo dõi lập tức tìm bổ sung
- Truy vấn đăng ký theo dõi hot, lịch sử đăng ký theo dõi, chia sẻ đăng ký theo dõi
- Trước thêm tải xuống hoặc đăng ký theo dõi, trước kiểm tra media đã ở thư viện chưa, đã đăng ký theo dõi chưa, tránh trùng

Câu hỏi điển hình:

- `Giúp tôi đăng ký theo dõi mùa 2 Severance`
- `Xem đăng ký theo dõi này vì sao chưa bổ sung đủ`
- `Phim này đã đăng ký theo dõi chưa`

## 4. Sắp xếp, thư viện media và hệ thống tập tin

Phần này là một trong những tình huống trợ lý thông minh thích hợp phát huy nhất:

- Truy vấn lịch sử sắp xếp, bản ghi thất bại, nguyên nhân thất bại, đường dẫn nguồn và đường dẫn đích
- Trực tiếp gọi công cụ sắp xếp, đối với tập tin hoặc thư mục nhận diện lại và sắp xếp
- Truy vấn cấu hình thư mục, hoặc trực tiếp xem nội dung tập tin trong một thư mục thật
- Truy vấn trong máy chủ media đã tồn tại tác phẩm nào chưa, tránh tải trùng
- Truy vấn nội dung mới vào thư viện gần đây của Plex / Emby / Jellyfin

Nếu đã bật `AI_AGENT_RETRY_TRANSFER=true`, hệ thống còn có thể giao bản ghi sắp xếp thất bại tự động cho kỹ năng tích hợp `transfer-failed-retry` xử lý; cùng một lô tập tin thất bại sẽ gộp phân tích, lại thử lại hàng loạt.

Câu hỏi điển hình:

- `Giúp tôi phân tích nguyên nhân lần sắp xếp thất bại gần nhất`
- `Tập tin dưới thư mục này giúp tôi nhận diện và sắp xếp`
- `Xem trong Plex gần đây vào thư viện gì`
- `Phim này trong thư viện media đã có chưa`

## 5. Trang nguồn, trình tải, lập lịch và quy trình công việc xử lý sự cố

Trợ lý thông minh không chỉ hiểu "media", cũng có thể trực tiếp truy vấn và kiểm tra trạng thái chạy:

- Truy vấn cấu hình trang nguồn, dữ liệu người dùng trang nguồn, độ ưu tiên trang nguồn
- Kiểm tra tính liên thông trang nguồn
- Cập nhật cấu hình trang nguồn, hoặc qua tài khoản mật khẩu tự động làm mới Cookie / UA trang nguồn
- Truy vấn cấu hình trình tải
- Truy vấn và thủ công kích hoạt dịch vụ định kỳ
- Truy vấn và thủ công thực hiện quy trình công việc

Câu hỏi điển hình:

- `Kiểm tra trang nguồn này có liên thông được không`
- `Giúp tôi xem cấu hình trình tải có vấn đề rõ ràng không`
- `Liệt kê mọi tác vụ định kỳ hiện tại, và chạy một lần điểm danh`
- `Quy trình công việc này thất bại ở bước nào`

## 6. Liên động plugin, phân phát lệnh và vận hành nâng cao

Nếu hệ thống cài plugin, trợ lý thông minh còn có thể tiếp tục mở rộng năng lực:

- Truy vấn plugin đã cài
- Truy vấn lệnh, hành động, dịch vụ định kỳ plugin phơi bày cho hệ thống
- Trực tiếp kích hoạt `/lệnh` hệ thống và `/lệnh` plugin
- Tự động nạp công cụ Agent plugin cung cấp

Ngoài ra, trong công cụ tích hợp hiện tại còn gồm một số năng lực thiên nâng cao hơn:

- Đọc, biên tập, ghi tập tin văn bản tại máy
- Thực hiện lệnh Shell tại máy
- Dùng cách tự động hóa trình duyệt Playwright mở trang web, nhấp nút, lấy nội dung

Những năng lực này rất thích hợp xử lý sự cố, nhưng thường cũng nghĩa là yêu cầu quyền cao hơn.

Câu hỏi điển hình:

- `Liệt kê plugin đã cài hiện tại, và mỗi plugin có những lệnh nào`
- `Giúp tôi thực hiện /sites xem trạng thái trang nguồn`
- `Mở trang web này giúp tôi xem có phải đăng nhập hết hạn không`

## 7. Văn bản, hình ảnh, tập tin, giọng nói và trả lời tương tác

Trợ lý thông minh hỗ trợ không chỉ thuần văn bản:

- Văn bản: đối thoại bình thường, hỏi đáp, phân tích, thực hiện chỉ lệnh
- Hình ảnh: mô hình hỗ trợ đa phương thức thì trực tiếp xem ảnh; không hỗ trợ thì tự động chuyển thành đường dẫn đính kèm tại máy tiếp tục xử lý
- Tập tin: trước lưu tới thư mục tạm, lại cung cấp `local_path` cho trợ lý thông minh xử lý
- Giọng nói / âm thanh: tin nhắn thoại hoặc đính kèm âm thanh sẽ chuyển thành văn bản trước, lại tiếp tục đối thoại; trong kênh hỗ trợ gửi giọng nói thật, cũng có thể truyền về trả lời giọng nói
- Nút: trong kênh tin nhắn hỗ trợ nút và gọi lại, trợ lý thông minh có thể chủ động gửi nút để bạn nhấp chọn, chứ không phải lặp lại truy hỏi

Vì vậy bạn có thể hiểu nó thành:

- Vừa có thể phân tích vấn đề
- Cũng có thể động tay tra hệ thống
- Còn có thể trong phạm vi nhất định trực tiếp thay bạn thực hiện thao tác thật trong MoviePilot

# Bật nhanh

## Cách một: trình hướng dẫn cài đặt

`moviepilot setup --wizard` của CLI tại máy có thể hoàn thành cấu hình tham số AI thường dùng. Khởi tạo lần đầu Web V3 chỉ tạo quản trị viên và API Key, trợ lý thông minh sau đăng nhập vào cài đặt hệ thống cấu hình; đừng theo số bước trình hướng dẫn V1, V2 thao tác.

## Cách hai: cài đặt hệ thống

Cũng có thể trong `Cài đặt -> Hệ thống -> Cài đặt cơ bản` điều chỉnh sau tham số liên quan trợ lý thông minh. Sửa xong nhấp `Lưu` ở đáy trang có hiệu lực.

# Quan hệ tương ứng mục cài đặt WEB

Giao diện đã cung cấp lối vào cấu hình trực quan cho tham số trợ lý thông minh thường dùng. Khi bạn không cần thủ công biên tập biến môi trường, có thể theo trường giao diện dưới đây cài đặt.

> Trước mở `Bật trợ lý thông minh` xong, các trường trợ lý thông minh, LLM, đầu vào ảnh, đầu vào âm thanh, đầu ra âm thanh, tiếp quản sắp xếp thất bại, đề xuất thông minh khác mới hiển thị; trường liên quan âm thanh cần theo nhu cầu mở `Hỗ trợ đầu vào âm thanh` hoặc `Hỗ trợ đầu ra âm thanh` xong mới mở rộng.
{.is-info}

| Tham số | Trường giao diện WEB | Vị trí cài đặt và giải thích |
| --- | --- | --- |
| `AI_AGENT_ENABLE` | `Bật trợ lý thông minh` | Công tắc tổng; ở bước 7 trình hướng dẫn cài đặt hoặc `Cài đặt -> Hệ thống -> Cài đặt cơ bản` mở |
| `AI_AGENT_GLOBAL` | `Trợ lý thông minh toàn cục` | Mở xong, đối thoại tin nhắn mặc định đi trợ lý trả lời, không cần mỗi lần dùng lệnh `/ai` |
| `AI_AGENT_VERBOSE` | `Chế độ lắm lời` | Mở xong, trợ lý thông minh trả lời sẽ hiển thị quá trình gọi công cụ, thích hợp xử lý sự cố |
| `AI_AGENT_PET` | `Hình tượng trợ lý mặc định` | Hình tượng trợ lý góc phải dưới trang dùng khi người dùng chưa chọn riêng, để trống là robot tích hợp, chi tiết xem [Hình tượng trợ lý](#hình-tượng-trợ-lý) dưới đây |
| `LLM_PROVIDER` | `Nhà cung cấp LLM` | Từ danh sách thả xuống giao diện chọn nhà cung cấp dịch vụ mô hình phiên bản hiện tại hỗ trợ |
| `LLM_BASE_URL` | `URL cơ sở LLM` | Địa chỉ API LLM tùy chỉnh; khi dùng dịch vụ tương thích OpenAI, địa chỉ trung chuyển hoặc cổng riêng điền |
| `LLM_API_KEY` | `Khóa API LLM` | Điền API Key nhà cung cấp dịch vụ mô hình cung cấp |
| `LLM_MODEL` | `Tên mô hình LLM` | Có thể thủ công nhập, cũng có thể sau khi điền nhà cung cấp, khóa và URL cơ sở nhấp biểu tượng làm mới nạp danh sách mô hình |
| `LLM_MAX_CONTEXT_TOKENS` | `Số Token ngữ cảnh tối đa LLM (K)` | Đơn vị là `K`, ví dụ `64` biểu thị giới hạn trên ngữ cảnh khoảng 64K Token |
| `LLM_THINKING_LEVEL` | `Cường độ suy nghĩ` | Có thể chọn `Tắt`, `Tự động`, `Tối thiểu`, `Thấp`, `Trung`, `Cao`, `Cực cao`, `Siêu cao`, hiệu quả thật tùy mô hình hỗ trợ |
| `AI_AGENT_JOB_INTERVAL` | `Đánh thức định kỳ` | Chọn `Không bật`, `1 giờ`, `3 giờ`, `6 giờ`, `12 giờ`, `24 giờ`, `1 tuần` hoặc `1 tháng` |
| `LLM_SUPPORT_IMAGE_INPUT` | `Mô hình hỗ trợ đầu vào ảnh` | Khi mô hình hỗ trợ ảnh đa phương thức mở; tắt xong ảnh sẽ lưu thành đính kèm tại máy và giao đường dẫn cho trợ lý thông minh |
| `LLM_SUPPORT_AUDIO_INPUT` | `Hỗ trợ đầu vào âm thanh` | Mở xong, trợ lý thông minh sẽ chuyển tin nhắn âm thanh người dùng gửi thành văn tự rồi xử lý |
| `AUDIO_INPUT_PROVIDER` | `Nhà cung cấp đầu vào âm thanh` | Dùng nhận diện tin nhắn âm thanh người dùng, hỗ trợ giao diện âm thanh OpenAI, giao diện tương thích Chat Audio và Xiaomi MiMo |
| `AUDIO_INPUT_API_KEY` | `Khóa API đầu vào âm thanh` | API Key dùng chuyển âm thanh đầu vào; độc lập với `Khóa API LLM` |
| `AUDIO_INPUT_BASE_URL` | `URL cơ sở đầu vào âm thanh` | Giao diện chính thức OpenAI có thể để trống; dịch vụ loại Chat Audio hoặc dịch vụ tương thích OpenAI điền địa chỉ cơ sở tương ứng, MiMo mặc định `https://api.xiaomimimo.com/v1` |
| `AUDIO_INPUT_MODEL` | `Mô hình đầu vào âm thanh` | Tên mô hình chuyển giọng nói / âm thanh người dùng thành văn tự |
| `AUDIO_INPUT_LANGUAGE` | `Ngôn ngữ nhận diện` | Chỉ dùng khi chuyển giọng nói cung cấp gợi ý ngôn ngữ cho mô hình, ví dụ `zh`, `en`; không phải công tắc ngôn ngữ trả lời trợ lý thông minh |
| `LLM_SUPPORT_AUDIO_OUTPUT` | `Hỗ trợ đầu ra âm thanh` | Mở xong, trợ lý thông minh có thể gửi trả lời giọng nói trên kênh hỗ trợ |
| `AUDIO_OUTPUT_PROVIDER` | `Nhà cung cấp đầu ra âm thanh` | Dùng sinh trả lời giọng nói, hỗ trợ giao diện âm thanh OpenAI, giao diện tương thích Chat Audio và Xiaomi MiMo |
| `AUDIO_OUTPUT_API_KEY` | `Khóa API đầu ra âm thanh` | API Key dùng tổng hợp giọng nói; độc lập với `Khóa API LLM` |
| `AUDIO_OUTPUT_BASE_URL` | `URL cơ sở đầu ra âm thanh` | Giao diện chính thức OpenAI có thể để trống; dịch vụ loại Chat Audio hoặc dịch vụ tương thích OpenAI điền địa chỉ cơ sở tương ứng, MiMo mặc định `https://api.xiaomimimo.com/v1` |
| `AUDIO_OUTPUT_MODEL` | `Mô hình đầu ra âm thanh` | Tên mô hình chuyển trả lời văn tự thành giọng nói |
| `AUDIO_OUTPUT_VOICE` | `Âm sắc giọng nói` | Định danh người phát âm / âm sắc dùng tổng hợp giọng nói |
| `AUDIO_OUTPUT_INCLUDE_TEXT` | `Trả lời giọng nói kèm văn tự` | Khi gửi trả lời giọng nói, đồng thời lại kèm một bản nội dung văn tự |
| `AI_AGENT_RETRY_TRANSFER` | `Tiếp quản thông minh sắp xếp tập tin thất bại` | Mở xong, bản ghi sắp xếp thất bại có thể do trợ lý thông minh tự động phân tích và thử sắp xếp lại |
| `AI_RECOMMEND_ENABLED` | `Đề xuất thông minh kết quả tìm kiếm` | Mở xong, trang kết quả tìm kiếm tài nguyên sẽ hiển thị lối vào `Đề xuất thông minh AI` |
| `AI_RECOMMEND_USER_PREFERENCE` | `Sở thích người dùng` | Chỉ hiển thị sau khi mở `Đề xuất thông minh kết quả tìm kiếm`; dùng mô tả sở thích đề xuất, ví dụ `4K WEB-DL Dolby Vision` |
| `AI_RECOMMEND_MAX_ITEMS` | `Giới hạn trên số mục phân tích đề xuất thông minh` | Chỉ hiển thị sau khi mở `Đề xuất thông minh kết quả tìm kiếm`; giới hạn số kết quả tìm kiếm đưa vào trợ lý thông minh phân tích |

Sau này trong `Cài đặt -> Hệ thống -> Cài đặt cơ bản` điều chỉnh tham số LLM, có thể nhấp `Kiểm tra gọi` xác minh `Nhà cung cấp LLM`, `URL cơ sở LLM`, `Khóa API LLM` và `Tên mô hình LLM` có dùng được không.

> `Hỗ trợ đầu vào âm thanh` và `Hỗ trợ đầu ra âm thanh` là hai công tắc độc lập. Thật sự có nhận diện được giọng nói không, có truyền về giọng nói được không, vẫn tùy cấu hình `AUDIO_INPUT_*` / `AUDIO_OUTPUT_*` có dùng được không, cùng bản thân kênh tin nhắn hiện tại có hỗ trợ không.
{.is-info}

Mục nâng cao hoàn chỉnh và giá trị mặc định thật xem [Chỉ mục mục cấu hình](/vi/configuration-reference); nguồn cấu hình và lối vào giao diện xem [Tham chiếu cấu hình](/vi/configuration). Lấy trường phiên bản triển khai hiện tại hỗ trợ làm chuẩn, không đem Key dịch vụ tìm kiếm hoặc tham số mô hình trong hướng dẫn cũ trực tiếp áp vào cấu hình bản mới.

# Gợi ý cấu hình cơ bản

`LLM_TEMPERATURE` để trống không ghi đè giá trị mặc định nhà cung cấp; `LLM_API_PROTOCOL` và `LLM_WEB_SEARCH_MODE` nên cấu hình theo điểm cuối đã chọn và năng lực mô hình. Danh mục mô hình, giao thức và giá trị mặc định trường xem [Tham chiếu cấu hình](/vi/configuration) và [Chỉ mục mục cấu hình](/vi/configuration-reference), đừng theo ví dụ cũ giả định một mô hình nào đó luôn dùng được.

Ít nhất cần chuẩn bị các mục sau:

- Trong WEB mở `Bật trợ lý thông minh` (`AI_AGENT_ENABLE`)
- Chọn `Nhà cung cấp LLM` (`LLM_PROVIDER`)
- Điền `Khóa API LLM` (`LLM_API_KEY`)
- Điền hoặc làm mới chọn `Tên mô hình LLM` (`LLM_MODEL`)
- Nếu hy vọng xử lý tin nhắn thoại, lại mở `Hỗ trợ đầu vào âm thanh`, và ít nhất cấu hình `Khóa API đầu vào âm thanh` và `Mô hình đầu vào âm thanh` dùng được

Gợi ý thường gặp:

- Nếu mô hình hoặc nền tảng hỗ trợ đầu vào đa phương thức, gợi ý giữ `LLM_SUPPORT_IMAGE_INPUT=true`
- Nếu chỉ cần "người dùng gửi giọng nói, hệ thống chuyển trước rồi tiếp tục đối thoại", trọng điểm xác nhận `LLM_SUPPORT_AUDIO_INPUT=true` và `AUDIO_INPUT_*` dùng được
- Nếu còn hy vọng trợ lý thông minh truyền về giọng nói, lại tiếp tục mở `LLM_SUPPORT_AUDIO_OUTPUT` và cấu hình `AUDIO_OUTPUT_MODEL` và `AUDIO_OUTPUT_VOICE`
- Key và địa chỉ cơ sở đầu vào/đầu ra âm thanh độc lập với LLM; dù LLM và giọng nói dùng chung một dịch vụ tương thích OpenAI, cũng xin điền Key và địa chỉ tương ứng trong `AUDIO_INPUT_*` / `AUDIO_OUTPUT_*`
- Nếu dùng giao diện tương thích OpenAI, có thể theo nhu cầu điền `LLM_BASE_URL`
- Nếu hy vọng trợ lý thông minh có thể trực tiếp dùng trong nhiều lối vào, có thể mở `AI_AGENT_GLOBAL`
- Nếu hy vọng hệ thống nền định kỳ kiểm tra tác vụ trợ lý, có thể cấu hình `AI_AGENT_JOB_INTERVAL`

# Hệ thống công cụ, hệ thống kỹ năng và ranh giới quyền

## Hệ thống công cụ

Trợ lý thông minh hiện tại không phải đóng chết vài hành động cố định, mà qua nhà máy công cụ nạp động bộ công cụ.

Điều này nghĩa là:

- Phiên bản MoviePilot khác nhau, số công cụ và phạm vi năng lực có thể tiếp tục mở rộng
- Plugin đã cài cũng có thể tiếp tục tiêm công cụ cho trợ lý thông minh
- "Năng lực thật" bạn thấy, nên lấy công cụ phiên bản hiện tại thật sự phơi bày làm chuẩn

Nếu bạn muốn xem phiên bản hiện tại rốt cuộc có những công cụ dùng được nào, có thể dùng:

```shell
moviepilot tool list
moviepilot tool show moviepilot_api
moviepilot tool run moviepilot_api operation_id=scheduler.list
```

Công cụ nghiệp vụ hiện tại thống nhất qua `operation_id` của `moviepilot_api` chọn năng lực, tham số lấy Schema `tool show` hiện tại làm chuẩn, không còn dùng tên công cụ nghiệp vụ độc lập cũ. MCP bên ngoài còn có lối vào trình tải, máy chủ media và cơ sở dữ liệu chuyên biệt, xem [MCP](/vi/mcp). Lệnh tại máy thêm tham khảo [CLI tại máy](/vi/cli).

## Hệ thống kỹ năng

Đối với quy trình phức tạp, trợ lý thông minh không nhất định chỉ dựa gọi công cụ một bước, cũng sẽ kết hợp hệ thống kỹ năng.

Kỹ năng tích hợp hiện tại đã bao phủ hướng gồm:

- `transfer-failed-retry`: tự động phân tích sắp xếp thất bại và thử lại hàng loạt
- `generate-identifiers`: sinh hoặc cập nhật từ nhận diện tùy chỉnh
- `command-dispatch`: cho nhu cầu ngôn ngữ tự nhiên khớp và thực hiện lệnh hệ thống hoặc plugin
- `moviepilot-api`: trực tiếp gọi API MoviePilot
- `moviepilot-update`: quy trình bảo trì nâng cấp, khởi động lại v.v.

Nếu tự bạn thêm thư mục kỹ năng dưới `CONFIG_DIR/agent/skills` và cung cấp `SKILL.md`, trợ lý thông minh cũng có thể coi nó thành mẫu quy trình mới dùng.

### Lệnh `/skills`: quản lý kỹ năng

`/skills` là lệnh từ xa trong kênh tin nhắn, dùng quản lý kỹ năng trợ lý thông minh dùng được. Nó khác `moviepilot agent`, không phải thực hiện trong CLI tại máy, mà gửi trong kênh tin nhắn đã kết nối `/lệnh` như Telegram, WeChat.

Nó chủ yếu có thể hoàn thành những việc này:

- Xem kỹ năng đã cài hiện tại, và phân biệt `Tích hợp`, `Tại máy`, `Nguồn kho`, `Sổ đăng ký cộng đồng`
- Duyệt nguồn kỹ năng công khai cấu hình trong `SKILL_MARKET`, mặc định gồm `ClawHub`, `openai/skills`, `anthropics/skills`, `vercel-labs/agent-skills`
- Theo `ID` kỹ năng, tên, mô tả, nhãn nguồn tìm kiếm kỹ năng chợ
- Cài kỹ năng chợ tới `CONFIG_DIR/agent/skills/<skill-id>/`
- Xóa kỹ năng không tích hợp; kỹ năng tích hợp MoviePilot tự mang chỉ có thể xem, không thể xóa
- Làm mới bộ nhớ đệm chợ kỹ năng, kéo lại danh sách kỹ năng công khai mới nhất

Cách dùng thường gặp (hai dòng cuối là lệnh chữ Trung hệ thống nhận, lần lượt nghĩa làm mới và tìm kiếm):

```text
/skills
/skills refresh
/skills 刷新
/skills weather
/skills 搜索 weather
```

Cách tương tác:

- Nếu kênh tin nhắn hiện tại hỗ trợ nút và gọi lại, gửi `/skills` xong sẽ trực tiếp xuất hiện nút `Kỹ năng đã cài`, `Chợ kỹ năng`, `Tìm kiếm`, `Cài đặt`, `Xóa`, `Làm mới`, `Đóng` v.v.
- Nếu kênh hiện tại không hỗ trợ nút, cũng có thể tiếp tục gửi chỉ lệnh văn bản: `1`, `2`, `搜索 <từ-khóa>` (tìm kiếm), `清除搜索` (xóa tìm kiếm), `安装 <số-thứ-tự>` (cài đặt), `删除 <số-thứ-tự>` (xóa), `n`, `p`, `返回` (quay lại), `刷新` (làm mới), `退出` (thoát)

Cần chú ý:

- Danh sách chợ của `/skills` đến từ cấu hình `SKILL_MARKET`; nếu không cấu hình nguồn chợ, lệnh vẫn có thể xem kỹ năng đã cài, nhưng sẽ không có mục chợ cài được
- `ClawHub` trong giao diện sẽ trình bày theo `Sổ đăng ký cộng đồng`, trước cài đặt nên tự phân biệt chất lượng và an toàn kỹ năng
- Kỹ năng tùy chỉnh bạn thủ công đặt dưới `CONFIG_DIR/agent/skills`, cũng sẽ xuất hiện trong danh sách đã cài của `/skills`

## Bộ nhớ và tác vụ định kỳ

Ngoài đối thoại tức thời, trợ lý thông minh còn mang hai loại cơ chế phụ trợ:

- **Phiên và bộ nhớ:** Phiên lưu theo người dùng và ID phiên đồng thời kiểm tra thuộc về, giữ trong bộ nhớ và dọn lịch sử bền vững là cài đặt khác nhau; sở thích dài hạn và kỹ năng tùy chỉnh bảo trì theo quy tắc thư mục Agent.
- **Tác vụ định kỳ tự chủ:** Qua hợp đồng `agent_task` hiện tại tạo, xem, tạm dừng và điều chỉnh, khi tạo cố định tài khoản thực hiện; nền dùng quyền thời gian thực của tài khoản đó, sẽ không tự động nâng thành quản trị viên.
- **Nhịp tim Jobs:** Việc cần làm trong `CONFIG_DIR/agent/jobs` là cơ chế kiểm tra khác, khi `AI_AGENT_JOB_INTERVAL` lớn hơn `0` bật kiểm tra chu kỳ; mặc định `0` không bật. Đừng coi nó thành công tắc tổng mọi tác vụ định kỳ đều phải bật.

Từ kênh tin nhắn tạo tác vụ định kỳ còn cần năng lực tác vụ của kênh tương ứng; tài khoản hoặc ủy quyền hết hạn sẽ ngăn thực hiện, tác vụ cũ có thể cần phiên gốc xác nhận lại. Hành vi hoàn chỉnh xem [Tài khoản thực hiện tác vụ tự chủ](https://github.com/jxxghp/MoviePilot/blob/v3/docs/agent-execution.md#自主任务执行账号).

## Ranh giới quyền

Không phải mọi lối vào, mọi người dùng đều có thể không giới hạn gọi mọi công cụ.

Cần đặc biệt chú ý:

- Nhiều năng lực loại truy vấn có thể trực tiếp dùng
- Nhưng thao tác rủi ro cao sửa cấu hình, xóa bản ghi, thực hiện `/lệnh`, kích hoạt lập lịch, chạy quy trình công việc, thực hiện lệnh tại máy, biên tập tập tin v.v., thường cần quyền quản trị viên
- Kênh tin nhắn qua `Quản lý người dùng → Ủy quyền kênh` phê duyệt và kiểm tra thời gian thực năng lực thành viên; liên kết tài khoản trang web cũng không thể vòng qua vô hiệu hoặc giới hạn quyền, xem [Người dùng và bảo mật](/vi/security)
- Năng lực hình ảnh, tập tin, giọng nói, nút v.v., cũng tùy bản thân kênh tin nhắn hiện tại có hỗ trợ không

Vì vậy, trợ lý thông minh là "trợ lý có công cụ", nhưng không phải "siêu quản trị viên vô điều kiện".

Tích hợp cấp quản trị viên bên ngoài cần hiểu riêng: MCP cùng API Agent tương thích OpenAI / Anthropic dùng `API_TOKEN` xác thực, máy khách nắm khóa này sẽ được coi là tích hợp Agent cấp quản trị viên đáng tin. Nó khác quyền UI người dùng đăng nhập thông thường trong trang WEB, cũng sẽ không vì một phiên người dùng thông thường nào đó mà tự động thu hẹp phạm vi năng lực. Chỉ nên cấu hình `API_TOKEN` cho máy khách, cổng hoặc hệ thống tự động hóa bạn tin cậy.

# Hình ảnh, tập tin và giọng nói

## Đầu vào ảnh

`LLM_SUPPORT_IMAGE_INPUT` là công tắc duy nhất năng lực ảnh hiện tại:

- Là `true` thì, ảnh sẽ gửi cho mô hình theo đầu vào đa phương thức
- Là `false` thì, ảnh sẽ không bị từ chối, mà tự động chuyển thành tập tin đính kèm, lưu đĩa xong cung cấp cho trợ lý thông minh bằng đường dẫn tập tin tại máy

## Đầu vào tập tin

Tập tin người dùng tải lên sẽ giữ tên tập tin gốc và metadata cơ bản, MoviePilot sẽ lưu tập tin tới thư mục tạm trước, lại cung cấp `local_path` cho trợ lý thông minh dùng.

Vị trí thư mục tạm ở:

```text
TEMP_PATH/agent_uploads/<session_id>/
```

Điều này nghĩa là:

- Không cần thêm thủ công dán nội dung tập tin vào trò chuyện
- Trợ lý thông minh có thể trực tiếp dựa đường dẫn tập tin tại máy xử lý tập tin gốc
- Tập tin sẽ dọn theo chiến lược dọn tập tin tạm hệ thống, số ngày giữ do `TEMP_FILE_DAYS` kiểm soát

## Đầu vào âm thanh và trả lời giọng nói

Năng lực giọng nói hiện tại của MoviePilot không phải trực tiếp nhúng trong LLM, mà qua trình quản lý năng lực âm thanh độc lập hoàn thành. Đầu vào âm thanh dùng `LLM_SUPPORT_AUDIO_INPUT` + `AUDIO_INPUT_*`, trả lời giọng nói dùng `LLM_SUPPORT_AUDIO_OUTPUT` + `AUDIO_OUTPUT_*`.

Mấy điểm then chốt trong mã hiện tại:

- Provider âm thanh tích hợp và đã đăng ký hiện tại có `openai`, `openai_chat_audio` và `mimo`
- `openai` áp dụng giao diện âm thanh chính thức OpenAI cùng dịch vụ tương thích giao diện âm thanh OpenAI
- `openai_chat_audio` áp dụng dịch vụ tương thích qua năng lực âm thanh Chat Completions hoàn thành chuyển văn bản hoặc đầu ra giọng nói
- `mimo` áp dụng Xiaomi MiMo, địa chỉ cơ sở mặc định là `https://api.xiaomimimo.com/v1`
- Đầu vào âm thanh và đầu ra giọng nói có thể chọn provider khác nhau, cũng có thể dùng Key, địa chỉ cơ sở và mô hình khác nhau
- `AUDIO_INPUT_API_KEY` / `AUDIO_OUTPUT_API_KEY` sẽ không tự động tái sử dụng `LLM_API_KEY`; nếu dùng cùng một dịch vụ với LLM, cũng cần điền cùng một Key trong trường âm thanh
- Giới hạn trên kích thước một âm thanh chuyển văn bản hiện tại là `10MB`; khi chỉ có âm thanh nhưng chuyển thất bại, hệ thống sẽ trực tiếp nhắc `Nhận diện giọng nói thất bại, xin thử lại sau`

### Kênh tin nhắn hiện tại đã kết nối

- `Telegram`: hỗ trợ nhận `voice` / `audio`, cũng hỗ trợ truyền về giọng nói thật
- `Chế độ ứng dụng WeChat doanh nghiệp` (`WECHAT_MODE=app`): hỗ trợ nhận giọng nói, chuyển giọng nói và truyền về giọng nói thật
- `Slack`, `Discord`, `QQ`, `VoceChat`, `SynologyChat`: hỗ trợ tải đính kèm âm thanh xuống rồi chuyển văn bản, trả lời mặc định hiện tại vẫn chủ yếu văn tự
- `Chế độ robot WeChat doanh nghiệp` (`WECHAT_MODE=bot`): hiện tại có thể nhận diện được "nhận là tin nhắn thoại", nhưng trong mã sẽ không tự động tải và chuyển giọng nói đó; nếu bạn cần tương tác giọng nói hoàn chỉnh, gợi ý đổi dùng chế độ ứng dụng

> `Ngôn ngữ nhận diện` tương ứng `AUDIO_INPUT_LANGUAGE`, chỉ dùng giai đoạn chuyển giọng nói cho mô hình một gợi ý ngôn ngữ, ví dụ `zh`, `en`. Nó sẽ không giới hạn trợ lý thông minh cuối cùng dùng ngôn ngữ gì trả lời, cũng không phải cài đặt ngôn ngữ giao diện WEB.
{.is-info}

## Ví dụ: dùng SiliconFlow cấu hình năng lực âm thanh

SiliconFlow cung cấp giao diện tương thích OpenAI, vì vậy trong MoviePilot nên kết nối theo cách nhà cung cấp `OpenAI`. Dưới đây dùng một bộ tên mô hình đã xuất hiện trong tài liệu chính thức SiliconFlow làm ví dụ:

- Mô hình đối thoại: `deepseek-ai/DeepSeek-V3`
- Mô hình chuyển âm thanh: `FunAudioLLM/SenseVoiceSmall`
- Mô hình tổng hợp giọng nói: `FunAudioLLM/CosyVoice2-0.5B`
- Âm sắc giọng nói: `FunAudioLLM/CosyVoice2-0.5B:alex`

### Trong WEB điền như vậy

| Trường WEB | Giá trị ví dụ | Giải thích |
| --- | --- | --- |
| `Nhà cung cấp LLM` | `OpenAI` | SiliconFlow kết nối theo giao diện tương thích OpenAI |
| `URL cơ sở LLM` | `https://api.siliconflow.cn/v1` | Chú ý giữ `/v1` cuối |
| `Khóa API LLM` | `sk-khóa-SiliconFlow-của-bạn` | Lấy từ bảng điều khiển SiliconFlow |
| `Tên mô hình LLM` | `deepseek-ai/DeepSeek-V3` | Mô hình đối thoại chính trợ lý thông minh |
| `Hỗ trợ đầu vào âm thanh` | `Bật` | Mở rộng và bật cài đặt liên quan chuyển âm thanh |
| `Nhà cung cấp đầu vào âm thanh` | `OpenAI` | SiliconFlow kết nối theo giao diện âm thanh tương thích OpenAI |
| `Khóa API đầu vào âm thanh` | `sk-khóa-SiliconFlow-của-bạn` | Key đầu vào âm thanh lưu độc lập, cần điền rõ ràng |
| `URL cơ sở đầu vào âm thanh` | `https://api.siliconflow.cn/v1` | Khi cùng nhà cung cấp với LLM cũng gợi ý điền rõ ràng |
| `Mô hình đầu vào âm thanh` | `FunAudioLLM/SenseVoiceSmall` | Dùng chuyển giọng nói thành văn tự |
| `Hỗ trợ đầu ra âm thanh` | `Bật` | Khi cần trả lời giọng nói mở |
| `Nhà cung cấp đầu ra âm thanh` | `OpenAI` | SiliconFlow kết nối theo giao diện âm thanh tương thích OpenAI |
| `Khóa API đầu ra âm thanh` | `sk-khóa-SiliconFlow-của-bạn` | Key đầu ra giọng nói lưu độc lập, cần điền rõ ràng |
| `URL cơ sở đầu ra âm thanh` | `https://api.siliconflow.cn/v1` | Khi cùng nhà cung cấp với LLM cũng gợi ý điền rõ ràng |
| `Mô hình đầu ra âm thanh` | `FunAudioLLM/CosyVoice2-0.5B` | Dùng chuyển trả lời văn tự thành giọng nói |
| `Âm sắc giọng nói` | `FunAudioLLM/CosyVoice2-0.5B:alex` | Dùng ví dụ âm sắc định sẵn hệ thống trong tài liệu SiliconFlow |
| `Ngôn ngữ nhận diện` | `zh` | Giọng nói tiếng Trung có thể dùng `zh`; tiếng Anh có thể đổi `en` |
| `Trả lời giọng nói kèm văn tự` | Theo nhu cầu bật | Khi hy vọng đồng thời nhận âm thanh và văn tự mở |

Nếu bạn qua biến môi trường hoặc biến nền tảng triển khai bảo trì cấu hình, cũng có thể trực tiếp viết thành:

```env
AI_AGENT_ENABLE=true
LLM_PROVIDER=openai
LLM_BASE_URL=https://api.siliconflow.cn/v1
LLM_API_KEY=sk-khóa-SiliconFlow-của-bạn
LLM_MODEL=deepseek-ai/DeepSeek-V3

LLM_SUPPORT_AUDIO_INPUT=true
AUDIO_INPUT_PROVIDER=openai
AUDIO_INPUT_API_KEY=sk-khóa-SiliconFlow-của-bạn
AUDIO_INPUT_BASE_URL=https://api.siliconflow.cn/v1
AUDIO_INPUT_MODEL=FunAudioLLM/SenseVoiceSmall
AUDIO_INPUT_LANGUAGE=zh

LLM_SUPPORT_AUDIO_OUTPUT=true
AUDIO_OUTPUT_PROVIDER=openai
AUDIO_OUTPUT_API_KEY=sk-khóa-SiliconFlow-của-bạn
AUDIO_OUTPUT_BASE_URL=https://api.siliconflow.cn/v1
AUDIO_OUTPUT_MODEL=FunAudioLLM/CosyVoice2-0.5B
AUDIO_OUTPUT_VOICE=FunAudioLLM/CosyVoice2-0.5B:alex
AUDIO_OUTPUT_INCLUDE_TEXT=true
```

> Key, địa chỉ cơ sở đầu vào âm thanh và đầu ra giọng nói đều độc lập với LLM. Khi dùng cùng một dịch vụ có thể điền cùng một giá trị, nhưng đừng chỉ điền `LLM_API_KEY` / `LLM_BASE_URL` rồi để trống trường âm thanh.
{.is-info}

> Tính khả dụng mô hình của SiliconFlow có thể điều chỉnh; nếu mô hình ví dụ sau này gỡ xuống hoặc bạn muốn đổi hiệu quả, xin lấy [Quảng trường mô hình](https://cloud.siliconflow.cn/models), [Tài liệu giọng nói chuyển văn bản](https://docs.siliconflow.cn/cn/api-reference/audio/create-audio-transcriptions) và [Tài liệu văn bản chuyển giọng nói](https://docs.siliconflow.cn/cn/userguide/capabilities/text-to-speech) của nó làm chuẩn.
{.is-info}

# Lối vào sử dụng

## WEB: đề xuất thông minh AI trang tìm kiếm

Khi `AI_RECOMMEND_ENABLED` mở, trang kết quả tìm kiếm tài nguyên có thể dựa kết quả hiện tại thực hiện đề xuất thông minh.

Đặc điểm hành vi hiện tại:

- Đề xuất là dựa kết quả tìm kiếm hiện tại sắp xếp/sàng lọc lần hai, sẽ không thay thế tìm kiếm gốc
- Khi chuyển xem `Kết quả đề xuất AI` và `Kết quả gốc`, điều kiện sàng lọc vốn có sẽ tự động lưu và khôi phục
- Khi đang tìm kiếm, trang sẽ ưu tiên trình bày tiến độ dạng luồng và xem trước kết quả, tránh cả trang trắng chờ

## WEB: trợ lý thông minh sắp xếp trong lịch sử

Trong `Lịch sử -> Lịch sử sắp xếp`, menu một bản ghi đã cung cấp thao tác `Trợ lý thông minh sắp xếp`.

Nó thích hợp xử lý:

- Bản ghi nhận diện sai nhưng rất khó thủ công sửa
- Bản ghi sắp xếp nguyên nhân thất bại phức tạp, cần phán đoán ngữ cảnh
- Tình huống hy vọng trợ lý thông minh kết hợp công cụ hệ thống phân tích lại và thực hiện sắp xếp

Quá trình thực hiện sẽ qua `SSE` đầu ra thời gian thực văn bản tiến độ cuộn, chứ không phải giả tạo phần trăm cố định. Tác vụ hoàn thành xong, danh sách sẽ tự động làm mới.

> `Trợ lý thông minh sắp xếp` là giao diện độc lập, không tương đương lệnh văn bản `/redo` truyền thống.
{.is-success}

## CLI: moviepilot agent

Chế độ CLI tại máy, có thể trực tiếp gửi yêu cầu cho trợ lý thông minh:

```shell
moviepilot agent Giúp tôi phân tích nguyên nhân lần tìm kiếm thất bại gần nhất
moviepilot agent --user-id admin Giúp tôi kiểm tra cấu hình trình tải hiện tại
moviepilot agent --session cli-debug-1 Giúp tôi xem vì sao không tự động sắp xếp
```

Thích hợp:

- Nhanh kiểm tra cấu hình hiện tại
- Để trợ lý thông minh phân tích vấn đề nhật ký, đăng ký theo dõi, trình tải, sắp xếp v.v.
- Với phiên bản tại máy tiến hành một lần đối thoại tạm, mà không cần vào giao diện WEB

Giải thích lệnh thêm tham khảo [CLI tại máy](/vi/cli).

## Kênh tin nhắn: tương tác từ xa

Hoàn thành cấu hình kênh thông báo tương ứng xong, trợ lý thông minh cũng có thể qua lối vào tin nhắn tham gia tương tác. Tình huống thường gặp gồm:

- Gửi văn bản để trợ lý thông minh phân tích vấn đề
- Gửi `/skills` duyệt kỹ năng đã cài và chợ kỹ năng, và trực tiếp hoàn thành thao tác cài đặt, xóa, tìm kiếm, làm mới v.v.
- Trong kênh hỗ trợ năng lực đính kèm gửi hình ảnh hoặc tập tin, để trợ lý thông minh kết hợp nội dung đính kèm xử lý
- Trong kênh hỗ trợ năng lực giọng nói gửi giọng nói và tự động chuyển văn bản xong tiếp tục đối thoại

Cách kết nối bản thân kênh tin nhắn tham khảo [Thông báo](/vi/notification).

# Hình tượng trợ lý

Trợ lý thông minh góc phải dưới trang mặc định là một robot tích hợp. Cài plugin cung cấp hình tượng xong, có thể đổi nó thành nhân vật khác, ví dụ nhân vật toàn màn hình có thể đi lại trong trang. Đổi hình tượng chỉ thay đổi ngoại hình, đối thoại, mô hình và công cụ của trợ lý thông minh đều không bị ảnh hưởng.

## Đổi ở đâu

1. Nhấp trợ lý thông minh góc phải dưới trang, mở bảng trợ lý.
2. Nhấp nút biểu tượng `Đổi hình tượng` ở đầu bảng (khi chuột dừng sẽ hiển thị tên này).
3. Trong bảng chọn một hình tượng, chọn xong nhấp nút `Quay lại đối thoại` hoặc lại nhấp `Đổi hình tượng` về trò chuyện.

Chọn xong lập tức có hiệu lực, không cần làm mới trang. Hình tượng lưu theo tài khoản, mỗi người dùng có thể chọn cái mình thích.

Mục có thể chọn có ba loại.

| Tùy chọn | Hiệu quả |
| --- | --- |
| `Theo mặc định hệ thống` | Dùng hình tượng mặc định quản trị viên đặt, khi quản trị viên sau này đổi hình tượng mặc định sẽ tự động theo biến. Trên tùy chọn sẽ hiển thị mặc định hiện tại là hình tượng nào |
| `Robot tích hợp` | Cố định dùng robot MoviePilot tự mang, không theo cài đặt mặc định quản trị viên biến |
| Hình tượng plugin cung cấp | Hiển thị tên hình tượng và đến từ plugin nào, và ghi chú là `Nhân vật toàn màn hình` hay `Ngoại hình lối vào` |

Người dùng chưa từng chọn riêng đều ở `Theo mặc định hệ thống`.

Chọn hình tượng plugin xong, đầu bảng trợ lý, trang đối thoại trống và ảnh đại diện cạnh mỗi trả lời đều đổi thành ảnh đại diện hình tượng đó, tiêu đề bảng cũng sẽ hiển thị tên hình tượng. Chọn về robot tích hợp xong khôi phục thành `Trợ lý thông minh`.

## Quản trị viên đặt hình tượng mặc định

Quản trị viên trong `Cài đặt -> Hệ thống -> Cài đặt cơ bản -> Cấu hình trợ lý thông minh` sửa `Hình tượng trợ lý mặc định`, nhấp `Lưu` đáy trang có hiệu lực. Trong danh sách thả xuống có `Robot tích hợp` và hình tượng mọi plugin đã bật cung cấp.

Hình tượng mặc định chỉ ảnh hưởng người dùng đã chọn `Theo mặc định hệ thống`, người dùng đã rõ ràng chọn hình tượng khác hoặc `Robot tích hợp` không bị ảnh hưởng.

> `Hình tượng trợ lý mặc định` chỉ hiển thị khi mở `Bật trợ lý thông minh` và không mở `Ẩn lối vào toàn cục`.
{.is-info}

## Lấy thêm hình tượng

Hình tượng do plugin cung cấp. Lấy plugin `AgentPets` (hình tượng trợ lý) làm ví dụ, nó nằm ở kho plugin [InfinityPacer/MoviePilot-Plugins](https://github.com/InfinityPacer/MoviePilot-Plugins/tree/main/plugins.v3/agentpets), kho này đã trong danh sách kho plugin công khai trang [Plugin](/vi/plugin). Thêm kho vào chợ plugin xong, cài và bật plugin `Hình tượng trợ lý`, hình tượng nó cung cấp sẽ xuất hiện trong `Đổi hình tượng`.

Hình tượng plugin chia hai loại.

- **Ngoại hình lối vào** chỉ thay nhân vật trong nút góc phải dưới, cách kéo, dán cạnh và nhấp mở trợ lý giống robot tích hợp.
- **Nhân vật toàn màn hình** có thể hoạt động trong toàn bộ trang. Giữ nhân vật có thể kéo nó tới vị trí khác, nhấp đơn nhân vật mở trợ lý thông minh. Nhấp chỗ trống khác trang sẽ không bị nhân vật chặn, thao tác trang bình thường tức được.

## Khi nào không thấy hình tượng

- Trong cài đặt hệ thống mở `Ẩn lối vào toàn cục`. Lúc này góc phải dưới trang không hiển thị trợ lý thông minh, cũng sẽ không hiển thị bất kỳ hình tượng nào, chức năng trợ lý thông minh kênh tin nhắn và nền không bị ảnh hưởng.
- Hình tượng plugin đã chọn nạp thất bại, nạp quá chậm hoặc chạy sai, sẽ tự động về robot tích hợp, sẽ không bật nhắc. Khi plugin cung cấp hình tượng bị vô hiệu hoặc gỡ cài cũng vậy. Có thể kiểm tra plugin đã bật chưa, có cần cập nhật không, lại chọn lại hình tượng đó một lần.

# Bạn có thể nói với nó như vậy

Những cách biểu đạt dưới đây, thường đều dễ để trợ lý thông minh trực tiếp làm việc hơn "giúp tôi xem một chút":

- `Giúp tôi kiểm tra cấu hình trình tải hiện tại có vấn đề rõ ràng không`
- `Tìm kiếm tài nguyên mùa 2 The Last of Us, ưu tiên miễn phí và 1080p`
- `Xem Severance đã đăng ký theo dõi chưa, chưa thì giúp tôi thêm`
- `Giúp tôi phân tích lần sắp xếp thất bại gần nhất, nếu tự sửa được thì trực tiếp thử lại`
- `Liệt kê 20 bản ghi sắp xếp thất bại gần nhất`
- `Kiểm tra tính liên thông trang nguồn HDC`
- `Xem Plex gần đây vào thư viện những phim nào`
- `Liệt kê mọi lệnh plugin hiện tại, và nói cho tôi lệnh nào làm điểm danh được`
- `Tôi gửi bạn một tập tin nhật ký, bạn giúp tôi định vị vì sao không tự động sắp xếp`
- `Tôi gửi bạn một ảnh chụp màn hình, bạn giúp tôi phán đoán trang nguồn này có phải đăng nhập hết hạn không`

# Tình huống thường gặp

## 1. Khi cài lần đầu đồng thời hoàn thành cấu hình AI

Gợi ý trong trình hướng dẫn khởi tạo trực tiếp điền tốt mô hình, khóa và công tắc năng lực ảnh, tránh sau này lại phân tán tới nhiều trang cài đặt bổ sung cấu hình.

## 2. Kết quả tìm kiếm quá nhiều, hy vọng sàng lọc lần hai

Trước hoàn thành tìm kiếm thông thường, lại dùng `Đề xuất thông minh AI` đối với kết quả hiện tại tiến hành sàng lọc và sắp xếp thêm.

## 3. Một bản ghi sắp xếp nào đó lặp lại thất bại

Trong `Lịch sử` ưu tiên thử `Trợ lý thông minh sắp xếp`. Nếu bạn rõ ID media hoặc loại đúng hơn, cũng vẫn có thể dùng sắp xếp lại thủ công truyền thống hoặc `/redo`.

## 4. Mô hình không hỗ trợ đa phương thức

Tắt `LLM_SUPPORT_IMAGE_INPUT` tức được. Ảnh vẫn sẽ lưu thành đính kèm tại máy, và qua đường dẫn tập tin giao cho trợ lý thông minh, sẽ không vì mô hình không hỗ trợ đầu vào ảnh mà cả tin nhắn mất hiệu lực.

# Tài liệu liên quan

- [Hướng dẫn cài đặt](/vi/install)
- [CLI tại máy](/vi/cli)
- [Tham chiếu cấu hình](/vi/configuration)
- [MCP](/vi/mcp)
- [Tìm kiếm](/vi/search)
- [Sắp xếp tập tin](/vi/reorganize)
- [Thông báo](/vi/notification)
