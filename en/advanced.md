---
title: Advanced
description: Advanced usage such as recognition word tables and classification strategies
published: 1
date: 2026-12-17T11:20:00.000Z
tags: Advanced, English
editor: markdown
dateCreated: 2024-05-30T09:47:08.061Z
---

# Priority Rules

Priority rules include subscription priority, search priority and better-release upgrade priority, applied by the following rules:
1. When no priority rules are set, priority rules are not used for filtering by default.
2. Match in rule order, using **the first matching rule as that resource's priority**. **If no rule matches, that resource is filtered out.**
3. The higher a resource's matched priority (smaller number), the earlier it ranks in search and downloading, and the more likely it is downloaded.
4. Rule items within one rule are an `and` relationship; **same-type rule items cannot be selected simultaneously**, for example `Resolution: 1080P` and `Resolution: 4K` cannot be selected together and cannot match simultaneously.
5. To globally exclude a rule item, **all priority rules need to exclude this item**, otherwise the global exclusion purpose is not achieved.

## Example

**Prefer special-effect subtitles and Chinese subtitles, exclude Dolby and Blu-ray original discs, limit to 4K and 1080P only, with 1080P first**:
```
 SPECSUB & !BLU & !DOLBY & 1080P > CNSUB & !BLU & !DOLBY & 1080P > SPECSUB & BLU & !DOLBY & 4K > CNSUB & !BLU & !DOLBY & 4K  
```

![Subscription priority rule configuration example](/subscribe_rule.png)

The `Chinese subtitles` rule only takes effect for non-Chinese movies and TV shows.

## Sharing
Click the button at the top right of priority, choose `Share` to copy priority rules to the clipboard; choose `Import` to quickly import priority rules shared by others.

# Custom Recognition Words
For non-standardly named resources, custom recognition words can be written in `Shortcuts -> Word Table`, using regular expressions to correct resource names so MoviePilot recognizes them correctly.

Derivative content such as variety show bonus episodes, pure viewing versions, behind-the-scenes, opening episodes and easter egg scenes is recognized separately as content variants, handled apart from main content. A program's own derivative columns can add regular expression rules in system settings `Content Variant Recognition Words`; rules can be written as `regular expression => label`, for example `跑男的料 => Extra`.

> V2 supports setting recognition words specific to that subscription in subscriptions, and sharing that subscription for other MP users to reference. After filling custom recognition words in a subscription, global custom recognition words are overridden by default; to also keep global recognition words, add a separate `@global` line in the subscription's custom recognition words, and the system expands global recognition words at the `@global` line position.
{.is-success}

**Custom recognition words support the following configuration formats (note spaces on both sides of connectors):**
- Block word
- Replaced word => Replacement word
- Front locator word <> Back locator word >> Episode offset (EP)
- Replaced word => Replacement word && Front locator word <> Back locator word >> Episode offset (EP)
  
Where:
- `Block word`: removes that word from text to recognize.
- `Replacement word` supports special format: `{[tmdbid=xxx;type=movie/tv;s=xxx;e=xxx]}`, and by data source `doubanid`, `bangumiid` or `anilistid` can also be used, directly specifying corresponding media IDs for recognition. `s` and `e` are season and episode numbers (optional). When using this type, **be careful not to replace away the resource's original title**.
- `Episode offset`: locates the `episode number position` in text to recognize and calculates on the recognized episode number, solving recognized episode numbers not matching actual TMDB. All numbers between `front and back locator words` (including lowercase Chinese numerals, excluding uppercase Chinese numerals) are treated as episode numbers; `offset episode number` supports calculations, for example episode plus 1: `EP+1`; episode doubled: `2*EP`; episode doubled minus 1: `2*EP-1` (`EP` represents the original episode number).

## Examples
The following links have related examples, automatically updatable locally for use through the `Shared Recognition Words` plugin:
- https://movie-pilot.org/etherpad/p/MoviePilot_TV_Words
- https://movie-pilot.org/etherpad/p/MoviePilot_Anime_Words

