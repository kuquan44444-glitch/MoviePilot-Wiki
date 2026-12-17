---
title: Hướng dẫn cài đặt
description: Cách cài đặt MoviePilot
published: 1
date: 2026-12-17T07:57:47.000Z
tags: Cài đặt, Tiếng Việt
editor: markdown
dateCreated: 2024-05-30T09:48:38.889Z
---

# Docker

> Người dùng mới xác định thư mục và dịch vụ đi kèm theo [Bắt đầu nhanh](/vi/quickstart) trước, rồi chọn ví dụ V3 ở trang này. Mẫu V1, V2 chỉ giữ cho phiên bản đã có.
{.is-info}

Trong image Docker, MoviePilot còn tích hợp các đặc tính như `hiển thị ảo`, `mô phỏng trình duyệt`, `khởi động lại tích hợp`, `bộ nhớ đệm proxy`, **khuyến nghị cài đặt bằng Docker**.
Khi dùng lệnh `docker run -itd` cài đặt, hãy bỏ các dòng chú thích bắt đầu bằng `#` trong đó để tránh báo lỗi.

> V3 tương thích cấu hình và dữ liệu cơ sở dữ liệu của V2, plugin chưa dùng hợp đồng thay đổi của V3 có thể tái sử dụng trực tiếp; plugin cần thích ứng nên cài bản chuyên cho V3 do nhà phát triển cung cấp. Chuyển từ V2 sang V3 không cần di chuyển dữ liệu người dùng, giữ ánh xạ `/config` và cấu hình cơ sở dữ liệu gốc là được. Sao lưu dữ liệu trước, đổi image thành `jxxghp/moviepilot-v3:latest`, kéo lại và dựng lại container; không thể chỉ khởi động lại container V2 để nâng cấp xuyên phiên bản chính. Sau khi V3 hoàn thành nâng cấp cơ sở dữ liệu không đổi trực tiếp về image V2 được, cách quay lui xem [Từ V3 hạ xuống V2](/vi/upgrade). Chi tiết xem [Giới thiệu phiên bản V3](/vi/v3) và [Chuyển plugin V2 sang V3](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/V3_Plugin_Adaptation.md) của kho plugin.
{.is-warning}

## docker-cli {.tabset}

### Phiên bản V3

Image bản chính thức V3 là `jxxghp/moviepilot-v3:latest`, cũng có thể thay nhãn bằng số phiên bản cụ thể như `3.0.0`. Ví dụ dưới là đường dẫn cài mới; khi chuyển từ V2, thay `/moviepilot-v3/config` bằng thư mục cấu hình V2 gốc là tái sử dụng dữ liệu được. Khởi động mới V3 không đặt sẵn người dùng quản trị, mật khẩu hoặc API Key; truy cập địa chỉ Web lần đầu sẽ vào trang khởi tạo, điền tên người dùng quản trị, mật khẩu (xác nhận hai lần) và sinh API Key rồi lưu, sau đó chuyển tới trang đăng nhập.

Khi dừng, V3 lần lượt đóng tác vụ nền, plugin và mô-đun chạy khác. Nên chừa cho container `120` giây dừng nhẹ nhàng, tránh Docker dùng thời gian chờ ngắn mặc định cưỡng chế kết thúc tiến trình đang thu dọn.

Image V3 tích hợp supervisor, đồng thời quản lý Nginx và tiến trình backend. Khởi động lại tích hợp trong Web do supervisor trong container hoàn thành, không cần ánh xạ `/var/run/docker.sock`, cũng không phụ thuộc chính sách khởi động lại container của Docker; `--restart always` chỉ dùng khôi phục sau khi container thoát bất thường toàn bộ hoặc máy chủ khởi động lại.

```shell
docker run -itd \
    --name moviepilot-v3 \
    --hostname moviepilot-v3 \
    --network bridge \
    -p 3000:3000 \
    -p 3001:3001 \
    -v /media:/media \
    -v /moviepilot-v3/config:/config \
    -v /moviepilot-v3/core:/moviepilot/.cloakbrowser \
    -e 'NGINX_PORT=3000' \
    -e 'PORT=3001' \
    -e 'PUID=0' \
    -e 'PGID=0' \
    -e 'UMASK=000' \
    -e 'TZ=Asia/Shanghai' \
    --stop-timeout 120 \
    --restart always \
    jxxghp/moviepilot-v3:latest
```

