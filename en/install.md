---
title: Installation Guide
description: How to install MoviePilot
published: 1
date: 2026-12-17T10:00:00.000Z
tags: Installation, English
editor: markdown
dateCreated: 2024-05-30T09:48:38.889Z
---

# Docker

> New users should first determine directories and companion services following the [Quick Start](/en/quickstart), then choose a V3 example on this page. V1 and V2 templates are kept only for existing versions.
{.is-info}

In the Docker image, MoviePilot also integrates features such as `virtual display`, `browser simulation`, `built-in restart` and `proxy cache`; **Docker installation is recommended**.
When installing with the `docker run -itd` command, remove comment lines starting with `#` to avoid errors.

> V3 is compatible with V2 configuration and database data, and plugins that do not use V3's changed contracts can be reused directly; plugins needing adaptation should use the V3-specific builds provided by their developers. Migrating from V2 to V3 does not require migrating user data; keep the original `/config` mapping and database configuration. Back up data first, change the image to `jxxghp/moviepilot-v3:latest`, pull again and rebuild the container; you cannot upgrade across major versions by merely restarting the V2 container. After V3 completes the database upgrade, you cannot switch directly back to the V2 image; for rollback see [Downgrading from V3 to V2](/en/upgrade). See [Introducing V3](/en/v3) and the plugin repository's [Migrating V2 Plugins to V3](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/V3_Plugin_Adaptation.md) for details.
{.is-warning}

## docker-cli {.tabset}

### V3

The official V3 image is `jxxghp/moviepilot-v3:latest`; the tag can also be replaced with a specific version number such as `3.0.0`. The example below is a fresh-install path; when migrating from V2, replace `/moviepilot-v3/config` with the original V2 configuration directory to reuse data. A fresh V3 start does not preset an administrator user, password or API Key; first access to the web address enters the initialization page, where you fill in the administrator username and password (confirmed twice) and generate the API Key, then save and proceed to the login page.

On shutdown, V3 closes background tasks, plugins and other runtime modules in sequence. Allow the container `120` seconds for graceful shutdown, avoiding Docker's short default timeout force-killing processes that are cleaning up.

The V3 image integrates supervisor, managing both Nginx and the backend process. Built-in restart in the web UI is completed by supervisor inside the container, without mapping `/var/run/docker.sock` and without depending on Docker's container restart policy; `--restart always` is only for recovery after the whole container exits abnormally or the host restarts.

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

### V2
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
    -e 'SUPERUSER=admin' \ #Super administrator username
    -e 'SUPERUSER_PASSWORD=your-initial-admin-password' \ # Initial super administrator password, change it yourself
    --restart always \
    jxxghp/moviepilot-v2:latest
```

### V1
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
    -e 'API_TOKEN=your-api-token' \
    --restart always \
    jxxghp/moviepilot:latest
```

## docker-compose  {.tabset}

### V3 - Beginner edition

This edition suits first-time Docker use, needing only one MoviePilot container. It uses the SQLite database and built-in cache, with no extra PostgreSQL, Redis or Docker Socket configuration. Save the content below as `docker-compose.yml` and first adjust only the 3 host directories:

- `/media`: the shared root of the library and download directories. When planning to use hard links, keep both the download directory and the library under this root.
- `/moviepilot-v3/config`: stores configuration, database and logs; do not delete.
- `/moviepilot-v3/core`: stores the browser kernel, avoiding repeated downloads after rebuilding the container.

