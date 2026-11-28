# Bettercord

**130 extra features, UI tools, Android 14–17 fixes, and privacy patches for Discord on Android**, built for **[Morphe](https://morphe.software)** (Morphe Manager & Morphe Desktop/CLI). Offline-first with zero tracking (only ReviewDB, Translate messages, Fix link previews, and Bring back Tenor GIFs contact external services when you turn them on).

**Supported target:** Discord **352.17 - Stable** (`352017`, original APKM).

## Install with Morphe Manager

1. Install [Morphe Manager](https://github.com/MorpheApp/morphe-manager/releases).
2. Add the Bettercord patch bundle (choose any method):
   - **1-tap deep link (Morphe Manager 2.9+):** Tap **[Add Bettercord to Morphe Manager](https://morphe.software/add-source?github=Kevz-ozz/Bettercord-Patches&name=Bettercord)** on your phone.
   - **Remote source (manual):** Under **Sources → + → Remote**, paste `https://github.com/Kevz-ozz/Bettercord-Patches` (or `https://raw.githubusercontent.com/Kevz-ozz/Bettercord-Patches/main/patches-bundle.json`).
   - **Local file:** Download `patches-0.0.1.mpp` from [GitHub Releases](https://github.com/Kevz-ozz/Bettercord-Patches/releases/latest) and add it under **Sources → + → Local**.
3. Select the **original** Discord `352.17 - Stable` `.apkm` from APKMirror directly in Morphe Manager (not an already patched APK).
4. Keep the default patch selection (optionally enable **Custom branding** to install side-by-side as `com.discord.bettercord`), then patch and install.
5. Open **Discord Settings → Bettercord → Bettercord Hub** or **Features** and enable the features you want. Everything starts off.

> Patched APKs are signed with your own key, so installing directly as `com.discord` requires uninstalling stock Discord first unless you enable [Custom branding](#custom-branding). Keep the same keystore so future updates install cleanly over the top.

## Built-in Settings Suite

- **Bettercord Hub**: One-tap presets (*Essentials*, *Turbo Speed*, *Clean UI*, *Power User*), quick memory trim, Android screenshare status check, and shortcuts to saved data.
- **Extensions & Styling Studio**: Unified manager for Custom Themes, Material You, Nitro Themes, Icon Packs, Custom Fonts, Custom Emojis, and Interface Declutter.
- **Performance & Speed**: Live Hermes JS heap & stall metrics, tracker/survey suppression, idle media freeze, and one-tap memory & cache trimming.
- **Patch Health & Self-Test**: Inspects real loaded Metro modules, export contracts, live trigger counts, hook error status, and Android ForegroundService screenshare permissions.
- **Language, Backup & Crash Diagnostics**: 30 languages (English + 29 translations), offline JSON backup/restore, debug logs, and an Android crash screen with Copy/Share/Export.

## Features (130 Morphe Patches)

| Group | Features |
| --- | --- |
| **Messages** | Keep deleted messages · Bulk delete messages · Hide blocked or ignored messages · Hide system messages · Message highlights · Translate messages · Double-tap to reply · Show me your name · Exact message timestamps (with 24h toggle) · Reveal masked links · Local keyword highlights · Local message bookmarks · Selective copy and quote · Copy bot & webhook embeds · Detailed message reactors · Confirm before reacting · Load full-quality images · Download voice messages · Keep media playing (background audio + video PiP) · Banners in Do Not Disturb · Always trust links and files · Jump to first message · Favourite any image or video · Bypass NSFW and spoiler gates · Reverse image search · Skip delete confirmation · Skip pin confirmation |
| **Sending** | Quick text macros & timestamps (`/shrug`, `/tableflip`, `/lenny`, `/ts`, custom macros) · Send Nitro stickers and emojis as links · Bring back Tenor GIFs · Fix link previews · Send audio as voice messages · Send long messages · Quote & forward anywhere · Clean tracking links · Send silent messages (`@silent`) · Quick text transforms · Bypass client slowmode lock · Prevent voice note cancel · Hide typing indicator · Show file sizes when attaching · Anonymous file names · Tap mentions to open profiles · Expand the message bar · Compress big files · Reply without pinging · Edit without "(edited)" · Delete without a trace · Edit messages on this phone |
| **People & Profiles** | Custom Rich Presence (Playing/Streaming/Listening/Watching/Competing + presets & timer) · Pastel name colors · Show device indicators · Show owner and mod tags · Alert when you're removed · Fix unknown mentions · Copy profile bios · Copy profile info & connections · Account & server creation dates · Role info and member viewer · Save avatars and server icons · Direct friend invite links · Unfriend & request guard · Confirm before calling · Skip block/ignore confirmation · Full typing usernames · Leave group DMs silently · Show timeout duration · User and server reviews (ReviewDB) · User activity notifications · Account switcher (up to 50 accounts) · Listen along · Unlock Spotify free features · Open Spotify links in app · HypeSquad house · Custom idle time · Mutual group DMs · Platform spoof *(against Discord ToS)* |
| **Servers & Voice** | Auto-mute / deafen on voice join · Voice channel join & leave alerts (with activity log) · Force Krisp fullband noise cancellation · Read all button · Show hidden channels · Server info · Edit servers locally · Server member & online count · Permissions viewer · Voice channel status editor · Live voice call timer · Pin DMs to top · Unlock 1080p/60fps streaming (with Android 14–17 screenshare FGS fix) · Unlock soundboard sounds · Voice channel options · Keep Bluetooth audio clear in calls (A2DP + LE Audio) · Fake deafen · Clone emojis and stickers · Clean channel names · Preview servers without joining · Pause invites · Skip server onboarding · Fast delete channels *(no undo)* |
| **Appearance** | Custom branding · Use your phone's font · Use your phone's emojis · Material You colors · Custom themes (Revenge/Vendetta JSON) · Icon packs · Unlock app icons · Unlock Nitro themes · Hide Nitro and Shop upsells · Hide profile cosmetics · Clean chat input buttons · Reduce chat animations · Freeze animated stickers · Remove anything · Bettercord button on profile bar · Full-screen chat in landscape |
| **Quests** | Complete Quests automatically · Complete badges automatically *(risky, experimental)* |
| **Advanced** | Performance & Speed Booster · Startup & memory profiler · View raw data · Always open links externally · Enhanced Developer Mode · Unlock Discord experiments |

### Custom branding

Enable **Custom branding** in Morphe to install Bettercord side-by-side next to stock Discord. Options: **App name** (`Bettercord`), **Package name** (`com.discord.bettercord`), **Icon color**, and **Icon picture**.

### Privacy options (enabled by default)

| Option | What it stops |
| --- | --- |
| **Disable analytics** | Discord's usage tracking |
| **Disable crash reporting** | Crash reports sent to Sentry |
| **Disable telemetry and touch logging** | Performance tracking and tap logging |
| **Disable advertising identifiers** | Reading your Google advertising ID |
| **Disable install attribution** | AppsFlyer install tracking |

## For developers

```bash
python3 scripts/build.py                      # builds patches/build/libs/patches-0.0.1.mpp, patches-list.json, patches-bundle.json
python3 scripts/build.py --check-metadata     # validates patches-bundle.json for Morphe Manager
node scripts/hbc/runtime_audit.cjs --built    # AST scope, dead-code, Rules-of-Hooks & 198-render UI audit
python3 scripts/verify_apk.py <discord.apkm>  # patches & verifies signed APK via Morphe CLI + VerifyApkKt
```

## License

[GPL-3.0](LICENSE). Third-party notices are in [NOTICE](NOTICE).
