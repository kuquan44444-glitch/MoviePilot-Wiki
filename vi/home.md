---
title: Bắt đầu
description: Điều hướng tài liệu cài đặt, tự động hóa media, vận hành và phát triển MoviePilot V3
published: 1
date: 2026-12-17T07:57:47.000Z
tags: Điều hướng, V3, Tiếng Việt
editor: markdown
dateCreated: 2024-05-30T04:38:01.345Z
---

> MoviePilot được thiết kế lại dựa trên một phần mã nguồn NAStool, tập trung vào nhu cầu tự động hóa cốt lõi, giảm sự cố đồng thời dễ mở rộng và bảo trì hơn.

**Giới thiệu dự án:** https://movie-pilot.org · **Tài liệu API:** https://api.movie-pilot.org · **Kênh phát hành:** https://t.me/moviepilot_channel

> Wiki này đồng bộ với https://github.com/jxxghp/MoviePilot-Wiki.
{.is-success}

> Vui lòng không đăng hoặc trích dẫn bất kỳ nội dung nào của wiki này trên **bất kỳ nền tảng trong nước (Trung Quốc) nào**, hạn chế nhắc tên đầy đủ `MoviePilot` nơi công cộng trong nước; nếu thật cần, hãy dùng tên viết tắt: `MP`.
{.is-danger}

> Bản tiếng Việt đang dịch theo từng đợt. Liên kết dạng `/vi/...` là trang đã dịch; liên kết dạng `/...` còn lại vẫn là bản gốc tiếng Trung, danh sách tiến độ xem tại `vi/README.md` trong kho GitHub.
{.is-info}

# Bắt đầu sử dụng

Tài liệu này lấy **V3** làm dòng chính hiện tại. Nội dung riêng của V1, V2 sẽ được ghi rõ riêng; người dùng hiện tại trước khi chuyển phiên bản chính cần đọc hướng dẫn nâng cấp và sao lưu trước.

| Bạn muốn làm gì lúc này | Bắt đầu từ đây |
| --- | --- |
| Triển khai lần đầu, để một phim tải xuống và vào thư viện | [Bắt đầu nhanh](/vi/quickstart) |
| Hiểu MoviePilot, trình phát và trình tải mỗi bên phụ trách gì | [Bản đồ dự án và tính năng](/vi/projects) |
| Đã cài đặt, chỉ muốn tìm một cài đặt nào đó | [Tham chiếu cấu hình](/vi/configuration) |
| Chuyển từ V2, hoặc tìm hiểu ranh giới media và plugin của V3 | [Giới thiệu V3](/vi/v3), [Nâng cấp](/vi/upgrade) |
| Tải tự động, sắp xếp hoặc thông báo không chạy như mong đợi | [Xử lý sự cố](/vi/troubleshooting) |

# Cài đặt

- [Chuẩn bị môi trường *Điều kiện mạng, dịch vụ đi kèm và hệ thống tập tin.*](/vi/ready)
- [Hướng dẫn cài đặt *Docker, Windows, gói Synology và triển khai tại máy.*](/vi/install)
- [CLI tại máy *Cài đặt, khởi tạo và quản lý bằng dòng lệnh trên macOS/Linux.*](/vi/cli)
- [Tham chiếu cấu hình *Nguồn cấu hình, lối vào giao diện và cài đặt thường dùng.*](/vi/configuration)
- [Chỉ mục mục cấu hình *Kiểu, giá trị mặc định và công dụng sinh từ mã nguồn.*](/configuration-reference)
- [Thư mục và đường dẫn *Ánh xạ container, khớp thư mục và điều kiện hard link.*](/vi/directories)
{.links-list}

# Hướng dẫn sử dụng

Nên chạy thông **nhận diện → tìm kiếm → tải xuống → sắp xếp → máy chủ media quét** trước, rồi mới bật đăng ký theo dõi và các tự động hóa khác.

- [Cơ bản *Khởi tạo, xác thực người dùng, nhận diện và độ ưu tiên.*](/vi/basic)
- [Trang nguồn *Thông tin đăng nhập trang nguồn, chỉ mục, CookieCloud và kết nối.*](/vi/site)
- [Tìm kiếm *Media, tài nguyên trên trang nguồn, tìm kiếm trực tuyến và gợi ý AI.*](/vi/search)
- [Kết nối trình tải *Loại trình tải, đường dẫn lưu và ánh xạ đường dẫn.*](/vi/downloaders)
- [Tải xuống *Tải thủ công, sắp xếp tự động và tương tác từ xa.*](/vi/download)
- [Đăng ký theo dõi *Theo dõi tập mới, bổ sung tập thiếu, làm mới, tìm kiếm và nâng cấp bản tốt hơn.*](/vi/subscribe)
- [Sắp xếp tập tin *Cách sắp xếp, chính sách ghi đè, xem trước và sắp xếp lại.*](/vi/reorganize)
- [Máy chủ media *Kết nối, đồng bộ thư viện, làm mới và lối vào phát.*](/vi/mediaserver)
- [Âm nhạc *Tìm kiếm, đăng ký theo dõi, sắp xếp và lấy thông tin bài hát, album.*](/vi/music)
- [Phân loại tự động *Danh mục, quy tắc, xem trước, phân tích ảnh hưởng và phát hành.*](/vi/classification)
- [Lưu trữ và quản lý tập tin *Tại máy, SMB, ổ đĩa đám mây và lưu trữ gộp.*](/vi/storage)
- [Quy trình *Kết hợp hành động, kiểm tra thủ công, hẹn giờ và kích hoạt theo sự kiện.*](/vi/workflow)
- [Nâng cao *Quy tắc ưu tiên, từ nhận diện và mẫu đổi tên.*](/vi/advanced)
{.links-list}

