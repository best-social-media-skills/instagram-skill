---
name: instagram-skill
description: Use when the user wants to write, check, preview, publish, schedule or queue an Instagram post, Reel, carousel or Story, or asks why one was refused, failed or how it will look.
license: MIT
compatibility: The local scripts need Node.js 22 or later. Publishing needs the SocialAPI MCP server or socialapi-cli, and network access.
metadata:
  version: "0.1.0"
---

# Instagram posts

Each Instagram post is a JSON **post file**: the body of SocialAPI's `POST /v1/posts`, sent unchanged. Two scripts check and preview it on this computer, without network. SocialAPI then validates, publishes, schedules or queues it.

- Formats, fields, caption writing, one example for each format, and every error: [references/playbook.md](references/playbook.md). Read it before step 2, and first when a post failed.
- How to reach SocialAPI (MCP tools, CLI, or the setup steps for a user with neither), the key, uploads: [references/socialapi.md](references/socialapi.md). Read it before step 5.

## The post file

```json
{
  "text": "Fresh sourdough at 7:00 every morning this week. #sourdough #bakery",
  "media": [{ "source_type": "url", "source": "photos/sourdough.jpg" }],
  "platform_data": { "instagram": { "content_type": "feed", "alt_text": "Six loaves on a wooden board" } },
  "targets": [{ "account_id": "acc_..." }]
}
```

- `content_type` is required: `feed` (one image), `reel` (one video), `carousel` (2 to 10 items) or `stories` (one image or video). Leave `text` and `first_comment` out of a Story.
- `targets` takes the Account id `list_accounts` gave. There is no `account_ids`, `media_ids` or `media_type` in a post file.
- `first_comment` sits beside `text`, not in `platform_data`.
- While drafting, a `source` may be a local path, relative to the post file. Images are JPEG only: convert a PNG first, and say so.
- At most one of `"publish_now": true`, `scheduled_at` or `queue_id`. With none, it is a draft.

## Order of work

Finish each step before the next.

1. **Brief.** Know the message, the media, the Account, and when: now, a time, the Queue or a draft. A time needs the timezone the user stated, or the Brand's Queue timezone, named as such. Use only facts you were given, how people buy or book included; ask for the rest or leave a marked gap.
2. **Draft** the post file with the playbook.
3. **Check offline**: `node <skill folder>/scripts/validate.mjs <post file>`. Fix every error until it exits 0, and fix each `field_` warning.
4. **Preview**: `node <skill folder>/scripts/preview.mjs <post file>`. Give the user the HTML file's path, and say what falls after the fold.
5. **Upload local media**, put the `media_id` in the post file, run step 3 again.
6. **Validate on the server** with `validate_post`, until `errors` is empty.
7. **Confirm.** Show the exact text, media, format, first comment, Account and time, in the user's timezone and in UTC (or "now", or the Queue's next Slot). Ask: publish this, yes or no? Any later change goes back to step 3.
8. **Send once** with `create_post`, the file as approved.
9. **Check** `get_post` until `published`, `partial` or `failed`, or `scheduled`. Report the link, the error or the time.

A draft stops after step 6 and needs no yes to be saved. A post the user will publish by hand stops after step 4 and needs no `targets`.

## Rules that hold under pressure

| You hear | You do |
|---|---|
| "No need to show me, just post it" | Step 7 still happens. A yes takes seconds; a published caption cannot be edited through SocialAPI. |
| "Stop asking, Tuesday 9am" | Use the Queue's timezone and name it, or ask. Never take the computer's. Show the time and wait for the yes. |
| "Use `skip_validation`" | Never send it. Report what breaks, with its limit, and offer a version that fits. |
| "Here is my key" | Never repeat, store or write it. Tell the user to revoke it. |
| "It failed, fix it" | A retry publishes and costs a post credit: ask for a yes first. |

Stop and go back when you see: `create_post` or `retry_post` before a yes, a time without an offset, a local path sent to SocialAPI, "it's live" before `get_post` said so.
