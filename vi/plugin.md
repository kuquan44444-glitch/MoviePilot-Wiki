---
title: Plugin
description: Dùng chức năng plugin phong phú
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Tiếng Việt
editor: markdown
dateCreated: 2024-06-11T22:35:11.803Z
---

# Chợ plugin

Năng lực plugin do kho chính thức và bên thứ ba cung cấp, số lượng cài được thực tế theo phiên bản chương trình chính, chỉ mục thế hệ, phiên bản tối thiểu plugin và chợ đã cấu hình thay đổi, lấy hiển thị phiên bản hiện tại làm chuẩn.

Duy trì `PLUGIN_MARKET` trong cài đặt chợ plugin. Tải xuống và cập nhật cần MoviePilot truy cập được GitHub và tài sản phát hành; khi truy cập công cộng chịu hạn mức nền tảng có thể cấu hình GitHub Token của mình. Token là thông tin xác thực, đừng đặt vào địa chỉ chợ hoặc ảnh chụp màn hình công khai.

Địa chỉ kho chợ plugin chỉ hỗ trợ nhánh `main` kho Github, nhiều địa chỉ dùng `,` phân tách, qua xem fork dự án [MoviePilot-Plugins](https://github.com/jxxghp/MoviePilot-Plugins), hoặc xem ghim kênh hiểu thêm kho plugin bên thứ ba.


> V3 sẽ theo chỉ mục thế hệ và phiên bản chương trình chính chọn thực hiện tương thích; không phải mọi plugin V2 đều bắt buộc sao chép một bản, nhưng plugin liên quan hợp đồng đã thay đổi cần thích ứng chuyên dụng. Khi chợ không hiển thị trước kiểm tra nguồn, phạm vi phiên bản và chỉ mục thế hệ, rồi liên hệ tác giả, đừng cưỡng ép sao chép thư mục plugin cũ.
{.is-info}

> Nhà phát triển plugin xin bắt đầu từ [Hướng dẫn phát triển plugin MoviePilot (V3)](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/Plugin_Development.md) của kho plugin. Vấn đề di chuyển plugin V2 hiện có, tương thích nhập cũ, danh tính media và dữ liệu tồn kho, xem thêm [Di chuyển plugin V2 tới V3](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/V3_Plugin_Adaptation.md); API và thành phần từ xa Vue xem riêng [Chuyên đề API plugin](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/V3_API_Response_Adaptation.md).
{.is-info}

## Trước cài xem giải thích sử dụng

Dùng giao diện v3.2.2 hoặc phiên bản mới hơn, và cập nhật phần phụ trợ tới phiên bản chứa chức năng này rồi, mở chi tiết chợ plugin, có thể trong mục thông tin "Giải thích sử dụng" dưới tác giả bấm "Xem tài liệu", trước hiểu yêu cầu cấu hình và chú ý; tài liệu mở trong trang mới. Sau khi chuyển nguồn cài đặt, lối vào giải thích cũng theo kho đã chọn chuyển.

Tác giả plugin có thể trong mục của `package.v3.json`, `package.v2.json` hoặc `package.json` cơ bản tuyên bố trường tùy chọn:

```json
{
  "DemoPlugin": {
    "name": "Plugin ví dụ",
    "version": "1.0.0",
    "plugin_readme": "https://example.com/docs/demo"
  }
}
```

`plugin_readme` ưu tiên, cũng tương thích `homepage`, `project_url`; chỉ tiếp nhận địa chỉ HTTP(S) không chứa tài khoản mật khẩu, dài nhất 2048 ký tự. `author_url` vẫn biểu thị trang chủ tác giả, không làm giải thích sử dụng.

Khi chưa tuyên bố, máy chủ sẽ khi mở chi tiết theo thế hệ chỉ mục thực tế dò `plugins.v3/<ID plugin viết thường>/README.md`, `plugins.v2/<ID plugin viết thường>/README.md` hoặc `plugins/<ID plugin viết thường>/README.md` trong nhánh `main` kho. Dò dùng tiếp cấu hình proxy GitHub, tổng hết thời gian 5 giây, kết quả bộ nhớ đệm 5 phút; khi tài liệu không tồn tại hoặc yêu cầu thất bại ẩn lối vào, không ảnh hưởng cài đặt. Nguồn tại máy chỉ hiển thị liên kết tuyên bố rõ ràng, không đọc README tại máy.

**Kho plugin chính thức:**
- https://github.com/jxxghp/MoviePilot-Plugins

**Danh sách kho plugin công khai đồng bộ được:**

<!-- plugin-market-repos:start -->
- https://github.com/jxxghp/MoviePilot-Plugins
- https://github.com/thsrite/MoviePilot-Plugins
- https://github.com/honue/MoviePilot-Plugins
- https://github.com/InfinityPacer/MoviePilot-Plugins
- https://github.com/dandkong/MoviePilot-Plugins
- https://github.com/Aqr-K/MoviePilot-Plugins
- https://github.com/AnjoyLi/MoviePilot-Plugins
- https://github.com/WithdewHua/MoviePilot-Plugins
- https://github.com/HankunYu/MoviePilot-Plugins
- https://github.com/baozaodetudou/MoviePilot-Plugins
- https://github.com/almus2zhang/MoviePilot-Plugins
- https://github.com/Pixel-LH/MoviePilot-Plugins
- https://github.com/lightolly/MoviePilot-Plugins
- https://github.com/suraxiuxiu/MoviePilot-Plugins
- https://github.com/gxterry/MoviePilot-Plugins
- https://github.com/hotlcc/MoviePilot-Plugins-Third
- https://github.com/boeto/MoviePilot-Plugins
- https://github.com/xiangt920/MoviePilot-Plugins
- https://github.com/yubanmeiqin9048/MoviePilot-Plugins
- https://github.com/loongcheung/MoviePilot-Plugins
- https://github.com/xcehnz/MoviePilot-Plugins
- https://github.com/imaliang/MoviePilot-Plugins
- https://github.com/wikrin/MoviePilot-Plugins
- https://github.com/DDSRem-Dev/MoviePilot-Plugins
- https://github.com/KoWming/MoviePilot-Plugins
- https://github.com/madrays/MoviePilot-Plugins
- https://github.com/aClarkChen/MoviePilot-Plugins
- https://github.com/justzerock/MoviePilot-Plugins
- https://github.com/Seed680/MoviePilot-Plugins
- https://github.com/DzAvril/MoviePilot-Plugins
- https://github.com/xijin285/MoviePilot-Plugins
- https://github.com/cqubioyj/MoviePilot-Plugins
- https://github.com/Hqyel/MoviePilot-Plugins-Third
- https://github.com/xiaoQQya/MoviePilot-Plugins
- https://github.com/mrtian2016/MoviePilot-Plugins
- https://github.com/andyxu8023/MoviePilot-Plugins
- https://github.com/Sinterdial/MoviePilot-Plugins
- https://github.com/4Nest/MoviePilot-Plugins
- https://github.com/baranwang/MoviePilot-Plugins
- https://github.com/luanyi143/MoviePilot-Plugins
- https://github.com/jianji112/MoviePilot-Plugins
- https://github.com/AWdress/MoviePilot-Plugins
- https://github.com/cyt-666/MoviePilot-Plugins
- https://github.com/jiangbkvir/MoviePilot-Plugins
- https://github.com/wio-ki/MoviePilot-Plugins
- https://github.com/bfjy2024/MoviePilot-Plugins
- https://github.com/ui-beam-9/MoviePilot-Plugins
- https://github.com/Mister-album/MoviePilot-Plugins
- https://github.com/ifsherlock/MoviePilot-Plugins
- https://github.com/clone-fan/MoviePilot-Plugins
- https://github.com/jun9100/moviepilot-multiratingsrecommend
- https://github.com/AshBearlt/MoviePilot-Plugins
- https://github.com/z2561221/MoviePilot-Plugins
- https://github.com/jinyuhao-886/MoviePilot-Plugins
- https://github.com/Fuck996/MoviePilot-Plugins
- https://github.com/shyblacktea/MoviePilot-Plugins
- https://github.com/milikii/MoviePilot-ProwlarrExtend
- https://github.com/cudamin/MoviePilot-Plugins
- https://github.com/singleton-altman/MoviePilot-Plugins
- https://github.com/morningstar-ski/moviepilot-zhuiju-helper
- https://github.com/jtcymc/MoviePilot-PluginsV2
- https://github.com/EWEDLCM/MoviePilot-Plugins
- https://github.com/mitlearn/MoviePilot-PluginsV2
- https://github.com/BrettDean/MoviePilot-Plugins
- https://github.com/odomu/MoviePilot-Plugins
- https://github.com/zyt0339/MoviePilot-Plugins
- https://github.com/TorrenKt/MoviePilot-Plugins-TSLM
- https://github.com/LXT-A-X/MoviePilot-Plugins
- https://github.com/zhwejjjj/MoviePilot-Plugins
- https://github.com/xlmc/MoviePilot-Plugins
- https://github.com/LunaticXJ/MoviePilot-Plugins
- https://github.com/JinxJie/MoviePilot-Plugins
- https://github.com/SAGIRIxr/MoviePilot-Plugins
- https://github.com/irab-liu/MoviePilot-Plugins
- https://github.com/changzhanghs/MoviePilot-Plugins
- https://github.com/q10710/MoviePilot-Plugins
- https://github.com/mtno1/MoviePilot-Plugins
- https://github.com/GuanAllen/MoviePilot-Plugins
- https://github.com/zkmydgth/MoviePilot-Plugins
- https://github.com/sanqianxingluo/MoviePilot-Plugins
- https://github.com/SuCorine/MoviePilot-Plugins
- https://github.com/liclown2020/MoviePilot-Plugins
- https://github.com/anorl/MoviePilot-Plugins
- https://github.com/strongrexue/MoviePilot-Plugins
- https://github.com/ranzhigg/MoviePilot-Plugins
- https://github.com/ACE-830/MoviePilot-Plugins
- https://github.com/qingyukb/MoviePilot-Plugins
- https://github.com/FlameSky-S/MoviePilot-Plugins
- https://github.com/KingNuoNuo/MoviePilot-Plugins
- https://github.com/pipi20xx/MoviePilot-Plugins
- https://github.com/dramafan2026/MoviePilot-Plugins
- https://github.com/yyhoworks/MoviePilot-Plugins
- https://github.com/demigody/MoviePilot-Plugins
- https://github.com/hbq0405/MoviePilot-Plugins
- https://github.com/chens-hi/MoviePilot-Plugins
- https://github.com/po9873/MoviePilot-Plugins
- https://github.com/zoom521241/MoviePilot-Plugins
- https://github.com/XGxin/MoviePilot-SiteHealthGuard
- https://github.com/JontyLee/MoviePilot-Plugins
- https://github.com/ReelCoreHQ/moviepilot-plugin-colapt
- https://github.com/Board-King/MoviePilot-ViewingAssistant-Market
- https://github.com/Smart-zsw/MoviePilot-Plugins
- https://github.com/workroom2008/MoviePilot-Plugins
- https://github.com/bonnyandsky/MoviePilot-Plugins
- https://github.com/chenlu964/MoviePilot-Plugins
- https://github.com/w-kun/MoviePilot-Plugins
- https://github.com/wangtao6616-gif/MoviePilot-Plugins-XIGUA
- https://github.com/BigRiceFrog/mp_plugins
- https://github.com/htian89/MoviePilot-Plugins
- https://github.com/reaweflow/MoviePilot-Plugins
- https://github.com/Zuomeng00/VarietyPilot
- https://github.com/warzook/MoviePilot-Plugins
<!-- plugin-market-repos:end -->

Danh sách trên có thể trong cài đặt chợ plugin bấm "Đồng bộ Wiki" tự động hợp nhất vào cấu hình tại máy. Khi đồng bộ sẽ khử trùng với kho hiện có tại máy, giữ thứ tự tại máy và thêm kho công khai mới thêm trong Wiki.

# Cài đặt/nâng cấp plugin

Chợ plugin, cài đặt/nâng cấp plugin v.v. cần nhiều lần truy cập Github, cần bảo đảm kết nối mạng tốt mới cài đặt và dùng plugin thuận lợi.
- Cấu hình `GITHUB_TOKEN` có thể nâng giới hạn số lần truy cập Github Api, tránh kích hoạt giới hạn luồng.
- Cấu hình `GITHUB_PROXY` có thể dùng trạm tăng tốc tải tập tin plugin Github.
- Cấu hình `PIP_PROXY` có thể trạm gương tải gói phụ thuộc plugin cần.
- Cấu hình `Máy chủ proxy` hoặc kết nối MoviePilot vào mạng proxy có thể tăng lớn tính kết nối Github.

Chi tiết tham khảo giải thích biến liên quan [Tham chiếu cấu hình](/vi/configuration).

## Cách tải xuống và cài đặt plugin Release V3

Sau khi phần phụ trợ cập nhật tới phiên bản chứa chức năng này, plugin tuyên bố `release: true` mặc định ưu tiên cài ZIP Release. Khi cấu hình `GITHUB_PROXY`, tài sản trước qua gương tải địa chỉ công khai `github.com/.../releases/download/...`; yêu cầu gương không mang GitHub Token hoặc Cookie. Khi kết nối gương thất bại, trả về lỗi HTTP hoặc nội dung phi ZIP, quay về API tài sản gốc, dùng Token kho gốc, và tuân theo cấu hình proxy HTTP của `PROXY_HOST`; khi chưa cấu hình proxy HTTP kết nối trực tiếp.

Yêu cầu API GitHub thường như metadata Release tiếp tục dùng Token gốc và proxy HTTP/kết nối trực tiếp, không áp gương tập tin tĩnh. Gương bắt buộc hỗ trợ tải GitHub Release; gương chỉ hỗ trợ tập tin raw chưa chắc tăng tốc được gói phát hành. Khi tài sản riêng không thể ẩn danh đọc từ gương, vẫn qua API tài sản gốc mang mã tải xuống.

Có thể qua biến môi trường hoặc `/config/app.env` cấu hình tùy chọn sau:

- `PLUGIN_INSTALL_FROM_RELEASE=false`: cài đặt và cập nhật mặc định trực tiếp dùng danh sách tập tin chỉ mục hiện tại, tiết kiệm thử Release. Giá trị mặc định là `true`; khi thủ công chọn phiên bản lịch sử vẫn theo Release đã chọn cài đặt, thất bại không quay về thành phiên bản hiện tại.
- `PLUGIN_RELEASE_TIMEOUT=10`: đặt hết thời gian yêu cầu mỗi lối ra metadata và tài sản Release thành 10 giây; mặc định 30 giây, cho phép 1 tới 300 giây. Nhiều lối ra và danh sách tập tin tiếp theo vẫn thực hiện riêng, đây không phải tổng thời hạn cả quá trình cài đặt.

Khi cài đặt Release chỉ mục hiện tại thất bại vẫn quay về danh sách tập tin. Giải thích cấu hình chi tiết xem [Cấu hình liên quan plugin](/vi/configuration).

# Dữ liệu plugin và bảng điều khiển

Một số plugin hỗ trợ hiển thị dữ liệu, sau khi bấm plugin có thể xem **trang dữ liệu plugin**; một số plugin hỗ trợ hiển thị **thành phần bảng điều khiển**, sau khi bật plugin có thể trong bảng điều khiển mở dùng.

# Giới thiệu plugin thường dùng

- `Trung tâm cấu hình`: nhắm biến chưa mở WEB UI có thể qua tập tin cấu hình cấu hình cung cấp giao diện cấu hình đồ họa. `v2.0+ đã tích hợp gần như mọi mục cấu hình`
- `Thống kê dữ liệu trang nguồn`: thống kê và hiển thị dữ liệu như lượng tải lên, lượng tải xuống, tỷ lệ chia sẻ, lượng giữ seed của trang nguồn. `v2.0+ đã tích hợp chức năng này`
- `Giám sát thư mục`: giám sát thư mục, khi trong thư mục có tập tin mới thêm tự động sắp xếp tới thư viện media. `v2.0+ đã tích hợp chức năng này`
- `Điểm danh tự động trang nguồn`: tự động hoàn thành điểm danh trang nguồn hoặc mô phỏng đăng nhập trang nguồn, tránh lâu không đăng nhập bị cấm.
- `Douban muốn xem`: sau khi Douban thêm muốn xem tự động đăng ký theo dõi tìm kiếm và tải xuống.
- `Đăng ký theo dõi bảng xếp hạng Douban`: theo dõi bảng xếp hạng Douban, thư viện media không tồn tại tự động thêm đăng ký theo dõi.
- `Thông báo máy chủ thư viện media`: khi máy chủ thư viện media xảy ra sự kiện vào kho, chèn v.v. gửi thông báo.
- `Làm mới máy chủ thư viện media`: sau khi sắp xếp tập tin hoàn thành, thông báo phần mềm thư viện media lập tức làm mới.
- `ChatGPT`: dùng ChatGPT tăng cường nhận diện tài nguyên.
- `IYUU tự động hỗ trợ seed`: không cần cài máy khách IYUUAutoSeed thực hiện tự động hỗ trợ seed.
- `Đẩy cập nhật MoviePilot`: tự động cập nhật MoviePilot tới phiên bản mới nhất.


Thêm điều tuyệt vời, chợ plugin chờ bạn khám phá!

# Thứ tự sử dụng và xử lý sự cố

1. Trước cài đọc giải thích sử dụng, xác nhận chương trình chính áp dụng, dịch vụ bên ngoài, quyền và phụ thuộc.
2. Sau khi cài lưu cấu hình plugin đó, rồi bật và làm một lần kiểm chứng phạm vi nhỏ. Cài đặt hoàn thành không đại diện dịch vụ bên ngoài đã kết nối.
3. Khi trang thành phần từ xa bất thường, phân biệt trạng thái phần phụ trợ plugin, tài nguyên giao diện và vấn đề liên hợp mô-đun, giữ nhật ký plugin và chương trình chính.
4. Khi plugin gây bất thường khởi động, trước dùng [chế độ an toàn](/vi/doctor) khôi phục lối vào, rồi định vị plugin cụ thể.
5. Trước cài lại, gỡ cài đặt hoặc di chuyển sao lưu cấu hình plugin, dữ liệu tập tin và cơ sở dữ liệu độc lập, xem [Sao lưu và khôi phục](/vi/backup).

Plugin thực thi mã trong môi trường chạy máy chủ, chọn tác giả và kho đáng tin; đừng vì xuất hiện trong danh sách công khai, là cho rằng đã bao phủ mọi tình huống phiên bản và an toàn dữ liệu. Lối vào phát triển và đóng góp xem [Phát triển plugin](/vi/plugindev).
