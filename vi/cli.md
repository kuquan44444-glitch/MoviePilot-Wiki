---
title: CLI tại máy
description: Cài đặt tại máy, khởi tạo, quản lý dịch vụ, cập nhật, sao lưu và gọi công cụ V3
published: 1
date: 2026-12-17T09:13:00.000Z
tags: CLI, Cài đặt, Vận hành, Tiếng Việt
editor: markdown
dateCreated: 2026-04-16T12:04:54.839Z
---

# Giải thích

`moviepilot` là lối vào tích hợp triển khai mã nguồn tại máy, quản lý phụ thuộc, gói phát hành giao diện, tài nguyên trang nguồn, khởi tạo, tiến trình giao diện phần phụ trợ và cập nhật. Bài này lấy **V3** làm chuẩn, áp dụng macOS, Linux; cách hỗ trợ cài đặt gốc Windows và WSL nên xem riêng [Hướng dẫn cài đặt](/vi/install).

Dùng thường không cần riêng nhân bản giao diện, cài chuỗi công cụ Rust hoặc thủ công sao chép tài nguyên trang nguồn. Phát triển lần hai xem riêng [Nhập môn phát triển](/vi/development).

# Cài đặt một chạm

```shell
curl -fsSL https://raw.githubusercontent.com/jxxghp/MoviePilot/v3/scripts/bootstrap-local.sh | bash
```

Tập lệnh kiểm tra và cố gắng chuẩn bị Git, curl, **uv 0.12.5+, Python 3.14+**, tải mã nguồn và theo `uv.lock` cài phụ thuộc; giao diện mặc định tải gói phát hành tương ứng `FRONTEND_VERSION` phần phụ trợ `version.py` tuyên bố; tài nguyên V3 từ `resources.v3/` cài tới `app/application/site/`.

Sau đó chuẩn bị thời gian chạy Node tại máy, khởi tạo cấu hình và lệnh toàn cục, và theo quy trình cài đặt khởi động dịch vụ. Phụ thuộc hệ thống Linux có thể cần sudo; trước cài nên đọc tập lệnh và gợi ý, sửa đổi mã nguồn hiện có không nên chưa đối chiếu đã dọn.

Nếu terminal không tìm thấy `moviepilot`, mở lại terminal, hoặc theo gợi ý trình cài đặt thêm thư mục lệnh thực tế vào PATH. Đừng vì sửa PATH lặp lại tạo phiên bản vị trí khác nhau.

# Thư mục cấu hình

Thư mục cấu hình mặc định nằm ngoài thư mục chương trình:

- macOS: `~/Library/Application Support/MoviePilot`
- Linux: `${XDG_CONFIG_HOME:-~/.config}/moviepilot`

```shell
moviepilot config path
moviepilot setup --config-dir /path/to/moviepilot-config
```

Cài đặt tương tác khi chưa chỉ định thư mục sẽ hỏi và hiển thị đường dẫn mặc định. Khi đường dẫn mang khoảng trắng nên thêm dấu ngoặc kép. Mã chương trình, giao diện và thời gian chạy có thể cài lại, thư mục cấu hình và cơ sở dữ liệu bên ngoài bắt buộc sao lưu riêng.

# Hướng dẫn khởi tạo

```shell
moviepilot setup --wizard
moviepilot init --wizard
```

Hướng dẫn CLI có thể cấu hình mục như quản trị viên, API Key, cơ sở dữ liệu, thư mục tải xuống và thư viện media, xác thực trang nguồn người dùng, trình tải, máy chủ media, thông báo, AI và tự khởi động khi mở máy. Nó khác trang khởi tạo quản trị viên lần đầu Web V3.

Thư mục tải xuống trình tải từ xa lưu theo đường dẫn trình tải, không tự động tạo đường dẫn tải cùng tên ở máy này; thư mục thư viện media thuộc lưu trữ MoviePilot truy cập được. Quan hệ đường dẫn xem [Thư mục và đường dẫn](/vi/directories).

Phiên bản hiện có đừng vì điều chỉnh một mục lặp lại thực hiện khởi tạo cưỡng ép; ưu tiên dùng giao diện tương ứng hoặc lệnh con `config`. Tham số quản trị viên tự động hóa có thể vào lịch sử shell, tình huống tương tác ưu tiên dùng hướng dẫn nhập mật khẩu.

# Lệnh thường dùng

## Cài đặt và khởi tạo

```shell
moviepilot install deps
moviepilot install frontend
moviepilot install resources
moviepilot install cjk --check
moviepilot init --wizard
moviepilot setup --wizard
```