### Phiên bản V2
```shell
docker run -itd \
    --name moviepilot-v2 \
    --hostname moviepilot-v2 \
    --network bridge \
    -p 3000:3000 \
    -p 3001:3001 \
    -v /media:/media \
    -v /moviepilot-v2/config:/config \
    -v /moviepilot-v2/core:/moviepilot/.cloakbrowser \
    -v /var/run/docker.sock:/var/run/docker.sock:ro \
    -e 'NGINX_PORT=3000' \
    -e 'PORT=3001' \
    -e 'PUID=0' \
    -e 'PGID=0' \
    -e 'UMASK=000' \
    -e 'TZ=Asia/Shanghai' \
    -e 'SUPERUSER=admin' \ #Tên người dùng siêu quản trị
    -e 'SUPERUSER_PASSWORD=mật-khẩu-đăng-nhập-ban-đầu-của-bạn' \ #Mật khẩu ban đầu siêu quản trị
    --restart always \
    jxxghp/moviepilot-v2:latest
```

### Phiên bản V1
```shell
docker run -itd \
    --name moviepilot \
    --hostname moviepilot \
    -p 3000:3000 \
    -v /media:/media \
    -v /moviepilot/config:/config \
    -v /moviepilot/core:/moviepilot/moviepilot/.cache/ms-playwright \
    -v /var/run/docker.sock:/var/run/docker.sock:ro \
    -e 'NGINX_PORT=3000' \
    -e 'PORT=3001' \
    -e 'PUID=0' \
    -e 'PGID=0' \
    -e 'UMASK=000' \
    -e 'TZ=Asia/Shanghai' \
    -e 'AUTH_SITE=iyuu' \
    -e 'IYUU_SIGN=xxxx' \
    -e 'SUPERUSER=admin' \
    -e 'API_TOKEN=chuỗi-phức-tạp-nên-lớn-hơn-16-ký-tự' \
    --restart always \
    jxxghp/moviepilot:latest
```

## docker-compose  {.tabset}

### V3-Bản cho người mới

Bản này phù hợp tình huống lần đầu dùng Docker, chỉ cần một container MoviePilot. Nó dùng cơ sở dữ liệu SQLite và bộ nhớ đệm tích hợp, không cần cấu hình thêm PostgreSQL, Redis hoặc Docker Socket. Lưu nội dung dưới thành `docker-compose.yml`, chỉ cần sửa trước 3 thư mục máy chủ:

- `/media`: thư mục gốc chung của thư viện và thư mục tải xuống. Khi dự định dùng hard link, để cả thư mục tải xuống và thư viện nằm dưới gốc này.
- `/moviepilot-v3/config`: lưu cấu hình, cơ sở dữ liệu và nhật ký, không được xóa.
- `/moviepilot-v3/core`: lưu nhân trình duyệt, tránh dựng lại container rồi tải lặp lại.

```yaml
services:
  moviepilot:
    stdin_open: true # Giữ luồng nhập chuẩn mở
    tty: true # Cấp terminal giả
    container_name: moviepilot-v3 # Tên container
    hostname: moviepilot-v3 # Tên máy chủ container

    # Ánh xạ cổng: cổng máy chủ:cổng container
    ports:
      - '3000:3000' # Trang Web, trình duyệt truy cập cổng 3000 máy chủ
      - '3001:3001' # Giao diện API

    # Ánh xạ thư mục: thư mục máy chủ:thư mục trong container
    volumes:
      - '/media:/media' # Thư viện và thư mục tải xuống
      - '/moviepilot-v3/config:/config' # Cấu hình, cơ sở dữ liệu và nhật ký
      - '/moviepilot-v3/core:/moviepilot/.cloakbrowser' # Nhân trình duyệt

    # Biến môi trường cơ bản
    environment:
      - 'NGINX_PORT=3000' # Cổng trang Web
      - 'PORT=3001' # Cổng API
      - 'PUID=0' # ID người dùng chạy
      - 'PGID=0' # ID nhóm người dùng chạy
      - 'UMASK=000' # Mặt nạ quyền tập tin mới tạo
      - 'TZ=Asia/Shanghai' # Múi giờ (Việt Nam đổi thành Asia/Ho_Chi_Minh)

    restart: always # Container thoát hoặc máy chủ khởi động lại thì tự khởi động
    stop_grace_period: 120s # Cho V3 đủ thời gian hoàn thành dọn dẹp khi thoát
    image: jxxghp/moviepilot-v3:latest
```

