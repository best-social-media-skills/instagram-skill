# Instagram skill

An Agent Skill that helps your AI agent write Instagram posts, Reels, carousels and Stories. It checks each one on your computer, shows you a preview, and publishes, schedules or queues it through SocialAPI once you say yes.

Not affiliated with, endorsed by, or sponsored by Meta. Instagram is a trademark of Meta.

## What it does

| Capability | A request you might type |
| --- | --- |
| Write a caption: the news in the first 125 characters, one call to action, at most 5 hashtags | "Write our Instagram caption for the new rye sourdough, out tomorrow at 7am." |
| Check a feed image, a Reel, a carousel or a Story against Instagram's limits on your computer, with no network | "Check post.json for Instagram before I send it." |
| Preview the post on a phone, with the fold and each count against its limit | "Show me what people see before they tap more." |
| Explain why a post was refused or failed, and what to do | "My Reel says `platform.instagram.container_failed`. What now?" |
| Publish now, after you confirm | "Post this photo to our Instagram now." |
| Schedule a post for a time in your timezone, with a cover and a first comment if you want them | "Schedule this Reel for Friday at 6pm Paris time, and put the booking link in the first comment." |
| Add a post to your Queue, so it takes the next free Slot | "Add this carousel to our Instagram Queue." |
| Save a draft | "Save this post as a draft, I'll finish it later." |
| Check whether a post went out | "Did yesterday's Instagram post publish?" |

