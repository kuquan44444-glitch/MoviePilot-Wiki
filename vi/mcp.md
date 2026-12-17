---
title: MCP Server
description: Dùng MoviePilot MCP trong công cụ Agent bên thứ ba
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Tiếng Việt
editor: markdown
dateCreated: 2026-05-07T12:00:00.000Z
---

# MoviePilot MCP Server là gì

MoviePilot đã tích hợp dịch vụ `MCP (Model Context Protocol)` tiêu chuẩn, công cụ Agent bên thứ ba có thể trực tiếp coi MoviePilot là một MCP Server từ xa kết nối, dùng ngôn ngữ tự nhiên gọi năng lực như tìm kiếm media, đăng ký theo dõi, tải xuống, sắp xếp của MoviePilot.

Điều này có nghĩa bạn có thể trong OpenClaw, Claude Code, Claude Desktop và máy khách khác hỗ trợ HTTP MCP từ xa, trực tiếp để Agent gọi MoviePilot, chứ không tự thủ công ghép API.

> MCP Server của MoviePilot là một phần dịch vụ API, không cần triển khai thêm container MCP hoặc chương trình cầu nối riêng.
{.is-info}

# Trước kết nối trước xác nhận mấy việc này

1. MoviePilot đã chạy bình thường, và công cụ Agent bên thứ ba truy cập được địa chỉ API MoviePilot.
2. Bạn đã lấy `API_TOKEN`, nó chính là khóa xác thực MCP, cũng là thông tin xác thực cấp quản trị viên.
3. Bạn dùng là cổng `API`, mặc định là `3001`, không phải cổng trang giao diện `3000`.

`API_TOKEN` có thể xem hoặc sửa trong cài đặt hệ thống, cũng có thể từ nhật ký khởi động tìm kiếm `API_TOKEN` lấy. Giải thích về `API_TOKEN` có thể tham khảo [Cơ bản](/vi/basic).

> Máy khách MCP nắm `API_TOKEN` có thể gọi công cụ nghiệp vụ MoviePilot qua MCP phơi bày. Chỉ cấu hình nó cho công cụ Agent bạn tin cậy hoặc cổng được kiểm soát, đừng giao cho dịch vụ bên thứ ba không tin cậy.
{.is-warning}

Ví dụ địa chỉ thường gặp:

| Tình huống | Ví dụ địa chỉ MCP |
| --- | --- |
| Công cụ Agent và MoviePilot ở cùng một máy | `http://127.0.0.1:3001/api/v1/mcp` |
| Công cụ Agent qua mạng cục bộ truy cập NAS / máy chủ | `http://192.168.1.10:3001/api/v1/mcp` |
| Đã làm proxy ngược hoặc tên miền HTTPS | `https://moviepilot.example.com/api/v1/mcp` |
| Trong cùng mạng Docker theo tên dịch vụ truy cập | `http://moviepilot:3001/api/v1/mcp` |

> Nếu công cụ Agent bên thứ ba không chạy cùng một máy với MoviePilot, `localhost` hoặc `127.0.0.1` chỉ máy công cụ Agent tự ở, không phải MoviePilot.
{.is-warning}

# Tham số kết nối chung MoviePilot MCP

| Mục | Giá trị |
| --- | --- |
| Điểm cuối MCP | `/api/v1/mcp` |
| Ví dụ đầy đủ | `http://127.0.0.1:3001/api/v1/mcp` |
| Cách xác thực kiến nghị | Tiêu đề yêu cầu `X-API-KEY: <API_TOKEN>` |
| Cách xác thực dự phòng | Tham số truy vấn `?apikey=<API_TOKEN>` |
| Loại truyền kiến nghị | `HTTP` / `Remote HTTP` / `streamable-http` |
| Phiên bản giao thức hỗ trợ | `2025-11-25`, `2025-06-18`, `2024-11-05` |

Mấy điểm dễ nhầm lẫn:

