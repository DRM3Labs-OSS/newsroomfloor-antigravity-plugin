---
name: nrf-media
description: >
  Use this skill when the user wants to manage Newsroom Floor picture galleries, `/places`
  directory pages, video editions (`make_video`), on-camera anchor sets (`describe_show`,
  `save_show`, `build_show`), human likeness consent (`set_video_consent`, `read_as_mine`), or
  YouTube publishing (`get_youtube`, `set_youtube`, `upload_youtube`).
---

# Galleries, Places, Video Editions & YouTube

Follow the `newsroom-floor` house rules and the `nrf-approve` skill for every write.

## 1. Galleries (`get_gallery` / `set_gallery` / `paint_gallery_picture`)

- A paper can hold up to 6 named galleries (24 painted pictures each).
- Read first with `get_gallery`; configure a gallery with `set_gallery {title, section,
  gallery?, remove?}`.
- Paint images with `paint_gallery_picture {brief, caption, gallery?}` (describe the scene:
  place, season, time of day, light, foreground). Edit or remove with
  `caption_gallery_picture {id, caption}` and `remove_gallery_picture {id}`.
- **Required disclosures & cost:** Painting spends credits (state plainly before calling and
  check `get_credits` after). Never describe painted gallery images as photographs — always
  disclose them as paintings.

## 2. Places directory (`/places` via `get_places` / `set_places`)

- Reference directory of local civic/community spots (`kind`: `post`, `civic`, `market`,
  `film`, `arts`, `books`, `outdoors`, `food`, `other`; up to 80 places).
- **Read-before-write:** `set_places {title?, intro?, places?}` replaces the entire list in the
  order sent — always call `get_places` first and send every kept entry.
- Source every address, phone number, and URL from the place's own listing (never from memory),
  and omit opening hours so entries do not go stale.

## 3. Video editions & on-camera sets

- **Availability check first:** Video is a separate app that is not included in standard plans
  sold since December 2026 and is not on general sale yet. Check `get_config` (`video`,
  `on_camera`) or `make_video` error codes (`409 video_off`) before promising video features.
- **Edition setup (`set_config {video: {...}}` & `make_video`):**
  - Configure `enabled`, `template` (`deskcast` | `solo`), `presenter` (writer slug from
    `list_personas`), `lane` (`deskcast` | `generated`), `voice`, `look: {thumb, room}`, and
    `vertical: true` (1080x1920 vertical cut, no extra credits).
  - Call `make_video {day?}` (today or up to 14 days back). State credit cost before re-baking
    a delivered day; failed bakes cost 0 credits.
- **Human likeness consent (`get_video_consent` / `set_video_consent`):**
  - Never record `set_video_consent` on a guess — only set `on_file` when the owner confirms a
    written likeness/voice release is on file.
  - For a person's own column in their likeness, use the person-only tools `list_my_column`,
    `read_as_mine {id}`, and `take_back_read_as_mine {id}` only when the signed-in person
    asks for that piece.
- **On-camera sets:** `describe_show {description}` -> review brief -> `save_show {brief}` ->
  `build_show` (~20 min/seat) -> `get_show` / `retake_show` -> `publish_show`, then set
  `video.lane: "generated"`.

## 4. YouTube distribution (`get_youtube` / `set_youtube` / `upload_youtube`)

- Owners connect their YouTube channel in the browser using `connect_url` from `get_youtube`
  (or at `https://app.newsroomfloor.com/home/youtube`). Shared YouTube Studio permissions are
  not selectable; owners connect owned/Brand Account channels directly.
- Configure with `set_youtube {channel_id, enabled, mode: "approve" | "auto", privacy?,
  hour?}`. New setups default to `private`; only the owner opens privacy to `public` or
  `unlisted`.
- **Dry run & private-link rule:** Always run `upload_youtube {day?, dry_run: true}` before
  uploading. Never give a user a `private` YouTube link as watchable (`who_can_open` explains
  that only the channel's Google account can view private videos until changed in YouTube
  Studio).
