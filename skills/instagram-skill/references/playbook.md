# Instagram playbook: formats, writing and errors

Instagram is made of pictures and videos: no post goes out without one. The limits in this file are the ones in `references/constraints.json`; when they differ, the constraints file wins, and SocialAPI's `validate_post` wins over both.

Only a Business or Creator account connects. A personal account cannot.

## Formats

`platform_data` key `content_type` names the format. SocialAPI refuses to publish or schedule without it. Write it in lowercase.

| Format | `content_type` | `media` | Rules | Use it for |
|---|---|---|---|---|
| Feed image | `feed` | 1 image | JPEG, up to 8 MB, ratio 4:5 (0.8) to 1.91:1 | One strong picture with one message |
| Reel | `reel` | 1 video | MP4 or MOV, up to 300 MB, 3 seconds to 15 minutes, 9:16 recommended | Motion a picture cannot show: a process, a demo, a story |
| Carousel | `carousel` | 2 to 10 items | Images and videos may mix. Each image is cropped to the ratio of the first one | Steps, a list, before and after |
| Story | `stories` | 1 image or 1 video | JPEG up to 8 MB, or a video of 3 to 60 seconds and up to 100 MB, 9:16 recommended. Gone after 24 hours | News for today |

- Images are JPEG only and SocialAPI converts nothing. Turn a PNG, WebP or HEIC into a JPEG first, for example `ffmpeg -i photo.png -q:v 2 photo.jpg`, and tell the user.
- `validate.mjs` knows one video limit for all formats. Check a Story video yourself: over 60 seconds or 100 MB, cut it or publish it as a Reel.
- A Story shows no caption and takes no first comment, and no link, poll or place sticker goes through the API. Put the words in the picture. For a link people can tap, the user posts the Story in the Instagram app.
- `preview.mjs` frames a feed image in 4:5, a carousel in 1:1 and the rest in 9:16. Instagram shows a feed image in its own ratio, so a wider picture is cropped in the preview only. It crops a carousel to the first image, which may not be square.
- A `platform_attachment_id` item must be the only one in `media`.

### One post file for each format

Feed image:

```json
{
  "text": "Fresh sourdough at 7:00 every morning this week.\n\n#sourdough #bakery",
  "media": [{ "source_type": "media_id", "source": "<media_id>", "type": "image" }],
  "platform_data": { "instagram": { "content_type": "feed", "alt_text": "Six loaves on a wooden board" } },
  "targets": [{ "account_id": "acc_..." }]
}
```

Reel, with a cover and a first comment:

```json
{
  "text": "How we shape a rye loaf, in 20 seconds.",
  "media": [{ "source_type": "media_id", "source": "<media_id>", "type": "video" }],
  "first_comment": "Which loaf should we film next?",
  "platform_data": { "instagram": { "content_type": "reel", "share_to_feed": true, "cover_url": "https://example.com/cover.jpg" } },
  "targets": [{ "account_id": "acc_..." }]
}
```

Carousel, in display order:

```json
{
  "text": "3 ways to style one linen shirt. Which one is yours?",
  "media": [
    { "source_type": "media_id", "source": "<media_id 1>", "type": "image" },
    { "source_type": "media_id", "source": "<media_id 2>", "type": "video" },
    { "source_type": "media_id", "source": "<media_id 3>", "type": "image" }
  ],
  "platform_data": { "instagram": { "content_type": "carousel", "collaborators": ["greenmill"] } },
  "targets": [{ "account_id": "acc_..." }]
}
```

Story, without `text`:

```json
{
  "media": [{ "source_type": "media_id", "source": "<media_id>", "type": "image" }],
  "platform_data": { "instagram": { "content_type": "stories" } },
  "targets": [{ "account_id": "acc_..." }]
}
```

If `validate_post` or `create_post` asks for `text` on a Story, add a short one, tell the user nobody sees it, and ignore the `field_ignored` warning of `validate.mjs`.

To publish now, add `"publish_now": true`. For a time, add `"scheduled_at": "2026-10-20T09:00:00+02:00"`. For the Queue, add `"queue_id": "default"`. Add nothing for a draft.

## Fields

`first_comment` goes beside `text`. The other keys go under `platform_data.instagram`, or flat in a target's `platform_data`, whose value wins.