- MoviePilot trực tiếp dùng `.../api/v1/mcp` làm địa chỉ MCP, không cần ghép thêm đường dẫn thêm như `/sse`, `/messages`.
- Nếu tên trường cấu hình máy khách gọi `type`, thường điền `http`.
- Nếu tên trường cấu hình máy khách gọi `transport`, thường điền `streamable-http`.
- Nếu máy khách chỉ cấu hình được URL, không cấu hình được tiêu đề yêu cầu tùy chỉnh, có thể lùi một bước đặt `API_TOKEN` vào tham số truy vấn `?apikey=`.

> Kiến nghị ưu tiên dùng xác thực tiêu đề yêu cầu, không kiến nghị trực tiếp viết `API_TOKEN` vào URL, vì URL dễ xuất hiện trong nhật ký, bản ghi lịch sử hoặc ảnh chụp màn hình hơn.
{.is-warning}

> Nếu cần để Agent từ xa truy cập MoviePilot MCP, xin trước hoàn thành phòng hộ triển khai như HTTPS, kiểm soát truy cập, cách ly mạng hoặc xác thực proxy ngược, đừng trực tiếp phơi bày trần giao diện bảo vệ thông tin xác thực cấp quản trị viên tới mạng công cộng.
{.is-warning}

# Trước dùng yêu cầu đơn giản kiểm chứng dùng được không

Trước khi kết nối Agent bên thứ ba, kiến nghị trước dùng `curl` kiểm tra MoviePilot MCP tới được không.

Liệt kê công cụ MCP phiên bản hiện tại phơi bày:

```bash
curl -H "X-API-KEY: YOUR_API_TOKEN" \
  http://127.0.0.1:3001/api/v1/mcp/tools
```

Nếu bạn lấy được một nhóm danh sách công cụ JSON, giải thích mạng, cổng và xác thực cơ bản đều không vấn đề.

Nếu trả về `401`, thường là `API_TOKEN` không đúng hoặc không mang theo.

# Mẫu cấu hình chung

Dưới đây hiển thị hình dạng cấu hình `mcpServers` thường gặp, tiện tương ứng URL và tiêu đề xác thực; cấu trúc cấu hình máy khách và phiên bản khác nhau có thể khác, trường thực tế lấy tài liệu chính thức máy khách làm chuẩn. Tham số kết nối MoviePilot lấy bảng trên làm chuẩn.

## Cách viết kiến nghị: xác thực tiêu đề yêu cầu

```json
{
  "mcpServers": {
    "moviepilot": {
      "type": "http",
      "url": "http://127.0.0.1:3001/api/v1/mcp",
      "headers": {
        "X-API-KEY": "YOUR_API_TOKEN"
      }
    }
  }
}
```

Nếu máy khách của bạn không dùng `type`, mà dùng trường `transport`, thì đổi `type: "http"` trên thành `transport: "streamable-http"` là được.

## Cách viết dự phòng: xác thực tham số truy vấn

```json
{
  "mcpServers": {
    "moviepilot": {
      "type": "http",
      "url": "http://127.0.0.1:3001/api/v1/mcp?apikey=YOUR_API_TOKEN"
    }
  }
}
```

# Kết nối MoviePilot MCP trong OpenClaw

OpenClaw tự duy trì một bộ registry MCP Server. Với HTTP MCP từ xa như MoviePilot, kiến nghị rõ ràng viết thành `streamable-http`, đừng để trống thành `sse` mặc định.

Lệnh kiến nghị:

```bash
openclaw mcp set moviepilot '{
  "url": "http://127.0.0.1:3001/api/v1/mcp",
  "transport": "streamable-http",
  "headers": {
    "X-API-KEY": "YOUR_API_TOKEN"
  }
}'
```

Sau khi viết có thể kiểm tra:

```bash
openclaw mcp list
openclaw mcp show moviepilot
```

Nếu môi trường OpenClaw của bạn không tiện đặt tiêu đề yêu cầu, cũng có thể đổi thành:

```bash
openclaw mcp set moviepilot '{
  "url": "http://127.0.0.1:3001/api/v1/mcp?apikey=YOUR_API_TOKEN",
  "transport": "streamable-http"
}'
```

Cấu trúc cấu hình thủ công tương ứng đại khái như sau:

