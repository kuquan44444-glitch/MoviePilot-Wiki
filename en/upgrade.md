---
title: Upgrading
description: Automatic upgrade to new versions
published: 1
date: 2026-12-17T11:20:00.000Z
tags: English
editor: markdown
dateCreated: 2024-05-30T09:56:06.097Z
---

> Before upgrading, first make a [database and configuration backup](/en/backup). Normal restart, in-app stable upgrade, Docker image recreation and development-mode update are different operations; first confirm the current deployment method and target version.
{.is-warning}

# V3 Daily Updates

| Operation | Current behavior |
| --- | --- |
| Normal start or restart | Starts the currently installed version; does not mean updates were checked and installed |
| `MOVIEPILOT_AUTO_UPDATE=true` | Background-checks stable Releases and prompts; does not automatically download or install |
| `AUTO_UPDATE_RESOURCE=true` | Independently checks site resources; when updates exist, downloads and restart-installs by page confirmation |
| Upgrade confirmation page | Downloads and checks first; after preparation, confirms again to restart and apply |
| Pull and recreate Docker image | Also refreshes system dependencies and packaged environment in the image, keeping mounted data |
| Local `moviepilot update` | Updates backend, accompanying frontend and resources by parameters and mode |

The background stable version check period is six hours. When both main program and resources need updating, the current flow prepares the main program, accompanying frontend and resources, then restarts once when all are ready; download completion does not mean installed.

`MOVIEPILOT_UPDATE_DEV` is an independent boolean switch: on Docker startup it tracks development branches; for local CLI it affects manual update default mode. Regular users do not need to enable it; old `dev/release` configuration converts compatibly and is no longer filled by old enumeration.

## V3 Migration Notes

V3 is an independent major version but compatible with V2 configuration and database data; plugins not using changed V3 contracts can be reused directly, and plugins needing adaptation should install the V3-specific version provided by their developer. Moving from V2 to V3 needs no user data migration; continue mapping the original V2 `/config` directory and reuse the original database; back up fully before moving. Compatibility here means **a V2 database can be upgraded forward by V3**: after V3 first starts and completes database upgrade, you cannot directly switch back to a V2 image; database downgrade below must be done first. For details see [V3 Version Notes](/en/v3) and the plugin repository's [Migrating V2 Plugins to V3](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/V3_Plugin_Adaptation.md).

> V2 container built-in upgrade restart does not directly cross major versions to V3. First change the image to the V3 image, pull the latest image again and recreate the container. After V3 starts it uses site resources `resources.v3` and `user.sites.v3.bin`.
{.is-danger}

### V3 Docker Image

V3 uses an independent image repository. With Docker Compose, first change the `moviepilot` service `image` in the Compose file to `jxxghp/moviepilot-v3:latest`, then run:

Also setting `stop_grace_period: 120s` for the MoviePilot service is recommended, so container stopping before image recreation has enough time to finish background tasks and end modules. With `docker run` or `docker create` deployment set `--stop-timeout 120`.

```bash
docker compose pull moviepilot
docker compose up --force-recreate -d moviepilot
```

With other Docker managers, manually pull `jxxghp/moviepilot-v3:latest` and recreate the original container with that image. To fix a version, replace `latest` with the corresponding version tag, for example `3.0.0`. New installations can use container name `moviepilot-v3` and data directories `/moviepilot-v3/config` and `/moviepilot-v3/core`; when moving from V2 keep existing data mappings.

V3 web built-in restart is completed by supervisor in the image managing Nginx and backend processes, needs no Docker Socket mapping, and does not depend on Docker
restart policy; Docker restart policy only handles container-level abnormal recovery and bringing up after host restart.

### Downgrading from V3 to V2

V3 uniformly stores common media identity as `media_source` and `media_id`, and during database upgrade deletes V2 source-specific fields still read:

| Data table | V2 fields to restore |
| --- | --- |
| `subscribe`, `subscribehistory` | `tmdbid`, `imdbid`, `tvdbid`, `doubanid`, `bangumiid`, `anilistid`, `mediaid` |
| `downloadhistory`, `transferhistory` | `tmdbid`, `imdbid`, `tvdbid`, `doubanid`, `bangumiid`, `anilistid` |
| `downloadfailure` | `tmdbid`, `doubanid`, `bangumiid`, `anilistid` |
| `mediaserveritem` | `tmdbid`, `imdbid`, `tvdbid` |

Therefore you cannot just change the Compose image back to `jxxghp/moviepilot-v2:latest`. The correct order is: stop V3 writes, back up, still use the V3 image to downgrade the database, and finally switch to the V2 image.

> Database downgrade deletes V3-specific fields or data tables such as music and Agent. Supporting source IDs merged away during V3 upgrade, organizing history deleted by deduplication, and old notification templates overwritten by V3 cannot be fully restored from the post-upgrade database alone. For lossless rollback, only restoring a full pre-V3-upgrade backup works.
{.is-danger}

#### 1. Stop MoviePilot and Back Up

Stop only the MoviePilot service; with PostgreSQL do not stop the database service:

```bash
docker compose stop moviepilot
```

