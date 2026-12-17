---
title: Dùng CDN đám mây Tencent thực hiện proxy ngược WeChat doanh nghiệp
description: Hướng dẫn lịch sử: dùng CDN đám mây Tencent chuyển tiếp giao diện WeChat doanh nghiệp
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Tiếng Việt
editor: markdown
dateCreated: 2024-08-21T04:36:55.554Z
---

## 0. Công tác chuẩn bị
1. Xin tài khoản đám mây Tencent, và mở dịch vụ cdn
2. Xin WeChat doanh nghiệp, và tạo một ứng dụng ![Minh họa tạo ứng dụng WeChat doanh nghiệp](https://p.sda1.dev/18/858800e3a3d5d5f9bf788d50273e7b59/image.png)
3. Một tên miền, đăng ký lưu trữ hay không đều được
4. Chứng chỉ ssl (bắt buộc chọn)
## 1. Cấu hình cdn
1. Đăng nhập đám mây Tencent, vào [trang quản lý cdn](https://console.cloud.tencent.com/cdn/domains)
2. Bấm thêm tên miền, nhập tên miền tăng tốc, nếu đã đăng ký lưu trữ xin chọn tăng tốc trong nước, nếu không chọn tăng tốc ngoài nước
3. Mục cấu hình khác như hình, kiến nghị thêm một quy tắc giới hạn lượng dùng (mỗi tháng 1G là đủ), phòng lưu lượng quá lớn dẫn tới số dư tài khoản không đủ, cũng có thể thêm giới hạn tần suất truy cập IP đơn phòng ngự một phần tấn công CC ![Minh họa cấu hình khác của CDN Tencent](https://p.sda1.dev/18/a3756e3b08412d9c8623173b26542d1e/image.png)
4. Cấu hình https và bản ghi CNAME, phân giải tên miền tới tên miền đám mây Tencent cung cấp, sau khi kiểm chứng thành công gửi là được
5. Vào giao diện cấu hình về nguồn trong cấu hình tên miền tăng tốc, cấu hình tiêu đề yêu cầu HTTP về nguồn, thêm quy tắc, như hình ![Minh họa thêm quy tắc tiêu đề X-Forwarded-For](https://p.sda1.dev/18/1b6baf8d5b5fc2821357a86acedc6570/image.png)
6. Sau khi cấu hình toàn bộ xong, chờ cấu hình tên miền tăng tốc có hiệu lực là được
## 2. Cấu hình WeChat doanh nghiệp
1. Vào [hậu đài quản lý WeChat doanh nghiệp](https://work.weixin.qq.com/wework_admin/frame#apps), bấm quản lý ứng dụng, chọn ứng dụng vừa tạo

2.1 Cấu hình IP tin cậy doanh nghiệp, nếu là tăng tốc ngoài nước, có thể điền IP sau vào, nếu là tăng tốc trong nước, xin tự tra cứu
```
101.33.17.22;101.33.17.55;101.33.17.73;101.33.17.76;107.155.58.10;107.155.58.28;107.155.58.7;107.155.58.8;107.155.58.9;18.162.220.166;18.167.169.187;203.205.136.235;43.152.14.32;43.152.23.34;43.152.24.50;43.152.25.101;43.152.25.102;43.152.25.98;43.159.69.117;43.159.69.54;43.159.69.61;54.150.37.130
```
2.2
Có thể dùng `nslookup your-domain.com` lấy IP về nguồn cdn, và thêm IP này tới hosts và IP tin cậy doanh nghiệp, như
```
#hosts
101.33.17.22  api.qywxpush.email.cdn.dnsv1.com
```
3. Điền `WECHAT_PROXY=https://test.com` vào biến môi trường, trong đó `test.com` là tên miền tăng tốc (có thể dùng ``https://api.qywxpush.email`` kiểm tra)
4. Dùng WeChat quét mã QR trong [Plugin WeChat](https://work.weixin.qq.com/wework_admin/frame#profile/wxPlugin), theo dõi plugin