Trong thư mục chứa `docker-compose.yml` thực thi:

```shell
docker compose up -d
```

> Sau khi khởi động xong, mở `http://IP-máy-chủ:3000` trong trình duyệt. V3 khởi động lần đầu hiển thị trang khởi tạo, theo hướng dẫn trang tạo tài khoản quản trị, đặt mật khẩu và lưu API Key; trong mẫu không cần điền `SUPERUSER`, `SUPERUSER_PASSWORD` hoặc `API_TOKEN`. Sau này cập nhật image thực thi `docker compose pull && docker compose up --force-recreate -d`. Nếu sửa cổng máy chủ, `3000` trong địa chỉ truy cập cũng đổi thành cổng tương ứng.
{.is-info}

### V3-Bản đầy đủ tính năng

Mẫu này thêm PostgreSQL và Redis ngoài MoviePilot, phù hợp người dùng có nhu cầu bảo trì cơ sở dữ liệu độc lập; cài mới thông thường có thể chọn trực tiếp bản một container ở thẻ trước. Đặt trước trong `.env` cùng thư mục hai mật khẩu phức tạp khác nhau `MOVIEPILOT_DB_PASSWORD`, `MOVIEPILOT_REDIS_PASSWORD`; chúng để Compose thay biến trong mẫu, đừng gửi lên kho công khai.

Ví dụ cố định dùng bố cục thư mục dữ liệu PostgreSQL 17. Trước khi đổi phiên bản chính PostgreSQL phải sao lưu và di chuyển theo quy trình cơ sở dữ liệu; nâng cấp V2 lên V3 tự thân không yêu cầu đổi cơ sở dữ liệu. Người dùng đã có nên tiếp tục giữ ánh xạ cấu hình, kết nối cơ sở dữ liệu và ổ dữ liệu gốc.

```yaml
services:
  moviepilot:
    image: jxxghp/moviepilot-v3:latest
    container_name: moviepilot-v3
    hostname: moviepilot-v3
    ports:
      - '3000:3000'
      - '3001:3001'
    volumes:
      - /media:/media
      - /moviepilot-v3/config:/config
      - /moviepilot-v3/core:/moviepilot/.cloakbrowser
    environment:
      NGINX_PORT: '3000'
      PORT: '3001'
      PUID: '0'
      PGID: '0'
      UMASK: '000'
      TZ: Asia/Shanghai
      DB_TYPE: postgresql
      DB_POSTGRESQL_HOST: postgresql
      DB_POSTGRESQL_PORT: '5432'
      DB_POSTGRESQL_DATABASE: moviepilot
      DB_POSTGRESQL_USERNAME: moviepilot
      DB_POSTGRESQL_PASSWORD: ${MOVIEPILOT_DB_PASSWORD:?Set_MOVIEPILOT_DB_PASSWORD}
      CACHE_BACKEND_TYPE: redis
      CACHE_BACKEND_URL: redis://:${MOVIEPILOT_REDIS_PASSWORD:?Set_MOVIEPILOT_REDIS_PASSWORD}@redis:6379/0
    restart: always
    stop_grace_period: 120s
    depends_on:
      postgresql:
        condition: service_healthy
      redis:
        condition: service_healthy

  postgresql:
    image: postgres:17
    restart: always
    environment:
      POSTGRES_DB: moviepilot
      POSTGRES_USER: moviepilot
      POSTGRES_PASSWORD: ${MOVIEPILOT_DB_PASSWORD:?Set_MOVIEPILOT_DB_PASSWORD}
    volumes:
      - /moviepilot-v3/postgresql:/var/lib/postgresql/data
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U moviepilot -d moviepilot']
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7.4
    restart: always
    environment:
      REDISCLI_AUTH: ${MOVIEPILOT_REDIS_PASSWORD:?Set_MOVIEPILOT_REDIS_PASSWORD}
    command: ['redis-server', '--save', '600', '1', '--requirepass', '${MOVIEPILOT_REDIS_PASSWORD:?Set_MOVIEPILOT_REDIS_PASSWORD}']
    volumes:
      - /moviepilot-v3/redis:/data
    healthcheck:
      test: ['CMD', 'redis-cli', 'ping']
      interval: 10s
      timeout: 5s
      retries: 5
```

