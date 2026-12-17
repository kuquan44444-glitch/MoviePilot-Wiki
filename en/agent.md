---
title: Intelligent Assistant
description: Configuring and using the MoviePilot intelligent assistant
published: 1
date: 2026-12-17T11:20:00.000Z
tags: English
editor: markdown
dateCreated: 2026-04-20T12:01:10.386Z
---

# Feature Overview

MoviePilot V2 already integrates intelligent assistant capabilities, usable to:

- Complete AI configuration through the `WEB` settings page or initialization wizard
- Directly initiate an assistant request through `moviepilot agent ...` in the local CLI
- Interact with the intelligent assistant by text, images, files, voice, etc. in message channels with corresponding capabilities connected
- Run `AI Smart Recommendations` on resource search results pages
- Run `Intelligent Assistant Organizing` on a failed or suspicious record in organizing history

> The intelligent assistant is not an independently deployed third-party service, but part of the MoviePilot main program. Once enabled it can be used in existing pages, CLI and message channels.
{.is-info}

# What the Intelligent Assistant Can Actually Do

The intelligent assistant's core is not "chatting", but "reading current context + calling MoviePilot tools + executing by skill flows".

In other words, it does not only answer a suggestion sentence; within permitted scope it can really query, judge, filter, trigger operations, and even send results back to you.

Capability sources in current code mainly have three layers:

- **Built-in tools:** MoviePilot loads a set of built-in tools for the intelligent assistant at startup, covering system capabilities such as media, subscriptions, downloading, organizing, sites, directories, workflows and plugins
- **Skill system:** For complex flows, the intelligent assistant can read built-in or custom `SKILL.md` and combine tools by preset steps, rather than randomly trying from scratch each time
- **Plugin extensions:** Installed plugins can not only provide `/commands`, but also directly register new Agent tools for the intelligent assistant

## 1. Media Retrieval, Recognition and Recommendation

The intelligent assistant can:

- Search movies, TV shows and anime, get TMDB details, season/episode information and cast/crew information
- Recognize media information by resource titles, file paths and download content
- Query TV broadcast plans, helping judge "which season/episode is missing"
- Get hot recommendations and trending charts, and participate in second filtering of `AI Smart Recommendations`

Typical questions:

- `Help me find The Last of Us season 2`
- `What movie is this torrent title actually`
- `How many episodes has this show updated to now`

## 2. Resource Search, Result Filtering and Download Initiation

The intelligent assistant can not only "suggest what to search", but directly run the search-download chain:

- First search media and get exact `TMDB / Douban ID`
- Then call site search tools to find resources
- Continue filtering results by free, resolution, production group, seeder count, etc.
- After confirming, directly add download tasks
- Query current downloader configuration, download tasks, progress, labels and download history
- Perform query, delete, modify and other operations on download tasks

Typical questions:

- `Help me find Dune 2 resources, preferring 2160p and free`
- `See which downloads are stuck now`
- `Delete this download task and clean files`

## 3. Subscription Management and Missing Episode Handling

The intelligent assistant can directly participate in subscription lifecycle:

- Add, query, update and delete subscriptions
- Trigger a subscription to immediately search supplementary
- Query hot subscriptions, subscription history and subscription sharing
- Before adding downloads or subscriptions, first check whether media is already in the library or already subscribed, avoiding duplicates

Typical questions:

- `Help me subscribe to Severance season 2`
- `See why this subscription has not filled completely`
- `Is this show already subscribed`

## 4. Organizing, Media Library and File System

This is one of the scenarios where the intelligent assistant is most suitable:

- Query organizing history, failure records, failure causes, source paths and destination paths
- Directly call organizing tools to re-recognize and organize files or directories
- Query directory configuration, or directly view file content in a real directory
- Query whether works already exist in media servers, avoiding duplicate downloads
- Query recently added content in Plex / Emby / Jellyfin

If `AI_AGENT_RETRY_TRANSFER=true` is enabled, the system can also hand failed organizing records automatically to the built-in `transfer-failed-retry` skill; the same batch of failed files is analyzed together, then retried in batch.

Typical questions:

- `Help me analyze the most recent organizing failure cause`
- `Recognize and organize files under this directory for me`
- `See what recently entered the library in Plex`
- `Is this movie already in the media library`

## 5. Sites, Downloaders, Scheduling and Workflow Troubleshooting

