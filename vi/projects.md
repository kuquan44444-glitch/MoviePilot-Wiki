---
title: Bản đồ dự án và chức năng
description: Thành phần sản phẩm, trách nhiệm kho, luồng dữ liệu và điểm rơi phản hồi vấn đề MoviePilot
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Dự án, Điều hướng, Phát triển, Tiếng Việt
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Vị trí MoviePilot trong cả quy trình

MoviePilot kết nối metadata, trang nguồn, trình tải, lưu trữ tập tin, máy chủ media và kênh thông báo lại, hoàn thành quản lý phim ảnh và âm nhạc. Trước phân biệt trách nhiệm mỗi thành phần, dễ định vị cấu hình hoặc sự cố nên sửa ở đâu hơn.

| Giai đoạn | Đầu vào chính | Đầu ra và nơi đến |
| --- | --- | --- |
| Nhận diện và chọn phim | Tên, nguồn media, ID trong nguồn | Danh tính phim lẻ, phim bộ hoặc âm nhạc xác định |
| Tìm kiếm và đăng ký theo dõi | Mục tiêu media, trang nguồn, quy tắc, tồn kho | Tài nguyên trang nguồn đã khớp và lọc |
| Tải xuống | Torrent hoặc liên kết tải xuống, cấu hình trình tải | Tác vụ và tập tin nguồn trong trình tải |
| Sắp xếp và lấy thông tin | Tập tin nguồn, chiến lược thư mục, cài đặt đặt tên và ghi đè | Tập tin thư viện media, metadata, bìa v.v. |
| Quét và phát | Kết nối máy chủ media và thư mục đích | Thông tin tồn kho, hiển thị và lối vào phát |
| Tự động hóa và tương tác | Tác vụ nền, quy trình công việc, tin nhắn, Agent | Thao tác kết hợp, trạng thái và thông báo |

Web, iOS, bot tin nhắn, CLI và MCP là lối vào khác nhau, nghiệp vụ cốt lõi vẫn do phần phụ trợ MoviePilot xử lý. Máy khách hiển thị thành công nên kết hợp kết quả thực tế trình tải, lịch sử sắp xếp và máy chủ media nghiệm thu.

# Mỗi kho phụ trách gì