Khi mật khẩu Redis nhúng trong URL kết nối, nếu chứa ký tự dành riêng như `@`, `:`, `/`, nên mã hóa URL đúng hoặc cấu hình chuỗi kết nối qua secret độc lập. PostgreSQL và Redis không phát hành cổng mạng công cộng, dịch vụ cùng mạng kết nối theo tên. Kiểm tra `docker compose config --quiet` trước, rồi thực thi `docker compose up -d`.

Cơ sở dữ liệu và bộ nhớ đệm không phải thành phần bắt buộc cài; di chuyển và sao lưu lần lượt xem [Cơ sở dữ liệu và bộ nhớ đệm](/vi/database), [Sao lưu và khôi phục](/vi/backup).

### V2-Bản đầy đủ tính năng
```shell
services:

  moviepilot:
    stdin_open: true
    tty: true
    container_name: moviepilot-v2
    hostname: moviepilot-v2
    ports:
     - '3000:3000'
     - '3001:3001'
    volumes:
      - '/media:/media' #Media
      - '/moviepilot-v2/config:/config' #Cấu hình lưu bền vững
      - '/moviepilot-v2/core:/moviepilot/.cloakbrowser' #Trình duyệt nhân
      - '/var/run/docker.sock:/var/run/docker.sock:ro' #Quyền khởi động lại MP
      - '/tr/config/torrents:/torrents'  #Vị trí torrent TR
      - '/qbittorrent/data/data/BT_backup:/BT_backup' #Vị trí torrent QB
    environment:
      - 'NGINX_PORT=3000'
      - 'PORT=3001'
      - 'PUID=0'
      - 'PGID=0'
      - 'UMASK=000'
      - 'TZ=Asia/Shanghai'
      - 'SUPERUSER=admin'
      - 'SUPERUSER_PASSWORD=mật-khẩu-đăng-nhập-ban-đầu-của-bạn'
      - 'DB_TYPE=postgresql'
      - 'DB_POSTGRESQL_HOST=postgresql'
      - 'DB_POSTGRESQL_PORT=5432'
      - 'DB_POSTGRESQL_DATABASE=moviepilot'
      - 'DB_POSTGRESQL_USERNAME=moviepilot'
      - 'DB_POSTGRESQL_PASSWORD=pg_password'
      - 'CACHE_BACKEND_TYPE=redis'
      - 'CACHE_BACKEND_URL=redis://:redis_password@redis:6379'
    restart: always
    depends_on:
      postgresql:
        condition: service_healthy
      redis:
        condition: service_healthy
    image: jxxghp/moviepilot-v2:latest

  redis:
    volumes:
        - /volume1/docker/redis/data:/data
    image: redis
    command: redis-server --save 600 1 --requirepass redis_password
    healthcheck:
      test: ["CMD", "redis-cli", "--raw", "incr", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  postgresql:
    image: postgres
    restart: always
    environment:
      POSTGRES_DB: moviepilot
      POSTGRES_USER: moviepilot
      POSTGRES_PASSWORD: pg_password
    volumes:
    	# Chỉ postgresql 18.0+ trở lên dùng được, chọn một trong hai theo phiên bản
      - /volume1/docker/postgresql:/var/lib/postgresql
      # Chỉ postgresql 17.6 trở xuống dùng được, chọn một trong hai theo phiên bản
      #- /volume1/docker/postgresql/data:/var/lib/postgresql/data 
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U moviepilot -d moviepilot"]
      interval: 10s
      timeout: 5s
      retries: 5
  
	# Cuối cùng là cái di chuyển cơ sở dữ liệu này    
  pgloader:
    image: dimitri/pgloader:latest
    volumes:
      - <đường-dẫn-tập-tin-cấu-hình-MP>:/mp_config
    command: >
      pgloader 
      sqlite:///mp_config/user.db 
      postgresql://moviepilot:pg_password@postgresql:5432/moviepilot
    depends_on:
      postgresql:
        condition: service_healthy
```