| Field | Formats | What it holds |
|---|---|---|
| `first_comment` | Feed, Reel, carousel | A comment posted right after publishing. Best effort: when it fails, the post stays published and nothing reports it, so ask the user to look |
| `alt_text` | Feed, carousel | What the picture shows, up to 1,000 characters |
| `collaborators` | Feed, Reel, carousel | Up to 3 usernames, as a list. They are invited when the post goes out, never after, and the invite expires after 14 days |
| `location_id` | Feed, Reel, carousel | A Facebook place id, digits only, written as a string |
| `user_tags` | Feed, Reel | People in the picture: `[{"username": "ana", "x": 0.5, "y": 0.4}]`. A feed image needs `x` and `y` from 0 to 1; a Reel takes the username only. An error on a carousel |
| `is_ai_generated` | All | `true` adds the AI info label, for media made with AI, not for an AI-written caption |
| `share_to_feed` | Reel | `true`: the Reel can appear in the Feed and Reels tabs. `false`: the Reels tab only |
| `cover_url` | Reel | The public `https` address of a JPEG cover, up to 8 MB. Instagram cuts it to the middle 9:16, and to the middle square in the feed |
| `thumb_offset`, `video_cover_timestamp_ms` | Reel | The cover frame, in milliseconds from the start. `cover_url` wins over `thumb_offset`, which wins over `video_cover_timestamp_ms` |
| `audio_name` | Reel | The name of the Reel's audio |
| `trial_params` | Reel | `{"graduation_strategy": "MANUAL"}` or `"SS_PERFORMANCE"`: a trial Reel, shown first to people who do not follow the account |
| `is_paid_partnership`, `branded_content_sponsor_ids` | Feed, Reel, carousel | The paid partnership label, and the ids of 1 or 2 sponsors. Only on an Account connected through Facebook Login; on Instagram Login, the default, they fail validation |

Instagram takes no `title` and no `visibility`. `cover_url` is a link, not a `media_id`: a local cover needs a public address, or use `thumb_offset`.

## Writing the caption

1. **Hook.** About the first 125 characters, or two lines, show before "more". Instagram publishes no exact figure. Open with the news, a question, a surprising fact or a tease, and put the name of the thing people search for there. `preview.mjs` marks the fold.
2. **Body.** Tell the story or give the useful part, in short paragraphs with line breaks.
3. **One call to action**: comment, save, send, or visit the link in the bio. A link in a caption cannot be tapped.
4. **Hashtags** on their own line at the end.

Hook shapes that work, filled with the user's facts only:

| Shape | Example |
|---|---|
| A precise result | "We bake 140 loaves before 6am. Here is how." |
| A claim against the usual advice | "Stop kneading your sourdough." |
| A shared moment | "You bought the good flour and the bread still came out flat." |
| A short true story | "The first loaf we ever sold was burnt." |

Never invent a number, a quote, an offer, a product detail or a way to buy ("message us MUG", "link in bio"). Ask for it, or leave a gap such as `[price]` or `[how to order]` and say so.

- **Hashtags: write at most 5**, each one specific to the post. Instagram announced in December 2025 that it is bringing captions down to 5. SocialAPI's check still accepts 30, so it will not warn you.
- **Mentions: at most 20.** Each person mentioned gets a notification, so mention only those the post is about.
- **Keywords and hashtags belong in the caption**, not in a comment: that is where Instagram's search reads them.
- **2,200 characters at most**, line breaks and emoji included.

By format:

- **Reel.** The video carries the hook, in its first 1 to 3 seconds. The caption adds the context and the ask.
- **Carousel.** A strong first slide that works alone, one idea on each slide, the call to action on the last one. Give every image the ratio of the first.
- **Story.** One idea for each frame. On 1080 x 1920, keep the words between y=250 and y=1600, clear of the profile row and the reply bar.

## After publishing

- **A published caption cannot be changed through SocialAPI** (`409 post.state_invalid`). The user corrects it in the Instagram app: the three dots above the post, **Edit**, then **Done**. Do not offer to delete and repost as the first answer.
- **Deleting**: on Instagram Login, the default, only the user can delete the post, in the app. On Facebook Login, SocialAPI can too.
- **Retrying**: `retry_post` sends the post again and costs 1 post credit, so it needs a yes. Changing a failed post with `update_post` does not publish it.
- **Pace**: SocialAPI takes 25 posts an hour and 45 in 24 hours for one Account. Past that, publishing now returns `429 publishing.velocity_limit`, and a scheduled post goes out late.

