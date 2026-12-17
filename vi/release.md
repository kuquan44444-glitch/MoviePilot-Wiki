---
title: Giải thích phát hành
description: Thay đổi phiên bản quan trọng cần chú ý
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Tiếng Việt
editor: markdown
dateCreated: 2024-05-30T09:49:17.992Z
---

> Trang này giữ giải thích phiên bản lớn lịch sử, không phải nhật ký cập nhật đầy đủ thời gian thực. Phiên bản tải được hiện tại và thay đổi lấy [Releases chương trình chính](https://github.com/jxxghp/MoviePilot/releases) làm chuẩn; phạm vi hỗ trợ V3 xem [Giải thích V3](/vi/v3), bước nâng cấp xem [Nâng cấp](/vi/upgrade).
{.is-info}


> Truy cập [tại đây](https://github.com/jxxghp/MoviePilot/releases) hiểu mọi nhật ký cập nhật phiên bản, trang này chỉ nhắm thay đổi lớn trong lịch sử làm một số giải thích, trước khi tiến hành nâng cấp xin hiểu thông tin này và chuẩn bị tốt.
{.is-success}

# v3.0.0

MoviePilot V3 là phiên bản chính độc lập, chỉ mục trang nguồn và tài nguyên xác thực dùng hệ thống tài nguyên V3, ảnh độc lập là `jxxghp/moviepilot-v3:latest`. V3 tương thích cấu hình và dữ liệu cơ sở dữ liệu V2, plugin chưa dùng hợp đồng thay đổi V3 có thể trực tiếp tái sử dụng; plugin cần thích ứng nên cài phiên bản chuyên dụng V3 nhà phát triển cung cấp. Khi nâng cấp không cần di chuyển dữ liệu người dùng, nhưng không thể chỉ qua khởi động lại container V2 nâng cấp; cần đổi thành ảnh V3, kéo lại và dựng lại container. Sau khi V3 hoàn thành nâng cấp cơ sở dữ liệu không thể trực tiếp chuyển về V2, bắt buộc trước theo [bước hạ cấp](/vi/upgrade) khôi phục cấu trúc cơ sở dữ liệu V2.

[Giải thích phiên bản V3](/vi/v3)

[Di chuyển plugin V2 tới V3](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/V3_Plugin_Adaptation.md)

Thay đổi chính:

- Quy trình phim lẻ, phim bộ tiếp tục giữ, loại media thêm mới "Âm nhạc".
- Âm nhạc hỗ trợ tìm kiếm metadata, tìm kiếm tài nguyên trang nguồn, tải xuống, đăng ký theo dõi và sắp xếp tập tin âm thanh.
- Đề xuất và khám phá thêm lối vào âm nhạc.
- Trang nguồn tổng hợp có thể tuyên bố nhánh âm nhạc, không yêu cầu trang nguồn tự nó là trang chuyên âm nhạc.
- Thư mục tài nguyên trang nguồn chuyển thành `resources.v3`, gói trang nguồn chuyển thành `user.sites.v3.bin`.

Âm nhạc không gồm thư viện media tích hợp, danh sách phát, thư viện ca sĩ hoặc trình phát, phát và quản lý thư viện media vẫn do phần mềm như Navidrome, Emby, Jellyfin, Plex phụ trách.

{.is-info}

# v2.12.0
Đổi nhân trình duyệt thành Cloak Browser (https://cloakbrowser.dev/), để nâng năng lực xuyên qua kiểm chứng người máy Cloudflare

- Cần kéo lại ảnh mới mới có hiệu lực
- Lần đầu khởi động sẽ tải nhân trình duyệt (khoảng 140M), cần điều chỉnh ánh xạ thư mục bộ nhớ đệm nhân trình duyệt container docker:
> /moviepilot/.cache/ms-playwright ==> /moviepilot/.cloakbrowser


# v2.5.9
- Phiên bản này và sau sẽ không còn hỗ trợ môi trường Python 3.11, kiến nghị kéo lại ảnh mới nhất, nếu không tiếp theo sẽ không tự động cập nhật tài nguyên trang nguồn được

# v2.0.1
- Phiên bản MoviePilot V1 dừng cập nhật chức năng, chỉ sửa Bug lớn và đồng bộ cập nhật gói tài nguyên trang nguồn. Phiên bản V2 thêm mới nhiều đặc tính mới, một số chức năng thiết kế phát triển lại, dùng ảnh độc lập, không thể qua phiên bản V1 tự động nâng cấp, đồng thời cũng không tương thích tập tin cấu hình và cơ sở dữ liệu bản cũ.

# v1.9.8
- Hỗ trợ trực tiếp sắp xếp tập tin trong ổ đĩa đám mây Alibaba và ổ đĩa mạng 115, **sau phiên bản này chỉ làm sửa vấn đề, không còn thêm chức năng hoặc sửa đổi lớn chức năng hiện có.**

# v1.9.4
- Tối ưu logic xử lý liên kết cứng, tương thích ZSpace đồng thời **xuyên đĩa không còn tự động biến thành sao chép** nữa, **nếu ánh xạ thư mục gốc của bạn không phù hợp điều kiện liên kết cứng, sau khi nâng cấp tới phiên bản này sẽ trực tiếp báo lỗi `-1`.**


# v1.9.1
- Cài đặt thư mục đổi mới toàn diện, khớp theo độ ưu tiên, hỗ trợ nhiều thư mục, cấu hình thư mục tồn kho sẽ tự động nâng cấp thành định dạng mới, **nhưng với hoạt hình gốc là thư mục cấp một riêng cần điều chỉnh thủ công.**
- **Chú ý:** Vì cấu trúc cài đặt thư mục thư viện media điều chỉnh, khi plugin `Giám sát thư mục` chỉ định đường dẫn đích không còn hỗ trợ tự động tạo thư mục phân loại cấp dưới. Kiến nghị trong plugin không chỉ định thư mục đích, mà trong `Cài đặt->Thư mục` đặt tốt cấu trúc thư mục để hệ thống tự động khớp dùng (theo nhu cầu mở tùy chọn ưu tiên cùng đĩa). Thực tế nếu có thể qua phân loại chỉ định thư mục, kiến nghị trực tiếp dùng chức năng giám sát trình tải tích hợp, giám sát thư mục chỉ là một plugin, chỉ áp dụng giám sát sắp xếp tập tin không qua MoviePilot tự động tải xuống.

**So sánh thay đổi mục cài đặt:**

![So sánh thay đổi mục cài đặt thư mục](/dir.png)
