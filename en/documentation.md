---
title: Building Documentation Together
description: Wiki.js page format, documentation division, source verification and local check flow
published: 1
date: 2026-12-17T11:20:00.000Z
tags: Documentation, Contribution, Wiki.js, English
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Documentation Organized by Use Tasks

The home page provides entry points by **Getting Started → Installation → User Guide → Connections and Extensions → Maintenance and Troubleshooting → Developers**. Each topic answers one practical problem and links to prerequisites, next steps and troubleshooting pages.

Prefer supplementing existing pages; create new pages only when a topic has clear boundaries. Keep existing original paths and important heading anchors; adjusting home navigation improves reading order and does not require moving every file for categorization.

| Content | Maintenance location |
| --- | --- |
| First installation and full acceptance | `/quickstart`, `/ready`, `/install` |
| User feature steps and failure checks | Topics such as search, downloading, subscriptions, organizing and music |
| Configuration methods | `/configuration` |
| Configuration fields, types and defaults | Automatically generated `/configuration-reference` |
| Operations and data safety | Upgrading, backup, database, reverse proxy, diagnostics |
| Full development contracts, API and code conventions | Corresponding source repositories; Wiki keeps introduction and links |
| Community medals and honor roll | Automatic generation flow; do not directly edit generated results |

# Wiki.js Page Format

Root directory pages are used by Wiki.js Git storage sync; this repository is not VitePress, Docsify or another static site project. Do not add another build framework changing publishing paths.

## Metadata

Each published page starts with YAML metadata; `README.md` and script notes are not published pages. Example:

```yaml
---
title: Page title
description: Explain in one sentence the problem this page solves
published: 1
date: 2026-11-19T00:00:00.000Z
tags: Category, Keyword
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---
```

When editing content update `date` and keep original `dateCreated`. File names use stable, short lowercase English paths; page titles use Chinese. Dates and sources of generated pages are maintained by generators.

## Internal Links and Images

```markdown
[Installation Guide](/install)
[Directories and Paths](/directories)
![Dashboard](/仪表盘.png)
```

Wiki content uses root paths, not this machine's paths, and does not add `.md` suffixes to official Wiki routes. The GitHub repository README uses relative file links such as `install.md`.

Before referencing specific subsections, check rendered anchors, especially Chinese headings, number starts, punctuation and duplicates; do not guess from displayed titles that all renderers generate the same ID type.

## Hint Blocks, Link Lists and Page Tabs

Hint type markers occupy their own line, tight against the corresponding blockquote:

```markdown
> Check directories and backups before operating.
{.is-warning}
```

Navigation lists use the Wiki.js link list format:

```markdown
- [Quick Start *Complete a small sample first.*](/quickstart)
- [Troubleshooting *Check by failing stage.*](/troubleshooting)
{.links-list}
```

Heading levels and page tab group subheadings must match, for example:

```markdown
## Deployment Methods {.tabset}

### Docker

Container deployment notes.

### Local CLI

Local deployment notes.
```

Do not put `{.links-list}` in regular paragraphs, and do not arbitrarily insert same-level headings between page tab levels. Existing HTML icons and old page tab forms should be confirmed compatible in real Wiki.js before changing.

## Examples and Screenshots

- Code blocks state languages such as `shell`, `yaml`, `json`, `nginx` and close fences.
- YAML uses spaces, not Tab indentation; environment replacements, service names and Compose container names are explained separately.
- Use clear placeholders; do not put real Cookies, Tokens, Passkeys, private addresses or personal media data.
- Commands should state applicable deployment and version; do not let V2 commands appear in the V3 default path.
- Screenshots are only support; core steps should still have text; after interface changes check whether screenshots mislead.

Format reference: [Wiki.js Markdown Documentation](https://docs.requarks.io/en/editors/markdown).

# Where Fact Verification Comes From

| Documentation topic | Preferred verification source |
| --- | --- |
| Installation, CLI, Python and dependencies | Main repository `docs/cli.md`, installation scripts, `pyproject.toml`, `uv.lock` |
| Configuration defaults | Main repository configuration model, log model and `system_settings_catalog.json` |
| Frontend entry points, fields and options | Frontend pages, forms, Chinese translations and API types |
| Subscriptions, organizing, storage, workflows | Main repository application contracts, Schemas, flow implementation and related tests |
| Plugin development | Plugin repository development guide, SDK and frontend module federation documentation |
| Site resources | Build source and versions, Resources publishing directory, version actually loaded by the instance |
| App and push | App guides, frontend bridge and Server push documentation |
| OCR | OCR README, HTTP implementation and main program call adapter |

The comparison baseline is recorded in the [Source Snapshot List](https://github.com/jxxghp/MoviePilot-Wiki/blob/main/scripts/docs/sources.json); it indicates commits used when reviewing documentation and does not promise those branches will not change later.

Do not copy a plausible-looking version requirement from the old Wiki and treat it as source evidence. When source documents conflict, check current implementation, tests and release boundaries, explaining limits in documentation when needed.

# Local Checks

Prefer the Wiki project's own virtual environment:

```shell
python3.12 -m venv .venv
.venv/bin/python -m pip install -r scripts/docs/requirements.txt 'pytest>=8,<10'
.venv/bin/python scripts/docs/check.py
.venv/bin/python -m pytest scripts/docs/tests -q
git diff --check
```

When a virtual environment already exists, reuse it directly. Checks include metadata, code fences, YAML/JSON syntax, Markdown/HTML internal links, images, heading anchors and reachability from the home page to each published page. It does not access real instances or execute download, restore or delete commands in documentation.

When sibling source repositories have fetched commits in the list, official source file links can also be verified offline:

```shell
.venv/bin/python scripts/docs/check.py --source-root ..
```

When updating the configuration index, generate from a synced backend and configuration source files without unsubmitted changes, then review differences:

```shell
.venv/bin/python scripts/docs/generate_configuration.py --backend-dir ../MoviePilot
.venv/bin/python scripts/docs/generate_configuration.py --backend-dir ../MoviePilot --check
```

The generator only parses limited AST literals, does not import the backend or read runtime configuration; incomplete new fields, catalogs or groups fail. CI in this repository independently runs documentation checks and tool tests; cross-repository fact checking is still completed by maintainers by source baseline.

Local build cache, previews and test products should go in external temporary directories per workspace conventions, not into the documentation repository; with pytest, `--basetemp` can specify explicitly.

# Rendering and Publishing Acceptance

1. Check titles, hint blocks, tables, long code, images, page tabs and link lists on new and old pages.
2. Check reading and scrolling on desktop and narrow screens; Markdown parsing alone does not prove Wiki.js layout is correct.
3. Before submitting, confirm automatically generated content such as `community.md` and `community/medals.json` was not modified, and public plugin repository lists were not mistakenly deleted.
4. After pushing, check documentation CI for the final commit. After Git sync into Wiki.js, check public pages and new links again.

Wiki.js Git sync, global site sidebar, editor rendering modules and permissions belong to site configuration and are not automatically established by regular Markdown files. The repository maintains home entry points; if the site has its own fixed sidebar, corresponding navigation needs synchronous maintenance in the admin backend.

Documentation problems can be reported to [MoviePilot-Wiki](https://github.com/jxxghp/MoviePilot-Wiki/issues), attaching the page, expected content and verifiable sources.