The intelligent assistant does not only understand "media"; it can also directly query and check running status:

- Query site configuration, site user data and site priority
- Check site connectivity
- Update site configuration, or automatically refresh site Cookie / UA through account password
- Query downloader configuration
- Query and manually trigger periodic services
- Query and manually execute workflows

Typical questions:

- `Check whether this site connects`
- `Help me see whether downloader configuration has obvious problems`
- `List all current periodic tasks and run check-in once`
- `Which step did this workflow fail at`

## 6. Plugin Linkage, Command Dispatch and Advanced Operations

If plugins are installed, the intelligent assistant can further extend capabilities:

- Query installed plugins
- Query commands, actions and periodic services plugins expose to the system
- Directly trigger system `/commands` and plugin `/commands`
- Automatically load Agent tools provided by plugins

Additionally, current built-in tools include some more advanced capabilities:

- Reading, editing and writing local text files
- Executing local Shell commands
- Using Playwright browser automation to open web pages, click buttons and get content

These capabilities suit troubleshooting well, but usually also mean higher permission requirements.

Typical questions:

- `List currently installed plugins and what commands each plugin has`
- `Help me run /sites to see site status`
- `Open this web page and see whether login expired for me`

## 7. Text, Images, Files, Voice and Interactive Replies

The intelligent assistant supports not only plain text:

- Text: normal conversation, Q&A, analysis, instruction execution
- Images: multimodal-supporting models view images directly; unsupported models automatically convert to local attachment paths for continued processing
- Files: first saved to temporary directories, then `local_path` provided for the intelligent assistant to process
- Voice / audio: voice messages or audio attachments convert to text first, then conversation continues; in channels supporting real voice sending, voice replies can also be returned
- Buttons: in message channels supporting buttons and callbacks, the intelligent assistant can actively send buttons for you to click and choose, rather than repeatedly asking

So you can understand it as:

- Able to analyze problems
- Also able to hands-on check the system
- And within a certain scope directly perform real operations in MoviePilot for you

# Quick Enabling

## Method One: Installation Wizard

Local CLI `moviepilot setup --wizard` can complete common AI parameter configuration. V3 web first initialization only creates the administrator and API Key; configure the intelligent assistant in system settings after login; do not operate by V1/V2 wizard step numbers.

## Method Two: System Settings

Intelligent assistant related parameters can also be adjusted in `Settings -> System -> Basic Settings`. After changing, click `Save` at the page bottom to take effect.

# WEB Settings Item Correspondence

The interface provides visual configuration entry points for common intelligent assistant parameters. When you do not need to manually edit environment variables, set by the interface fields below.

> Only after first enabling `Enable Intelligent Assistant` do other intelligent assistant, LLM, image input, audio input, audio output, failed organizing takeover and smart recommendation fields show; audio-related fields need `Audio Input Support` or `Audio Output Support` enabled as needed before expanding.
{.is-info}