```json
{
  "mcp": {
    "servers": {
      "moviepilot": {
        "url": "http://127.0.0.1:3001/api/v1/mcp",
        "transport": "streamable-http",
        "headers": {
          "X-API-KEY": "YOUR_API_TOKEN"
        }
      }
    }
  }
}
```

Cần chú ý:

- `openclaw mcp set` chỉ đăng ký MoviePilot tới cấu hình MCP OpenClaw, không đại diện đã lập tức phát động kết nối.
- Nếu OpenClaw và MoviePilot không ở cùng máy chủ hoặc cùng mạng container, xin đổi `127.0.0.1` thành địa chỉ thật MoviePilot.
- Nếu bạn thấy ví dụ OpenClaw khác viết là `type: "http"`, thường cũng được OpenClaw xử lý tương thích, nhưng trong cấu hình của chính OpenClaw, ưu tiên kiến nghị cách viết `transport: "streamable-http"` này.

# Kết nối trong công cụ như Claude Code / Claude Desktop

Nếu bạn dùng máy khách hỗ trợ cấu hình `mcpServers` tiêu chuẩn, có thể trực tiếp dùng mẫu JSON chung trên.

Với Claude Code, cũng có thể trực tiếp dùng `add-json`:

```bash
claude mcp add-json moviepilot '{"type":"http","url":"http://127.0.0.1:3001/api/v1/mcp","headers":{"X-API-KEY":"YOUR_API_TOKEN"}}'
```

Nếu là máy khách loại Claude Desktop dùng tập tin cấu hình, có thể trực tiếp viết:

```json
{
  "mcpServers": {
    "moviepilot": {
      "url": "http://127.0.0.1:3001/api/v1/mcp",
      "headers": {
        "X-API-KEY": "YOUR_API_TOKEN"
      }
    }
  }
}
```

# Xem công cụ dùng được hiện tại thế nào

Số lượng công cụ MoviePilot phơi bày cho MCP sẽ theo phiên bản thay đổi, cũng có thể vì plugin đã cài tăng, vì vậy nên lấy danh sách công cụ phiên bản hiện tại của bạn thực tế trả về làm chuẩn.

Giao diện thường dùng:

- `GET /api/v1/mcp/tools`: liệt kê toàn bộ công cụ
- `GET /api/v1/mcp/tools/{tool_name}`: xem định nghĩa công cụ đơn lẻ
- `GET /api/v1/mcp/tools/{tool_name}/schema`: xem Schema tham số
- `POST /api/v1/mcp/tools/call`: theo cách REST trực tiếp gọi công cụ

Người dùng CLI tại máy cũng có thể trực tiếp dùng:

```bash
moviepilot tool list
moviepilot tool show moviepilot_api
```

> MCP không mở công cụ nội bộ như `execute_command`, đọc ghi tập tin tại máy bất kỳ và `read_skill`. Nhưng lối vào này vẫn có năng lực nghiệp vụ cấp quản trị viên, ẩn công cụ nội bộ không bằng cách ly quyền hạt mịn. Mỗi yêu cầu đều cần xác thực, trong phiên bản còn bắt buộc tồn tại quản trị viên cấp cao có hiệu lực; ủy quyền người dùng thao tác ghi do phía gọi lấy, không nên giả định xuất hiện hộp xác nhận Agent tích hợp.
{.is-info}

## Lối vào chính hiện tại

| Công cụ | Công dụng |
| --- | --- |
| `moviepilot_api` | Thao tác nghiệp vụ danh sách trắng như media, đăng ký theo dõi, tìm kiếm, tải xuống, sắp xếp, trang nguồn, plugin, cài đặt, lên lịch và quy trình công việc |
| `downloader_operation` | Hành động nâng cao gốc trình tải đã cấu hình |
| `mediaserver_operation` | Hành động gốc như kho, quét, phát máy chủ media đã cấu hình |
| `database_operation` | Truy vấn cơ sở dữ liệu trong phạm vi rõ ràng và sửa đã ủy quyền |

`moviepilot_api` theo `operation_id` chọn nhánh Schema, ba lối vào còn lại theo `action` chọn. Đừng trực tiếp gửi tên công cụ cũ như `search_torrents`, `add_subscribe` cho phiên bản bản mới, cũng đừng đoán đường dẫn REST bất kỳ đều trong danh sách trắng.

