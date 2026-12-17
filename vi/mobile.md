---
title: App di động và PWA
description: App ba nền tảng chính thức, trang web màn hình chính, kết nối, khóa truy cập gốc, thông báo và tiện ích nhỏ
published: 1
date: 2026-12-17T09:13:00.000Z
tags: iOS, PWA, Di động, Tiếng Việt
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Chọn cách sử dụng

| Cách | Đặc điểm | Cách bắt đầu |
| --- | --- | --- |
| Trình duyệt điện thoại | Trực tiếp dùng trang web hiện có, không cần cài IPA | Mở địa chỉ phiên bản điện thoại truy cập được |
| PWA / trang web màn hình chính | Dùng tài nguyên trang web và năng lực trình duyệt | Trong trình duyệt hỗ trợ thêm vào màn hình chính |
| App iOS chính thức | Giao diện gốc, nhiều phiên bản và tích hợp hệ thống | Tải IPA và tự ký cài đặt |
| App Android chính thức | Giao diện gốc và trình quản lý thông tin xác thực hệ thống | Tải APK ký chính thức cài đặt |
| App HarmonyOS chính thức | Giao diện gốc và FIDO2 hệ thống | Lấy kênh phân phối chính thức và trạng thái xét duyệt làm chuẩn |
| Máy khách cộng đồng | Phạm vi hỗ trợ do mỗi dự án duy trì | Xem [Dự án xung quanh](/vi/ecosystem) |

