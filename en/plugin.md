---
title: Plugins
description: Using rich plugin features
published: 1
date: 2026-12-17T11:20:00.000Z
tags: English
editor: markdown
dateCreated: 2024-06-11T22:35:11.803Z
---

# Plugin Market

Plugin capabilities are provided by official and third-party repositories; actually installable counts change by main program version, generation index, plugin minimum version and configured markets; follow the current instance display.

Maintain `PLUGIN_MARKET` in plugin market settings. Downloading and updating need MoviePilot to reach GitHub and release assets; when public access is subject to platform limits, your own GitHub Token can be configured. Tokens are credentials; do not put them in market addresses or public screenshots.

Plugin market repository addresses support only the `main` branch of GitHub repositories, with multiple addresses separated by `,`; learn more third-party plugin repositories by viewing forks of the [MoviePilot-Plugins](https://github.com/jxxghp/MoviePilot-Plugins) project, or channel pins.


> V3 chooses compatible implementations by generation index and main program version; not every V2 plugin must copy a version, but plugins involving changed contracts need dedicated adaptation. When the market does not show a plugin, first check source, version range and generation index, then contact the author; do not forcibly copy old plugin directories.
{.is-info}

> Plugin developers should start from the plugin repository's [MoviePilot Plugin Development Guide (V3)](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/Plugin_Development.md). For existing V2 plugin migration, legacy import compatibility, media identity and inventory data, also see [Migrating V2 Plugins to V3](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/V3_Plugin_Adaptation.md); for API and Vue remote components see [Plugin API Topics](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/V3_API_Response_Adaptation.md) separately.
{.is-info}

## Read Usage Notes Before Installing

Using frontend v3.2.2 or newer, with the backend updated to a version containing this feature, open plugin market details; in the "Usage Notes" information item under the author, click "View Documentation" to first understand configuration requirements and cautions; documentation opens in a new page. After switching installation source, the notes entry point also switches with the selected repository.

Plugin authors can declare optional fields in items of `package.v3.json`, `package.v2.json` or basic `package.json`:

```json
{
  "DemoPlugin": {
    "name": "Example Plugin",
    "version": "1.0.0",
    "plugin_readme": "https://example.com/docs/demo"
  }
}
```

`plugin_readme` takes priority, with `homepage` and `project_url` also compatible; only HTTP(S) addresses without account passwords are accepted, at most 2048 characters. `author_url` still means the author's homepage, not usage notes.

When undeclared, the host probes `plugins.v3/<lowercase plugin ID>/README.md`, `plugins.v2/<lowercase plugin ID>/README.md` or `plugins/<lowercase plugin ID>/README.md` in the repository `main` branch by actual generation index when opening details. Probing reuses GitHub proxy configuration, with 5-second total timeout and 5-minute result cache; when documentation does not exist or requests fail, the entry point hides without affecting installation. Local sources only show explicitly declared links and do not read local READMEs.

**Official plugin repository:**
- https://github.com/jxxghp/MoviePilot-Plugins

**Syncable public plugin repository list:**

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

The above list can be automatically merged into local configuration by clicking "Sync Wiki" in plugin market settings. Syncing deduplicates with existing local repositories, keeps local order and adds newly added public repositories in the Wiki.

# Installing/Upgrading Plugins

Plugin market, plugin installation/upgrade, etc. need multiple GitHub accesses; good network connection is needed to install and use plugins smoothly.
- Configuring `GITHUB_TOKEN` can raise GitHub API access limits and avoid triggering rate limits.
- Configuring `GITHUB_PROXY` can use an acceleration station for downloading GitHub plugin files.
- Configuring `PIP_PROXY` can mirror-download dependency packages plugins need.
- Configuring `Proxy Server` or connecting MoviePilot into a proxy network can greatly increase GitHub connectivity.

For details refer to related variable notes in [Configuration Reference](/en/configuration).

## V3 Release Plugin Download and Installation Method

After the backend updates to a version containing this feature, plugins declaring `release: true` prefer installing Release ZIPs by default. When `GITHUB_PROXY` is configured, assets first download the public `github.com/.../releases/download/...` address through the mirror; mirror requests carry no GitHub Token or Cookie. When mirror connection fails, returns HTTP errors or non-ZIP content, it falls back to the original asset API, uses the original repository Token, and follows `PROXY_HOST` HTTP proxy configuration; without HTTP proxy configured it connects directly.

Regular GitHub API requests such as Release metadata continue using the original Token and HTTP proxy/direct connection, without applying static file mirrors. Mirrors must support GitHub Release downloading; mirrors supporting only raw files may not accelerate release packages. When private assets cannot be read anonymously from mirrors, they still download through the original asset API with credentials.

The following options can be configured through environment variables or `/config/app.env`:

- `PLUGIN_INSTALL_FROM_RELEASE=false`: installation and updates by default directly use the current index file list, saving Release attempts. The default is `true`; when manually choosing a historical version it still installs by the selected Release, and failure does not fall back to the current version.
- `PLUGIN_RELEASE_TIMEOUT=10`: sets each Release metadata and asset exit request timeout to 10 seconds; default 30 seconds, allowing 1 to 300 seconds. Multiple exits and subsequent file lists still run separately; this is not the whole installation process total time limit.

When current-index Release installation fails it still falls back to the file list. For detailed configuration notes see [Plugin-Related Configuration](/en/configuration).

# Plugin Data and Dashboard

Some plugins support data display; after clicking a plugin you can view the **plugin data page**; some plugins support **dashboard components**, usable from the dashboard after enabling the plugin.

# Common Plugin Introduction

- `Configuration Center`: provides a graphical configuration interface for variables not yet exposed in the Web UI, configurable through configuration files. `v2.0+ has integrated almost all configuration items`
- `Site Data Statistics`: statistics and display of site data such as upload volume, download volume, sharing ratio and seeding volume. `v2.0+ has integrated this feature`
- `Directory Monitor`: monitors directories and automatically organizes new files in directories into the media library. `v2.0+ has integrated this feature`
- `Automatic Site Check-in`: automatically completes site check-in or simulates site login, avoiding bans from long inactivity.
- `Douban Want to Watch`: after adding want-to-watch on Douban, automatically subscribes, searches and downloads.
- `Douban Chart Subscription`: follows Douban charts and automatically adds subscriptions for media not in the library.
- `Media Library Server Notifications`: sends notifications when media library server events such as added to library and insertion occur.
- `Media Library Server Refresh`: after file organizing completes, notifies media library software to refresh immediately.
- `ChatGPT`: uses ChatGPT to enhance resource recognition.
- `IYUU Automatic Cross-Seeding`: achieves automatic cross-seeding without installing the IYUUAutoSeed client.
- `MoviePilot Update Push`: automatically updates MoviePilot to the latest version.


More wonderful things await your discovery in the plugin market!

# Usage Order and Troubleshooting

1. Before installing read usage notes and confirm applicable main program, external services, permissions and dependencies.
2. After installing save that plugin's configuration, then enable and do a small-scope verification. Installation completion does not mean external services are connected.
3. When remote component pages are abnormal, distinguish plugin backend status, frontend resources and module federation problems, keeping plugin and main program logs.
4. When plugins cause startup abnormalities, first use [safe mode](/en/doctor) to restore entry, then locate the specific plugin.
5. Before reinstalling, uninstalling or migrating, back up plugin configuration, file data and independent databases; see [Backup and Restore](/en/backup).

Plugins execute code in the host runtime environment; choose trusted authors and repositories; do not assume appearing in the public list covers all version and data safety scenarios. For development and contribution entry points see [Plugin Development](/en/plugindev).
