---
title: Automatic Classification
description: V3 classification categories, rules, preview, impact analysis and publishing
published: 1
date: 2026-12-17T11:20:00.000Z
tags: Classification, Directories, V3, English
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# What Problem Classification Solves

Automatic classification decides, from recognized media information, the genre path used when downloading or organizing. It is a different setting from resource filtering, downloader labels and file renaming:

| Setting | What it decides |
| --- | --- |
| Filter rules and priority | Which resources may download, and which quality is preferred |
| Automatic classification strategy | Which genre media belongs to and its directory path |
| Directory configuration | Which source and destination rules match, and whether type/genre directories are added |
| Rename template | The final names of media files and directories |

V3 provides an `Automatic Classification Strategy` management entry point in directory settings, maintained through classification, rule and publishing flows. For editing the old `category.yaml` line by line, see the historical notes in [Advanced](/en/advanced); it should not be the only configuration method for the current interface.

# Create Categories First, Then Set Rules

1. Open `Settings → Directories → Automatic Classification Strategy`.
2. Maintain name, media type and relative path in categories, for example "Anime Movies" under movies.
3. In rules, choose conditions and the target category, putting more specific rules first.
4. Set reasonable fallback categories for movies, TV shows and music that match no rule.
5. Enter the preview and validation flow, confirm, then publish.

Rules take the first matching result in order. Do not put an always-matching general rule before all special rules.

# Conditions and Source Differences

Available fields are decided by the current field catalog, including media type, year, language, country/region, genre, production or broadcast information, and music-related information. Plugins can also extend fields and sources.

Different recognition sources provide different facts. If a rule depends on a field a source does not have, "no data" cannot be understood as clearly "not of that type". See the interface's source support hints; adjust rules or use the missing-information completion mode when needed.

Completing missing information increases external queries and does not guarantee every media item gets a completed result. Verify with real samples first, then decide whether to enable it.

# Preview, Impact Analysis and Publishing

| Stage | What to look at | What it does not do |
| --- | --- | --- |
| Preview results | Which rule selected media matches and which genre it falls into | Does not organize files |
| Validate rules | Whether conditions, fields, target categories and structure are valid | Does not prove all real media fit expectations |
| Impact analysis | Differences of recent historical samples under old and new strategies | Is not the same as completing checks against every library file |
| Publish a new version | Makes the reviewed draft the active strategy | Does not automatically move the existing media library |

Before publishing, validation and impact analysis must both correspond to the current draft; after editing the draft, run them again. When samples are insufficient, information incomplete or results indeterminate, add preview verification first; do not only look at "change count is zero".

When several people adjust at the same time and a version conflict appears, reload the current strategy, review the differences, then publish, avoiding overwriting others' changes.

# Working With Directory Settings

- The automatic classification path is only added to the destination directory when the corresponding directory enables options such as "Classify by genre".
- A directory can link a fixed category using a stable category ID; the displayed path is only a readable result.
- After a category is disabled, deleted or its media type changes, existing directory references may become invalid. Choose again following the interface hints; do not just edit the display name to bypass validation.
- Changing a category path affects subsequent tasks; already downloaded and organized files do not all move automatically because of it.

For example, if the destination root directory is already `/media/library/movies`, first confirm whether the strategy and type subdirectory switch still add "Movies", avoiding duplicate levels.

# Rollback and Migration

Strategy history can be used to review and roll back published versions; rolling back a strategy is not rolling back the file system. If files have already been organized under new paths, plan file adjustment separately and preview first.

After upgrading from an old version, first check automatically migrated categories and directory references. When old paths are ambiguous, genres not found or types inconsistent, manual confirmation is needed; do not maintain multiple conflicting YAML and interface rule sets at the same time.

For implementation and field contracts, see the [Classification API](https://github.com/jxxghp/MoviePilot/blob/v3/app/api/endpoints/classification.py) and [Classification Model](https://github.com/jxxghp/MoviePilot/blob/v3/app/schemas/category.py).