| Parameter | WEB interface field | Setting location and explanation |
| --- | --- | --- |
| `AI_AGENT_ENABLE` | `Enable Intelligent Assistant` | Master switch; enable in installation wizard step 7 or `Settings -> System -> Basic Settings` |
| `AI_AGENT_GLOBAL` | `Global Intelligent Assistant` | When on, message conversation defaults to assistant replies without using `/ai` command each time |
| `AI_AGENT_VERBOSE` | `Verbose Mode` | When on, intelligent assistant replies show tool calling processes, suitable for troubleshooting |
| `AI_AGENT_PET` | `Default Assistant Avatar` | Assistant avatar used at the page bottom right when users have not chosen separately; empty means built-in robot; for details see [Assistant Avatar](#assistant-avatar) below |
| `LLM_PROVIDER` | `LLM Provider` | Choose a model service provider supported by the current instance from the interface dropdown |
| `LLM_BASE_URL` | `LLM Base URL` | Custom LLM API address; fill when using OpenAI-compatible services, relay addresses or private gateways |
| `LLM_API_KEY` | `LLM API Key` | Fill the API Key provided by the model service provider |
| `LLM_MODEL` | `LLM Model Name` | Can be manually entered, or after filling provider, key and base URL click the refresh icon to load the model list |
| `LLM_MAX_CONTEXT_TOKENS` | `LLM Maximum Context Tokens (K)` | Unit is `K`, for example `64` means context upper limit about 64K Tokens |
| `LLM_THINKING_LEVEL` | `Thinking Intensity` | Can choose `Off`, `Auto`, `Minimal`, `Low`, `Medium`, `High`, `Very High`, `Ultra High`; actual effect depends on model support |
| `AI_AGENT_JOB_INTERVAL` | `Periodic Wake-up` | Choose `Off`, `1 hour`, `3 hours`, `6 hours`, `12 hours`, `24 hours`, `1 week` or `1 month` |
| `LLM_SUPPORT_IMAGE_INPUT` | `Model Supports Image Input` | Enable when the model supports multimodal images; when off, images save as local attachments with paths handed to the intelligent assistant |
| `LLM_SUPPORT_AUDIO_INPUT` | `Audio Input Support` | When on, the intelligent assistant converts user-sent audio messages to text then processes |
| `AUDIO_INPUT_PROVIDER` | `Audio Input Provider` | Used to recognize user audio messages; supports OpenAI audio interface, Chat Audio compatible interface and Xiaomi MiMo |
| `AUDIO_INPUT_API_KEY` | `Audio Input API Key` | API Key for audio input transcription; independent of `LLM API Key` |
| `AUDIO_INPUT_BASE_URL` | `Audio Input Base URL` | Official OpenAI interface can be empty; Chat Audio-type or OpenAI-compatible services fill corresponding base addresses; MiMo defaults to `https://api.xiaomimimo.com/v1` |
| `AUDIO_INPUT_MODEL` | `Audio Input Model` | Model name converting user voice / audio to text |
| `AUDIO_INPUT_LANGUAGE` | `Recognition Language` | Only used when speech transcription provides language hints to the model, for example `zh`, `en`; not an intelligent assistant reply language switch |
| `LLM_SUPPORT_AUDIO_OUTPUT` | `Audio Output Support` | When on, the intelligent assistant can send voice replies on supporting channels |
| `AUDIO_OUTPUT_PROVIDER` | `Audio Output Provider` | Used to generate voice replies; supports OpenAI audio interface, Chat Audio compatible interface and Xiaomi MiMo |
| `AUDIO_OUTPUT_API_KEY` | `Audio Output API Key` | API Key for speech synthesis; independent of `LLM API Key` |
| `AUDIO_OUTPUT_BASE_URL` | `Audio Output Base URL` | Official OpenAI interface can be empty; Chat Audio-type or OpenAI-compatible services fill corresponding base addresses; MiMo defaults to `https://api.xiaomimimo.com/v1` |
| `AUDIO_OUTPUT_MODEL` | `Audio Output Model` | Model name converting text replies to voice |
| `AUDIO_OUTPUT_VOICE` | `Voice Timbre` | Speaker / timbre identifier used for speech synthesis |
| `AUDIO_OUTPUT_INCLUDE_TEXT` | `Voice Reply With Text` | When sending voice replies, also attach a text content copy |
| `AI_AGENT_RETRY_TRANSFER` | `Smart Takeover of Failed File Organizing` | When on, failed organizing records can be automatically analyzed and retried by the intelligent assistant |
| `AI_RECOMMEND_ENABLED` | `Search Result Smart Recommendations` | When on, resource search results pages show the `AI Smart Recommendations` entry point |
| `AI_RECOMMEND_USER_PREFERENCE` | `User Preference` | Only shown after enabling `Search Result Smart Recommendations`; describes recommendation preferences, for example `4K WEB-DL Dolby Vision` |
| `AI_RECOMMEND_MAX_ITEMS` | `Smart Recommendation Analysis Item Upper Limit` | Only shown after enabling `Search Result Smart Recommendations`; limits search result count sent to the intelligent assistant for analysis |

Later, when adjusting LLM parameters in `Settings -> System -> Basic Settings`, click `Test Call` to verify whether `LLM Provider`, `LLM Base URL`, `LLM API Key` and `LLM Model Name` work.

> `Audio Input Support` and `Audio Output Support` are two independent switches. Whether speech can really be recognized and voice returned still depends on whether `AUDIO_INPUT_*` / `AUDIO_OUTPUT_*` configuration works and whether the current message channel itself supports it.
{.is-info}

For complete advanced items and real defaults see the [Configuration Item Index](/en/configuration-reference); for configuration sources and interface entry points see [Configuration Reference](/en/configuration). Follow fields supported by the current deployed instance; do not directly apply search service Keys or model parameters from old guides to new configuration.

# Basic Configuration Recommendations

`LLM_TEMPERATURE` empty does not override provider defaults; `LLM_API_PROTOCOL` and `LLM_WEB_SEARCH_MODE` should be configured by selected endpoint and model capability. For model catalogs, protocols and field defaults see [Configuration Reference](/en/configuration) and the [Configuration Item Index](/en/configuration-reference); do not assume a model always works from old examples.

At least prepare:

- Enable `Enable Intelligent Assistant` (`AI_AGENT_ENABLE`) on the web
- Choose `LLM Provider` (`LLM_PROVIDER`)
- Fill `LLM API Key` (`LLM_API_KEY`)
- Fill or refresh-choose `LLM Model Name` (`LLM_MODEL`)
- To handle voice messages, also enable `Audio Input Support` and at least configure usable `Audio Input API Key` and `Audio Input Model`

Common recommendations:

- If the model or platform supports multimodal input, keeping `LLM_SUPPORT_IMAGE_INPUT=true` is recommended
- If only "user sends voice, system transcribes first then continues conversation" is needed, focus on confirming `LLM_SUPPORT_AUDIO_INPUT=true` and usable `AUDIO_INPUT_*`
- To also have the intelligent assistant return voice, continue enabling `LLM_SUPPORT_AUDIO_OUTPUT` and configure `AUDIO_OUTPUT_MODEL` and `AUDIO_OUTPUT_VOICE`
- Audio input/output Keys and base addresses are independent of LLM; even if LLM and voice share one OpenAI-compatible service, fill corresponding Keys and addresses in `AUDIO_INPUT_*` / `AUDIO_OUTPUT_*`
- With OpenAI-compatible interfaces, fill `LLM_BASE_URL` as needed
- To use the intelligent assistant directly in many entry points, enable `AI_AGENT_GLOBAL`
- For the background system to periodically check assistant tasks, configure `AI_AGENT_JOB_INTERVAL`

# Tool System, Skill System and Permission Boundaries

## Tool System

The current intelligent assistant does not hardcode a few fixed actions, but dynamically loads tool sets through a tool factory.

This means:

- Different MoviePilot versions may continue expanding tool counts and capability scope
- Installed plugins can also continue injecting tools for the intelligent assistant
- The "real capabilities" you see should follow tools actually exposed by the current instance

To see what usable tools the current instance has, use:

```shell
moviepilot tool list
moviepilot tool show moviepilot_api
moviepilot tool run moviepilot_api operation_id=scheduler.list
```

Current business tools uniformly choose capabilities through `moviepilot_api` `operation_id`, with parameters following current `tool show` Schema, no longer using old independent business tool names. External MCP also has dedicated downloader, media server and database entry points; see [MCP](/en/mcp). For local commands also refer to [Local CLI](/en/cli).

## Skill System

For complex flows, the intelligent assistant does not necessarily only call tools in one step; it also combines the skill system.

Current built-in skills cover directions including:

- `transfer-failed-retry`: automatically analyzes organizing failures and retries in batch
- `generate-identifiers`: generates or updates custom recognition words
- `command-dispatch`: matches natural language needs and executes system or plugin commands
- `moviepilot-api`: directly calls MoviePilot API
- `moviepilot-update`: upgrade, restart and other maintenance flows

If you add skill directories under `CONFIG_DIR/agent/skills` yourself and provide `SKILL.md`, the intelligent assistant can also treat them as new flow templates.

### `/skills` Command: Managing Skills

`/skills` is a remote command in message channels for managing usable intelligent assistant skills. It differs from `moviepilot agent`; it is not executed in local CLI, but sent in connected `/command` message channels such as Telegram and WeChat.

It mainly completes:

- Viewing currently installed skills, distinguishing `Built-in`, `Local`, `Repository Source` and `Community Registry`
- Browsing public skill sources configured in `SKILL_MARKET`, defaulting to `ClawHub`, `openai/skills`, `anthropics/skills`, `vercel-labs/agent-skills`
- Searching market skills by skill `ID`, name, description and source label
- Installing market skills to `CONFIG_DIR/agent/skills/<skill-id>/`
- Deleting non-built-in skills; MoviePilot's own built-in skills can only be viewed, not deleted
- Refreshing skill market cache and re-pulling the latest public skill list

Common usage (the last two lines are Chinese commands the system recognizes, meaning refresh and search respectively):

```text
/skills
/skills refresh
/skills 刷新
/skills weather
/skills 搜索 weather
```

Interaction methods:

- If the current message channel supports buttons and callbacks, sending `/skills` directly shows buttons such as `Installed Skills`, `Skill Market`, `Search`, `Install`, `Delete`, `Refresh`, `Close`
- If the current channel does not support buttons, text instructions can continue: `1`, `2`, `搜索 <keyword>` (search), `清除搜索` (clear search), `安装 <number>` (install), `删除 <number>` (delete), `n`, `p`, `返回` (back), `刷新` (refresh), `退出` (exit)

Note:

- `/skills` market lists come from `SKILL_MARKET` configuration; without market sources configured, the command can still view installed skills but will have no installable market items
- `ClawHub` presents as `Community Registry` in the interface; distinguish skill quality and safety yourself before installing
- Custom skills you manually place under `CONFIG_DIR/agent/skills` also appear in the `/skills` installed list

## Memory and Periodic Tasks

Besides instant conversation, the intelligent assistant has two auxiliary mechanism types:

- **Sessions and memory:** Sessions are saved by user and session ID with ownership checking; in-memory keeping and persistent history cleanup are different settings; long-term preferences and custom skills are maintained by Agent directory rules.
- **Autonomous periodic tasks:** Created, viewed, paused and adjusted through the current `agent_task` contract, fixing the execution account at creation; background uses that account's real-time permissions and does not automatically elevate to administrator.
- **Heartbeat Jobs:** To-dos in `CONFIG_DIR/agent/jobs` are another checking mechanism, enabling periodic checks when `AI_AGENT_JOB_INTERVAL` exceeds `0`; default `0` is off. Do not treat it as a master switch all periodic tasks must enable.

Creating periodic tasks from message channels also needs corresponding channel task capability; expired accounts or authorization prevent execution, and old tasks may need original session re-confirmation. For complete behavior see [Autonomous Task Execution Accounts](https://github.com/jxxghp/MoviePilot/blob/v3/docs/agent-execution.md#自主任务执行账号).

## Permission Boundaries

Not every entry point and every user can call all tools without limits.

Pay special attention:

- Many query-type capabilities can be used directly
- But high-risk operations modifying configuration, deleting records, executing `/commands`, triggering scheduling, running workflows, executing local commands, editing files, etc. usually need administrator permission
- Message channels approve through `User Management → Channel Authorization` and check member capability in real time; web account linking also cannot bypass disabling or permission limits; see [Users and Security](/en/security)
- Image, file, voice, button and other capabilities also depend on whether the current message channel itself supports them

So the intelligent assistant is an "assistant with tools", not an "unconditional super administrator".

External administrator-level integrations need separate understanding: MCP and OpenAI / Anthropic compatible Agent APIs authenticate with `API_TOKEN`; clients holding this key are treated as trusted administrator-level Agent integrations. It differs from regular logged-in user UI permissions on web pages and does not automatically narrow capability scope because of some regular user session. Configure `API_TOKEN` only for clients, gateways or automation systems you trust.

# Images, Files and Voice

## Image Input

`LLM_SUPPORT_IMAGE_INPUT` is the only current image capability switch:

- When `true`, images are sent to the model as multimodal input
- When `false`, images are not rejected but automatically converted to file attachments, saved to disk and provided to the intelligent assistant by local file path

## File Input

User-uploaded files keep original file names and basic metadata; MoviePilot saves files to temporary directories first, then provides `local_path` for the intelligent assistant.

Temporary directory location:

```text
TEMP_PATH/agent_uploads/<session_id>/
```

This means:

- No need to manually paste file content into chat
- The intelligent assistant can directly process original files by local file path
- Files clean by system temporary file cleanup strategy, with retention days controlled by `TEMP_FILE_DAYS`

## Audio Input and Voice Replies

MoviePilot's current voice capability is not directly embedded in the LLM, but completed through an independent audio capability manager. Audio input uses `LLM_SUPPORT_AUDIO_INPUT` + `AUDIO_INPUT_*`; voice replies use `LLM_SUPPORT_AUDIO_OUTPUT` + `AUDIO_OUTPUT_*`.

Key points in current code:

- Current built-in and registered audio Providers include `openai`, `openai_chat_audio` and `mimo`
- `openai` suits the official OpenAI audio interface and OpenAI audio-interface-compatible services
- `openai_chat_audio` suits compatible services completing transcription or voice output through Chat Completions audio capability
- `mimo` suits Xiaomi MiMo, with default base address `https://api.xiaomimimo.com/v1`
- Audio input and voice output can choose different providers, and can also use different Keys, base addresses and models
- `AUDIO_INPUT_API_KEY` / `AUDIO_OUTPUT_API_KEY` do not automatically reuse `LLM_API_KEY`; using the same service as LLM still needs the same Key filled in audio fields
- Current single audio transcription size upper limit is `10MB`; when only audio exists but transcription fails, the system directly prompts `Speech recognition failed, please try again later`

### Currently Connected Message Channels

- `Telegram`: supports receiving `voice` / `audio` and returning real voice
- `WeCom application mode` (`WECHAT_MODE=app`): supports receiving voice, transcribing voice and returning real voice
- `Slack`, `Discord`, `QQ`, `VoceChat`, `SynologyChat`: support downloading audio attachments then transcribing; current default replies remain mainly text
- `WeCom robot mode` (`WECHAT_MODE=bot`): currently recognizes "received as voice message", but code does not automatically download and transcribe that voice; for complete voice interaction, switching to application mode is recommended

> `Recognition Language` corresponds to `AUDIO_INPUT_LANGUAGE`, only giving the model a language hint in the speech transcription stage, for example `zh`, `en`. It does not limit what language the intelligent assistant finally replies in, and is not a WEB interface language setting.
{.is-info}

## Example: Configuring Audio Capability with SiliconFlow

SiliconFlow provides an OpenAI-compatible interface, so in MoviePilot connect as the `OpenAI` provider. Below uses model names that appeared in SiliconFlow official documentation as examples:

- Conversation model: `deepseek-ai/DeepSeek-V3`
- Audio transcription model: `FunAudioLLM/SenseVoiceSmall`
- Speech synthesis model: `FunAudioLLM/CosyVoice2-0.5B`
- Voice timbre: `FunAudioLLM/CosyVoice2-0.5B:alex`

### Fill in on the Web Like This

| WEB field | Example value | Explanation |
| --- | --- | --- |
| `LLM Provider` | `OpenAI` | SiliconFlow connects through the OpenAI-compatible interface |
| `LLM Base URL` | `https://api.siliconflow.cn/v1` | Note keeping trailing `/v1` |
| `LLM API Key` | `sk-your-SiliconFlow-key` | Obtain from the SiliconFlow console |
| `LLM Model Name` | `deepseek-ai/DeepSeek-V3` | Intelligent assistant main conversation model |
| `Audio Input Support` | `On` | Expands and enables audio transcription related settings |
| `Audio Input Provider` | `OpenAI` | SiliconFlow connects through the OpenAI audio-compatible interface |
| `Audio Input API Key` | `sk-your-SiliconFlow-key` | Audio input Key stored independently, needs explicit filling |
| `Audio Input Base URL` | `https://api.siliconflow.cn/v1` | Explicit filling also recommended with the same provider as LLM |
| `Audio Input Model` | `FunAudioLLM/SenseVoiceSmall` | Converts voice to text |
| `Audio Output Support` | `On` | Enable when voice replies are needed |
| `Audio Output Provider` | `OpenAI` | SiliconFlow connects through the OpenAI audio-compatible interface |
| `Audio Output API Key` | `sk-your-SiliconFlow-key` | Voice output Key stored independently, needs explicit filling |
| `Audio Output Base URL` | `https://api.siliconflow.cn/v1` | Explicit filling also recommended with the same provider as LLM |
| `Audio Output Model` | `FunAudioLLM/CosyVoice2-0.5B` | Converts text replies to voice |
| `Voice Timbre` | `FunAudioLLM/CosyVoice2-0.5B:alex` | Uses a system preset timbre example from SiliconFlow documentation |
| `Recognition Language` | `zh` | Chinese voice can use `zh`; English can change to `en` |
| `Voice Reply With Text` | Enable as needed | Enable when hoping to receive audio and text simultaneously |

If you maintain configuration through environment variables or deployment platform variables, write directly:

```env
AI_AGENT_ENABLE=true
LLM_PROVIDER=openai
LLM_BASE_URL=https://api.siliconflow.cn/v1
LLM_API_KEY=<redacted>
LLM_MODEL=deepseek-ai/DeepSeek-V3

LLM_SUPPORT_AUDIO_INPUT=true
AUDIO_INPUT_PROVIDER=openai
AUDIO_INPUT_API_KEY=<redacted>
AUDIO_INPUT_BASE_URL=https://api.siliconflow.cn/v1
AUDIO_INPUT_MODEL=FunAudioLLM/SenseVoiceSmall
AUDIO_INPUT_LANGUAGE=zh

LLM_SUPPORT_AUDIO_OUTPUT=true
AUDIO_OUTPUT_PROVIDER=openai
AUDIO_OUTPUT_API_KEY=<redacted>
AUDIO_OUTPUT_BASE_URL=https://api.siliconflow.cn/v1
AUDIO_OUTPUT_MODEL=FunAudioLLM/CosyVoice2-0.5B
AUDIO_OUTPUT_VOICE=FunAudioLLM/CosyVoice2-0.5B:alex
AUDIO_OUTPUT_INCLUDE_TEXT=true
```

> Audio input and voice output Keys and base addresses are all independent of LLM. Using the same service can fill the same values, but do not only fill `LLM_API_KEY` / `LLM_BASE_URL` and leave audio fields empty.
{.is-info}

> SiliconFlow model availability may adjust; if example models are later removed or you want different effects, follow its [Model Square](https://cloud.siliconflow.cn/models), [Speech-to-Text Documentation](https://docs.siliconflow.cn/cn/api-reference/audio/create-audio-transcriptions) and [Text-to-Speech Documentation](https://docs.siliconflow.cn/cn/userguide/capabilities/text-to-speech).
{.is-info}

# Usage Entry Points

## WEB: AI Smart Recommendations on Search Pages

When `AI_RECOMMEND_ENABLED` is on, resource search results pages can run smart recommendations based on current results.

Current behavior characteristics:

- Recommendations second-sort/filter based on current search results and do not replace original search
- When switching between `AI Recommendation Results` and `Original Results`, existing filter conditions save and restore automatically
- While searching, pages prefer presenting streaming progress and result previews, avoiding whole-page blank waiting

## WEB: Intelligent Assistant Organizing in History

In `History -> Organizing History`, a record menu provides the `Intelligent Assistant Organizing` operation.

It suits handling:

- Wrongly recognized records hard to manually correct
- Organizing records with complex failure causes needing context judgment
- Scenarios hoping the intelligent assistant combines system tools to re-analyze and execute organizing

Execution outputs real-time scrolling progress text through `SSE`, rather than fabricating fixed percentages. After tasks complete, lists refresh automatically.

> `Intelligent Assistant Organizing` is an independent interface, not equivalent to the traditional `/redo` text command.
{.is-success}

## CLI: moviepilot agent

In local CLI mode, requests can be sent directly to the intelligent assistant:

```shell
moviepilot agent Help me analyze the most recent search failure cause
moviepilot agent --user-id admin Help me check current downloader configuration
moviepilot agent --session cli-debug-1 Help me see why organizing is not automatic
```

Suitable for:

- Quickly checking current configuration
- Letting the intelligent assistant analyze log, subscription, downloader, organizing and other problems
- One temporary conversation with a local instance without entering the WEB interface

For more command notes refer to [Local CLI](/en/cli).

## Message Channels: Remote Interaction

After completing corresponding notification channel configuration, the intelligent assistant can also participate in interaction through message entry points. Common scenarios include:

- Sending text for the intelligent assistant to analyze problems
- Sending `/skills` to browse installed skills and the skill market, directly completing install, delete, search, refresh and other operations
- Sending images or files in attachment-capable channels for the intelligent assistant to process with attachment content
- Sending voice in voice-capable channels, automatically transcribing to text then continuing conversation

For message channel connection itself refer to [Notifications](/en/notification).

# Assistant Avatar

The intelligent assistant at the page bottom right defaults to a built-in robot. After installing avatar-providing plugins, it can change to other characters, for example full-screen characters that can walk in the page. Changing avatars only changes appearance; intelligent assistant conversation, model and tools are unaffected.

## Where to Change

1. Click the intelligent assistant at the page bottom right to open the assistant panel.
2. Click the `Change Avatar` icon button at the panel top (this name shows on mouse hover).
3. Choose an avatar in the panel; after choosing, click the `Back to Conversation` button or click `Change Avatar` again to return to chat.

Choices take effect immediately without page refresh. Avatars save per account; each user can choose favorites.

Selectable items have three types.

| Option | Effect |
| --- | --- |
| `Follow System Default` | Uses the default avatar set by administrators, automatically following when administrators later change the default avatar. The option shows which avatar the current default is |
| `Built-in Robot` | Fixed to MoviePilot's own robot, not following administrator default setting changes |
| Plugin-provided avatars | Shows avatar name and which plugin it comes from, noting `Full-Screen Character` or `Entry Appearance` |

Users who have never chosen separately are all on `Follow System Default`.

After choosing a plugin avatar, the assistant panel top, empty conversation page and avatars beside each reply all change to that avatar's image, and the panel title also shows the avatar name. Choosing back to the built-in robot restores `Intelligent Assistant`.

## Administrators Setting Default Avatars

Administrators change `Default Assistant Avatar` in `Settings -> System -> Basic Settings -> Intelligent Assistant Configuration` and click `Save` at the page bottom to take effect. The dropdown contains `Built-in Robot` and avatars provided by all enabled plugins.

Default avatars only affect users who chose `Follow System Default`; users who explicitly chose other avatars or `Built-in Robot` are unaffected.

> `Default Assistant Avatar` only shows when `Enable Intelligent Assistant` is on and `Hide Global Entry` is off.
{.is-info}

## Getting More Avatars

Avatars are provided by plugins. Taking the `AgentPets` (assistant avatar) plugin as an example, it is in plugin repository [InfinityPacer/MoviePilot-Plugins](https://github.com/InfinityPacer/MoviePilot-Plugins/tree/main/plugins.v3/agentpets), already in the public plugin repository list on the [Plugins](/en/plugin) page. After adding the repository to the plugin market, install and enable the `Assistant Avatar` plugin, and avatars it provides appear in `Change Avatar`.

Plugin avatars divide into two types.

- **Entry appearance** only replaces the character in the bottom-right button; dragging, edge-snapping and click-to-open assistant work the same as the built-in robot.
- **Full-screen characters** can move across the whole page. Hold the character to drag it to another position; single-click the character to open the intelligent assistant. Clicking other blank page areas is not blocked by the character; normal page operations work.

## When Avatars Are Not Visible

- `Hide Global Entry` is enabled in system settings. Then the page bottom right shows no intelligent assistant and no avatars; message channel and background intelligent assistant features are unaffected.
- Chosen plugin avatars failing to load, loading too slowly or running wrong automatically return to the built-in robot without prompts. The same applies when avatar-providing plugins are disabled or uninstalled. Check whether plugins are enabled and need updating, then choose that avatar again.

# You Can Say It Like This

The following expressions usually make it easier for the intelligent assistant to directly work than "help me take a look":

- `Help me check whether current downloader configuration has obvious problems`
- `Search The Last of Us season 2 resources, preferring free and 1080p`
- `See whether Severance is subscribed; if not, add it for me`
- `Help me analyze the most recent organizing failure; if self-fixable, retry directly`
- `List the 20 most recent failed organizing records`
- `Check HDC site connectivity`
- `See what movies recently entered the library in Plex`
- `List all current plugin commands and tell me which command does check-in`
- `I sent you a log file; help me locate why organizing is not automatic`
- `I sent you a screenshot; help me judge whether this site's login expired`

# Common Scenarios

## 1. Completing AI Configuration During First Installation

Filling model, key and image capability switches directly in the initialization wizard is recommended, avoiding later scattered supplementary configuration across many settings pages.

## 2. Too Many Search Results, Hoping for Second Filtering

First complete normal search, then use `AI Smart Recommendations` to further filter and sort current results.

## 3. An Organizing Record Repeatedly Fails

In `History`, prefer trying `Intelligent Assistant Organizing`. If you know media IDs or correct types better, traditional manual re-organizing or `/redo` can still be used.

## 4. Model Does Not Support Multimodal

Turn off `LLM_SUPPORT_IMAGE_INPUT`. Images still save as local attachments and hand to the intelligent assistant by file path, without the whole message becoming invalid because the model does not support image input.

# Related Documentation

- [Installation Guide](/en/install)
- [Local CLI](/en/cli)
- [Configuration Reference](/en/configuration)
- [MCP](/en/mcp)
- [Search](/en/search)
- [File Organizing](/en/reorganize)
- [Notifications](/en/notification)
