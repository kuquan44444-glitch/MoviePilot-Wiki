---
title: Cùng xây tài liệu
description: Định dạng trang Wiki.js, phân công tài liệu, kiểm chứng mã nguồn và quy trình kiểm tra tại máy
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Tài liệu, Đóng góp, Wiki.js, Tiếng Việt
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Tài liệu tổ chức theo tác vụ sử dụng

Trang chủ theo **Bắt đầu sử dụng → Cài đặt → Hướng dẫn người dùng → Kết nối và mở rộng → Bảo trì và xử lý sự cố → Nhà phát triển** cung cấp lối vào. Mỗi chuyên đề trả lời một vấn đề thực tế, và liên kết tới điều kiện tiên quyết, bước tiếp theo và trang xử lý sự cố.

Ưu tiên bổ sung trang hiện có, chỉ khi chủ đề có ranh giới rõ ràng mới tạo trang mới. Giữ đường dẫn gốc hiện có và neo tiêu đề quan trọng; điều chỉnh điều hướng trang chủ là cải thiện thứ tự đọc, không cần vì phân loại di chuyển mọi tập tin.

| Nội dung | Vị trí duy trì |
| --- | --- |
| Cài đặt lần đầu và nghiệm thu đầy đủ | `/quickstart`, `/ready`, `/install` |
| Bước chức năng người dùng và kiểm tra thất bại | Chuyên đề như tìm kiếm, tải xuống, đăng ký theo dõi, sắp xếp, âm nhạc |
| Cách cấu hình | `/configuration` |
| Trường, loại, giá trị mặc định cấu hình | `/configuration-reference` sinh tự động |
| Vận hành và an toàn dữ liệu | Nâng cấp, sao lưu, cơ sở dữ liệu, proxy ngược, chẩn đoán |
| Hợp đồng phát triển, API và quy chuẩn mã đầy đủ | Kho mã nguồn tương ứng, Wiki giữ nhập môn và liên kết |
| Huy chương cộng đồng và bảng vinh danh | Quy trình sinh tự động, không trực tiếp sửa kết quả sinh |

# Định dạng trang Wiki.js

Trang thư mục gốc do lưu trữ Git Wiki.js đồng bộ dùng, kho này không phải VitePress, Docsify hoặc dự án trạm tĩnh khác. Đừng thêm một bộ khung dựng khác thay đổi đường dẫn phát hành.

## Metadata

Mỗi trang phát hành bắt đầu bằng metadata YAML, `README.md` và giải thích tập lệnh không phải trang phát hành. Ví dụ:

```yaml
---
title: Tiêu đề trang
description: Dùng một câu giải thích vấn đề trang này giải quyết
published: 1
date: 2026-11-19T00:00:00.000Z
tags: Phân loại, Từ khóa
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---
```

Khi sửa nội dung cập nhật `date`, giữ `dateCreated` gốc. Tên tập tin dùng đường dẫn chữ thường tiếng Anh ổn định, ngắn gọn, tiêu đề trang dùng tiếng Trung. Ngày và nguồn trang sinh mã do bộ sinh duy trì.

## Liên kết trong trạm và ảnh

```markdown
[Hướng dẫn cài đặt](/install)
[Thư mục và đường dẫn](/directories)
![Bảng điều khiển](/仪表盘.png)
```

Nội dung Wiki dùng đường dẫn gốc, không viết đường dẫn máy này, cũng không thêm hậu tố `.md` vào định tuyến Wiki chính thức. README kho GitHub thì dùng liên kết tập tin tương đối như `install.md`.

Trước khi tham chiếu tiểu mục cụ thể kiểm tra neo sau kết xuất, đặc biệt tiêu đề tiếng Trung, bắt đầu số, dấu câu và trùng lặp; đừng dựa tiêu đề hiển thị đoán mọi bộ kết xuất đều sinh cùng loại ID.