> The above links are voluntarily shared and maintained by everyone for use; do not add content not fully recognition-tested, and do not maliciously vandalize!
{.is-warning}

> If you use the above shared recognition words and find MoviePilot recognition problems, with some content that should be recognized not recognizing normally, it may be caused by some wrong content in shared recognition words.
{.is-success}

# Custom Renaming

MoviePilot file rename format is based on `jinja2` syntax; for syntax content refer to [Jinja2 Template Engine Syntax Introduction](https://wsgzao.github.io/post/jinja/).

**Refer to the configuration item notes below and default format configuration to adjust naming format:**
- Use `/` to separate multi-level directories; directory name and file name formats can be adjusted.
- Before using a variable, adding an `if` judgment statement is recommended, **joining only when the variable is non-empty**.

> In V2 it can be set directly in the frontend interface
{.is-success}

**Common configuration items supported by rename format:**

| Configuration item | Explanation |
| --- | --- |
| `title` | Title in TMDB/Douban |
| `en_title` | English title in TMDB (Douban temporarily unsupported) |
| `original_title` | Original-language title in TMDB/Douban |
| `name` | Name recognized from file name (with both Chinese and English, Chinese preferred) |
| `en_name` | English name recognized from file name (may be empty) |
| `original_name` | Original file name (including file suffix) |
| `year` | Year |
| `title_year` | Title and year, such as `Movie Name (2024)` |
| `type` | Media type, such as movie, TV show |
| `category` | Media category |
| `vote_average` | Rating score |
| `poster` | Poster image address |
| `backdrop` | Backdrop image address |
| `actors` | Actors, at most first 5 |
| `overview` | Introduction |
| `resourceType` | Resource type |
| `effect` | Special effects |
| `edition` | Edition (resource type + special effects) |
| `videoFormat` | Resolution |
| `resource_term` | Quality (resource type + special effects + resolution) |
| `releaseGroup` | Production group/subtitle group |
| `videoCodec` | Video encoding |
| `videoBit` | Video bit depth, such as `8bit`, `10bit` |
| `audioCodec` | Audio encoding |
| `fps` | Frame rate |
| `webSource` | Streaming platform |
| `tmdbid` | TMDB ID (empty when recognition source is not TMDB) |
| `imdbid` | IMDB ID (may be empty) |
| `doubanid` | Douban ID (empty when recognition source is not Douban) |
| `part` | Segment/part |
| `variant` | Content variant, such as `Plus`, `Pure`, `Extra`; can distinguish variety show main and derivative content |
| `fileExt` | File extension, such as `.mkv` |
| `customization` | Custom placeholder |

For example, to add video encoding and bit depth to file names, write:

```jinja2
{{title}}{% if year %} ({{year}}){% endif %}/{{title}}{% if year %} ({{year}}){% endif %}{% if videoCodec %} - {{videoCodec}}{% endif %}{% if videoBit %} {{videoBit}}{% endif %}{{fileExt}}
```

To keep main and derivative content of the same season and episode simultaneously, add a variant label in TV naming templates:

```jinja2
{{title}}/Season {{season}}/{{title}} - {{season_episode}}{% if variant %} - {{variant}}{% endif %}{{fileExt}}
```
  
**Additional items supported by `TV_RENAME_FORMAT`:**

| Configuration item | Explanation |
| --- | --- |
| `season` | Season number |
| `season_fmt` | Season number format, such as `S01` |
| `season_year` | Season year |
| `episode` | Episode number or episode number range |
| `season_episode` | Season episode, such as `S01E02` |
| `episode_title` | Episode title |
| `episode_date` | Episode air date |

**Music (`MUSIC_RENAME_FORMAT`)**

Music is an independent media type with its own rename format, configured in `Settings -> Directories -> Music Rename Format`, without affecting movie and TV formats. Music renaming **prefers reading audio file tags** (title, artist, album, year, disc number, track number, ISRC, technical parameters, etc.) and combines music metadata saved when subscribing or searching; fields missing tags fall back to music metadata, so movie/TV resource naming conventions are not needed.

The default music rename format is:

```
{{album_artist or artist or 'Unknown Artist'}}
/{{album or 'Unknown Album'}}{% if year %} ({{year}}){% endif %}
{% if total_discs and total_discs > 1 %}/Disc {{disc_number or 1}}{% endif %}
/{% if track %}{{track}} - {% endif %}{{title}}{{fileExt}}
```

The default format's generated directory structure is: `Artist (album artist)/Album (Year)/Track - Song Name.Extension`, with multi-disc albums adding a `Disc N` directory under the album directory. Users can refer to this format with the table below to customize:

**Items supported by `MUSIC_RENAME_FORMAT` (additional on top of common items):**

| Configuration item | Explanation |
| --- | --- |
| `artist` | Artist, multiple artists separated by ` / ` |
| `artists` | Artist list |
| `album_artist` | Album artist |
| `album` | Album name |
| `track` | Track number, displayed zero-padded to two digits, such as `01` |
| `track_number` | Track sequence number |
| `total_tracks` | Total tracks in album |
| `disc_number` | Disc number |
| `total_discs` | Total album discs |
| `audio_format` | Audio format, such as `FLAC`, `MP3` |
| `bit_depth` | Audio bit depth, such as `8bit`, `24bit` |
| `sample_rate` | Sample rate |
| `bitrate` | Bit rate |
| `duration` | Duration (seconds) |
| `isrc` | International Standard Recording Code ISRC |
| `version` | Version, such as `single`, `remaster`, etc. |

> Music has no season/episode concept; TV variables such as `season` and `episode` do not apply to music; music currently also does not apply movie/TV custom recognition words.
{.is-info}

# Multiple Directory and Category Support

For V3 path matching and storage connection see [Directories and Paths](/en/directories) and [Storage and File Management](/en/storage). Current automatic classification uses the interface's category, rule, preview, impact analysis and publishing flow; for full notes see [Automatic Classification](/en/classification). Old YAML and TMDB original-field rule examples below are for corresponding historical version reference and do not replace the V3 field catalog.


In `Settings`, download and media library directories can be set uniformly, with multiple directory configuration items added; the system matches in order, **with the first directory matching conditions as the directory used**. Drag cards to adjust directory item priority order; usually directories needing refinement need adjusting to the front to take effect.

**Download directories and media library directories both support two-level classification systems:**
- Level-one classification is `Media Type`, fixed as: `Movies`, `TV Shows`.
- Level-two classification is `Media Genre`, determined through classification strategies combined with TheMovieDb metadata.

**Note the following characteristics when setting directories:**
- `Media Type` and `Media Genre` are judgment conditions for using this directory, matched by media metadata; `All` means match.
- `Automatic Classification` only takes effect when at least one of `Media Type` and `Media Genre` is `All`.
- When `Automatic Classification` is `Off`, the directory follows the set path without automatically creating subdirectories.
- When `Automatic Classification` is `On`:
   1. If `Media Type` is `All` and `Media Genre` is `All`, level-one and level-two classification directories are automatically generated under the set path;
   2. If `Media Type` is **not** `All` and `Media Genre` is `All`, level-two classification directories are automatically created under the set path;
   3. If `Media Type` is **not** `All` and `Media Genre` is **not** `All`, the set path is followed without automatically creating subdirectories.

## Level-Two Classification Strategy

V3 maintains categories in "Settings → Storage & Directories → Automatic Classification Strategy" without editing YAML:

1. In "Category Catalog", set names and relative paths, and choose default categories when movies, TV shows and music do not match. Actual download or media library root directories are still configured in directory settings.
2. In "Classification Rules", set conditions and categories to fall into. Rules match top to bottom, with the first hit taking effect; simultaneous satisfaction or any-condition satisfaction can be chosen. New rules are off by default; enable after configuring.
3. In "Test and Save", search and choose media; the system reads full details then shows classification results. Clicking matched rules returns to editing; when insufficient-information hints appear, check missing fields or information completion methods in advanced settings.
4. Click "Test Current Rules", confirm recent record classification changes, then save. With no samples or unreadable details, clear hints appear. Saving only updates classification configuration and does not move existing files.

Advanced settings provide information sources, matching details, default restoration and version rollback. When rules are updated by another page, reload or keep this edit and test again.

New default templates keep "Uncategorized" for movies missing language information, name TV shows covering many Asian countries "Asian TV", and add other-region animation such as Canada. Existing categories are not automatically rewritten; after restoring defaults, testing and saving are needed to take effect.

In default templates, TV shows with genre containing "Kids" preferentially fall into "Kids", with remaining animation then matching "Chinese Animation", "Japanese Anime" and "Other Animation" in order. Saved strategies can drag "Kids" before "Chinese Animation", test and save; when custom rules need not be kept, restore defaults then test and save.

Below are old-version YAML configuration notes. V3 first migration keeps old rule classification results; after migration completes, use the interface for changes.

Level-two classification strategies can be customized by editing `/config/category.yaml`, or through the `Level-Two Classification Strategy` plugin.

Below is the default level-two classification strategy configuration file; combined with notes, level-two classification can be customized:
```yaml
# Movie classification strategy configuration
movie:
  # Category name is also directory name
  Animated Movies:
    # Match genre_ids content type, 16 is animation
    genre_ids: '16'
  Chinese-Language Movies:
    # Match language
    original_language: 'zh,cn,bo,za'
  # When above conditions do not match, category is foreign-language movies
  Foreign-Language Movies:

# TV classification strategy configuration
tv:
  # Category name is also directory name
  Chinese Animation:
    # Match genre_ids content type, 16 is animation
    genre_ids: '16'
    # Match origin_country country, CN is mainland China, TW is Taiwan China, HK is Hong Kong China
    origin_country: 'CN,TW,HK'
  Japanese Anime:
    # Match genre_ids content type, 16 is animation
    genre_ids: '16'
    # Match origin_country country, JP is Japan
    origin_country: 'JP'
  Documentaries:
     # Match genre_ids content type, 99 is documentary
    genre_ids: '99'
  Kids:
    # Match genre_ids content type, 10762 is kids
    genre_ids: '10762'
  Variety:
    # Match genre_ids content type, 10764 and 10767 are both variety
    genre_ids: '10764,10767'
  Chinese TV:
    # Match origin_country country, CN is mainland China, TW is Taiwan China, HK is Hong Kong China
    origin_country: 'CN,TW,HK'
  Western TV:
    # Match origin_country country, main Western country list
    origin_country: 'US,FR,GB,DE,ES,IT,NL,PT,RU,UK'
  Japanese/Korean TV:
    # Match origin_country country, main Asian country list
    origin_country: 'JP,KP,KR,TH,IN,SG'
  # Not matching above categories is named uncategorized
  Uncategorized:
```

**Level-two classification strategy configuration notes:**
1. This configuration file uses movie and TV classification strategy configuration; after configuring, the program determines categories **matching top to bottom in order** by configured classification strategy names; the configuration file uses `yaml` format and must strictly follow syntax rules.
2. Level-one category names in the configuration file: `movie` and `tv` are fixed names that cannot be changed; **level-two names are also directory names**, and the program **creates level-two directories by these names** in matched order.
3. Multiple judgment conditions under the same category name are an `and` relationship; multiple values in one judgment condition are an `or` relationship, joined by `,`. Supported judgment conditions include:
   - `original_language` language; for specific meanings refer to the dictionary below.
   - `production_countries` country or region (movies), `origin_country` country or region (TV); for specific meanings refer to the dictionary below.
   - `genre_ids` content type; for specific meanings refer to the dictionary below.
   - `release_year` release year, format: YYYY; movies actually correspond to field `release_date`, TV actually corresponds to field `first_air_date`; ranges supported, such as: `YYYY-YYYY`
   - Other level-one fields returned by themoviedb detail APIs; refer to APIs: [Movies](https://developer.themoviedb.org/reference/movie-details), [TV Shows](https://developer.themoviedb.org/reference/tv-series-details).
4. Condition value ! means excluding that value, usually used for separately categorizing a subcategory within a category without considering category order

**Content type dictionary `genre_ids`:**
```
# Note some Chinese and English names differ
#	28	Action
#	12	Adventure
#	16	Animation
#	35	Comedy
#	80	Crime
#	99	Documentary
#	18	Drama
#	10751	Family
#	14	Fantasy
#	36	History
#	27	Horror
#	10402	Music
#	9648	Mystery
#	10749	Romance
#	878  Science Fiction
#	10770	TV Movie
#	53	Thriller
#	10752	War
#	37	Western
#	28	Action
#	12	Adventure
#	16	Animation
#	35	Comedy
#	80	Crime
#	99	Documentary
#	18	Drama
#	10751	Family
#	14	Fantasy
#	36	History
#	27	Horror
#	10402	Music
#	9648	Mystery
#	10749	Romance
#	878	Science Fiction
#	10770	TV Movie
#	53	Thriller
#	10752	War
#	37	Western
```

**Language dictionary `original_language`:**
```
#	af	Afrikaans
#	ar	Arabic
#	az	Azerbaijani
#	be	Belarusian
#	bg	Bulgarian
#	ca	Catalan
#	cs	Czech
#	cy	Welsh
#	da	Danish
#	de	German
#	dv	Divehi
#	el	Greek
#	en	English
#	eo	Esperanto
#	es	Spanish
#	et	Estonian
#	eu	Basque
#	fa	Persian
#	fi	Finnish
#	fo	Faroese
#	fr	French
#	gl	Galician
#	gu	Gujarati
#	he	Hebrew
#	hi	Hindi
#	hr	Croatian
#	hu	Hungarian
#	hy	Armenian
#	id	Indonesian
#	is	Icelandic
#	it	Italian
#	ja	Japanese
#	ka	Georgian
#	kk	Kazakh
#	kn	Kannada
#	ko	Korean
#	kok	Konkani
#	ky	Kyrgyz
#	lt	Lithuanian
#	lv	Latvian
#	mi	Maori
#	mk	Macedonian
#	mn	Mongolian
#	mr	Marathi
#	ms	Malay
#	mt	Maltese
#	nb	Norwegian Bokmål
#	nl	Dutch
#	ns	Northern Sotho
#	pa	Punjabi
#	pl	Polish
#	pt	Portuguese
#	qu	Quechua
#	ro	Romanian
#	ru	Russian
#	sa	Sanskrit
#	se	Northern Sami
#	sk	Slovak
#	sl	Slovenian
#	sq	Albanian
#	sv	Swedish
#	sw	Swahili
#	syr	Syriac
#	ta	Tamil
#	te	Telugu
#	th	Thai
#	tl	Tagalog
#	tn	Tswana
#	tr	Turkish
#	ts	Tsonga
#	tt	Tatar
#	uk	Ukrainian
#	ur	Urdu
#	uz	Uzbek
#	vi	Vietnamese
#	xh	Xhosa
#	zh	Chinese
#	cn	Chinese
#	zu	Zulu
```

**Country/region dictionary `origin_country`/`production_countries`:**
```
#	AR	Argentina
#	AU	Australia
#	BE	Belgium
#	BR	Brazil
#	CA	Canada
#	CH	Switzerland
#	CL	Chile
#	CO	Colombia
#	CZ	Czechia
#	DE	Germany
#	DK	Denmark
#	EG	Egypt
#	ES	Spain
#	FR	France
#	GR	Greece
#	HK	Hong Kong
#	IL	Israel
#	IN	India
#	IQ	Iraq
#	IR	Iran
#	IT	Italy
#	JP	Japan
#	MM	Myanmar
#	MO	Macau
#	MX	Mexico
#	MY	Malaysia
#	NL	Netherlands
#	NO	Norway
#	PH	Philippines
#	PK	Pakistan
#	PL	Poland
#	RU	Russia
#	SE	Sweden
#	SG	Singapore
#	TH	Thailand
#	TR	Turkey
#	US	United States
#	VN	Vietnam
#	CN	Mainland China
#	GB	United Kingdom
#	TW	Taiwan, China
#	NZ	New Zealand
#	SA	Saudi Arabia
#	LA	Laos
#	KP	North Korea
#	KR	South Korea
#	PT	Portugal
#	MN	Mongolia
```

## Directory Configuration Examples

**Classification scenario examples:**

```
* Suppose the root directory is: /video

1. Need automatic level-one and level-two classification

- Path: /video
  Type: All
  Genre: All
  Automatic classification: On
  
2. Manual level-one classification, automatic level-two classification

- Path: /video/Movies
  Type: Movies
  Genre: All
  Automatic classification: On

- Path: /video/TV Shows
  Type: TV Shows
  Genre: All
  Automatic classification: On
  

3. Manual level-one classification, no level-two classification

- Path: /video/Movies
  Type: Movies
  Genre: All
  Automatic classification: Off

- Path: /video/TV Shows
  Type: TV Shows
  Genre: All
  Automatic classification: Off


4. No classification needed

- Path: /video/Other
  Type: All
  Genre: All
  Automatic classification: Off


5. No level-one classification, automatic level-two classification

- Path: /video
  Type: Movies
  Genre: All
  Automatic classification: On

- Path: /video
  Type: TV Shows
  Genre: All
  Automatic classification: On
```

**Separate level-one directory example for animation:**
```

1. Only applies to v1.9.1-1+

2. In the classification strategy configuration file under movie/tv, configure level-two animation categories well; the anime configuration item has been removed

3. In directory settings add directories in the following format and raise priority; this is only an example, the principle is similar and names and paths can be flexibly adjusted yourself, or not added (then under movie/TV level-two directories)

- Path: /video/Animation
   Type: Movies
   Genre: Animated Movies

- Path: /video/Animation
   Type: TV Shows
   Genre: Chinese Animation
```

# Batch Manual Organizing

When many similarly named files cannot be recognized (for example a TV show with many episodes), batch manual organizing is often needed; MoviePilot provides batch handling to quickly manually organize files:
- In `File Management`, choose a whole directory to organize.
- In `History Records`, query records related to a TV show by keyword, select all, then choose `Re-organize`.

**After opening the organizing dialog, batch organizing uses the following fields:**
- **Automatic re-organizing**: all options left empty; built-in recognition re-organizes all files.
- **Specify episode number**: when episode numbers cannot be recognized, directly specify them, for example `1` means episode 1, `1-2` means episodes 1-2 (two episodes merged into one file), `1,3` means only processing files from episode 1 to episode 3.
- **Specify Part**: when Part cannot be recognized, directly specify Part, matching regular expression writing `(PART[0-9ABCI]{0,2}|^CD[0-9]{0,2}|^DVD[0-9]{0,2}|^DISK[0-9]{0,2}|^DISC[0-9]{0,2})`, for example `Part1`, `PartC`, `PartIII`, `Cd1`, `Dvd2`, `Disk10`, `Disc12`.
  
- **Locate episode number**: use an expression to determine episode number position, with placeholder `{ep}` representing the episode number. For example: `(BD)十二国記 第45話「東の海神 西の滄海 五章」(1440x1080 x264-10bpp flac).mkv`, `(BD)十二国記 第32話「風の万里 黎明の空　九章」(1440x1080 x264-10bpp flac).mkv`, 3 files total needing batch organizing; here fill `(BD)十二国記 第{ep}話{a}(1440x1080 x264-10bpp flac).mkv`, where `{ep}` means episode and `{a}` means arbitrarily using a variable to replace unneeded but inconsistent parts; if besides episode numbers there is no other differing content, marking only `{ep}` is enough.
- **Episode number offset**: calculates on recognized episode numbers, solving file episode numbers not matching media metadata episode numbers. For example `{ep}` locates episode number 11 but it is actually episode 1; fill `-10` here to handle multi-season collections. For complex calculations, `EP` can represent the recognized episode number, such as: `EP*2-1`.
