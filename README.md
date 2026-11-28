<div align="center">

# Bettercord

**142 offline-first patches, QoL tools, Rich Presence Studio, Custom Branding, and privacy guards for Discord on Android.**  
Built for **[Morphe](https://morphe.software)** (Morphe Manager & Morphe CLI).

[![Release](https://img.shields.io/github/v/release/Kevz-ozz/Bettercord-Patches?style=flat-square&color=6366f1&label=Release)](https://github.com/Kevz-ozz/Bettercord-Patches/releases/latest)
[![Discord Target](https://img.shields.io/badge/Discord-352.17%20Stable-5865F2?style=flat-square&logo=discord&logoColor=white)](https://github.com/Kevz-ozz/Bettercord-Patches/releases/latest)
[![Patches](https://img.shields.io/badge/Morphe%20Patches-142-10b981?style=flat-square)](#all-142-patches)
[![Build](https://img.shields.io/github/actions/workflow/status/Kevz-ozz/Bettercord-Patches/build.yml?branch=main&style=flat-square&label=CI)](https://github.com/Kevz-ozz/Bettercord-Patches/actions)
[![License](https://img.shields.io/github/license/Kevz-ozz/Bettercord-Patches?style=flat-square&color=475569)](LICENSE)

<br/>

[**Add Bettercord to Morphe Manager (1-Tap)**](https://morphe.software/add-source?github=Kevz-ozz/Bettercord-Patches&name=Bettercord) &nbsp;·&nbsp; [**Download Latest `.mpp`**](https://github.com/Kevz-ozz/Bettercord-Patches/releases/latest) &nbsp;·&nbsp; [**Changelog**](CHANGELOG.md)

</div>

---

## Quick Install

1. Install **[Morphe Manager](https://github.com/MorpheApp/morphe-manager/releases)** on your Android phone.
2. Add Bettercord as a patch source (pick any option):
   - **1-Tap Link (Morphe Manager 2.9+):** Tap **[Add Bettercord to Morphe Manager](https://morphe.software/add-source?github=Kevz-ozz/Bettercord-Patches&name=Bettercord)** on your phone.
   - **Manual Remote Source:** Open **Sources → + → Remote** and paste:
     ```text
     https://github.com/Kevz-ozz/Bettercord-Patches
     ```
   - **Local `.mpp` File:** Grab `patches-0.0.2.mpp` from [Releases](https://github.com/Kevz-ozz/Bettercord-Patches/releases/latest) and pick it under **Sources → + → Local**.
3. Pick the unmodified **Discord `352.17 - Stable`** (`352017`) `.apkm` from APKMirror in Morphe Manager.
4. *(Optional)* Enable **Custom branding** to install Bettercord side-by-side next to stock Discord as `com.discord.bettercord` with your own name, icon, fit mode, and notification color.
5. Patch, install, and open **Discord Settings → Bettercord → Bettercord Hub** to turn on what you want. Every feature starts off by default.

> **Note:** Patched APKs are signed with your own keystore. Installing directly over `com.discord` requires uninstalling stock Discord first unless you enable **Custom branding**. Keep your Morphe keystore so future updates install cleanly over your existing install.

---

## Highlights

| Area | What's Included |
| :--- | :--- |
| **Rich Presence Studio** | Playing / Streaming / Listening / Watching / Competing statuses with external large & small image URLs (via Discord's external-assets proxy), up to 2 clickable profile buttons, party size counter, elapsed or countdown timers, custom Stream URL & App ID, saved profiles, and a live check if Discord's Activity Sharing is disabled. |
| **Custom Branding** | **APK-level:** Custom app name, side-by-side package name, 16 icon color presets (including `#000000` AMOLED Pitch Black & Bettercord Indigo), custom PNG/JPG/WebP icon with **Full-bleed** or **Safe-zone** framing, and custom Android push notification accent color.<br/>**In-app:** Live customization of Bettercord's Settings title, Hub wordmark, and chat input placeholder without re-patching. |
| **Daily QoL & Voice** | Custom status presets, Keep screen awake in calls & streams, Auto-mute newly joined servers, Auto-mute/deafen on voice join, Call connect & join vibration, Voice channel join/leave alerts, Krisp fullband audio, Bluetooth A2DP/LE Audio clarity, Recent channels & DMs quick switcher, Personal note badges, Translate outgoing messages (`/tr`), Save emojis & stickers, Copy Spotify tracks & 640px covers, Always expand profile bios, Auto-spoiler uploads, and Android 14–17 screenshare fixes. |
| **Safety & Diagnostics** | **Offline-first** (only ReviewDB, Translate, Fix link previews, and Tenor GIFs talk to external services when explicitly turned on). Includes Crash-Loop Safe Mode, per-hook error circuit breakers, live **Patch Health & Self-Test** covering 100% of bundled features, 30 UI languages, offline JSON backups, and a native Android crash viewer. |

---

## Privacy Patches *(On by Default)*

| Patch | What It Stops |
| :--- | :--- |
| **Disable analytics** | Discord usage and event tracking |
| **Disable crash reporting** | Sentry crash uploads and breadcrumbs |
| **Disable telemetry and touch logging** | Frame jank telemetry, TTI markers, and tap logging |
| **Disable advertising identifiers** | Reading your Android Google Advertising ID |
| **Disable install attribution** | AppsFlyer install and session tracking |

---

## All 142 Patches

<details>
<summary><strong>Click to expand the full list of 142 Morphe patches</strong></summary>

<br/>

| Category | Patches |
| :--- | :--- |
| **Messages** | Keep deleted messages · Bulk delete messages · Hide blocked or ignored messages · Hide system messages · Message highlights · Translate messages · Personal note badges · Double-tap to reply · Show me your name · Exact message timestamps (with 24h toggle) · Reveal masked links · Local keyword highlights · Local message bookmarks · Selective copy and quote · Copy bot & webhook embeds · Detailed message reactors · Confirm before reacting · Load full-quality images · Download voice messages · Keep media playing (background audio + video PiP) · Banners in Do Not Disturb · Always trust links and files · Jump to first message · Favourite any image or video · Bypass NSFW and spoiler gates · Reverse image search · Skip delete confirmation · Skip pin confirmation |
| **Sending** | Quick text macros & timestamps (`/shrug`, `/tableflip`, `/lenny`, `/ts`, custom macros) · Translate outgoing messages (`/tr`) · Auto-spoiler media uploads · Send Nitro stickers and emojis as links · Bring back Tenor GIFs · Fix link previews · Send audio as voice messages · Send long messages · Quote & forward anywhere · Clean tracking links · Send silent messages (`@silent`) · Quick text transforms · Bypass client slowmode lock · Prevent voice note cancel · Hide typing indicator · Show file sizes when attaching · Anonymous file names · Tap mentions to open profiles · Expand the message bar · Compress big files · Reply without pinging · Edit without "(edited)" · Delete without a trace · Edit messages on this phone |
| **People & Profiles** | Custom Rich Presence (Rich Presence Studio) · Custom status presets · Copy Spotify track & cover art · Always expand profile bios · Pastel name colors · Show device indicators · Show owner and mod tags · Alert when you're removed · Fix unknown mentions · Copy profile bios · Copy profile info & connections · Account & server creation dates · Role info and member viewer · Save avatars and server icons · Direct friend invite links · Unfriend & request guard · Confirm before calling · Skip block/ignore confirmation · Full typing usernames · Leave group DMs silently · Show timeout duration · User and server reviews (ReviewDB) · User activity notifications · Account switcher (up to 50 accounts) · Listen along · Unlock Spotify free features · Open Spotify links in app · HypeSquad house · Custom idle time · Mutual group DMs · Platform spoof *(against Discord ToS)* |
| **Servers & Voice** | Keep screen awake in calls · Auto-mute new servers · Recent channels & DMs switcher · Call connect & join vibration · Save emojis & stickers · Auto-mute / deafen on voice join · Voice channel join & leave alerts · Force Krisp fullband noise cancellation · Read all button · Show hidden channels · Server info · Edit servers locally · Server member & online count · Permissions viewer · Voice channel status editor · Live voice call timer · Pin DMs to top · Unlock 1080p/60fps streaming (with Android 14–17 screenshare fix) · Unlock soundboard sounds · Voice channel options · Keep Bluetooth audio clear in calls (A2DP + LE Audio) · Fake deafen · Clone emojis and stickers · Clean channel names · Preview servers without joining · Pause invites · Skip server onboarding · Fast delete channels *(no undo)* |
| **Appearance & Branding** | Custom branding (APK name, package, 16 icon colors, full-bleed/inset icon fit, notification accent) · Custom in-app branding · Use your phone's font · Use your phone's emojis · Material You colors · Custom themes (Revenge/Vendetta JSON) · Icon packs · Unlock app icons · Unlock Nitro themes · Hide Nitro and Shop upsells · Hide profile cosmetics · Clean chat input buttons · Reduce chat animations · Freeze animated stickers · Remove anything · Bettercord button on profile bar · Full-screen chat in landscape |
| **Quests & Advanced** | Performance & Speed Booster · Startup & memory profiler · View raw data · Always open links externally · Enhanced Developer Mode · Unlock Discord experiments · Complete Quests automatically · Complete badges automatically *(risky, experimental)* |
| **Privacy** | Disable analytics · Disable crash reporting · Disable telemetry and touch logging · Disable advertising identifiers · Disable install attribution |

</details>

---

## Building From Source

Requires **Python 3.10+**, **Java 21**, and **Node.js 20+**.

```bash
python3 scripts/build.py                      # builds patches/build/libs/patches-0.0.2.mpp + metadata JSONs
python3 scripts/build.py --check-metadata     # validates patches-bundle.json and Morphe Manager DEX linkage
python3 scripts/release_notes.py --check      # validates CHANGELOG.md format for Morphe Manager
node scripts/hbc/runtime_audit.cjs --built    # AST scope, dead-code, Rules-of-Hooks & full UI render audit
python3 scripts/verify_apk.py <discord.apkm>  # patches & verifies signed APK via Morphe CLI + VerifyApkKt
```

---

## License

Released under **[GPL-3.0](LICENSE)**. Third-party attributions are in **[NOTICE](NOTICE)**.
