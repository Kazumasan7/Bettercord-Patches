## [0.0.2](https://github.com/Kevz-ozz/Bettercord-Patches/compare/v0.0.1...v0.0.2) (2026-11-28)

### ✨ New Features

* **Discord - Rich Presence Studio:** Upgraded Custom Rich Presence with external large/small image URLs (via Discord's external-assets proxy), up to 2 clickable profile buttons, party size counters, countdown timers, custom Twitch/YouTube stream URLs, custom Application IDs, saved profiles, and a live check if Discord's Activity Sharing is turned off
* **Discord - Custom branding:** Expanded the APK icon palette to 16 presets (including true `#000000` AMOLED Black and Bettercord Indigo), added a full-bleed vs centered safe-zone icon fit toggle, and added a custom Android push notification accent color option
* **Discord - Custom in-app branding:** Added live customization for Bettercord's Settings title, Hub wordmark, and optional chat input placeholder without needing to re-patch
* **Discord - Custom status presets:** Added one-tap saved custom statuses with emoji, text, and Online/Idle/DND/Invisible presence switching
* **Discord - Keep screen awake in calls:** Holds Android's native wake lock during active voice/video calls and streams and releases it as soon as you leave or background the app
* **Discord - Auto-mute new servers:** Automatically mutes and suppresses `@everyone`/`@here`/role pings and mobile push on newly joined servers without touching existing ones
* **Discord - Translate outgoing messages:** Translates messages before sending with `/tr <lang>` (or auto-translate mode) while keeping mentions, custom emojis, URLs, and code blocks intact
* **Discord - Save emojis & stickers:** Added gallery download and full-resolution CDN link copy buttons directly to custom emoji and sticker detail sheets
* **Discord - Copy Spotify track & cover art:** Added a profile menu option to copy the song/artist, open or copy the track link, or save the 640px album cover
* **Discord - Always expand profile bios:** Removes line clamping on user profile bios so full About Me text shows right away
* **Discord - Auto-spoiler media uploads:** Automatically marks outgoing photos, videos, or all attachments as spoilers across all chats, servers, or NSFW channels
* **Discord - Personal note badges:** Shows an inline badge/snippet on messages from people you've saved a Discord note on, plus a quick view row in the message menu
* **Discord - Recent channels & DMs switcher:** Keeps a searchable list of your last 20 visited chats with a quick Jump to previous chat option in channel menus
* **Discord - Call connect & join vibration:** Vibrates briefly when voice connects, disconnects, or someone joins your empty voice channel

### 🐛 Bug Fixes

* **Discord - Save avatars and server icons:** Fixed gallery downloads silently falling back to copying the URL by routing through Discord's permission-aware `MediaSourceUtil.downloadMediaAsset` first
* **Discord - Quick text macros:** Fixed macros and `/ts` timestamps expanding inside fenced code blocks, inline code spans, and URLs
* **Discord - Patch Health & Self-Test:** Fixed 10 existing runtime features missing from `PATCH_CONTRACTS` so self-test now covers 100% of bundled features
* **Discord - GitHub Releases CI:** Fixed re-tagged releases staying stuck in Draft by passing `--draft=false --latest` on `gh release edit`

## 0.0.1 (2026-11-28)

### 🚀 Updated App Support

* **Discord:** Initial release for Discord `352.17 - Stable` (`352017`) with 130 Morphe patches, 10 native Android DEX extensions, and 29 language packs

### ✨ New Features

* **Discord:** Added Bettercord Hub, Extensions & Styling Studio, Performance & Speed Booster, Patch Health & Self-Test, Crash-Loop Safe Mode, and per-hook error circuit breakers
* **Discord:** Added chat, sending, profile, server, voice, appearance, and privacy patch suites including deleted message retention, bulk delete, local bookmarks, message translation, Tenor GIFs, link embed fixes, custom themes, Material You, account switcher, custom Rich Presence, text macros, auto-mute on voice join, voice logger, and Krisp fullband

### 🐛 Bug Fixes

* **Discord - Mobile Screenshare:** Fixed Android 14–17 screensharing failing with missing permission errors and fixed the 6s ForegroundService tear-down race during the capture prompt
* **Discord - Blank Survey Modal:** Fixed empty "Okay / No thanks" Discord survey modals by guarding `SurveyStore.getCurrentSurvey()` against malformed payloads
* **Discord - Native Android 17 Extensions:** Fixed `BackgroundMedia` ForegroundService crash on pause, `SystemColors` RecyclerView color rebinding, `Diagnostics` edge-to-edge bar contrast, OpenType color-emoji font validation, Bluetooth LE Audio support, and float PCM decoding in `MediaCompressor`
