---
title: Chẩn đoán và tự cứu Doctor
description: Dùng moviepilot doctor thu thập thông tin chẩn đoán và khi bất thường tiến hành tự cứu an toàn
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Tiếng Việt
editor: markdown
dateCreated: 2026-06-12T07:48:42.000Z
---

# Giải thích

`moviepilot doctor` là lối vào chẩn đoán ngoại tuyến và tự cứu của MoviePilot, phù hợp khi WebUI, API phần phụ trợ, Agent hoặc plugin đều không dùng được.

Nó không gọi API phần phụ trợ MoviePilot, mà trực tiếp kiểm tra cấu hình tại máy, tập tin thời gian chạy, tiến trình, cổng, nhật ký, phụ thuộc, cơ sở dữ liệu, tài nguyên giao diện và môi trường Docker. Trước khi gửi Issue, cũng có thể trước dùng doctor thu thập thông tin chẩn đoán, giảm chi phí bổ sung nhật ký qua lại.

> Nếu trang không mở được, phần phụ trợ không khởi động được, plugin dẫn tới bất thường khởi động, ưu tiên thực hiện `moviepilot doctor` xem kết quả chẩn đoán; khi cần gửi Issue kiến nghị đính kèm tóm tắt doctor.
{.is-info}

# Dùng nhanh

## CLI tại máy

```shell
moviepilot doctor
moviepilot doctor --json
moviepilot doctor --fix
```

Khởi động chế độ an toàn:

```shell
moviepilot start --safe
```

## Docker

Nếu container vẫn đang chạy:

```shell
docker exec -it <container> moviepilot doctor
docker exec -it <container> moviepilot doctor --json
docker exec -it <container> moviepilot doctor --fix
```

Khi dùng Docker Compose, cũng có thể vào dịch vụ tương ứng thực hiện:

```shell
docker compose exec <service> moviepilot doctor
```

Trong đó `<container>` là tên container hoặc ID container, `<service>` là tên dịch vụ trong tập tin compose.

Nếu container đã hoàn toàn thoát, có thể dùng cùng ảnh tạm gắn thư mục cấu hình chạy doctor:

```shell
docker run --rm --entrypoint python -v <config-dir>:/config <image> -m app.cli doctor
```

Trong đó `<config-dir>` là thư mục cấu hình MoviePilot trên máy chủ, `<image>` là ảnh MoviePilot hiện dùng.

# Tham số thường dùng

```shell
moviepilot doctor --json
moviepilot doctor --fix
moviepilot doctor --deep
```

- `--json`: đầu ra kết quả chẩn đoán có cấu trúc, phù hợp lưu, báo lên hoặc giao quy trình phản hồi Issue dùng
- `--fix`: trong phạm vi danh sách trắng thực hiện sửa an toàn
- `--deep`: thực hiện kiểm tra sâu hơn, có thể chậm hơn chẩn đoán mặc định một chút

# Nội dung chẩn đoán

Doctor mặc định thực hiện kiểm tra chỉ đọc, chủ yếu gồm:

- Đường dẫn chạy: thư mục chương trình, thư mục cấu hình, thư mục nhật ký, trình thông dịch Python
- Cấu hình then chốt: `API_TOKEN`, `PORT`, `NGINX_PORT`, định dạng proxy, chế độ an toàn
- Tiến trình và cổng: trạng thái lắng nghe cổng phần phụ trợ, giao diện, tập tin runtime có hết hạn không
- Manh mối nhật ký: lỗi gần đây trong nhật ký phần phụ trợ, nhật ký khởi động, nhật ký giao diện và nhật ký plugin
- Phụ thuộc cốt lõi: FastAPI, Pydantic, SQLAlchemy, Uvicorn, CloakBrowser v.v. nhập được không
- Cơ sở dữ liệu: SQLite mở chỉ đọc và kiểm tra tính đầy đủ; PostgreSQL mặc định làm kiểm tra cấu hình
- Tài nguyên giao diện: `version.txt`, `service.js` hoặc tập tin tĩnh cốt lõi có tồn tại không
- Docker: `/config`, môi trường ảo và lệnh `moviepilot` trong container dùng được không

`--deep` sẽ bật kiểm tra có thể khá chậm hoặc phụ thuộc hơn môi trường mạng, cơ sở dữ liệu hiện tại, ví dụ tính kết nối TCP PostgreSQL.

# Năng lực tự cứu