### V2-Bản thuần
```shell
version: '3.3'
services:
  moviepilot:
    stdin_open: true
    tty: true
    container_name: moviepilot-v2
    hostname: moviepilot-v2
    network_mode: host
    volumes:
      - '/media:/media'
      - '/moviepilot-v2/config:/config'
      - '/moviepilot-v2/core:/moviepilot/.cloakbrowser'
      - '/var/run/docker.sock:/var/run/docker.sock:ro'
      
    environment:
      - 'NGINX_PORT=3000'
      - 'PORT=3001'
      - 'PUID=0'
      - 'PGID=0'
      - 'UMASK=000'
      - 'TZ=Asia/Shanghai'
      - 'SUPERUSER=admin' #Tên người dùng siêu quản trị
      - 'SUPERUSER_PASSWORD=mật-khẩu-đăng-nhập-ban-đầu-của-bạn' #Mật khẩu ban đầu siêu quản trị

    restart: always
    image: jxxghp/moviepilot-v2:latest
```

### V2-Bản cho người mới
```shell
version: '3.3'
services:
  moviepilot:
    stdin_open: true  #Có mở luồng nhập chuẩn (chế độ tương tác) không, khi true container giữ chạy và tương tác với người dùng được
    tty: true  #Có cấp terminal giả không, làm hành vi terminal container giống terminal thật hơn
    container_name: moviepilot-v2  #Tên container
    hostname: moviepilot-v2  #Tên máy chủ container
    
    # Cài đặt cổng mạng
    network_mode: host  #Cổng mạng tích hợp
    # networks:  #Cổng mạng tùy chỉnh
    #  - moviepilot  

    # Ánh xạ cổng, khi giá trị network_mode là host sẽ mất hiệu lực
    # ports:
    	# Hiển thị UI frontend
      # - target: 3000  #Cổng trong container đặt 3000
      #   published: 3000  #Ánh xạ tới cổng 3000 máy chủ, cho phép truy cập bên ngoài
      #   protocol: tcp  #Giao thức TCP, có thể chọn udp
      # Giao diện API
      # - target: 3001  #Cổng trong container đặt 3001
      #   published: 3001  #Ánh xạ tới cổng 3001 máy chủ, cho phép truy cập bên ngoài
      #   protocol: tcp  #Giao thức TCP, có thể chọn udp

    # Ánh xạ thư mục: thư mục máy chủ:thư mục trong container
    volumes:
      - '/media:/media'  #Đường dẫn thư viện hoặc kho tải xuống
      - '/moviepilot-v2/config:/config'  #Đường dẫn lưu tập tin cấu hình moviepilot
      - '/moviepilot-v2/core:/moviepilot/.cloakbrowser'  #Đường dẫn lưu nhân trình duyệt
      - '/var/run/docker.sock:/var/run/docker.sock:ro'  #Dùng lấy quyền quản lý docker máy chủ, thường dùng khởi động lại trang UI hoặc tự động cập nhật
      
    # Biến môi trường: - 'tên biến=giá trị'
    environment:
      - 'NGINX_PORT=3000'  #Cổng lắng nghe trong của trang UI
      - 'PORT=3001'  #Cổng lắng nghe trong của giao diện API
      - 'PUID=0'  #Đặt ID người dùng khi ứng dụng chạy là 0 (người dùng root)
      - 'PGID=0'  #Đặt ID nhóm khi ứng dụng chạy là 0 (nhóm root)
      - 'UMASK=000'  #Mặt nạ quyền mặc định khi tạo tập tin, 000 nghĩa không hạn chế quyền
      - 'TZ=Asia/Shanghai'  #Đặt múi giờ là Thượng Hải (Asia/Shanghai)
      - 'SUPERUSER=admin'  #Đặt siêu người dùng là admin
      - 'SUPERUSER_PASSWORD=mật-khẩu-đăng-nhập-ban-đầu-của-bạn' #Mật khẩu ban đầu siêu quản trị
      - 'ADVANCED_MODE=false' #Tắt chế độ nâng cao, chỉ hiển thị mục cài đặt rút gọn
      
    # Chế độ khởi động lại: 
    restart: always  #Luôn khởi động lại
    image: jxxghp/moviepilot-v2:latest
    
# Khi dùng cổng mạng tích hợp, có thể không bật
# networks:
#   moviepilot:  #Định nghĩa mạng tùy chỉnh tên moviepilot
#     name: moviepilot  #Tên mạng


```