```yaml
services:
  moviepilot:
    stdin_open: true # Keep standard input open
    tty: true # Allocate a pseudo-terminal
    container_name: moviepilot-v3 # Container name
    hostname: moviepilot-v3 # Container hostname

    # Port mapping: host port:container port
    ports:
      - '3000:3000' # Web page, browser accesses host port 3000
      - '3001:3001' # API interface

    # Directory mapping: host directory:directory in container
    volumes:
      - '/media:/media' # Library and download directory
      - '/moviepilot-v3/config:/config' # Configuration, database and logs
      - '/moviepilot-v3/core:/moviepilot/.cloakbrowser' # Browser kernel

    # Basic environment variables
    environment:
      - 'NGINX_PORT=3000' # Web page port
      - 'PORT=3001' # API port
      - 'PUID=0' # Runtime user ID
      - 'PGID=0' # Runtime user group ID
      - 'UMASK=000' # Permission mask for newly created files
      - 'TZ=Asia/Shanghai' # Time zone

    restart: always # Auto-start when the container exits or the host restarts
    stop_grace_period: 120s # Give V3 enough time to finish cleanup on exit
    image: jxxghp/moviepilot-v3:latest
```

In the directory containing `docker-compose.yml`, run:

```shell
docker compose up -d
```

> After startup, open `http://host-IP:3000` in the browser. On first start, V3 shows the initialization page; follow the page guidance to create the administrator account, set the password and save the API Key. The template does not need `SUPERUSER`, `SUPERUSER_PASSWORD` or `API_TOKEN`. To update the image later, run `docker compose pull && docker compose up --force-recreate -d`. If you change the host port, the `3000` in the access address changes to the corresponding port too.
{.is-info}

### V3 - Full-featured edition

This template adds PostgreSQL and Redis besides MoviePilot, suiting users who need independently maintained databases; ordinary fresh installs can choose the single-container edition in the previous tab directly. Set two different complex passwords `MOVIEPILOT_DB_PASSWORD` and `MOVIEPILOT_REDIS_PASSWORD` in advance in `.env` in the same directory; they are for Compose variable substitution in the template, do not commit them to a public repository.

The example pins the PostgreSQL 17 data directory layout. Before changing the PostgreSQL major version, back up and migrate following the database procedure; upgrading V2 to V3 itself does not require changing the database. Existing users should keep the original configuration mapping, database connection and data volumes.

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

When the Redis password is embedded in the connection URL and contains reserved characters such as `@`, `:`, `/`, URL-encode it correctly or configure the connection string via an independent secret. PostgreSQL and Redis do not publish public network ports; services on the same network connect by name. Check `docker compose config --quiet` first, then run `docker compose up -d`.

Database and cache are not required components; for migration and backup see [Database and Cache](/en/database) and [Backup and Restore](/en/backup) respectively.

### V2 - Full-featured edition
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
      - '/moviepilot-v2/config:/config' #Persistent configuration
      - '/moviepilot-v2/core:/moviepilot/.cloakbrowser' #Browser kernel
      - '/var/run/docker.sock:/var/run/docker.sock:ro' #MP restart permission
      - '/tr/config/torrents:/torrents'  #TR torrent location
      - '/qbittorrent/data/data/BT_backup:/BT_backup' #QB torrent location
    environment:
      - 'NGINX_PORT=3000'
      - 'PORT=3001'
      - 'PUID=0'
      - 'PGID=0'
      - 'UMASK=000'
      - 'TZ=Asia/Shanghai'
      - 'SUPERUSER=admin'
      - 'SUPERUSER_PASSWORD=your-initial-admin-password'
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
    	# Only for postgresql 18.0+, choose one of the two by version
      - /volume1/docker/postgresql:/var/lib/postgresql
      # Only for postgresql 17.6 and below, choose one of the two by version
      #- /volume1/docker/postgresql/data:/var/lib/postgresql/data 
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U moviepilot -d moviepilot"]
      interval: 10s
      timeout: 5s
      retries: 5
  
	# Finally, this database migration    
  pgloader:
    image: dimitri/pgloader:latest
    volumes:
      - <MP-config-file-path>:/mp_config
    command: >
      pgloader 
      sqlite:///mp_config/user.db 
      postgresql://moviepilot:pg_password@postgresql:5432/moviepilot
    depends_on:
      postgresql:
        condition: service_healthy