`moviepilot doctor --fix` chỉ làm sửa an toàn danh sách trắng, tránh làm hại nhầm dữ liệu người dùng.

Phạm vi sửa chính hiện tại:

- Dọn tập tin runtime chỉ tới tiến trình đã thoát
- Khi không bị biến môi trường hệ thống khóa, sinh giá trị hợp quy cho `API_TOKEN` thiếu hoặc quá ngắn

Doctor không tự động xóa cơ sở dữ liệu, sửa Docker Compose, quay lại di chuyển, tắt hàng loạt plugin hoặc xóa dữ liệu người dùng. Khi gặp thao tác rủi ro cần xác nhận thủ công, nó chỉ đưa kiến nghị xử lý.

# Chế độ an toàn

`moviepilot start --safe` hoặc `MOVIEPILOT_SAFE_MODE=true` sẽ trong lần khởi động này bỏ qua:

- Tải plugin bên thứ ba và đồng bộ plugin
- Bộ lên lịch và tác vụ định giờ Agent
- Giám sát thư mục
- Đăng ký lệnh
- Dịch vụ nền quy trình công việc

Chế độ an toàn không sửa cấu hình người dùng, phù hợp khi plugin, tác vụ lên lịch hoặc Agent dẫn tới phần phụ trợ không khởi động được trước khôi phục lối vào hậu đài. Sau khi sửa vấn đề, loại bỏ `MOVIEPILOT_SAFE_MODE=true` hoặc dùng `moviepilot start` thường khởi động lại là khôi phục năng lực đầy đủ.

Môi trường Docker kiến nghị tạm thêm biến môi trường rồi khởi động lại container:

```env
MOVIEPILOT_SAFE_MODE=true
```

# Giữ sống chẩn đoán Docker

Công tắc giữ sống chẩn đoán ảnh cũ không làm cách quản lý tiến trình V3 hiện tại. V3 do supervisor trong container quản lý Nginx và phần phụ trợ, khi phần phụ trợ thoát bất thường do supervisor kéo lên; restart policy của Docker chỉ phụ trách khôi phục sau khi cả container thoát bất thường hoặc máy chủ khởi động lại.

```shell
docker exec -it <container> moviepilot doctor
```

Docker `HEALTHCHECK` dùng báo cáo sức khỏe container, không bằng Docker sẽ vì trạng thái unhealthy bất kỳ tự động khởi động lại. Kiểm tra nhật ký supervisor thực tế, số lần khởi động lại và nguyên nhân thoát.

## Đầu dò sẵn sàng và sống

Phần phụ trợ `/health/live` chỉ xác nhận tiến trình và vòng lặp sự kiện đáp ứng được; `/health/ready` sau khi di chuyển, kiểm chứng Alembic head và khởi động vòng đời hoàn thành trả về 200, khi khởi động thất bại hoặc tắt trả về 503. Chúng không cần mã và không công khai đường dẫn cơ sở dữ liệu hoặc ngăn xếp bất thường.

Trực tiếp truy cập cổng phần phụ trợ, tránh nhầm HTML trang chủ Web thành kết quả khỏe. Lệnh và phán đoán phân lớp xem [Vận hành bảo trì](/vi/operations).

## Số lượng API worker

V3 đầy đủ chức năng chỉ hỗ trợ `API_WORKERS=1`, lối vào khởi động sẽ trước khi di chuyển và dịch vụ nền khởi động từ chối giá trị lớn hơn, tránh lên lịch, giám sát, quy trình công việc và plugin chạy trùng. Đừng vì hiệu năng sao chép mẫu nhiều worker dịch vụ Web chung; ngoại lệ chẩn đoán tạm thời chế độ an toàn không đại diện triển khai bình thường mở được.

# Phản hồi Issue

Skill liên quan phản hồi Issue đã hỗ trợ gọi:

```shell
moviepilot doctor --json
```

Tóm tắt chẩn đoán sẽ viết vào xem trước và nội dung Issue cuối cùng, JSON doctor đầy đủ sẽ lưu trong tập tin diagnostics thời gian chạy, mặc định không trực tiếp dán vào Issue, tránh công khai đường dẫn máy này và đầu ra quá dài.

Trước khi dán công khai kết quả chẩn đoán, vẫn kiến nghị kiểm tra có chứa đường dẫn máy này, tên miền, tên người dùng v.v. thông tin không muốn công khai không.