| Kho | Trách nhiệm | Ranh giới không nên nhầm lẫn |
| --- | --- | --- |
| [MoviePilot](https://github.com/jxxghp/MoviePilot) | Thời gian chạy phần phụ trợ, đăng ký theo dõi, tìm kiếm, tải xuống, sắp xếp, API, Agent và máy chủ plugin | Không duy trì trang nghiệp vụ Vue và mã nguồn plugin chính thức |
| [MoviePilot-Frontend](https://github.com/jxxghp/MoviePilot-Frontend) | Giao diện nghiệp vụ Vue, cài đặt, UI plugin, liên hợp mô-đun và thích ứng container | Không sao chép xác thực và quy tắc nghiệp vụ phần phụ trợ |
| [MoviePilot-App](https://github.com/jxxghp/MoviePilot-App) | Điều hướng gốc iOS, WKWebView, kết nối, thông báo và tiện ích nhỏ hệ thống | Trang nghiệp vụ tiếp tục tái sử dụng giao diện, không thể thay thế dịch vụ phần phụ trợ |
| [MoviePilot-Plugins](https://github.com/jxxghp/MoviePilot-Plugins) | Mã nguồn plugin chính thức, chỉ mục chợ, biểu tượng, tài liệu plugin và phát hành | Chạy và quyền plugin vẫn do chương trình chính đảm nhận |
| [MoviePilot-Build](https://github.com/jxxghp/MoviePilot-Build) | Từ mã nguồn trang nguồn, cấu hình xác thực và tập tin phiên bản sinh tài nguyên | Không phải phần phụ trợ người dùng cài đặt hằng ngày |
| [MoviePilot-Resources](https://github.com/jxxghp/MoviePilot-Resources) | Phát hành chỉ mục trang nguồn và tài nguyên xác thực thời gian chạy tiêu thụ | Logic sinh tài nguyên ở kho Build |
| [MoviePilot-Rust](https://github.com/jxxghp/MoviePilot-Rust) | Phần mở rộng tăng tốc hiệu năng như phân tích, lọc và phát hành wheel | Chương trình chính qua phụ thuộc `moviepilot-rust` dùng, không phải dịch vụ nghiệp vụ độc lập |
| [MoviePilot-Server](https://github.com/jxxghp/MoviePilot-Server) | Chia sẻ, thống kê, năng lực công cộng và trung chuyển tin nhắn App tùy chọn | Khác phần phụ trợ, cấu hình cơ sở dữ liệu MoviePilot của chính người dùng |
| [MoviePilot-OCR](https://github.com/jxxghp/MoviePilot-OCR) | Dịch vụ HTTP nhận diện mã kiểm chứng trang nguồn | Không phụ trách trạng thái đăng nhập trang nguồn và tư cách xác thực người dùng |
| [MoviePilot-Web](https://github.com/jxxghp/MoviePilot-Web) | Giới thiệu và hiển thị trang web chính thức | Không phải mã nguồn giao diện quản lý sản phẩm |
| [MoviePilot-Wiki](https://github.com/jxxghp/MoviePilot-Wiki) | Điều hướng cài đặt, cấu hình, sử dụng, vận hành và phát triển | Không thay thế hợp đồng phát triển đầy đủ mỗi kho mã nguồn |

# Vì sao phiên bản không nhất định giống nhau

- Phát hành phần phụ trợ tuyên bố phiên bản giao diện đi kèm; cài đặt mặc định và cập nhật ổn định CLI tuân theo tuyên bố đó.
- App, plugin, tài nguyên xác thực trang nguồn, chỉ mục trang nguồn và gói Rust riêng có phiên bản của mình, không yêu cầu số hoàn toàn giống phần phụ trợ.
- Tài nguyên V3 từ `resources.v3/` cài tới `app/application/site/` phần phụ trợ, không thể sao chép tập tin V2 dùng lẫn.
- Plugin có chỉ mục thế hệ và phạm vi phiên bản chương trình chính; "thấy trong chợ" không đại diện bản sao cũ nào đó phù hợp hợp đồng hiện tại.

Khi gặp vấn đề tương thích, nên ghi lại kết hợp **phần phụ trợ, giao diện, tài nguyên, plugin liên quan hoặc App**, chứ không chỉ báo một "phiên bản mới nhất". Chuyển phiên bản xem [Nâng cấp](/vi/upgrade).

# Phản hồi vấn đề tới đâu

| Vấn đề | Điểm rơi ưu tiên | Kiến nghị đính kèm |
| --- | --- | --- |
| Đăng ký theo dõi, nhận diện, lên lịch tải xuống, sắp xếp và API chương trình chính | Kho chương trình chính | Phiên bản phần phụ trợ, nhật ký khử nhạy cảm, tái hiện tối thiểu |
| Tương tác trang, hiển thị cài đặt, trang web và PWA | Kho giao diện | Phiên bản giao diện phần phụ trợ, trình duyệt, chiều rộng và ảnh chụp màn hình |
| Kết nối gốc, điều hướng, ký hoặc tiện ích nhỏ | Kho App | Phiên bản App/iOS, cách ký, giao diện tương thích |
| Hành vi plugin nào đó | Kho tác giả plugin | Phiên bản plugin, phiên bản chương trình chính và nhật ký plugin đó |
| Thích ứng trang nguồn nào đó | Lối vào duy trì liên quan chương trình chính hoặc tài nguyên | Loại trang nguồn, phiên bản tài nguyên và mẫu khử nhạy cảm hợp quy |
| Sự cố tự thân OCR, trung tâm tin nhắn riêng | Kho OCR hoặc Server | Phiên bản dịch vụ tương ứng, trạng thái gọi và nhật ký |
| Wiki quá hạn, thiếu sót hoặc liên kết sai | Kho Wiki | Địa chỉ trang, nội dung sai và căn cứ hành vi hiện tại |

Khi không chắc có thể trước theo [Xử lý sự cố](/vi/troubleshooting) phân định khâu thất bại, rồi chọn kho. Lối vào phát triển xem [Nhập môn phát triển](/vi/development).
