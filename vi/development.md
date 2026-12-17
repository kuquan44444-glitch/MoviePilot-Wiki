---
title: Nhập môn phát triển
description: Lối vào tài liệu phát triển phần phụ trợ, giao diện, plugin, tài nguyên, Rust, App và dịch vụ ngoại vi
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Phát triển, Đóng góp, Tiếng Việt
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Trước xác định điểm rơi sửa đổi

Trước xem [Bản đồ dự án và chức năng](/vi/projects), rồi đọc `AGENTS.md`, README và tài liệu phát triển liên quan kho đích. Wiki cung cấp nhập môn và lối vào hợp đồng, không sao chép toàn bộ danh sách giao diện không ngừng thay đổi.

Đừng trực tiếp phát triển và kiểm tra trên phiên bản sản xuất. Chỉ định thư mục cấu hình độc lập cho dữ liệu phát triển, dùng môi trường ảo hoặc trình quản lý gói dự án tương ứng, thao tác ghi trang nguồn bên ngoài, trình tải thật và tập tin media nghiệm thu riêng.

# Phần phụ trợ

V3 hiện tại chạy phụ thuộc **Python 3.14+, uv 0.12.5+**, tuyên bố và khóa phụ thuộc riêng ở `pyproject.toml`, `uv.lock`. Môi trường phát triển kiểm tra độc lập thường từ thư mục gốc kho thực hiện:

```shell
uv sync --locked
```

Khi đã có môi trường chạy chia sẻ và môi trường kiểm tra cách ly, trước theo quy ước không gian làm việc chọn, đừng ghi đè môi trường đang chạy. Kiểm tra bắt buộc dùng `CONFIG_DIR` tạm, đừng đọc `app.env` hoặc cơ sở dữ liệu sản xuất.