SQLite users should copy the host-mapped actual configuration directory, at least backing up `user.db` in it; PostgreSQL users should use `pg_dump` to back up the database. Also back up configuration files in the `/config` directory. Paths, service names, database names and usernames below should be adjusted to actual deployment:

```bash
# SQLite
cp -a /actual-config-directory/user.db /actual-backup-directory/user.db.v3-before-downgrade

# PostgreSQL
docker compose exec -T postgresql \
  pg_dump -U moviepilot -d moviepilot -Fc \
  > moviepilot-v3-before-downgrade.dump
```

Confirm backup files are readable, then continue.

#### 2. Downgrade the Database with the V3 Image

Keep the `moviepilot` service in the Compose file still pointing to the currently used V3 image, and run in the Compose file's directory:

```bash
docker compose run --rm --no-deps \
  --entrypoint /opt/venv/bin/python \
  moviepilot -c '
from configparser import ConfigParser

from alembic.command import downgrade
from alembic.config import Config

from app.runtime.config import settings

config = Config()
config.file_config = ConfigParser(interpolation=None)
config.set_main_option("script_location", str(settings.ROOT_PATH / "database"))
if settings.DB_TYPE.lower() == "postgresql":
    database_url = settings.DB_POSTGRESQL_URL()
else:
    database_path = settings.CONFIG_PATH / "user.db"
    database_url = f"sqlite:///{database_path}"
config.set_main_option("sqlalchemy.url", database_url)
downgrade(config, "a8c4e2f6b1d9")
'
```

`a8c4e2f6b1d9` is the last shared revision of the V2 and V3 database migration chains. That command adds the above V2 fields through V3's bundled downgrade migrations and refills current main source IDs into corresponding old fields by `media_source + media_id`; other supporting IDs dropped during V3 upgrade stay empty.

If you already switched to a V2 image and errors `no such column`, `UndefinedColumn` or unrecognized V3 revision appear, first stop the service, temporarily switch the image back to the V3 version used before upgrading, complete this step successfully, then continue. Do not directly modify `alembic_version`; changing only the version number does not restore deleted fields and constraints.

Local CLI installation should stop MoviePilot first and run the same Python code with the project virtual environment in the V3 backend project root; replace the container entry point in the above command with `.venv/bin/python` and ensure `CONFIG_DIR` points to the actual configuration directory.

#### 3. Switch to the V2 Image

After the database downgrade command ends successfully, change the Compose file image to:

```yaml
image: jxxghp/moviepilot-v2:latest
```

Then pull and recreate the MoviePilot service:

```bash
docker compose pull moviepilot
docker compose up --force-recreate -d moviepilot
docker compose logs -f moviepilot
```

Confirm logs have no database field or Alembic revision errors, and check subscriptions, download history, organizing history and media server data before deleting V3 containers or old backups.


# Upgrade Methods

See the upgrade method for your deployment platform.

## Platforms {.tabset}

### Docker <i class="mdi mdi-docker"></i>



#### V3 In-App Upgrade

After enabling stable checks, confirm download on the page, wait for download and checking to complete, then confirm restart again. V3 web built-in restart is completed by supervisor in the container and requires no Docker Socket mapping.

If the image system baseline is too old, system dependencies need updating, or the container environment is already incomplete, directly pull and recreate the V3 image. In-app installation packages cannot replace all lower-layer image updates.

#### Manual Upgrade

Run in the Compose file's directory; `moviepilot` is the service name:

```bash
docker compose pull moviepilot
docker compose up --force-recreate -d moviepilot
docker compose logs --tail 100 moviepilot
```

First confirm `image` points to the needed V3 image and `/config`, browser core and media mounts are kept. Other managers use their pull and recreate functions; `docker pull` alone does not replace the running container.

#### Historical V1 and V2 Behavior

Old automatic update and Docker Socket conventions are not a basis for V3 operations. V1 to V2 cannot reuse all configuration and databases; for V2 to V3 follow the flow above on this page. Do not repeatedly click normal restart for cross-major-version upgrading.

### Local CLI <i class="mdi mdi-console"></i>

Back up first, then stop and update explicitly:

```shell
moviepilot stop
moviepilot update all
moviepilot start
```

Default stable mode chooses the accompanying frontend by backend declaration. To explicitly override development mode use `moviepilot update all --no-dev`; to update only part use `update backend` or `update frontend`.

For `MOVIEPILOT_UPDATE_DEV`, same-version frontend recreation, source change confirmation and version-fixing parameters see [Local CLI](/en/cli). Before confirming cleaning tracked source changes, save your own work first.

### Synology Package <i class="mdi mdi-linux"></i>

Install the new version in the software source.

### Windows <i class="mdi mdi-microsoft-windows"></i>
- Using the executable version, delete the old version `exe executable file` and `nginx` directory (the `config` directory must not be deleted), visit [here](https://github.com/jxxghp/MoviePilot/releases) to download the latest executable to the original run directory, and double-click to run.

- Using the [Windows-MoviePilot](https://github.com/developer-wlj/Windows-MoviePilot) installed version, refer to the project upgrade notes.
