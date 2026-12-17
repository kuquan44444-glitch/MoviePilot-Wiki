---
title: Phát triển plugin
description: Phát triển plugin thêm chức năng cho MoviePilot
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Tiếng Việt
editor: markdown
dateCreated: 2024-05-30T09:48:59.557Z
---

# Phát triển plugin

Mục tiêu phát triển plugin hiện tại của MoviePilot là V3. Hợp đồng phát triển đầy đủ thống nhất duy trì trong kho `MoviePilot-Plugins`, Wiki chỉ cung cấp lối vào, không sao chép danh mục, giao diện hoặc danh sách ánh xạ, tránh nhiều tài liệu nội dung không nhất quán.

> Lần đầu phát triển plugin, xin bắt đầu từ [Hướng dẫn phát triển plugin MoviePilot (V3)](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/Plugin_Development.md) của kho plugin. Hướng dẫn đó bao phủ môi trường phát triển, thư mục, khung tối thiểu, vòng đời, SDK ổn định, trang, sự kiện, API, dịch vụ, kiểm tra và phát hành.
{.is-success}

## Tài liệu chuyên đề

- Di chuyển plugin V2 hiện có, tương thích nhập cũ, danh tính media hoặc dữ liệu tồn kho:
  [Di chuyển plugin V2 tới V3](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/V3_Plugin_Adaptation.md)
- API phần phụ trợ plugin, gọi HTTP Python hoặc thành phần từ xa Vue:
  [Chuyên đề API plugin](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/V3_API_Response_Adaptation.md)
- Lưu trữ nhiều phiên bản, tương thích mục đầu loại cũ, tuyên bố năng lực phiên bản, sự kiện tập tin và bộ chọn:
  [Phát triển lưu trữ nhiều phiên bản](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/storage-instances.md)
- Thư mục, chỉ mục, phiên bản, CI và Release kho plugin chính thức:
  [Hướng dẫn kho và phát hành](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/Repository_Guide.md)
- Năng lực cụ thể như tin nhắn, dịch vụ định giờ, bộ nhớ đệm, quy trình công việc, Agent, lưu trữ:
  [Vấn đề thường gặp plugin](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/FAQ.md)
- Thành phần từ xa liên hợp mô-đun Vue và SDK máy chủ giao diện:
  [Hướng dẫn liên hợp mô-đun](https://github.com/jxxghp/MoviePilot-Frontend/blob/v3/docs/module-federation-guide.md), [SDK giao diện plugin](https://github.com/jxxghp/MoviePilot-Frontend/blob/v3/docs/plugin-frontend-sdk.md)
- Hộp chứa plugin App di động, viên nang nổi thu nhỏ, tiện ích nhỏ màn hình ba nền tảng (hình thái đặt trước và bố cục tùy chỉnh tuyên bố) và năng lực thiết bị gốc:
  [Hướng dẫn phát triển plugin App](https://github.com/jxxghp/MoviePilot-App/blob/v2/docs/plugin-development-guide.md), [Giải thích giao thức tiện ích nhỏ phần phụ trợ](https://github.com/jxxghp/MoviePilot/blob/v3/docs/widgets.md)
- Âm thanh nền gốc plugin Vue, phân tích phổ thời gian thực và liên động tiện ích nhỏ thanh trạng thái/khóa màn hình/đang phát:
  [Hướng dẫn âm thanh gốc App và điều khiển phát thanh trạng thái](https://github.com/jxxghp/MoviePilot-App/blob/v2/docs/plugin-audio-and-status-bar-guide.md)

Nhập đã đăng ký cũ như `app.core.*`, `app.helper.*`, `app.utils.*` trong V3 vẫn tương thích được; chế độ Debug sẽ gợi ý đường di chuyển SDK ổn định. Đừng vì loại bỏ cảnh báo mà sao chép thực hiện máy chủ, xử lý cụ thể theo chuyên đề di chuyển thực hiện.

Plugin chỉ phụ thuộc SDK công khai, Host SPI và hợp đồng đăng ký `get_api()`. Phân tách API, Application, Runtime, Adapter nội bộ máy chủ không yêu cầu plugin giữ nhiều bản xuất; đường cũ đã di chuyển do lớp tương thích máy chủ ánh xạ chính xác. API động plugin không bắt buộc dùng phong bì phản hồi `{success, message, data}` của máy chủ, `pluginApi` công cộng thành phần từ xa Vue dùng gặp cấu trúc `Response` phi tiêu chuẩn sẽ nguyên trạng giao cho phía gọi plugin.

## Phát hành plugin

Kho plugin bên thứ ba kiến nghị fork [MoviePilot-Plugins](https://github.com/jxxghp/MoviePilot-Plugins), giữ cấu trúc thư mục và chỉ mục V3, qua `PLUGIN_MARKET` cung cấp cho người dùng; cũng có thể gửi PR tới kho plugin chính thức.

Trước phát hành bắt buộc theo hướng dẫn phát triển đầy đủ và hướng dẫn kho hoàn thành kiểm tra nhất quán phiên bản, kiểm tra liên quan và kiểm chứng tải máy chủ V3 thật.