The first four work without a SocialAPI account. The others need one: see [What needs a SocialAPI account](#what-needs-a-socialapi-account).

The skill publishes. It does not answer comments or DMs, and it does not report on results.

## Requirements

- An AI agent that reads Agent Skills (`SKILL.md` files). The agents with install steps below all do.
- Node.js 22 or later, to run the two local scripts. Check with `node --version`.
- Optional: `ffprobe` from FFmpeg on your `PATH`. With it, the check also reads a local video's length. Without it, that check is skipped and the result says so.
- Optional: a SocialAPI account, to upload media, publish, schedule or queue. The Free plan is enough to start.
- To publish: an Instagram Business or Creator account. A personal account cannot connect.
- JPEG images. Instagram takes no PNG, and SocialAPI does not convert files.

## Install

The skill lives in this repository, `best-social-media-skills/instagram-skill`. Each release on the [releases page](https://github.com/best-social-media-skills/instagram-skill/releases) also has a zip, `instagram-skill-<version>.zip`, that holds the skill folder.

The Claude Code, Codex, Gemini CLI, Antigravity, Cursor and Copilot CLI plugins also add the SocialAPI MCP server, `https://api.social-api.ai/mcp`. The `skills` CLI, the zip and a manual copy add the skill only: follow [Connect SocialAPI](#connect-socialapi) to give it a way to publish.

### Any agent, with the `skills` CLI

```sh
npx skills add best-social-media-skills/instagram-skill
```

It asks which agents to install for. Pass `-a claude-code`, `-a codex`, `-a cursor` (and so on) to choose them yourself, and `-g` to install for your user instead of the current project. `npx skills add best-social-media-skills/instagram-skill --list` shows what it would install.

### Claude Code

In a Claude Code session:

```text
/plugin marketplace add best-social-media-skills/instagram-skill
/plugin install instagram-skill@instagram-skill
```

From a terminal, the same two steps:

```sh
claude plugin marketplace add best-social-media-skills/instagram-skill
claude plugin install instagram-skill@instagram-skill
```

### Codex

```sh
codex plugin marketplace add best-social-media-skills/instagram-skill
```

Then start `codex`, type `/plugins`, pick `instagram-skill` and install it.

### Gemini CLI

```sh
gemini extensions install https://github.com/best-social-media-skills/instagram-skill
```

### Antigravity

```sh
agy plugin install https://github.com/best-social-media-skills/instagram-skill
```

### Cursor

```sh
git clone https://github.com/best-social-media-skills/instagram-skill ~/.cursor/plugins/local/instagram-skill
```

Then run **Developer: Reload Window** from the Command Palette. To install the skill alone, use `npx skills add best-social-media-skills/instagram-skill -a cursor`.

### GitHub Copilot

Copilot CLI:

```sh
copilot plugin install best-social-media-skills/instagram-skill
```

With the GitHub CLI, for Copilot or another agent:

```sh
gh skill install best-social-media-skills/instagram-skill instagram-skill
```

VS Code finds the skill in any of the folders listed under [Copy it by hand](#copy-it-by-hand).

### Claude.ai

1. Turn on code execution: **Settings**, then **Capabilities**. On a Team or Enterprise plan an owner may need to allow skills first.
2. Download `instagram-skill-<version>.zip` from the [releases page](https://github.com/best-social-media-skills/instagram-skill/releases). Do not unzip it.
3. Open **Plugins** ([claude.ai/plugins](https://claude.ai/plugins)), choose **Add**, then **Upload plugin**, and pick the zip. If your account shows **Customize**, then **Skills** instead, choose **+**, then **Upload a skill**.

Claude.ai runs the scripts in its own sandbox. It cannot reach files on your computer, so attach the photos and videos to the conversation.

### Copy it by hand

Copy the folder `skills/instagram-skill` into a skills folder your agent reads:

| Folder | Read by |
| --- | --- |
| `.agents/skills/` in a project | Codex, Gemini CLI, Antigravity, Cursor, GitHub Copilot, VS Code |
| `.claude/skills/` in a project | Claude Code, GitHub Copilot, VS Code |
| `~/.agents/skills/` for your user | Codex, Gemini CLI, Cursor, GitHub Copilot, VS Code |
| `~/.claude/skills/` for your user | Claude Code, VS Code |

```sh
git clone https://github.com/best-social-media-skills/instagram-skill
mkdir -p .agents/skills
cp -r instagram-skill/skills/instagram-skill .agents/skills/
```

On Windows PowerShell, the last two lines are:

```powershell
New-Item -ItemType Directory -Force .agents\skills
Copy-Item -Recurse instagram-skill\skills\instagram-skill .agents\skills\
```

## Quick start

This first post goes from a draft to published. It needs a SocialAPI account with your Instagram account connected ([Connect SocialAPI](#connect-socialapi)). Steps 1 to 3 work without one.

1. Put the photo in your project folder and type:

   > Write the Instagram post about our new rye sourdough, out tomorrow at 7am. Use photos/rye.jpg.

   The agent writes a post file, such as `rye-post.json`, with the caption, the photo and the format (`content_type`, here `feed`). It asks what it still needs: which Instagram account, and whether the post goes out now, at a set time, through your Queue, or stays a draft.

2. The agent runs the local check and tells you the result. It reports a caption over 2,200 characters, a missing `content_type` or a photo that is not a JPEG. The agent fixes the problem, tells you, and checks again.

3. The agent writes `rye-post.preview.html` beside the post file and gives you its path. Open it in a browser: you see the post on a phone, the caption cut where Instagram folds it behind "more" (about 125 characters), the photo in a 4:5 frame, and each count next to its limit.

4. When the preview looks right, type:

   > Looks good. Post it now.

   The agent uploads the photo to SocialAPI, puts the returned media id in the post file, checks it again, and runs SocialAPI's own validation. Nothing is published yet.

5. The agent shows you the exact caption, the photo, the account and "now", and asks one question: publish this, yes or no. Type:

   > Yes.

   Any change after this point, even one word of the caption, brings the same question back.

6. The agent publishes the post, then reads its status until it is `published` or `failed`. You get the status and the link to the post on Instagram. SocialAPI cannot change a published caption, so correct a typo in the Instagram app: the three dots above the post, then **Edit**.

To schedule instead, ask "Schedule it for Friday at 6pm Paris time": at step 5 you see the time in your timezone and in UTC. To use your Queue, ask "Add it to our Queue": you see when the next free Slot is.

## What needs a SocialAPI account

| Without an account | With a SocialAPI account |
| --- | --- |
| Writing and editing the caption | Uploading local photos and videos |
| Checking the post on your computer (`validate.mjs`) | SocialAPI's own validation of the post |
| The phone preview (`preview.mjs`) | Publishing now, scheduling, or adding to a Queue |
| Advice on Instagram formats and limits | Checking whether a post went out, with its link |

On the Free plan, as the [plans page](https://docs.social-api.ai/guides/plans) gives it:

| Allowance | Free plan |
| --- | --- |
| Brands | 2 |
| Posts per billing period (on the Free plan, a month that starts on the day your SocialAPI account was created) | 10 |
| Interactions (replies and DMs) per billing period | 50 |
| Media storage | 100 MB |

Publishing, scheduling or queueing a post uses one post credit, whatever the number of accounts it goes to. A draft and SocialAPI's validation use none. Paid plans have no post limit. Check current prices and allowances on the [plans page](https://docs.social-api.ai/guides/plans).

## Connect SocialAPI

1. Sign up at [app.social-api.ai](https://app.social-api.ai). The Free plan needs no payment.
2. Connect your Instagram Business or Creator account in the dashboard. Or, once step 3 is done, ask your agent to "connect my Instagram account to SocialAPI": it gives you a link, you sign in to Instagram and approve, and the account connects.
3. Give your agent a way to reach SocialAPI, in one of two ways:
   - The MCP server. The plugins above add it for you. Otherwise add `https://api.social-api.ai/mcp` (Streamable HTTP) to your agent. In Claude Code:

     ```sh
     claude mcp add socialapi --transport http https://api.social-api.ai/mcp
     ```

     The first time a tool runs, your agent opens a SocialAPI sign-in page. You need no API key. Steps for each agent are in the [MCP server docs](https://docs.social-api.ai/integrations/overview).
   - `socialapi-cli`, when your agent has a shell and Node.js. Sign in once:

     ```sh
     npx -y socialapi-cli login
     ```

     Or create an API key in the dashboard (**API Keys**, then **Create API Key**) and set it as `SOCIALAPI_API_KEY` in your environment:

     ```sh
     export SOCIALAPI_API_KEY="your key"
     ```

     On Windows PowerShell: `setx SOCIALAPI_API_KEY "your key"`, then open a new terminal. The dashboard shows a key once. It starts with `sapi_key_`.

With the MCP server the agent uses it first. Without it, it uses `socialapi-cli`. With neither, it gives you these steps and stops before anything leaves your computer.

## Limits

The skill checks a post against these limits before anything is sent. They are SocialAPI's limits for Instagram, plus Instagram's own rules for each format and field, the image ratios and the caption fold, which is an estimate. Limits change, so when this table and SocialAPI's validation disagree, SocialAPI's validation decides.

Three limits are not in the check:

- Hashtags: the check accepts 30, but Instagram [announced in December 2025](https://www.socialmediatoday.com/news/instagram-implements-new-limits-on-hashtag-use/808309/) that it is lowering the limit to 5 for each caption. The agent writes at most 5.
- Story videos: 3 to 60 seconds and at most 100 MB. The table gives the limits of a Reel.
- Pace: SocialAPI publishes at most 25 posts an hour and 45 in 24 hours to one Instagram account.

<!-- limits:start -->

| Limit | Value |
| --- | --- |
| Longest text | 2,200 |
| Text length counted in | characters |
| Most hashtags | 30 |
| Most mentions | 20 |
| Image types | `image/jpeg` |
| Largest image | 8 MiB (8,388,608 bytes) |
| Video types | `video/mp4`, `video/quicktime` |
| Largest video | 300 MiB (314,572,800 bytes) |
| Shortest video | 3 seconds |
| Longest video | 900 seconds |
| Carousels | Yes |
| Fewest carousel items | 2 |
| Most carousel items | 10 |
| Videos in a carousel | Yes |
| Carousel takes images only | No |
| Carousel takes photos only | No |
| Scheduled posts | Yes |
| Scheduling mode | `server_side` |
| Other media beside a `platform_attachment_id` | No |
| Media already on the platform (platform_attachment_id) | Yes |
| Caption characters shown before "more" | 125 |
| Crop aspect ratio | 0.8 |
| Format `feed` | When `platform_data.content_type` is `feed`. Media: exactly 1 image. Crop aspect ratio 0.8. Min aspect ratio 0.8. Max aspect ratio 1.91 |
| Format `reel` | When `platform_data.content_type` is `reel`. Media: exactly 1 video. Crop aspect ratio 0.5625 |
| Format `carousel` | When `platform_data.content_type` is `carousel`. Media: 2 to 10 media items. Crop aspect ratio 1. Min aspect ratio 0.8. Max aspect ratio 1.91 |
| Format `stories` | When `platform_data.content_type` is `stories`. Media: exactly 1 media item. Crop aspect ratio 0.5625 |
| Field `text` | When the format is `stories`: ignored |
| Field `first_comment` | Type string. When the format is `stories`: ignored |
| Field `platform_data.content_type` | Required, type string, one of `feed`, `reel`, `carousel`, `stories` |
| Field `platform_data.alt_text` | Type string, at most 1,000 characters. When the format is `reel` or `stories`: ignored |
| Field `platform_data.location_id` | Type string, only when the format is `feed` or `reel` or `carousel` |
| Field `platform_data.collaborators` | Type string or array, at most 3 items. When the format is `stories`: ignored |
| Field `platform_data.user_tags` | Type array, only when the format is `feed` or `reel`. When the format is `stories`: ignored |
| Field `platform_data.is_ai_generated` | Type boolean |
| Field `platform_data.share_to_feed` | Type boolean. When the format is `feed` or `carousel` or `stories`: ignored |
| Field `platform_data.cover_url` | Type string. When the format is `feed` or `carousel` or `stories`: ignored |
| Field `platform_data.thumb_offset` | Type integer. When the format is `feed` or `carousel` or `stories`: ignored |
| Field `platform_data.video_cover_timestamp_ms` | Type integer. When the format is `feed` or `carousel` or `stories`: ignored |
| Field `platform_data.audio_name` | Type string. When the format is `feed` or `carousel` or `stories`: ignored |
| Field `platform_data.trial_params` | When the format is `feed` or `carousel` or `stories`: ignored |
| Field `platform_data.is_paid_partnership` | Type boolean. When the format is `stories`: ignored |
| Field `platform_data.branded_content_sponsor_ids` | Type array, at most 2 items. When the format is `stories`: ignored |

From SocialAPI's `GET /v1/posts/validate`, read on 2026-12-13.

<!-- limits:end -->

## Commands

The agent runs these for you. You can run them yourself from the repository folder; replace `skills/instagram-skill` with the folder you installed. Both work offline and from any working directory.

### `validate.mjs`

```sh
node skills/instagram-skill/scripts/validate.mjs <post.json> [--constraints <file>]
```

Checks a post file against `references/constraints.json`, or against the file given with `--constraints`. Try it on an example:

```sh
node skills/instagram-skill/scripts/validate.mjs examples/posts/invalid/text_too_long.json
```

It prints one JSON document:

```json
{
  "ok": false,
  "platform": "instagram",
  "issues": [
    {
      "code": "text_too_long",
      "severity": "error",
      "field": "text",
      "message": "Text is 2211 characters, over the limit of 2200.",
      "limit": 2200,
      "actual": 2211
    }
  ]
}
```

The check covers the text, the media, the time, `first_comment` and `platform_data`. Instagram takes no `title` and no `visibility`, so either one gives a warning. Instagram's own fields may sit on the post under `platform_data.instagram`, or flat in a target's `platform_data`, whose value wins.

Each issue has a `code`, a `severity` (`error` or `warning`), the `field` it concerns, a `message`, and `limit` and `actual` when a number applies. Warnings never block a post.

| Exit code | Meaning |
| --- | --- |
| 0 | No error. There may be warnings. |
| 1 | At least one error. |
| 2 | Wrong usage, or a file that cannot be read or is not JSON. The message is on stderr. |

### `preview.mjs`

```sh
node skills/instagram-skill/scripts/preview.mjs <post.json> [--out <file.html>] [--constraints <file>]
```

Writes one self-contained HTML file: the post on a phone with its format, the caption fold, each count against its limit, each photo or video in the frame of its format, and every issue `validate.mjs` finds. Without `--out`, the file goes beside the post file as `<name>.preview.html`. It prints:

```json
{
  "ok": true,
  "file": "/tmp/posts/reel.preview.html"
}
```

`file` is the absolute path. `ok` is `false` when the post has an error. The exit codes are the same as `validate.mjs`.

## Examples

`examples/posts/` holds post files in the shape SocialAPI takes. Replace `acc_YOUR_ACCOUNT_ID` with your account id before you send one.

| File | What it shows |
| --- | --- |
| [valid/feed-image.json](examples/posts/valid/feed-image.json) | One photo with a caption, two hashtags and `alt_text` |
| [valid/reel.json](examples/posts/valid/reel.json) | A Reel with a cover, a collaborator and a first comment |
| [valid/carousel.json](examples/posts/valid/carousel.json) | A carousel of two photos and a video |
| [valid/story.json](examples/posts/valid/story.json) | A Story with no text, its `content_type` set on the target |
| [valid/reel-scheduled.json](examples/posts/valid/reel-scheduled.json) | A Reel scheduled with `scheduled_at` and its UTC offset, its cover taken from the video |
| [valid/feed-image-queue.json](examples/posts/valid/feed-image-queue.json) | A photo added to the default Queue with `queue_id` |

The `media_id` values in the valid files are placeholders too. Use the id SocialAPI returns for your upload.

Each file in `examples/posts/invalid/` breaks one rule, and its name is the `code` that `validate.mjs` reports: `text_required`, `text_too_long`, `too_many_hashtags`, `too_many_mentions`, `media_not_found`, `media_type_unsupported`, `mixed_media`, `carousel_too_many_items`, `media_count`, `media_kind`, `field_required` (no `content_type`), `field_type`, `field_value_not_allowed`, `field_too_long`, `field_too_many_items`, `field_not_allowed`, `queue_conflict`, `scheduled_at_invalid` and `scheduled_at_past`.

## Safety and privacy

- Nothing is published, scheduled or added to a Queue before you approve the exact text, media, account and time. A change after your yes needs a new yes. Drafts and checks need none.
- What leaves your computer at each step:
  - Writing, `validate.mjs` and `preview.mjs`: nothing. The scripts make no network request. When you open the preview, your browser loads any photo or video the post links to by `https` URL.
  - Uploading media: each local file you use goes to SocialAPI.
  - SocialAPI's validation: the post's text, media references and account ids go to SocialAPI. Nothing is published.
  - Publishing, scheduling or queueing: SocialAPI sends the post to Instagram at the time you approved.
  - Checking the status: the post id goes to SocialAPI.
- Your agent sees the files and requests you give it, as with any other task.
- The MCP server signs you in through SocialAPI and needs no key. With `socialapi-cli`, keep the key in `SOCIALAPI_API_KEY` or the CLI's login. Do not put it in a post file, a project file or a commit. The agent never prints or stores a key. If you paste a key into a chat, revoke it in the dashboard and create a new one.
- SocialAPI's privacy policy: [social-api.ai/privacy](https://social-api.ai/privacy).

## Troubleshooting

| What you see | What to do |
| --- | --- |
| `node: command not found`, or a syntax error from a script | Install Node.js 22 or later and open a new terminal. |
| Exit code 2 and `cannot read post file` | The path is wrong, or the file is not JSON. A relative path is read from your working directory. |
| Warning `media_local_file` | Normal while drafting. The file must be uploaded before publishing: the agent does it, or asks you for a public `https` link. |
| Warning `video_duration_unchecked` | Install FFmpeg so `ffprobe` is on your `PATH`, or let SocialAPI's validation check the video. |
| Error `text_too_long`, `too_many_hashtags` or `too_many_mentions` | Shorten the caption or drop hashtags. `limit` and `actual` give the numbers. |
| Error `field_required` for `content_type` | Set `platform_data.instagram.content_type` to `feed`, `reel`, `carousel` or `stories`. |
| Error `media_type_unsupported` | Instagram takes JPEG photos and MP4 or MOV videos. Convert a PNG, WebP or HEIC photo to JPEG. |
| Error `media_count` or `media_kind` | The format takes another number or kind of media. The message names the format and what it takes. |
| An error that starts with `field_` | The message names the field and what it may hold. The [limits table](#limits) lists every field. |
| Warning `field_ignored` or `field_unknown` | Instagram does not use that field. Remove it, or correct its name. |
| Warning `format_unknown` | Set `content_type`: it tells the check which format the post is. |
| Error `scheduled_at_invalid` or `scheduled_at_past` | Give a future time with its UTC offset, such as `2030-04-02T09:00:00+02:00`. |
| Error `queue_conflict` | Choose one of publish now, a scheduled time, or the Queue. |
| `socialapi-cli` exits with code 2 and `no_credential` | Run `npx -y socialapi-cli login`, or set `SOCIALAPI_API_KEY`. |
| MCP tool calls fail with HTTP 401 | Remove the SocialAPI server from your agent and add it again to sign in again. |
| `429 validation.post_limit_exhausted` | Your plan's posts for this billing period are used up. They all come back when the next period starts. `period_end` in `GET /v1/usage` gives that time, or ask the agent for your usage. |
| The post stays `publishing` | Wait and ask for the status again. Do not post it a second time: it may already be live. |
| `platform.instagram.container_failed` | Instagram could not process the file, and gives no reason. Retry once. If it fails again, convert the video to MP4 with H.264 video and AAC audio. A retry uses one post credit. |
| `platform.instagram.auth` | Instagram access expired or was revoked. Reconnect the account in the SocialAPI dashboard. |
| `429 publishing.velocity_limit` | Too many posts to this account in an hour or a day. Wait, or schedule the post. |
| The first comment is missing | It can fail, for example because of a rate limit, and SocialAPI does not report it. The post stays published. Write the comment in the Instagram app. |
| The post reads `failed` for another reason | The reason is in the post's target error. Ask the agent what failed. |
| The agent ignores the skill | Name Instagram in your request. Check that the skill folder is in a folder your agent reads, then start a new session. |

Errors from SocialAPI are listed in the [errors reference](https://docs.social-api.ai/guides/errors).

## Compatibility

- The skill uses the Agent Skills format: one `SKILL.md` with its scripts and references. The agents in [Install](#install) read it.
- The scripts use Node.js built-ins only, with no package to install. Their tests run on Ubuntu and Windows with Node.js 22 on every change. macOS is not in that test run.
- The plugin manifests pass Claude Code's `claude plugin validate --strict`, and the `skills` CLI lists the skill.
- Claude.ai runs the scripts in its own sandbox. It reads attached files only.

## Update and uninstall

| Installed with | Update | Uninstall |
| --- | --- | --- |
| `skills` CLI | `npx skills update instagram-skill` | `npx skills remove instagram-skill` |
| Claude Code | `claude plugin update instagram-skill@instagram-skill` | `claude plugin uninstall instagram-skill@instagram-skill`, then `claude plugin marketplace remove instagram-skill` |
| Codex | `codex plugin marketplace upgrade instagram-skill` | Uninstall it in `/plugins`, then `codex plugin marketplace remove instagram-skill` |
| Gemini CLI | `gemini extensions update instagram-skill` | `gemini extensions uninstall instagram-skill` |
| Antigravity | Uninstall, then install again | `agy plugin uninstall instagram-skill` |
| Cursor | `git -C ~/.cursor/plugins/local/instagram-skill pull`, then reload the window | Delete `~/.cursor/plugins/local/instagram-skill` and reload the window |
| Copilot CLI | `copilot plugin update instagram-skill` | `copilot plugin uninstall instagram-skill` |
| GitHub CLI | `gh skill update instagram-skill` | Delete the skill folder it installed |
| Claude.ai | Upload the new zip | Remove it from **Plugins** (or **Skills**) |
| A copy by hand | Copy the new folder over the old one | Delete the folder |

What changed in each version is in [CHANGELOG.md](CHANGELOG.md).

## Support

- A problem with the skill or its scripts: open an issue on [GitHub](https://github.com/best-social-media-skills/instagram-skill/issues). Include the command, its output and your Node.js version, and never a key.
- A problem with your SocialAPI account, billing or publishing: [social-api.ai/contact](https://social-api.ai/contact). SocialAPI's documentation is at [docs.social-api.ai](https://docs.social-api.ai), and its status at [status.social-api.ai](https://status.social-api.ai).

## License

[MIT](LICENSE), copyright SocialAPI.