| Tài liệu | Công dụng |
| --- | --- |
| [Môi trường phát triển](https://github.com/jxxghp/MoviePilot/blob/v3/docs/development-setup.md) | Khóa phụ thuộc, nền tảng và môi trường chia sẻ |
| [Tổng quan kiến trúc](https://github.com/jxxghp/MoviePilot/blob/v3/docs/architecture-overview.md) | Phân lớp, luồng dữ liệu và vòng đời |
| [Lối vào quy tắc](https://github.com/jxxghp/MoviePilot/blob/v3/docs/rules/README.md) | Mã hóa, đặt tên, chú thích, giao diện, bền vững và phối hợp |
| [Giải thích kiểm tra](https://github.com/jxxghp/MoviePilot/blob/v3/docs/testing.md) | Cách ly, phạm vi thực hiện và bằng chứng CI |
| [CLI](https://github.com/jxxghp/MoviePilot/blob/v3/docs/cli.md) | Lệnh cài đặt, chạy, chẩn đoán và quản lý |

Chương trình chính đã theo trách nhiệm như `foundation`, `domain`, `application`, `runtime`, `adapters` phân lớp. `app.core`, `app.helper`, `app.utils` là lối vào tương thích plugin cũ đã đăng ký, không nên trong chương trình chính dựng lại thư mục thực thể hoặc tiếp tục thêm phụ thuộc đường cũ.

# Giao diện

Giao diện là dự án Vue 3, Vuetify 3, TypeScript và Vite, hiện Node.js tối thiểu 20.19, kiến nghị Node.js 24, cố định dùng Yarn 1 và `yarn.lock`. Trước theo [README giao diện](https://github.com/jxxghp/MoviePilot-Frontend/blob/v3/README.md) kết nối phần phụ trợ phát triển độc lập.

- Thay đổi trang và bố cục ngoài kiểm tra tĩnh, cần dùng trình duyệt thật bao phủ màn hình máy tính và màn hình hẹp.
- Giao diện plugin dùng [Hướng dẫn liên hợp mô-đun](https://github.com/jxxghp/MoviePilot-Frontend/blob/v3/docs/module-federation-guide.md) và [SDK giao diện plugin](https://github.com/jxxghp/MoviePilot-Frontend/blob/v3/docs/plugin-frontend-sdk.md).
- Thích ứng máy khách gốc vào từ tài liệu [Menu gốc](https://github.com/jxxghp/MoviePilot-Frontend/blob/v3/docs/native-menus.md), [Tiện ích nhỏ](https://github.com/jxxghp/MoviePilot-Frontend/blob/v3/docs/native-widgets.md) và [Cách ly phiên](https://github.com/jxxghp/MoviePilot-Frontend/blob/v3/docs/session-data-isolation.md).
- Dựng phát triển đạt không đại diện phiên bản sản xuất đã cập nhật, tài sản phát hành và bộ nhớ đệm trình duyệt thực tế cần kiểm chứng riêng.

# Plugin

Plugin mới hướng V3, ưu tiên dùng hợp đồng ổn định `app.sdk`; thực hiện, chỉ mục, phiên bản và tuyên bố phụ thuộc plugin bắt buộc đồng bộ. Lối vào xem [Phát triển plugin](/vi/plugindev).

Hướng dẫn đầy đủ, vòng đời, truy cập cơ sở dữ liệu, sự kiện, thông báo, lưu trữ, quy trình công việc, Agent, mở rộng tiện ích nhỏ màn hình và thành phần từ xa giao diện plugin thống nhất duy trì trong [Hướng dẫn phát triển plugin](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/Plugin_Development.md) và [FAQ](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/FAQ.md); khi liên quan cầu nối gốc App di động, tùy chỉnh tiện ích nhỏ màn hình ba nền tảng hoặc âm thanh nền gốc, phối hợp tham khảo [Hướng dẫn phát triển plugin App](https://github.com/jxxghp/MoviePilot-App/blob/v2/docs/plugin-development-guide.md) và [Hướng dẫn âm thanh gốc và điều khiển phát](https://github.com/jxxghp/MoviePilot-App/blob/v2/docs/plugin-audio-and-status-bar-guide.md).

# Trang nguồn, xác thực và tài nguyên

- Chương trình chính sở hữu nghiệp vụ trang nguồn, bộ lập chỉ mục và logic cài đặt tài nguyên.
- `MoviePilot-Build` sở hữu sinh tài nguyên trang nguồn, cấu hình xác thực và `resource_versions.toml`.
- `MoviePilot-Resources` phát hành `resources.v3/` đã sinh, đừng thủ công sửa tập tin đã biên dịch làm sửa mã nguồn.
- Xử lý sự cố vấn đề người dùng cần đối chiếu ba lớp mã nguồn sinh, tài nguyên phát hành và phiên bản phiên bản thực tế tải.

Lối vào phát triển: [README Build](https://github.com/jxxghp/MoviePilot-Build/blob/main/README.md), [Hợp đồng kết nối API trang nguồn](https://github.com/jxxghp/MoviePilot/blob/v3/docs/site-api-integration.md), [Giao thức gói thu thập khử nhạy cảm](https://github.com/jxxghp/MoviePilot-Build/blob/main/site_samples/README.md).

Trước khi gửi mẫu trang nguồn bắt buộc kiểm tra khử nhạy cảm, không gửi Cookie, Passkey, tiêu đề ủy quyền hoặc địa chỉ tải xuống riêng đầy đủ. Tuyên bố khử nhạy cảm của bộ thu thập không thể thay thế đối chiếu thủ công.

# Rust, App và dịch vụ ngoại vi

| Hướng | Lối vào phát triển và kiểm chứng |
| --- | --- |
| Tăng tốc Rust / PyO3 | [MoviePilot-Rust](https://github.com/jxxghp/MoviePilot-Rust), dựng wheel rồi quay lại chương trình chính kiểm chứng kết nối Python và quay về |
| iOS | [Giải thích phát triển App](https://github.com/jxxghp/MoviePilot-App/blob/main/ios/README.md) và [Tích hợp giao diện](https://github.com/jxxghp/MoviePilot-App/blob/main/integration/README.md), phân biệt kết quả mô phỏng, IPA, ký và máy thật |
| Dịch vụ trung tâm | [Server](https://github.com/jxxghp/MoviePilot-Server), cấu hình, cơ sở dữ liệu, triển khai và hợp đồng đẩy độc lập |
| OCR | [OCR](https://github.com/jxxghp/MoviePilot-OCR), đồng bộ kiểm chứng giao thức HTTP chương trình chính gọi |
| Tài liệu người dùng | [Cùng xây tài liệu](/vi/documentation), dùng định dạng Wiki.js và kiểm tra liên kết |

# Một đóng góp nghiệm thu được

1. Đưa vấn đề, hành vi dự kiến và kho sửa đổi rõ ràng.
2. Bắt đầu từ mã mới nhất nhánh đích, giữ công việc chưa gửi hiện có.
3. Lớp, phương thức, giao diện mới thêm và liên quan bổ sung giải thích tiếng Trung có ý nghĩa.
4. Chạy kiểm tra khớp rủi ro, dịch vụ bên ngoài và dữ liệu người dùng thật giữ cách ly.
5. Khi hành vi người dùng thấy thay đổi đồng bộ Wiki; khi hợp đồng phát triển thay đổi đồng bộ tài liệu kho đích.
6. Giải thích PR ghi lại kiểm tra thực tế thực hiện, không trộn lẫn đạt tại máy, CI, phát hành, triển khai và nghiệm thu máy thật.

Quy tắc mỗi kho ưu tiên hơn tổng quan trang này; giao diện, phiên bản và lệnh đầy đủ lấy nhánh tương ứng hiện tại làm chuẩn.