Khi máy khách mô hình không xử lý được Schema lớn, có thể thêm `X-MCP-Schema-Mode: compact`, lại từ `GET /api/v1/mcp/tools/{tool_name}/schema` lấy hợp đồng đầy đủ cần thiết. Chế độ gọn chỉ thay đổi hiển thị khi khám phá, không nới lỏng kiểm chứng tham số và quyền thực tế.

Điểm cuối hỗ trợ REST trả về đóng gói `success`, `message`, `data`; `/api/v1/mcp` dùng JSON-RPC, trong công cụ còn có thể trả về thất bại nghiệp vụ. Kiểm tra riêng HTTP, giao thức, nghiệp vụ và kết quả cuối cùng tác vụ, tránh vì chỉ xem 200 là lặp lại gửi thao tác ghi. Ví dụ đầy đủ và xử lý lỗi xem [Tài liệu MCP kho chính](https://github.com/jxxghp/MoviePilot/blob/v3/docs/mcp-api.md).

# Vấn đề thường gặp

## 1. Trả về 401 hoặc chưa xác thực

Ưu tiên kiểm tra:

- `API_TOKEN` có viết sai không
- Có bỏ sót tiêu đề yêu cầu `X-API-KEY` không
- Nếu dùng `?apikey=`, có thật ghép sau `/api/v1/mcp` không

## 2. Không kết nối được MoviePilot

Nguyên nhân thường gặp nhất:

- Cổng viết thành cổng trang giao diện `3000`, chứ không phải cổng API `3001`
- Chỉ ánh xạ cổng WEB, không phơi bày cổng API
- Proxy ngược không chuyển tiếp đúng `/api/v1/mcp` tới dịch vụ API MoviePilot
- Công cụ Agent và MoviePilot không ở cùng một máy, lại vẫn dùng `localhost`

Nếu bạn đã qua tên miền thống nhất truy cập trang MoviePilot, cũng có thể ưu tiên thử `https://tên-miền-của-bạn/api/v1/mcp`.

## 3. Máy khách yêu cầu SSE, hoặc sau khi kết nối luôn báo transport không khớp

Phía MoviePilot ưu tiên theo HTTP MCP từ xa dùng.

Kiến nghị xử lý:

- Khi máy khách có `type` chọn `http`
- Khi máy khách có `transport` chọn `streamable-http`
- Đừng coi MoviePilot là địa chỉ SSE riêng cấu hình

Nếu công cụ Agent nào đó chỉ hỗ trợ `stdio` hoặc cưỡng ép yêu cầu định dạng từ xa `SSE` cố định nào đó, lại không cấu hình được HTTP MCP, thì nó thường không trực tiếp đối nối MoviePilot được, cần MCP bridge hoặc lớp proxy thêm.

## 4. Danh sách công cụ và ảnh chụp màn hình người khác không giống

Đây là hiện tượng bình thường, nguyên nhân thường gặp gồm:

- Phiên bản MoviePilot khác nhau
- Tình hình cài plugin khác nhau
- Cấu hình phiên bản hiện tại khác nhau
- Một số công cụ rủi ro cao bị MoviePilot cố ý ẩn, không phơi bày ra ngoài qua MCP

## 5. Muốn phơi bày tới mạng công cộng cho Agent từ xa dùng

Được, nhưng mạnh mẽ kiến nghị:

- Dùng `HTTPS`
- Trong proxy ngược, cổng hoặc lớp mạng thêm kiểm soát truy cập, chỉ cho phép máy khách đáng tin truy cập
- Đừng viết `API_TOKEN` vào kho công khai hoặc ảnh chụp màn hình công khai
- Đừng tùy ý chia sẻ URL mang `apikey=`
- Coi `API_TOKEN` là thông tin xác thực nhạy cảm cao cấp quản trị viên bảo quản

# Tài liệu liên quan

- [Cơ bản](/vi/basic)
- [Tham chiếu cấu hình](/vi/configuration)
- [Trợ lý thông minh](/vi/agent)
