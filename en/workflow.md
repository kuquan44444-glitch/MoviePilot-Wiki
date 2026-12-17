---
title: Workflows
description: Combining media, resource, download, file and notification actions and configuring triggers
published: 1
date: 2026-12-17T11:20:00.000Z
tags: Workflows, Automation, English
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# When to Use Workflows

Workflows combine multiple existing capabilities through connections, suitable for periodically organizing a specified directory, reading RSS then filtering resources, creating subscriptions from media charts, and sending notifications after completion.

If you only need normal movie following, prefer [Subscriptions](/en/subscribe); if you only need organizing after downloads complete, first configure [directory monitoring](/en/directories). Workflows suit scenarios with a clear combination need.

# Triggers

Create a workflow on the `Workflows` page, choosing a name and trigger method:

| Method | Usage | Notes |
| --- | --- | --- |
| Manual | Run actively by the user after saving | Recommended for first-time setup |
| Scheduled | Fill in a five-field Cron expression | Check the instance time zone and avoid running too frequently |
| Event | Choose event type and filter conditions | First confirm the event's actual source and fields |

For example `0 3 * * *` means daily 03:00 and `0 */6 * * *` means on the hour every six hours, both interpreted in the configured instance time zone. A scheduled trigger does not mean downstream external services guarantee completion at that time.

# Recognizing Actions and Data

| Action | Main use |
| --- | --- |
| Get media data | Get media candidates from supported recommendation, chart or discovery sources |
| Filter media data | Narrow media scope by type, year, rating, etc. |
| Search site resources | Search resources in specified sites, optionally matching media |
| Get RSS resources | Read an RSS address, with configurable timeout, proxy and media matching |
| Filter resources | Apply quality, specification, size, include/exclude words or rule groups |
| Add subscription | Add media candidates to subscriptions |
| Add download | Hand resources to a specified downloader, with options such as only filling missing episodes |
| Get download tasks | Read download tasks, waiting or polling as needed |
| Scan directory | List files in specified storage and directory |
| Organize files | Process files by directory and organizing configuration |
| Scrape file information | Add media metadata for files |
| Send message | Send results to selected notification channels and users |
| Call plugin | Use workflow actions and parameters explicitly provided by plugins |
| Send event | Send a specified event to the host |
| Note | Add explanations to the workflow |

Connections indicate not only order but also what data downstream can obtain. Media lists, site resources, download tasks and file lists are not the same data type; do not just connect similarly named actions together.

# Example One: Manually Organize a Test Directory

1. In file management prepare a directory with only a few samples, and first verify manual organizing succeeds.
2. Create a **manually triggered** workflow.
3. Add "Scan Directory" and choose the storage and test directory.
4. Connect "Organize Files" and check source and organizing behavior by the interface options.
5. Optionally connect "Send Message" and choose a verified notification channel.
6. Save and run manually; check each action's result, organizing history and actual files.

After confirming paths and rules are correct, copy the workflow to expand scope or change to scheduled triggering. Do not scan a whole storage root directory in the first round.

# Example Two: Filter RSS Then Download

Combine **Get RSS Resources → Filter Resources → Add Download**, adding notifications when needed.

- RSS links may contain personal Passkeys; store them as credentials and do not share publicly.
- If later steps depend on media identity, enable and verify recognition matching, and check how unrecognized resources are handled.
- Check downloader, save directory and filter rules separately first.
- "Add Download" succeeding means the request was accepted; download completion and organizing need separate records checked.

# Sharing and Reuse

The workflow page provides entry points to browse and reuse shared workflows. After reuse, first check all sites, downloaders, storage, directories, plugins, notification recipients and Cron settings, then test manually.

Names and paths in someone else's environment do not necessarily exist on this machine. Before sharing externally, remove RSS URLs carrying identity information, internal network addresses, Tokens and other credentials.

# Troubleshooting Failed Runs

| Symptom | Troubleshooting direction |
| --- | --- |
| Not triggered | Whether enabled, trigger type, Cron/time zone, event conditions, safe mode |
| An action has no data | Upstream output type, filter conditions, actual storage or site results |
| Download or organizing failed | See business logs and corresponding history, not only workflow status |
| Always waiting | Loop conditions, external service status, timeout and running tasks |
| Plugin call failed | Whether the plugin is installed and enabled, and action ID and parameters are still supported |

Retrying may resend downloads, send notifications or modify files, so first confirm the previous round's actual results. V3 execution status keeps node progress and results, but do not assume from it that all external side effects can be undone.

For development extensions see [Plugin Workflow Topics](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/faq/13-integrate-workflow.md).