## What to do on each error

From `validate.mjs`, before anything is sent:

| Code | What to do |
|---|---|
| `field_required` | Add the field it names, most often `content_type` |
| `field_value_not_allowed`, `field_type`, `field_too_long`, `field_too_many_items` | Use a value the message allows |
| `field_not_allowed` | Remove the field: `location_id` on a Story, `user_tags` on a carousel |
| `field_ignored`, `field_unknown` | Remove the field, or correct its name: SocialAPI would drop it |
| `media_count`, `media_kind` | Change `content_type` or the media: one video is a Reel, several items are a carousel |
| `carousel_too_many_items` | Keep 10 items, or make two posts |
| `media_type_unsupported` | Convert to JPEG, or to MP4 |
| `image_aspect_ratio` | Crop the image to between 4:5 and 1.91:1 |
| `text_too_long`, `too_many_hashtags`, `too_many_mentions` | Offer a shorter version, and get approved words approved again |

From SocialAPI, on the call or in `targets[].error` of `get_post`:

| Code | What it means | What to do |
|---|---|---|
| `publishing.validation_failed` | The post breaks a limit, or has no `content_type` or no media | Read the message, fix the file, validate again |
| `publishing.media.url_unreachable`, `publishing.media.untyped_url` | The link is not public, or its file type cannot be read | Upload the file and use its `media_id` |
| `publishing.media.mixing_unsupported` | A `platform_attachment_id` next to other media | Send it alone |
| `publishing.velocity_limit` | The Account's hourly or daily cap | Wait for `Retry-After`, or schedule |
| `resource.conflict` | The same text went out on this Account in the last 24 hours | Look at that post before changing anything |
| `validation.post_limit_exhausted` | The plan's posts for this billing period are used up | Tell the user when the period ends |
| `account.reconnection_required`, `platform.instagram.auth`, `platform.instagram.200` | Access expired, was revoked, or lacks a permission | The user reconnects the Account |
| `platform.instagram.rate_limit` | Instagram's own limit | Wait, then retry after a yes |
| `platform.instagram.container_failed` | Instagram could not process the file and gives no reason. Almost always the file is out of its specifications | Retry once after a yes. If it fails again, re-encode as below |
| `platform.instagram.container_expired` | Not published within 24 hours of being prepared | Create the post again |
| `platform.instagram.container_timeout` | Still processing after about 5 minutes | Upload the file again, then retry after a yes |
| `platform.instagram.9007`, `platform.instagram.1`, `platform.instagram.2`, `platform.instagram.api_error` | Instagram was not ready, or could not be reached | Retry after a yes |
| `platform.instagram.36003`, `.36000`, `.36001`, `.352` | Image ratio, image size, image format, video format | Fix the file as the message says |
| `platform.instagram.36004` | The caption is too long | Shorten it |
| `platform.instagram.9004` | Instagram could not fetch the file | Upload it and use its `media_id` |
| `platform.instagram.25`, `.4` | The account is restricted, or the action looks like spam | The user opens the Instagram app and follows it. Do not keep retrying |

Re-encode a Reel to H.264 video and AAC audio, 23 to 60 frames a second:

```sh
ffmpeg -i in.mp4 -c:v libx264 -pix_fmt yuv420p -r 30 -c:a aac -movflags +faststart out.mp4
```

Upload the new file as `references/socialapi.md` says and go through the check, the preview and the yes again. Then put its `media_id` in the failed post with `update_post` and send it with `retry_post`.

## Limits SocialAPI does not carry

The `local` object of `references/constraints.json` holds Instagram's own rules, which the scripts read:

| Key | Value | Read by | Meaning |
|---|---|---|---|
| `formats` | 4 formats | both | How each format is told, its media, its preview frame and, for a feed image and a carousel, the image ratios it accepts |
| `fields` | 16 fields | both | What each field may hold, and for which format |
| `caption_fold_chars` | 125 | `preview.mjs` | Characters shown before "more", an estimate |
| `crop_aspect_ratio` | 0.8 | `preview.mjs` | The preview frame when the format is not known |