```

### V2 - Plain edition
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
      - 'SUPERUSER=admin' #Super administrator username
      - 'SUPERUSER_PASSWORD=your-initial-admin-password' # Initial super administrator password, change it yourself

    restart: always
    image: jxxghp/moviepilot-v2:latest
```

### V2 - Beginner edition
```shell
version: '3.3'
services:
  moviepilot:
    stdin_open: true  #Whether to open standard input (interactive mode); when true the container keeps running and can interact with the user
    tty: true  #Whether to allocate a pseudo-terminal, making container terminal behavior more like a real terminal
    container_name: moviepilot-v2  #Container name
    hostname: moviepilot-v2  #Container hostname
    
    # Network port settings
    network_mode: host  #Built-in network port
    # networks:  #Custom network port
    #  - moviepilot  

    # Port mapping, ineffective when network_mode is host
    # ports:
    	# Frontend UI display
      # - target: 3000  #Container port set to 3000
      #   published: 3000  #Map to host port 3000, allowing external access
      #   protocol: tcp  #TCP protocol, udp can be chosen
      # API interface
      # - target: 3001  #Container port set to 3001
      #   published: 3001  #Map to host port 3001, allowing external access
      #   protocol: tcp  #TCP protocol, udp can be chosen

    # Directory mapping: host directory:directory in container
    volumes:
      - '/media:/media'  #Library or download storage path
      - '/moviepilot-v2/config:/config'  #MoviePilot configuration file storage path
      - '/moviepilot-v2/core:/moviepilot/.cloakbrowser'  #Browser kernel storage path
      - '/var/run/docker.sock:/var/run/docker.sock:ro'  #Used to obtain host Docker management permission, commonly for restarting the UI or auto-updating
      
    # Environment variables: - 'variable name=value'
    environment:
      - 'NGINX_PORT=3000'  #Internal listening port of the UI page
      - 'PORT=3001'  #Internal listening port of the API interface
      - 'PUID=0'  #Set the application runtime user ID to 0 (root user)
      - 'PGID=0'  #Set the application runtime group ID to 0 (root group)
      - 'UMASK=000'  #Default permission mask when creating files, 000 means no permission restriction
      - 'TZ=Asia/Shanghai'  #Set time zone to Shanghai (Asia/Shanghai)
      - 'SUPERUSER=admin'  #Set super user to admin
      - 'SUPERUSER_PASSWORD=your-initial-admin-password' # Initial super administrator password, change it yourself
      - 'ADVANCED_MODE=false' #Disable advanced mode, only show simplified settings
      
    # Restart mode: 
    restart: always  #Always restart
    image: jxxghp/moviepilot-v2:latest
    
# When using the built-in network port, this can stay disabled
# networks:
#   moviepilot:  #Define a custom network named moviepilot
#     name: moviepilot  #Network name


```

### V1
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
            - 'API_TOKEN=your-api-token'
        restart: always
        image: jxxghp/moviepilot:latest

networks:
  moviepilot:
    name: moviepilot