| Lệnh | Công dụng |
| --- | --- |
| `install deps` | Tạo môi trường ảo đã chọn và theo tập tin khóa cài phụ thuộc phần phụ trợ |
| `install frontend` | Cài gói phát hành giao diện đi kèm và phụ thuộc chạy tại máy |
| `install resources` | Cài tài nguyên trang nguồn V3 tới `app/application/site/` |
| `install cjk` | Cài hoặc kiểm tra phần mở rộng chỉ mục toàn văn tiếng Trung Agent |
| `init` | Khởi tạo cấu hình, có thể rõ ràng chỉ định thư mục cấu hình |
| `setup` | Tuần tự thực hiện phụ thuộc, giao diện, tài nguyên và khởi tạo |

Khi phần mở rộng chỉ mục tiếng Trung chưa sẵn sàng, quy trình cài tự động sẽ cảnh báo và giữ quay về tìm kiếm; khi cần cài bổ sung xem trợ giúp lệnh hiện tại và [Tài liệu CLI kho chính](https://github.com/jxxghp/MoviePilot/blob/v3/docs/cli.md), không cần lặp lại cài lại mọi thành phần.

## Quản lý dịch vụ

```shell
moviepilot start
moviepilot stop
moviepilot restart
moviepilot status
moviepilot version
moviepilot logs --lines 100
moviepilot logs --stdio
moviepilot logs --frontend
```

`start` trước khởi động phần phụ trợ rồi khởi động giao diện. **Khởi động và khởi động lại thường không kiểm tra, không tải, không cài cập nhật**; chế độ phát triển cũng không thể thay cập nhật rõ ràng.

Khi cần xử lý sự cố khởi động:

```shell
moviepilot doctor
moviepilot doctor --json
moviepilot start --safe
```

Doctor mặc định chỉ đọc; `--fix` sẽ tiến hành sửa giới hạn, ranh giới cụ thể xem [Chẩn đoán Doctor](/vi/doctor).

## Tự khởi động khi mở máy

```shell
moviepilot startup status
moviepilot startup enable
moviepilot startup disable
```

macOS dùng LaunchAgent; Linux ưu tiên dịch vụ người dùng systemd, khi không dùng được quay về XDG autostart. Mục đăng ký gọi cùng lối vào khởi động CLI; sau khi đường dẫn cài đặt, môi trường ảo hoặc thư mục cấu hình thay đổi nên đối chiếu lại.

## Cập nhật

Kiến nghị trước [sao lưu](/vi/backup), rồi:

```shell
moviepilot stop
moviepilot update all
moviepilot start
```

Theo nhu cầu cập nhật riêng hoặc chọn chế độ:

```shell
moviepilot update backend
moviepilot update frontend
moviepilot update all --skip-resources
moviepilot update all --no-dev
moviepilot update all --dev
```

- Chế độ phi DEV theo tuyên bố phần phụ trợ chọn giao diện đi kèm; đừng mặc định mọi thành phần đều nên mù quáng chọn nhánh mới nhất riêng.
- Chế độ DEV theo dõi nhánh phát triển và tải gói phát hành giao diện mới nhất, cùng phiên bản cũng lấy lại, áp dụng người dùng rõ ràng chấp nhận trạng thái phát triển.
- `MOVIEPILOT_UPDATE_DEV` ảnh hưởng chế độ mặc định cập nhật thủ công, `--dev` / `--no-dev` có thể ghi đè.
- Khi cần cố định phiên bản, dùng `moviepilot help update` xem `--ref` và `--frontend-version`; phiên bản bắt buộc thực tế tồn tại và tương thích.
- Khi mã nguồn đã theo dõi có sửa đổi, cập nhật sẽ gợi ý có dọn không; từ chối hoặc phi tương tác sẽ hủy. Trước khi xác nhận dọn trước lưu sửa đổi của mình, đừng hiểu xác nhận này thành cập nhật không tổn thất.

Quy trình nhắc nền, tải và khởi động lại cài đặt phiên bản ổn định xem [Nâng cấp](/vi/upgrade).

## Sao lưu cơ sở dữ liệu

```shell
moviepilot database backup
moviepilot database list
moviepilot database verify <filename>
```

Khôi phục dùng `database restore <filename> --confirm`, bắt buộc trước dừng MoviePilot, đối chiếu phiên bản và phạm vi sao lưu. Quy trình chi tiết và cách dùng container một lần Docker xem [Sao lưu và khôi phục](/vi/backup).

## Agent

```shell
moviepilot agent giúp tôi phân tích nguyên nhân tìm kiếm gần nhất thất bại
moviepilot agent --session cli-debug-1 giúp tôi xem vì sao không tự động sắp xếp
moviepilot agent --new-session giúp tôi tổng kết vấn đề rõ ràng trong cấu hình
```

Trước bật trợ lý thông minh và cấu hình mô hình dùng được. CLI Agent trong tiến trình độc lập tại máy lắp ráp năng lực chính thức; cùng người dùng và phiên có thể khôi phục lịch sử bền vững, không phải bộ truy vấn nhật ký chỉ đọc. Khi cần giới hạn hành động trong nhu cầu rõ ràng, chi tiết xem [Trợ lý thông minh](/vi/agent).

## Cấu hình, công cụ và lên lịch

```shell
moviepilot config path
moviepilot config keys
moviepilot config describe API_TOKEN
moviepilot config get PORT

moviepilot tool list
moviepilot tool show moviepilot_api
moviepilot tool run moviepilot_api operation_id=scheduler.list
moviepilot scheduler list
```

Năng lực nghiệp vụ hiện tại thống nhất dùng `operation_id` cố định của `moviepilot_api`, không còn dùng tên công cụ nghiệp vụ độc lập cũ như `query_schedulers`, `search_torrents`. Trước dùng `tool show` đọc hợp đồng tham số hiện tại, đối tượng, mảng và giá trị boolean dùng JSON hợp lệ.

Ví dụ tìm kiếm media chỉ đọc:

```shell
moviepilot tool run moviepilot_api operation_id=media.search 'query={"title":"流浪地球","type":"media"}'
```

Muốn thực hiện tác vụ lên lịch, trước từ danh sách lấy ID chính xác, rồi chạy `moviepilot scheduler run <job_id>`. Năng lực gốc nâng cao trình tải và máy chủ media có lối vào chuyên dụng, không thể trực tiếp coi tên giao diện bên thứ ba là operation MoviePilot.

## Gỡ cài đặt

```shell
moviepilot uninstall
```

Gỡ cài đặt sẽ dừng dịch vụ CLI quản lý, dọn sản phẩm cài đặt của nó và xử lý mục tự khởi động, thư mục mã nguồn giữ; có xóa thư mục cấu hình không cần xác nhận rõ ràng, mặc định không xóa. Trước khi bắt đầu trước xác nhận phiên bản hiện tại và sao lưu, đừng coi gỡ cài đặt là bước xử lý sự cố thường.

# Trợ giúp và khám phá

```shell
moviepilot --help
moviepilot commands
moviepilot help install
moviepilot help update
moviepilot help config
moviepilot help database
moviepilot help tool
moviepilot help scheduler
```

Lệnh và trường sẽ tiến hóa, trợ giúp cài đặt hiện tại ưu tiên hơn ảnh chụp màn hình cũ. Tham số đầy đủ do [Tài liệu CLI kho chính](https://github.com/jxxghp/MoviePilot/blob/v3/docs/cli.md) duy trì.

# Danh sách lệnh đầy đủ

```text
moviepilot install deps
moviepilot install cjk
moviepilot install frontend
moviepilot install resources
moviepilot init
moviepilot setup
moviepilot uninstall
moviepilot update backend
moviepilot update frontend
moviepilot update all
moviepilot startup enable
moviepilot startup disable
moviepilot startup status
moviepilot agent
moviepilot start
moviepilot stop
moviepilot restart
moviepilot status
moviepilot logs
moviepilot doctor
moviepilot version
moviepilot config path
moviepilot config list
moviepilot config get
moviepilot config set
moviepilot config keys
moviepilot config describe
moviepilot database backup
moviepilot database list
moviepilot database verify
moviepilot database restore
moviepilot tool list
moviepilot tool show
moviepilot tool run
moviepilot scheduler list
moviepilot scheduler run
moviepilot help
moviepilot commands
```

Lệnh con cần tham số trước qua `moviepilot help <lệnh>` xem, đừng coi danh sách là tập lệnh cài đặt cần tuần tự thực hiện toàn bộ.

# Giải thích liên quan

- Triển khai Docker tiếp tục dùng vòng đời container; đừng trên máy chủ khởi động thêm phiên bản tại máy cùng thư mục cấu hình.
- Tài nguyên, plugin, giao diện, phần phụ trợ và gói Rust có phiên bản riêng, khi nghiệm thu ghi lại kết hợp thật.
- Khi Agent bên thứ ba dùng HTTP kết nối xem [MCP](/vi/mcp), không điền đường dẫn cài đặt CLI tại máy vào URL máy chủ từ xa.