### Phiên bản V1
```shell
version: '3.3'

services:

    moviepilot:
        stdin_open: true
        tty: true
        container_name: moviepilot
        hostname: moviepilot
        networks:
            - moviepilot
        ports:
            - target: 3000
              published: 3000
              protocol: tcp
        volumes:
            - '/media:/media'
            - '/moviepilot/config:/config'
            - '/moviepilot/core:/moviepilot/.cache/ms-playwright'
            - '/var/run/docker.sock:/var/run/docker.sock:ro'
        environment:
            - 'NGINX_PORT=3000'
            - 'PORT=3001'
            - 'PUID=0'
            - 'PGID=0'
            - 'UMASK=000'
            - 'TZ=Asia/Shanghai'
            - 'AUTH_SITE=iyuu'
            - 'IYUU_SIGN=xxxx'
            - 'SUPERUSER=admin'
            - 'API_TOKEN=chuỗi-phức-tạp-nên-lớn-hơn-16-ký-tự'
        restart: always
        image: jxxghp/moviepilot:latest

networks:
  moviepilot:
    name: moviepilot
```

**Giải thích liên quan:**
- `/media` là thư mục tập tin media, điều chỉnh theo tình hình thực tế; cần chú ý, **nếu bạn dự định dùng `hard link` sắp xếp tập tin, `thư mục tải tập tin` và `thư mục thư viện` sau sắp xếp chỉ được ánh xạ một thư mục gốc, không tách ánh xạ, nếu không sẽ dẫn đến khác ổ không hard link được.** Đây do cơ chế ánh xạ thư mục Docker quyết định, các tình huống dưới đều dẫn đến khác ổ không hard link được:
   1. Thư mục tải xuống và thư mục thư viện thuộc hai ổ đĩa khác nhau
   2. Thư mục tải xuống và thư mục thư viện cùng ổ đĩa, nhưng ở hai phân vùng/không gian lưu trữ/bể lưu trữ khác nhau
   3. Thư mục tải xuống và thư mục thư viện lần lượt làm hai đường dẫn thư mục ánh xạ vào container Docker
- `/moviepilot/config` là thư mục tập tin dùng cho tập tin cấu hình, tập tin cơ sở dữ liệu, tập tin nhật ký, tập tin bộ nhớ đệm; thư mục này lưu mọi cài đặt và dữ liệu, điều chỉnh theo tình hình thực tế.
- `/moviepilot/core` là thư mục lưu tải nhân trình duyệt (**tránh đặt lại container rồi tải lại nhân trình duyệt**), điều chỉnh theo tình hình thực tế.
- Mặc định dùng `3000` làm cổng dịch vụ WEB, `3001` làm cổng dịch vụ Api, điều chỉnh theo tình hình thực tế.
- Cài mới V3 không cần điền `SUPERUSER`, `SUPERUSER_PASSWORD` hoặc `API_TOKEN` trong mẫu Docker: truy cập địa chỉ Web lần đầu sẽ vào trang khởi tạo, lưu rồi mới ghi tài khoản quản trị, mật khẩu và API Key. Mẫu và cách cấu hình khởi động lần đầu của V2, V1 giữ nguyên; biến khác điều chỉnh và bổ sung theo giải thích [Tham chiếu cấu hình](/vi/configuration).

# Windows

Môi trường Windows cung cấp hai cách cài đặt, khuyến nghị dùng `bản cài đặt`.