## Khối gợi ý, danh sách liên kết và thẻ trang

Đánh dấu loại gợi ý độc chiếm một dòng, sát khối trích dẫn tương ứng:

```markdown
> Trước thao tác đối chiếu thư mục và sao lưu.
{.is-warning}
```

Danh sách điều hướng dùng định dạng danh sách liên kết Wiki.js:

```markdown
- [Bắt đầu nhanh *Trước hoàn thành một mẫu nhỏ.*](/quickstart)
- [Xử lý sự cố *Theo khâu thất bại kiểm tra.*](/troubleshooting)
{.links-list}
```

Cấp tiêu đề và tiêu đề con nhóm thẻ trang cần khớp, ví dụ:

```markdown
## Cách triển khai {.tabset}

### Docker

Giải thích triển khai container.

### CLI tại máy

Giải thích triển khai tại máy.
```

Đừng đặt `{.links-list}` vào đoạn thường, cũng đừng giữa cấp thẻ trang tùy ý chèn tiêu đề cùng cấp. Biểu tượng HTML hiện có và hình thức thẻ trang cũ nên xác nhận tương thích trong Wiki.js thực tế rồi sửa.

## Ví dụ và ảnh chụp màn hình

- Khối mã ghi rõ ngôn ngữ như `shell`, `yaml`, `json`, `nginx` và đóng hàng rào.
- YAML dùng khoảng trắng, không thể dùng Tab thụt lề; thay thế môi trường, tên dịch vụ và tên container Compose giải thích riêng.
- Dùng chỗ giữ rõ ràng, không đặt Cookie, Token, Passkey, địa chỉ riêng hoặc dữ liệu media cá nhân thật.
- Lệnh nên ghi rõ triển khai và phiên bản áp dụng, không để lệnh V2 xuất hiện trong đường mặc định V3.
- Ảnh chụp màn hình chỉ dùng hỗ trợ, bước cốt lõi vẫn nên có văn bản; sau khi giao diện thay đổi kiểm tra ảnh chụp màn hình có gây hiểu lầm không.