# Kết nối và mở rộng

- [Thông báo *Kênh thông báo, loại tin nhắn và tương tác từ xa.*](/vi/notification)
- [Người dùng và bảo mật *Tài khoản, ủy quyền kênh, API Key và khóa truy cập (passkey).*](/vi/security)
- [Plugin *Chợ plugin, cài đặt, nâng cấp và dữ liệu plugin.*](/vi/plugin)
- [Trợ lý thông minh *Cài đặt mô hình, công cụ, kỹ năng và tình huống sử dụng.*](/agent)
- [MCP *Kết nối HTTP cho Agent bên thứ ba và khám phá tham số.*](/vi/mcp)
- [iOS và PWA *Cài đặt, kết nối, nhiều phiên bản, thông báo và widget.*](/vi/mobile)
- [Tích hợp bên ngoài *Seerr, Webhook, OCR và trung tâm tin nhắn riêng.*](/vi/integrations)
- [Dự án xung quanh *Ứng dụng khách cộng đồng và tiện ích trình duyệt.*](/vi/ecosystem)
{.links-list}

# Bảo trì và xử lý sự cố

- [Nâng cấp *Image, CLI tại máy, tài nguyên trang nguồn và quay lui giữa các phiên bản.*](/vi/upgrade)
- [Sao lưu và khôi phục *Sao lưu nhất quán khi đang chạy, khôi phục ngoại tuyến và nghiệm thu di chuyển.*](/vi/backup)
- [Cơ sở dữ liệu và bộ nhớ đệm *Lựa chọn và triển khai SQLite, PostgreSQL, Redis.*](/vi/database)
- [Tên miền và reverse proxy *HTTPS, phản hồi trực tuyến và lối vào truy cập công khai.*](/vi/reverse-proxy)
- [Vận hành *Kiểm tra sức khỏe, nhật ký, tác vụ hẹn giờ và quản lý dung lượng.*](/vi/operations)
- [Chẩn đoán Doctor *Chẩn đoán ngoại tuyến và chế độ an toàn khi trang không dùng được.*](/vi/doctor)
- [Xử lý sự cố *Định vị theo từng lớp triệu chứng và chuẩn bị phản hồi hiệu quả.*](/vi/troubleshooting)
- [Ghi chú phát hành *Thay đổi các phiên bản lớn trong lịch sử.*](/vi/release)
{.links-list}

# Nhà phát triển

- [Bản đồ dự án và tính năng *Trách nhiệm từng kho mã và điểm sửa đổi liên kho.*](/vi/projects)
- [Nhập môn phát triển *Lối vào tài liệu backend, frontend, plugin, tài nguyên và ứng dụng khách.*](/vi/development)
- [:closed_book: Phát triển plugin *SDK ổn định, module federation và quy chuẩn phát hành.*](/vi/plugindev)
- [:art: Phong cách giao diện *Cách dùng CSS bổ sung và phạm vi tương thích.*](/vi/themedev)
- [Cùng xây dựng tài liệu *Định dạng Wiki.js, kiểm chứng nguồn và kiểm tra tại máy.*](/vi/documentation)
{.links-list}

# Tham gia

- [:question: Hỏi đáp trao đổi *Vào nhóm Telegram trao đổi, tôn trọng người khác, giao tiếp văn minh lịch sự.*](https://t.me/moviepilot_official)
- [:fire: Báo lỗi *Trước khi gửi, định vị khâu bị lỗi và chuẩn bị nhật ký đã che thông tin nhạy cảm.*](https://github.com/jxxghp/MoviePilot/issues/new?assignees=&labels=bug&projects=&template=bug_report.yml&title=%5B%E9%94%99%E8%AF%AF%E6%8A%A5%E5%91%8A%5D%3A+)
- [:bulb: Đề xuất tính năng *Hoan nghênh đề xuất cải tiến có tình huống sử dụng cụ thể.*](https://github.com/jxxghp/MoviePilot/issues/new?assignees=&labels=feature+request&projects=&template=feature_request.yml&title=%5BFeature+Request%5D%3A+)
- [Vinh danh cộng đồng *Người cùng xây dựng, huy chương và quy tắc thống kê.*](/community)
{.links-list}

# Kho mã dự án

Trách nhiệm và lối vào kho mã của chương trình chính, frontend, plugin, App, tài nguyên và dịch vụ ngoại vi xem thống nhất tại [Bản đồ dự án và tính năng](/vi/projects).

# Xem trước tính năng

> **https://movie-pilot.org**

![仪表盘.png](/仪表盘.png)
