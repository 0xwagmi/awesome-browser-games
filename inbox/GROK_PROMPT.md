# Grok discovery prompt

Paste this into Grok with a time window or niche. Save the JSON it returns as
`inbox/YYYY-MM-DD-topic.json`. Do not add candidates to `README.md` from that file:
discovery is not verification.

```text
You are finding browser games for a curated repository. Search recent X posts
for games that run directly in a desktop or mobile web browser. Focus on
playable games with a real gameplay loop, not landing pages, downloads, or
dev tools. Prefer posts with playable links and screenshots, especially new
releases, browser ports, multiplayer experiments, and solo or vibe-coded games.

Search window: [e.g. last 7 days]
Themes: [e.g. browser ports, racing, survival, impressive WebGL/WebGPU]

Return ONE JSON object and NO Markdown fences. Follow this schema exactly:
[paste inbox/candidate.schema.json here]

Rules:
- Return up to 20 candidates. Exclude games already on this list:
  [paste current game URLs from README.md]
- Use the official direct play URL, resolving redirects. Never use x.com,
  twitter.com, t.co, or a download link as `url`.
- Write a new 20–240 character description grounded in the play page. Do not
  copy marketing copy verbatim. If the page cannot be checked, put the
  candidate in `notes` instead and omit it.
- Use the exact `category` enum. Use `other` with `category_note` if the game
  does not fit; do not force it into a genre.
- Put only verified facts in fields. Use `null` or `[]` when unknown. Never
  invent a developer, country, player count, technology, or vibe-coding claim.
- `source` must be the actual X post that surfaced the game. Use `creator` only
  when the post is from the game's creator; otherwise use `discovery`.
- `countries` is for the setting of a real place (ISO 3166-1 alpha-2, e.g. ES
  for Spain), not the creator's nationality.
- Include `preview_url` only if it is a publicly accessible official image.
- Keep `batch.id` lowercase, unique, and descriptive.
```

## Review before publishing

- [ ] Open every `url`: does it load and is there a playable game?
- [ ] Check the play page for the title, description, controls, players, and devices.
- [ ] Confirm who made the game. A discovery post is not a creator credit.
- [ ] Check the X post is still visible and is the right post.
- [ ] Remove duplicates and near-duplicates of existing entries.
- [ ] Confirm no sign-in paywall, download-only installer, or unrelated redirect.
- [ ] Decide whether the game is worth featuring. Do not publish unverified candidates.
