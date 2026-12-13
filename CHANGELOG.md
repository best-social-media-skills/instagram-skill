# Changelog

## 0.1.0

First release.

- `validate.mjs` checks a feed image, a Reel, a carousel or a Story against Instagram's limits on your computer, with no network: `content_type`, text length, hashtags, mentions, media type, count and size, image ratio, `first_comment` and `platform_data` fields, and, when `ffprobe` is installed, video length.
- `preview.mjs` writes an HTML page that shows the post on a phone with its format, each item in the frame of that format, where the caption folds, each count against its limit, and every problem `validate.mjs` found.
- The playbook covers caption structure and hooks, hashtags and mentions, one post file for each format, and what to do on each error.
- The skill takes a post from draft to published. It checks and previews the post, uploads local media, has SocialAPI validate it and asks you to confirm. Then it publishes, schedules or queues the post and checks its status.
- `examples/posts/` holds 6 valid post files and 19 invalid ones, each breaking one rule.
- Plugin files for Claude Code, Codex, Gemini CLI, Antigravity, Cursor and GitHub Copilot, which also add the SocialAPI MCP server, and a zip of the skill for Claude.ai.
