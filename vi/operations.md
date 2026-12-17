---
title: Vận hành bảo trì
description: Kiểm tra hằng ngày đầu dò sức khỏe, nhật ký, tác vụ nền, dung lượng và cập nhật
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Vận hành, Chẩn đoán, Tiếng Việt
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Hằng ngày xem thông tin nào

| Mục kiểm tra | Điểm chú ý |
| --- | --- |
| Trạng thái dịch vụ | Phần phụ trợ có sẵn sàng không, container có khởi động lại lặp lại không |
| Kết quả nghiệp vụ | Hoạt động đăng ký theo dõi, tiến độ tải xuống, lịch sử sắp xếp và nguyên nhân thất bại |
| Không gian | Đĩa cấu hình, đĩa tải xuống, thư viện media, sao lưu và nhật ký |
| Kết nối bên ngoài | Trang nguồn, trình tải, máy chủ media, thông báo và dịch vụ mô hình |
| Sao lưu | Thời gian lần gần nhất, kết quả kiểm tra, bản sao khác máy và chiến lược giữ |
| Phiên bản | Phần phụ trợ, giao diện, tài nguyên trang nguồn và plugin, không chỉ xem một số phiên bản đơn lẻ |

# Kiểm tra sức khỏe

Phần phụ trợ cung cấp hai đầu dò tối thiểu không cần mã:

| Đường dẫn | Biểu thị gì |
| --- | --- |
| `/health/live` | Tiến trình và vòng lặp sự kiện đáp ứng được |
| `/health/ready` | Di chuyển cơ sở dữ liệu, kiểm chứng Alembic head và khởi động vòng đời đã hoàn thành |

Cổng API tại máy mặc định là 3001:

```shell
curl --fail --show-error http://127.0.0.1:3001/health/ready
```

Kiểm tra nội bộ Docker có thể thực hiện:

```shell
docker compose exec moviepilot curl --fail --show-error http://127.0.0.1:3001/health/ready
```

Xin theo cổng phần phụ trợ thực tế sửa. Đừng coi trang chủ HTML trả về trên giao diện 3000 là đầu dò đạt. Đầu dò sẵn sàng khi khởi động chưa hoàn thành, thất bại hoặc tắt trả về 503; nó không bảo đảm mỗi trang nguồn, plugin và dịch vụ bên ngoài đều khỏe.

Đầu dò chỉ trả về trạng thái tối thiểu, nguyên nhân chi tiết nên xem nhật ký hoặc Doctor tại máy. Ảnh Docker tích hợp kiểm tra sức khỏe, trạng thái khỏe của container và số lần khởi động lại của nó nên xem riêng.

# Nhật ký và chẩn đoán

CLI tại máy:

```shell
moviepilot status
moviepilot version
moviepilot logs --lines 100
moviepilot logs --stdio
moviepilot logs --frontend
moviepilot doctor
```

Docker Compose:

```shell
docker compose ps
docker compose logs --tail 100 moviepilot
docker compose exec moviepilot moviepilot doctor
```

Nhật ký chính nằm tại `logs/moviepilot.log` của thư mục cấu hình thực tế. CLI còn giữ nhật ký khởi động phần phụ trợ và giao diện; vấn đề lớp container cần kết hợp `docker compose logs`. Lệnh chi tiết xem [CLI tại máy](/vi/cli) và [Doctor](/vi/doctor).

Ưu tiên cắt lỗi đầy đủ trong cùng phạm vi thời gian thao tác, chứ không chỉ cắt dòng cuối. Ghi lại nhận diện tác vụ hoặc lịch sử, tiện liên quan tìm kiếm, tải xuống và sắp xếp. Trước công khai che thông tin xác thực, URL gọi lại đầy đủ và đường dẫn riêng không cần thiết.

# Tác vụ nền

Lên lịch tích hợp hệ thống, làm mới đăng ký theo dõi, giám sát thư mục, dịch vụ plugin, quy trình công việc và tác vụ định giờ Agent mỗi cái có lối vào. Trước khi kích hoạt thủ công trước xem có cùng tác vụ đang chạy không, tránh bấm lặp lại tạo yêu cầu thêm.

```shell
moviepilot scheduler list
```

Khi cần thực hiện tác vụ, từ danh sách hiện tại lấy ID tác vụ thực tế, rồi dùng `moviepilot scheduler run <job_id>`. Đừng trực tiếp coi tên công cụ nghiệp vụ hoặc tên tác vụ trong hướng dẫn cũ là ID hiện tại.

Đăng ký theo dõi tạm dừng, quy trình tắt, dịch vụ khởi động lại đều không bằng thu hồi tác vụ đã gửi tới trình tải bên ngoài. Kiểm tra trạng thái cuối cùng tác vụ, xem [Đăng ký theo dõi](/vi/subscribe) và [Quy trình công việc](/vi/workflow).

# Tắt và khởi động lại

Docker V3 do supervisor quản lý Nginx và phần phụ trợ; khởi động lại tích hợp Web không cần Docker Socket. Compose dùng `stop_grace_period: 120s` dành thời gian cho kết thúc nền, khởi động lại máy chủ và khôi phục bất thường container do chiến lược khởi động lại Docker xử lý.

Khởi động lại không thay thế nâng cấp. Cập nhật bản ổn định, cập nhật tài nguyên và chế độ phát triển có công tắc khác nhau, xem [Nâng cấp](/vi/upgrade). Khi plugin dẫn tới không vào được trang, trước dùng [chế độ an toàn](/vi/doctor), rồi định vị plugin cụ thể.

# Không gian và hiệu năng

- Thư mục cấu hình ngoài cơ sở dữ liệu, còn tăng nhật ký, ảnh, bộ nhớ đệm gói, tập tin tạm và sao lưu.
- Dọn dữ liệu theo thể loại bản ghi đặt thời gian giữ, không bằng tự động dọn mọi tập tin media.
- Đồng bộ thư viện media lớn, quét thư mục tương thích, lấy thông tin âm nhạc và sắp xếp hàng loạt có thể tăng rõ tải đĩa và mạng, kiểm tra theo lô rồi mở rộng.
- Đừng vì "tối ưu" trực tiếp xóa trống Redis chia sẻ, xóa tập tin nhật ký cơ sở dữ liệu hoặc dọn thư mục nguồn media vẫn đang dùng.
- Trạng thái và công tắc tăng tốc Rust xem trong cài đặt phòng thí nghiệm hiện tại; tắt tăng tốc có thể dùng đối chiếu xử lý sự cố, không đại diện cần trong chương trình chính tự biên dịch Rust.

Trước dọn hoặc di chuyển trước xác nhận cái nào là bộ nhớ đệm sinh lại được, cái nào là dữ liệu duy nhất. Cấu hình, sao lưu và bảo trì cơ sở dữ liệu cụ thể xem riêng [Tham chiếu cấu hình](/vi/configuration), [Sao lưu và khôi phục](/vi/backup), [Cơ sở dữ liệu và bộ nhớ đệm](/vi/database).
