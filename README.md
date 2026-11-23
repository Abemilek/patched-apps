# Patched Android Apps

Prebuilt APKs for Android, patched with [Morphe](https://morphe.software) and community patch bundles. No root required.

Download the builds from **[Releases](https://github.com/Abemilek/patched-apps/releases)**. Each release lists the exact patches, supported architecture, minimum Android version and SHA-256 checksum.

> Unofficial builds. Not affiliated with the app developers or patch authors. Use at your own risk.

## Available apps

| App | Version | Architecture | Patched with | Min Android |
| --- | --- | --- | --- | --- |
| [X](https://github.com/Abemilek/patched-apps/releases/tag/x-12.19.1) | 12.19.1 / 11.0.0 | arm64-v8a / armeabi-v7a | Piko 3.10.0 / 2.0.0 | 9.0 / 8.0 |
| [YouTube](https://github.com/Abemilek/patched-apps/releases/tag/youtube-20.21.37) | 20.21.37 | arm64-v8a, armeabi-v7a | Morphe 1.47.0 | 8.0 |
| [Instagram](https://github.com/Abemilek/patched-apps/releases/tag/instagram-447.0.0.55.81) | 447.0.0.55.81 / 423.0.0.47.66 | arm64-v8a / armeabi-v7a | Piko 3.10.0 / 3.2.0 | 9.0 / 8.0 |
| [Facebook](https://github.com/Abemilek/patched-apps/releases/tag/facebook-583.0.0.39.55) | 583.0.0.39.55 | arm64-v8a, armeabi-v7a | Hushfacebook 0.16.1 | 11.0 |
| [Facebook Lite](https://github.com/Abemilek/patched-apps/releases/tag/facebook-lite-536.0.0.11.107) | 536.0.0.11.107 | arm64-v8a, armeabi-v7a | BlazeFTL 1.6.7 + FTL 1.43.7.4 | 8.0 / 6.0 |
| [Reddit](https://github.com/Abemilek/patched-apps/releases/tag/reddit-2026.24.0) | 2026.24.0 | arm64-v8a, armeabi-v7a | Morphe 1.47.0 | 29 |
| [Gboard Lite](https://github.com/Abemilek/patched-apps/releases/tag/gboard-18.5.1) | 18.5.1.993608717 | arm64-v8a, armeabi-v7a | Kveld 2.10.1 | 8.1 |
| [Brave](https://github.com/Abemilek/patched-apps/releases/tag/brave-1.98.63) | 1.98.63 | arm64-v8a, armeabi-v7a | Kveld 2.10.1 | 10.0 |
| [Proton Mail](https://github.com/Abemilek/patched-apps/releases/tag/proton-mail-7.12.1) | 7.12.1 | arm64-v8a, armeabi-v7a | hxreborn 1.83.0 + Kveld 2.10.1 | 29 |
| [Pinterest](https://github.com/Abemilek/patched-apps/releases/tag/pinterest-14.44.0) | 14.44.0 | arm64-v8a, armeabi-v7a | HushPinterest 0.0.14 + Kveld 2.10.1 | 29 |

## Installation

1. Check your CPU architecture:

   ```bash
   adb shell getprop ro.product.cpu.abilist
   ```

   Use the `arm64-v8a` build if it is listed, otherwise use `armeabi-v7a`.
2. Back up the data you want to keep.
3. Uninstall the official app first. These builds use a different signing key, so Android will not install them over the original.

   Exceptions that can coexist with the official app: patched YouTube (separate package), the arm64 Instagram build (Piko clone) and Gboard Lite (separate package).
4. Install the APK.

## App notes

- **YouTube:** install MicroG first (included in the YouTube release). The patched app uses the package `app.morphe.android.youtube`.
- **Instagram:** the arm64 build is a Piko clone and can coexist with the official app. The armv7 build replaces the official app.
- **Facebook:** requires Android 11 or newer.
- **Facebook Lite:** arm64-v8a requires Android 8.0+, armeabi-v7a requires Android 6.0+. Non-AMOLED builds; dark mode follows server-provided colors. Video download, seek bar and Morphe settings are included. Sponsored posts are hidden client-side and third-party analytics SDKs are removed, but Meta's own server-side telemetry cannot be fully disabled by patching. The auto next reel toggle is disabled because the feature is non-functional in this build.
- **Reddit:** requires Android 10 or newer (API 29). Built with Morphe 1.47.0. The AMOLED theme is Reddit's built-in **Midnight (AMOLED)** theme (canvas `#0a0a0a`, tones through `#000000`). Reduce motion is enabled by default through a smali patch to `com.reddit.accessibility.c.d()` and can still be toggled in settings. Sponsored posts and third-party analytics SDKs are removed or disabled client-side; Reddit's server-side telemetry cannot be fully disabled by patching. `versionCode` is fixed at `2147483647` to block Play Store updates.
- **Gboard Lite:** the offline build has no `INTERNET` permission. To download a language dictionary, install the `setup-online` build from the release, download the language, then install the offline build over it.
- **Brave:** after installing, open **Settings → General → Brave Origin** and disable Leo AI, VPN, Rewards, News and Wallet. Set **Appearance → Theme → Dark** to enable the AMOLED theme.
- **Proton Mail:** requires Android 10 or newer (API 29). Built with hxreborn 1.83.0 + Kveld 2.10.1. Separate arm64-v8a and armeabi-v7a APKs; unused native libraries, extra languages (English and Spanish kept), unused screen densities and debug metadata are removed. The free-account limit, upgrade promotions and the "Sent from Proton Mail" signature are patched out; tracking SDKs are blocked and system logs are silenced. Premium features remain server-side. Signed with the same key as the 7.11.12 patched build, so it installs as an update over that build; the official app still requires an uninstall.
- **Pinterest:** requires Android 10 or newer (API 29). Built from the untouched APKMirror universal APK (SHA-256 `fc84952636f66fd97e5f76d6d6878024fe2f480eaa446d47cdaafa43df10504f`; signer `CN=Carl Rice, O=Pinterest Inc`) with HushPinterest 0.0.14 + Kveld 2.10.1. Separate arm64-v8a and armeabi-v7a APKs; only English and Spanish resources are kept, along with xhdpi/xxhdpi assets, and unused native libraries, debug data and tracking SDKs are removed. Default-on switches include AMOLED black (bottom bar, comments sheet and pin menu), original-quality images, pin/AI/shopping filtering, assistant and comment-clutter hiding, pin/board/long-press downloads, link-tracking removal, ad ID removal, analytics blocking, update-nag removal and a disabled HushPinterest release check. The AMOLED theme only applies when Pinterest's own dark theme is active. There is no dedicated reduce-animations patch for Pinterest; use Android's system-wide **Remove animations** accessibility setting if you want motion gone. `versionCode` is fixed at `2147483647` to block Play Store updates. The official app must be uninstalled first because of the different signing key.

## Pinterest 14.44.0 APK checksums

| Architecture | SHA-256 |
| --- | --- |
| arm64-v8a | `55e5f02b74168bd8cff5aec1d55f828807c91836e66b83825b615871665d92d7` |
| armeabi-v7a | `d495daf6a781dea611cb8aa83fed3d3b9c369d0b813ce63400518be9776f0659` |

## Proton Mail 7.12.1 APK checksums

| Architecture | SHA-256 |
| --- | --- |
| arm64-v8a | `db9ecd02bad8d9202a438bc7df60539d0420db0f2fc8231848aa973835eb644c` |
| armeabi-v7a | `ef21bbeb46ae9112557032139801277806848f70d621582fcfa6dac32d9537d4` |

## Non-AMOLED Facebook Lite 536.0.0.11.107 APK checksums

| Architecture | SHA-256 |
| --- | --- |
| arm64-v8a | `a892a281f4005e04716abd9984c3adac34380f462dae56eecd3c65c331fba5c0` |
| armeabi-v7a | `24486bfaac3dd0fbfeeefa3c6e0bfd452c8c0a6a0df6316aec56c29f233c66f6` |

*Non-AMOLED builds. These APKs can be installed over the AMOLED version without data loss.*

## Verification

Every release includes the SHA-256 of each APK. Compare it locally:

```bash
sha256sum <file.apk>
```

## Disclaimer

These builds are provided for personal use. All applications are property of their respective owners. The patch authors and this repository are not responsible for account bans, data loss or device damage.