Mã nguồn và gói phát hành App chính thức nằm tại [MoviePilot-App](https://github.com/jxxghp/MoviePilot-App), hỗ trợ tối thiểu **iOS 16**. Ba nền tảng đều kết nối phần phụ trợ MoviePilot hiện có. Bản chợ ứng dụng HarmonyOS tính đến ngày 1 tháng 12 năm 2026 vẫn đang chờ xét duyệt, không thể coi gói dựng là đã lên chợ.

# Cài App iOS

1. Trong [Release mới nhất](https://github.com/jxxghp/MoviePilot-App/releases/latest) tải IPA chưa ký, theo thông tin kiểm tra của trang phát hành đối chiếu.
2. Dùng tài khoản Apple của mình, qua công cụ như SideStore, AltStore Classic, Sideloadly hoặc Xcode ký cài đặt.
3. Theo gợi ý công cụ hoàn thành cài đặt tin cậy, chế độ nhà phát triển và ký lại; IPA chưa ký không thể trực tiếp tải xuống rồi bấm mở cài đặt.
4. Giữ phần mở rộng tiện ích nhỏ và nhóm chia sẻ; khi tự ký miễn phí không có quyền APNs gốc, theo giải thích cài đặt loại bỏ quyền đẩy và đổi dùng thông báo màn hình chính.

Thao tác và giới hạn tài khoản của công cụ ký có thể thay đổi, bước đầy đủ lấy [giải thích cài đặt và ký lại](https://github.com/jxxghp/MoviePilot-App/blob/main/guides/install.md) của App và tài liệu chính thức công cụ đã chọn làm chuẩn. Khi nâng cấp giữ Bundle ID và cách ký nhất quán, mới theo quy tắc công cụ tương ứng ghi đè cài đặt gốc.

# Kết nối phiên bản

- Trước cập nhật tới phần phụ trợ, giao diện và App tương thích, phiên bản tối thiểu cụ thể xem Release hiện tại và [giải thích kết nối](https://github.com/jxxghp/MoviePilot-App/blob/main/guides/connection.md).
- Nhập **địa chỉ Web điện thoại truy cập được**. `localhost` trên điện thoại chỉ chính điện thoại, không thể dùng nó kết nối NAS hoặc máy tính.
- Phiên bản lần đầu chưa khởi tạo, theo gợi ý App bản mới tạo quản trị viên rồi đăng nhập; khi phần phụ trợ cũ thiếu giao diện khởi tạo, trước theo hướng dẫn khởi tạo phiên bản tương ứng hoàn thành cài đặt.
- HTTP mạng cục bộ có thể dùng đăng nhập mật khẩu; HTTPS bắt buộc có chứng chỉ hệ thống tin cậy. Khi truy cập mạng nội bộ cho phép quyền mạng cục bộ của App.
- Khóa truy cập gốc App dùng cửa sổ xác thực hệ thống. Trước dùng mật khẩu/OTP đăng nhập, thêm trong "Cài đặt → Khóa truy cập"; phiên bản mới do quản trị viên bấm "Bật địa chỉ hiện tại" và đối chiếu lối vào rồi bật. Khóa trang web gốc có thể giữ, nhưng cần lập riêng khóa App.
- App chính thức ba nền tảng thống nhất liên kết `movie-pilot.org`, tài khoản, khóa công khai và mã đăng nhập vẫn thuộc phiên bản của mình. Người dùng tự triển khai thông thường không cần triển khai nút xác thực công cộng; ký chính thức và liên kết tên miền bắt buộc khớp, iOS ký lại cá nhân bất kỳ không thể thừa hưởng liên kết chính thức, Android cần nhà cung cấp thông tin xác thực hệ thống dùng được, xác thực gốc HarmonyOS cần 6.0/API 20 trở lên. Khi chưa từng liên kết thông tin xác thực gốc, trang đăng nhập không hiển thị lối vào khóa truy cập.

Trang kết nối có thể lưu nhiều địa chỉ, và giữ riêng trạng thái đăng nhập. Địa chỉ mạng nội bộ, mạng ngoài có thể lưu riêng; từ `Menu thao tác → Kết nối và hiển thị → Chuyển dịch vụ` quay lại danh sách địa chỉ. Đừng nhầm địa chỉ mạng nội bộ không tới được là tài khoản gốc hoặc cấu hình đã mất.

Nếu chọn ghi nhớ tài khoản mật khẩu, App sau khi đăng nhập thành công lưu vào chuỗi khóa máy này; xóa địa chỉ dịch vụ hoặc tắt tùy chọn ghi nhớ sẽ theo logic máy khách dọn dữ liệu tương ứng. Phiên và cách ly bộ nhớ đệm chi tiết xem giải thích kết nối.

# Thông báo chọn thế nào

Trung tâm thông báo của App là danh sách tin nhắn phiên bản; đẩy hệ thống còn cần kênh, liên kết thiết bị và quyền thông báo hệ thống.

| Cách cài đặt | Cách đẩy hệ thống | Điều kiện tối thiểu |
| --- | --- | --- |
| Tự ký tài khoản Apple miễn phí | Trang web thông báo độc lập thêm vào màn hình chính rồi nhận Web Push | iOS 16.4+, HTTPS, cho phép thông báo |
| Ký có hiệu lực mang năng lực Push Notifications | APNs gốc App | Ký, tập tin mô tả, cấu hình Server và đăng ký thiết bị khớp |

Ký miễn phí không thể dựa trung chuyển Server bổ sung quyền APNs; WKWebView cũng không thừa hưởng đăng ký đẩy của Safari hoặc PWA gốc.

Quy trình cấu hình thường dùng:

1. Trong `Cài đặt → Thông báo` của phiên bản bật **AppPush**, chọn loại tin nhắn và người dùng nhận.
2. Trong `Kết nối và hiển thị → Thông báo` của App dùng cùng trung tâm dịch vụ tin nhắn.
3. Tự ký miễn phí chọn sinh mã liên kết, trong Safari mở trang web thông báo, thêm màn hình chính rồi hoàn thành liên kết; ký gốc có hiệu lực thì dùng mở thông báo hệ thống và đăng ký thiết bị.
4. Gửi tin nhắn kiểm tra, rồi trên máy thật nền hoặc khóa màn hình kiểm chứng nhận và bấm chuyển.

Chuỗi tin nhắn là **MoviePilot → MoviePilot-Server → Dịch vụ đẩy hệ thống → Điện thoại**. Người dùng thông thường thường không cần tự dựng Server; trung tâm tự dựng và ranh giới riêng tư xem [Tích hợp bên ngoài](/vi/integrations). "Đã gửi" không bằng điện thoại đã nhận, quyền hệ thống, mạng và chế độ tập trung vẫn ảnh hưởng tới nơi.

Giải thích đầy đủ: [Thông báo tin nhắn App](https://github.com/jxxghp/MoviePilot-App/blob/main/guides/notifications.md).

# Tiện ích nhỏ hệ thống

Tiện ích nhỏ hệ thống cần **iOS 17+**. Bật cho dịch vụ hiện tại trong `Kết nối và hiển thị → Tiện ích nhỏ` của App, rồi từ màn hình chính hệ thống, khóa màn hình hoặc chế độ xem hôm nay thêm.

- Nội dung gồm tổng quan hệ thống, trạng thái tải xuống, đăng ký theo dõi và vào kho gần đây.
- Mỗi tiện ích chọn riêng dịch vụ và nội dung, không tự động theo chuyển đổi phiên bản hiện tại của App.
- Dùng ủy quyền chỉ đọc độc lập, không qua tiện ích nhỏ tự động tải xuống, xóa tập tin hoặc sửa đăng ký theo dõi.
- Làm mới do iOS lên lịch, không bảo đảm cố định mỗi phút cập nhật; xem thời gian lấy mẫu, và sau khi ủy quyền hết hạn quay lại App gia hạn.
- Khi tự ký bắt buộc giữ phần mở rộng `MoviePilotWidgets` và quyền chia sẻ đúng.

Kích thước, quyền và quy tắc làm mới xem [giải thích tiện ích nhỏ hệ thống](https://github.com/jxxghp/MoviePilot-App/blob/main/guides/widgets.md).

# Vấn đề thường gặp

| Hiện tượng | Trước kiểm tra |
| --- | --- |
| Rời nhà rồi không kết nối được | Lưu là địa chỉ mạng nội bộ, chuyển sang địa chỉ mạng ngoài hoặc VPN điện thoại tới được |
| Gợi ý lỗi chứng chỉ | Chứng chỉ HTTPS có hiệu lực và được điện thoại tin cậy không, địa chỉ có khớp không |
| App đăng nhập được nhưng trang chuẩn bị thất bại | Tính tương thích giao diện phần phụ trợ và App, tính kết nối API, proxy và bộ nhớ đệm tài nguyên |
| Nút khóa truy cập không dùng được | Tên miền, HTTPS, trạng thái liên kết, năng lực hệ thống và giao diện tương thích |
| Không có thông báo gốc | Năng lực ký, kênh AppPush, trung tâm liên kết và đăng ký thiết bị, chứ không chỉ xem ủy quyền hệ thống |
| Không tìm thấy tiện ích nhỏ | Phiên bản iOS, phần mở rộng có bị công cụ ký lại loại bỏ không, quyền chia sẻ |

Vấn đề bộ nhớ đệm PWA và trang web xem [Xử lý sự cố](/vi/troubleshooting), vấn đề máy khách cụ thể ưu tiên phản hồi tới kho tương ứng.