### Bản tập tin thực thi
Khi biên dịch, dự án đóng gói Python và mã liên quan vào một tập tin exe sử dụng; bấm [tại đây](https://github.com/jxxghp/MoviePilot/releases) tải tập tin exe, nhấp đúp chạy sẽ tự động sinh thư mục tập tin cấu hình `config`, và thư mục tài nguyên frontend `nginx`; chạy bình thường rồi khay hệ thống sẽ sinh biểu tượng MoviePilot, nhập `localhost:3000` truy cập WEB quản lý backend.
- Nếu chạy rồi không giải nén bình thường được, dùng **quyền quản trị viên** chạy.
- Nếu bị phần mềm diệt virus chặn, cần thêm thư mục chạy vào **danh sách trắng** cho qua; do cách đóng gói, một số phần mềm diệt virus nhận nhầm là virus.
- **Còn cần theo [Tham chiếu cấu hình](/vi/configuration), thêm biến môi trường xác thực... trong `Thuộc tính hệ thống Windows -> Cài đặt nâng cao -> Biến môi trường`.**
- Do bản này là cách biên dịch trước rồi đóng gói, tính năng có hạn chế nhất định, ví dụ không hỗ trợ `khởi động lại tích hợp`, ngoài `kho plugin tích hợp` không hỗ trợ cài plugin kho plugin bên thứ ba khác...

### Bản cài đặt
Do dự án [Windows-MoviePilot](https://github.com/developer-wlj/Windows-MoviePilot) cung cấp, tham khảo giải thích dự án sử dụng.

Phiên bản V2: https://github.com/developer-wlj/Windows-MoviePilot/tree/v2


# Gói Synology
DSM7 thêm nguồn gói: https://spk7.imnks.com/ , cài xong qua lối vào `Cấu hình MoviePilot`, cấu hình sử dụng theo [Tham chiếu cấu hình](/vi/configuration).

Gói này do tác giả nguồn gói bảo trì, có vấn đề cần tìm phía bảo trì nguồn gói giúp đỡ.


# CLI tại máy (macOS / Linux)

CLI tại máy V3 thống nhất phụ trách phụ thuộc, frontend, tài nguyên, khởi tạo và quản lý tiến trình:

```shell
curl -fsSL https://raw.githubusercontent.com/jxxghp/MoviePilot/v3/scripts/bootstrap-local.sh | bash
```

Hiện yêu cầu Python 3.14+ và uv 0.12.5+, trình cài đặt cố gắng chuẩn bị môi trường cần. Phụ thuộc cài theo `uv.lock`; frontend mặc định chọn Release đi kèm backend tuyên bố; tài nguyên trang nguồn V3 cài vào `app/application/site/`, không sao chép tới `app/helper` nữa.

`setup --wizard` của CLI cấu hình được quản trị viên, cơ sở dữ liệu, thư mục, trang nguồn, kết nối, thông báo và AI...; nó khác khởi tạo quản trị viên lần đầu của Web.

```shell
moviepilot status
moviepilot config path
moviepilot logs --stdio
moviepilot logs --frontend
```

Thư mục cấu hình mặc định ngoài thư mục chương trình: macOS là `~/Library/Application Support/MoviePilot`, Linux là `${XDG_CONFIG_HOME:-~/.config}/moviepilot`. Nâng cấp, sao lưu, tự khởi động khi mở máy và lệnh đầy đủ xem [CLI tại máy](/vi/cli).

# Chạy mã nguồn (gỡ lỗi phát triển)

Nếu mục đích của bạn là phát triển thứ cấp, phát triển plugin hoặc liên thông frontend, tham khảo:

- [CLI tại máy](/vi/cli) hoàn thành khởi tạo môi trường chạy tại máy
- [Phát triển plugin](/vi/plugindev) xem giải thích liên quan chế độ phát triển

Không khuyến nghị sao chép thủ công frontend, tài nguyên và phụ thuộc rồi khởi động riêng nhiều dự án nữa; tình huống chạy tại máy thông thường ưu tiên dùng CLI `moviepilot`.

# Reverse proxy

Khi cần tên miền, HTTPS hoặc gọi ngược bên ngoài, cấu hình theo [Tên miền và reverse proxy](/vi/reverse-proxy). Proxy lớp ngoài thường trỏ lối vào Web 3000, giữ đường dẫn `/api`; phản hồi trực tuyến tìm kiếm, nhật ký, thông báo và trợ lý cần tắt đệm và bộ nhớ đệm chia sẻ.

`APP_DOMAIN` nên nhất quán tên miền truy cập thực tế. Điều kiện kết nối khóa truy cập, Web Push, App và gọi ngược khác nhau, cấu hình rồi nghiệm thu từng mục.