```

**Related explanations:**
- `/media` is the media file directory; adjust to your actual situation. Note that **if you plan to use `hard link` for organizing files, the `download directory` and the post-organizing `library directory` may only map one root directory, not separate mappings, otherwise cross-device hard links will fail.** This is determined by Docker's directory mapping mechanism; the following situations all cause cross-device hard link failure:
   1. The download directory and library directory belong to two different disks
   2. The download directory and library directory are on the same disk but in two different partitions/storage spaces/storage pools
   3. The download directory and library directory are mapped into the Docker container as two separate directory paths
- `/moviepilot/config` is the file directory for configuration files, database files, log files and cache files; this directory stores all settings and data, adjust to your actual situation.
- `/moviepilot/core` is the directory storing browser kernel downloads (**avoid resetting the container and re-downloading the browser kernel**), adjust to your actual situation.
- By default `3000` is the WEB service port and `3001` is the API service port, adjust to your actual situation.
- Fresh V3 installs do not need `SUPERUSER`, `SUPERUSER_PASSWORD` or `API_TOKEN` in the Docker template: first access to the web address enters the initialization page, and only after saving are the administrator account, password and API Key written. V2 and V1 templates and first-start configuration methods remain unchanged; adjust and add other variables according to the [Configuration Reference](/en/configuration).

# Windows

Windows provides two installation methods; the `installer edition` is recommended.

### Executable edition
During compilation, the project packages Python and related code into a usable exe file; click [here](https://github.com/jxxghp/MoviePilot/releases) to download the exe file. Double-clicking to run automatically generates the `config` configuration file directory and the `nginx` frontend resource directory; after normal startup, a MoviePilot icon appears in the system tray, and entering `localhost:3000` accesses the backend management WEB.
- If it does not extract normally after running, run with **administrator privileges**.
- If blocked by antivirus software, add the running directory to the **whitelist**; due to the packaging method, some antivirus software misidentifies it as a virus.
- **You also need to follow the [Configuration Reference](/en/configuration) and add authentication environment variables etc. in `Windows System Properties -> Advanced Settings -> Environment Variables`.**
- Because this edition is precompiled and packaged, features have certain limitations, for example it does not support `built-in restart`, and beyond the `built-in plugin repository` it does not support installing plugins from other third-party plugin repositories...

### Installer edition
Provided by the [Windows-MoviePilot](https://github.com/developer-wlj/Windows-MoviePilot) project; refer to that project's instructions.

V2: https://github.com/developer-wlj/Windows-MoviePilot/tree/v2


# Synology package
Add the DSM7 package source: https://spk7.imnks.com/ , after installation configure and use via the `MoviePilot Configuration` entry following the [Configuration Reference](/en/configuration).

This package is maintained by the package source author; for problems, seek help from the package source maintainer.


# Local CLI (macOS / Linux)

The V3 local CLI uniformly handles dependencies, frontend, resources, initialization and process management:

```shell
curl -fsSL https://raw.githubusercontent.com/jxxghp/MoviePilot/v3/scripts/bootstrap-local.sh | bash
```

Currently Python 3.14+ and uv 0.12.5+ are required, and the installer tries to prepare the needed environment. Dependencies are installed per `uv.lock`; the frontend by default selects the Release declared as accompanying the backend; V3 site resources are installed into `app/application/site/`, no longer copied to `app/helper`.

The CLI's `setup --wizard` can configure the administrator, database, directories, sites, connections, notifications and AI...; it differs from the web first-time administrator initialization.

```shell
moviepilot status
moviepilot config path
moviepilot logs --stdio
moviepilot logs --frontend
```

The default configuration directory is outside the program directory: `~/Library/Application Support/MoviePilot` on macOS, `${XDG_CONFIG_HOME:-~/.config}/moviepilot` on Linux. For upgrade, backup, autostart on boot and full commands, see [Local CLI](/en/cli).

# Running from source (development debugging)

If your goal is secondary development, plugin development or frontend integration, refer to:

- [Local CLI](/en/cli) to complete local runtime environment initialization
- [Plugin Development](/en/plugindev) for development-mode related explanations

Manually copying frontend, resources and dependencies and starting multiple projects separately is no longer recommended; for ordinary local running, prefer the `moviepilot` CLI.

# Reverse proxy

When a domain, HTTPS or external callbacks are needed, configure following [Domain and Reverse Proxy](/en/reverse-proxy). The outer proxy usually points to the web entry 3000 and keeps the `/api` path; streaming responses for search, logs, notifications and the assistant need buffering and shared cache disabled.

`APP_DOMAIN` should match the actual access domain. Connection conditions for passkeys, Web Push, the App and callbacks differ; verify each item after configuring.