Tham khảo định dạng: [Tài liệu Markdown Wiki.js](https://docs.requarks.io/en/editors/markdown).

# Kiểm chứng sự thật từ đâu

| Chủ đề tài liệu | Nguồn kiểm chứng ưu tiên |
| --- | --- |
| Cài đặt, CLI, Python và phụ thuộc | `docs/cli.md` kho chính, tập lệnh cài đặt, `pyproject.toml`, `uv.lock` |
| Giá trị mặc định cấu hình | Mô hình cấu hình, mô hình nhật ký và `system_settings_catalog.json` kho chính |
| Lối vào, trường và tùy chọn giao diện | Trang giao diện, biểu mẫu, bản dịch tiếng Trung và loại API |
| Đăng ký theo dõi, sắp xếp, lưu trữ, quy trình công việc | Hợp đồng ứng dụng, Schema, thực hiện quy trình và kiểm tra liên quan kho chính |
| Phát triển plugin | Hướng dẫn phát triển, SDK kho plugin và tài liệu liên hợp mô-đun giao diện |
| Tài nguyên trang nguồn | Mã nguồn và phiên bản Build, thư mục phát hành Resources, phiên bản phiên bản thực tế tải |
| App và đẩy | Hướng dẫn App, cầu nối giao diện và tài liệu đẩy Server |
| OCR | README OCR, thực hiện HTTP và bộ thích ứng gọi chương trình chính |

Đường cơ sở đối chiếu ghi trong [Danh sách ảnh chụp mã nguồn](https://github.com/jxxghp/MoviePilot-Wiki/blob/main/scripts/docs/sources.json), nó biểu thị lần gửi dùng khi xét duyệt tài liệu, không hứa các nhánh này sau không đổi.

Đừng từ Wiki cũ sao chép một yêu cầu phiên bản trông hợp lý, rồi coi nó là bằng chứng mã nguồn. Khi tài liệu mã nguồn xung đột lẫn nhau, nên kiểm tra thực hiện, kiểm tra và ranh giới phát hành hiện tại, khi cần trong tài liệu giải thích giới hạn.

# Kiểm tra tại máy

Ưu tiên dùng môi trường ảo của chính dự án Wiki:

```shell
python3.12 -m venv .venv
.venv/bin/python -m pip install -r scripts/docs/requirements.txt 'pytest>=8,<10'
.venv/bin/python scripts/docs/check.py
.venv/bin/python -m pytest scripts/docs/tests -q
git diff --check
```

Khi đã có môi trường ảo trực tiếp tái sử dụng. Kiểm tra gồm metadata, hàng rào mã, cú pháp YAML/JSON, liên kết trong trạm Markdown/HTML, ảnh, neo tiêu đề và tính tới được từ trang chủ tới mỗi trang phát hành. Nó không truy cập phiên bản thật, cũng không thực hiện lệnh tải xuống, khôi phục hoặc xóa trong tài liệu.

Khi kho mã nguồn cùng cấp đã lấy lần gửi trong danh sách, còn có thể ngoại tuyến kiểm chứng liên kết tập tin mã nguồn chính thức:

```shell
.venv/bin/python scripts/docs/check.py --source-root ..
```

Khi cập nhật chỉ mục cấu hình, từ phần phụ trợ đã đồng bộ và tập tin nguồn cấu hình không có sửa đổi chưa gửi sinh, rồi xét duyệt khác biệt:

```shell
.venv/bin/python scripts/docs/generate_configuration.py --backend-dir ../MoviePilot
.venv/bin/python scripts/docs/generate_configuration.py --backend-dir ../MoviePilot --check
```

Bộ sinh chỉ phân tích chữ mặt AST giới hạn, không nhập phần phụ trợ hoặc đọc cấu hình chạy; trường, thư mục hoặc nhóm mới thêm không đầy đủ sẽ thất bại. CI trong kho này độc lập thực hiện kiểm tra tài liệu và kiểm tra công cụ, đối chiếu sự thật xuyên kho vẫn do người duy trì theo đường cơ sở mã nguồn hoàn thành.

Bộ nhớ đệm dựng tại máy, xem trước và sản phẩm kiểm tra nên đặt trong thư mục tạm bên ngoài quy ước không gian làm việc, không vào kho tài liệu; khi dùng pytest có thể dùng `--basetemp` chỉ định rõ ràng.

# Nghiệm thu kết xuất và phát hành

1. Kiểm tra tiêu đề, khối gợi ý, bảng, mã dài, ảnh, thẻ trang và danh sách liên kết trang mới cũ.
2. Kiểm tra đọc và cuộn dưới màn hình máy tính và màn hình hẹp; không thể chỉ thấy Markdown phân tích được là nhận định sắp xếp Wiki.js đúng.
3. Trước khi gửi xác nhận không sửa tới nội dung sinh tự động như `community.md`, `community/medals.json`, cũng chưa xóa nhầm danh sách kho công khai plugin.
4. Sau khi đẩy đối chiếu CI tài liệu lần gửi cuối cùng. Sau khi đồng bộ Git vào Wiki.js, lại đối chiếu trang công khai và liên kết mới.

Đồng bộ Git Wiki.js, thanh bên toàn cục trạm, mô-đun kết xuất trình sửa và quyền thuộc cấu hình trạm, không theo tập tin Markdown thường tự động lập. Kho duy trì lối vào trang chủ; trạm nếu có thanh bên cố định riêng, cần trong hậu đài đồng bộ duy trì điều hướng tương ứng.

Vấn đề tài liệu có thể phản hồi tới [MoviePilot-Wiki](https://github.com/jxxghp/MoviePilot-Wiki/issues), đính kèm trang, nội dung dự kiến và nguồn kiểm chứng được.
