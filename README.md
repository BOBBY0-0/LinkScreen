<div align="center">

<img src="docs/screenshots/linkscreen-icon.png" alt="LinkScreen Logo" width="96" height="96" />

# LinkScreen

**A private, local Wi-Fi bridge between your Windows PC and Android phone.**

Screen mirroring, standalone Android apps, two-way Quick Share file transfers, live gallery browsing, synced notifications, phone calls, clipboard sync, and remote PC controls — all running directly over your home network with no cloud servers, no subscriptions, and no internet data required.

<p>
  <img src="https://img.shields.io/badge/Version-v5.1.4-22C55E?style=flat-square" alt="Version v5.1.4" />
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-18181B?style=flat-square&logo=windows&logoColor=white" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Android-8.0%2B-18181B?style=flat-square&logo=android&logoColor=3DDC84" alt="Android 8.0+" />
  <img src="https://img.shields.io/badge/Local%20Wi--Fi-mTLS%20Encrypted-27272A?style=flat-square" alt="mTLS Encrypted Local Wi-Fi" />
</p>

<br />

## ⬇ Download LinkScreen v5.1.4

> **Update both apps to v5.1.4.** Keep your existing pairing. Open LinkScreen on your phone and tap **Connect** to start each session.

<table>
  <tr>
    <td align="center" width="50%">
      <h3>⬇ Windows Desktop App</h3>
      <a href="https://github.com/BOBBY0-0/LinkScreen/releases/latest/download/LinkScreen-Setup.exe">
        <img src="https://img.shields.io/badge/⬇_Download_LinkScreen--Setup.exe-61.8_MB-F5F5F5?style=for-the-badge&labelColor=18181B" alt="Download Windows Installer" />
      </a>
      <br />
      <sub>Self-contained x64 installer • No .NET install needed • Windows 10 / 11</sub>
    </td>
    <td align="center" width="50%">
      <h3>⬇ Android Companion App</h3>
      <a href="https://github.com/BOBBY0-0/LinkScreen/releases/latest/download/LinkScreen.apk">
        <img src="https://img.shields.io/badge/⬇_Download_LinkScreen.apk-16.4_MB-22C55E?style=for-the-badge&labelColor=18181B" alt="Download Android APK" />
      </a>
      <br />
      <sub>Release-signed APK • Android 8.0 or newer • Built-in updater</sub>
    </td>
  </tr>
</table>

<p>
  <sub>
    <a href="https://github.com/BOBBY0-0/LinkScreen/releases/tag/v5.1.4">View Release Notes</a>
    &nbsp;•&nbsp;
    <a href="#checksums-v514">SHA-256 Checksums</a>
    &nbsp;•&nbsp;
    <a href="#installing-on-android-google-play-protect-notice">Play Protect Install Guide</a>
  </sub>
</p>

> **Distribution note:** This repository hosts official binary releases, documentation, and the update manifest (`version.json`) only. Source code is kept private.

</div>

---

## Screenshots

<table>
  <tr>
    <td align="center" width="66%">
      <img src="docs/screenshots/windows-settings.png" alt="LinkScreen Windows App" width="100%" />
      <br /><sub><strong>Windows Desktop</strong> — Sidebar rail, live notifications, and organized Settings</sub>
    </td>
    <td align="center" width="34%">
      <img src="docs/screenshots/android-home.jpg" alt="LinkScreen Android Home Screen" width="220" />
      <br /><sub><strong>Android Companion</strong> — Home dashboard with live connection state</sub>
    </td>
  </tr>
</table>

<table align="center">
  <tr>
    <td align="center" width="60%">
      <img src="docs/screenshots/windows-file-transfer.png" alt="LinkScreen File Transfer" width="100%" />
      <br /><sub><strong>Quick Share & Phone Storage</strong> — Send any file, APK, or media folder locally</sub>
    </td>
    <td align="center" width="40%">
      <img src="docs/screenshots/browser-integration.png" alt="Browser Extension Integration" width="100%" />
      <br /><sub><strong>Browser Media Companion</strong> — Guided setup for Chrome, Brave & Opera</sub>
    </td>
  </tr>
</table>

---

## What LinkScreen Does

LinkScreen turns your Windows PC and Android phone into a single connected workspace over local Wi-Fi. Everything stays between your own two devices — no accounts, no external relays, and no internet usage for mirroring, file transfers, notifications, or controls.

### Features at a Glance

- **Low-Latency Screen Mirroring & Audio** — Mirror your phone screen inside a dedicated window powered by `scrcpy` with configurable resolution, FPS, bitrate, codec (H.264 / H.265), audio forwarding, and optional borderless / always-on-top modes.
- **Standalone Android Apps** — Open individual phone apps in their own sized PC windows. Closing an app window on Windows cleanly stops the Android app and clears its card from Recent Apps (protected system apps and LinkScreen itself are never touched).
- **Two-Way Quick Share File Transfer** — Send and receive photos, videos, documents, ZIP/RAR archives, APKs, and any other file type over mutual-TLS encrypted local Wi-Fi. Streamed in 64 KB chunks with no artificial file-size limit, destination free-space checking, real transfer speed and ETA, cancellation, and smart retry / *Send again* history.
- **Built-In Phone Storage Browser** — Browse `/storage/emulated/0/` directly from Windows (with expandable Quick Folders) to pull files from your phone to your PC.
- **Live Gallery** — Browse your phone's photos on Windows with persistent thumbnail caching, quick cache-size tracking, a one-click clear-cache button, and a full lightbox viewer.
- **Phone Calls on Windows** — Place calls from the dialer, search contacts and Recents / Missed calls, answer or decline incoming calls with a dedicated classic ringtone, toggle mute, switch phone loudspeaker on/off, and send DTMF keypad tones. Includes a **Show caller numbers** privacy toggle (OFF by default) that hides phone numbers for saved contacts while still showing unknown numbers.
- **Live Notification Mirroring & Sync** — View phone notifications in a filterable sidebar (`All`, `Messages`, `Calls`, `Apps`), copy detected verification codes quickly, and control native Windows pop-ups and sounds independently for app alerts and calls. Accepting an incoming call or clicking a Windows call pop-up takes you straight to the Calls tab.
- **Two-Way Clipboard Sync** — Copy text or images on either device and paste them on the other seamlessly. Includes EXIF orientation correction for camera photos copied from Android Gallery.
- **Remote PC Controls from Your Phone** — Control PC system volume, play/pause/skip media, seek YouTube videos, navigate YouTube Shorts and Instagram Reels, toggle fullscreen, and optionally trigger Lock, Sleep, Monitor Off/Wake, Restart, or Shutdown (sensitive power controls are OFF by default).
- **Browser Media Companion (Chrome, Brave & Opera)** — Bundled local extension (`v5.3.1`) with an interactive 6-step setup wizard — free, no Chrome Web Store needed. Tab volume changes are session-only so closing or reloading a tab never leaves your browser volume stuck.
- **Custom System Tray Flyout & Background Toast** — A dark monochrome tray popup anchored directly to your tray icon (works on the taskbar, inside the hidden-icons overflow panel, and across DPI scales / multi-monitor setups), plus a clickable dark toast when minimizing to the tray.
- **Optional Start with Windows & Single-Instance Restore** — Opt-in during installation or in Settings (unchecked by default). Launches silently to the tray with no window flash; clicking any shortcut while already running brings the existing window forward.
- **Built-In In-App Auto-Updater** — Both Windows and Android check `version.json` on launch (and on demand in Settings), show your live version status (`✓ Latest`, `Update available`, or `Offline`), download updates directly inside the app, verify SHA-256 checksums, and install cleanly.

---

## Where Every Feature Lives

### Windows Desktop App

| Area | Location | What You Can Do |
| --- | --- | --- |
| **Device Rail** *(left sidebar)* | Always visible when connected | View live phone name, IP, battery, storage, ringer mode, and **Open Mirror** button. |
| **Notifications Sidebar** *(left panel)* | Below the Device Rail | Filter live alerts (`All`, `Messages`, `Calls`, `Apps`), dismiss individual items, or clear all. |
| **Overview** | Top tab → `Overview` | Connection status, hero phone preview, quick connect/disconnect, and feature availability when Wireless Debugging is off. |
| **Apps** | Top tab → `Apps` | Search and launch installed Android apps in their own Windows windows. |
| **Gallery** | Top tab → `Gallery` | Browse cached phone photos, inspect them in the lightbox, monitor cache size, and clear cache. |
| **Files (Quick Share)** | Top tab → `Files` | Drag-and-drop or add multiple files/APKs, choose your PC receive folder, open Recent Transfers to retry failed/partial batches, or toggle **Phone Folders** to browse phone storage. |
| **Calls** | Top tab → `Calls` | Dialer keypad, Contacts / Recents / Missed lists, incoming call controls, mute, loudspeaker, and DTMF keypad. |
| **Controls** | Top tab → `Controls` | Browser Extension Setup Wizard (`Chrome`, `Brave`, `Opera`), and granular remote PC control permissions (media, volume, clipboard, lock/sleep, monitor, power). |
| **Settings** | Top tab → `Settings` | **Application** (*Always on top*, *Start with Windows*, *Minimize to system tray*), **Alerts & sounds** (separate Windows pop-up and sound toggles for notifications and calls, *Show caller numbers*, *24-hour clock*), **Mirror window** tuning, **Devices**, and **About** (live version, `✓ Latest` badge, *Check Updates*, *Replay Intro*). |
| **System Tray Flyout** | Right-click the LinkScreen tray icon | Quick status card, *Open LinkScreen*, *Quick Share*, *Mirror Phone*, *Reconnect*, *Pair New Phone*, *Settings*, *Disconnect*, and *Quit LinkScreen*. |

### Android Companion App

| Screen | Location | What You Can Do |
| --- | --- | --- |
| **Home** | Launch screen | View live connection stage (*Finding your PC…* → *Securing connection…* → *Connected*), PC name & IP, and tap **Connect**, **Disconnect**, **Quick Share**, **Controls**, or **Settings**. |
| **Quick Share** | Home → `Quick Share` | Pick photos, videos, documents, or APKs to send, browse incoming stacked-card previews with swipe gestures, choose specific files from a batch, track live progress/speed/ETA, and retry/resend from transfer history. |
| **PC Controls** | Home → `Controls` | Live media controls, session-only browser player volume, PC system volume, and permitted quick actions (Lock, Sleep, Monitor, Restart/Shutdown). |
| **Settings** | Home → `Settings` | Manage auto-reconnect, clipboard sync, theme, Wireless Debugging/battery shortcuts, replay setup guide, troubleshooting, and **Version** (tap to check for updates). |
| **Share Menu** | Android *Share* sheet → `Send to PC Clipboard` | One-tap sharing of text or images straight to your PC clipboard. |
| **Wireless Debugging Gate** | Shown automatically when disabled | Step-by-step instructions to enable Developer Options and Wireless Debugging, while still keeping Quick Share and PC controls usable over Wi-Fi. |

---

## How LinkScreen Works

LinkScreen uses two complementary local-network channels so each feature stays fast, private, and reliable:

1. **Encrypted companion channel over local Wi-Fi**
   Discovery uses UDP `27194`. Pairing and controls use TCP `27193`, and Quick Share uses TCP `27196`. LinkScreen authenticates the paired devices with pinned certificates over mutual TLS.
   - Quick Share streams files directly in **64 KB chunks** using 64-bit file sizes, checking destination disk space before accepting and cleaning up incomplete files if cancelled or disconnected.
2. **Wireless Debugging Channel (ADB & `scrcpy`):**
   Used for low-latency screen mirroring, standalone Android app windows, gallery browsing, phone storage browsing, reading contacts/recents/calls, and mirroring live notifications without requiring a rooted phone or USB cable.
3. **Browser Media Companion (`v5.3.1`):**
   A lightweight local extension for **Google Chrome**, **Brave**, and **Opera** authenticated with a local per-PC token over loopback (`127.0.0.1:27195`). It powers YouTube Shorts / Instagram Reels navigation, video seeking, fullscreen toggling, and session-only tab volume.
4. **In-App Updates (GitHub Releases + `version.json`):**
   Both apps check `version.json` over HTTPS on launch. Downloads are allowed only from GitHub's HTTPS release hosts and are checked against the published **SHA-256** digest before installation.

If your phone and PC have no internet connection, local Wi-Fi features continue working normally — update checks simply report *Offline* and stay out of your way.

---

## Installing on Windows

1. Download **`LinkScreen-Setup.exe`** from the download button above.
2. Because the installer is currently **unsigned** (no commercial code-signing certificate), Windows SmartScreen may show *"Windows protected your PC"*. Click **More info → Run anyway**.
3. Follow the installer wizard:
   - Installs per-user under `%LOCALAPPDATA%\Programs\LinkScreen` (no administrator prompt required).
   - **Start LinkScreen when I sign in to Windows** is unchecked by default — enable it only if you want silent background startup.
   - Upgrades preserve your pairing, certificates, settings, and downloaded files.
4. Uninstalling via **Settings → Apps → Installed apps** removes binaries, shortcuts, and startup registration while keeping your received files in `Downloads\LinkScreen`.

---

## Installing on Android (Google Play Protect Notice)

> **Important status:** LinkScreen is **not** on the Google Play Store. It has been **submitted to Google Play Protect for review**, and **Google has not approved the app**.

Because LinkScreen is downloaded directly from GitHub/Chrome and declares Android's `BIND_NOTIFICATION_LISTENER_SERVICE` permission (used for instant two-way notification clearing and change pings, similar to Microsoft Phone Link and KDE Connect), **Google Play Protect's Enhanced Fraud Protection** may display one of the two screens below during sideloaded installation — especially in regions like India:

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/play-protect-scan.jpg" alt="Google Play Protect App scan recommended" width="240" />
      <br /><sub><strong>First-time cloud scan prompt</strong><br />Tap <em>Scan app</em> (free) to let Google scan the APK.</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/play-protect-block.jpg" alt="Google Play Protect App blocked to protect your device" width="240" />
      <br /><sub><strong>Hard-block prompt on browser sideloads</strong><br />Triggered automatically by <code>BIND_NOTIFICATION_LISTENER_SERVICE</code>.</sub>
    </td>
  </tr>
</table>

### Option 1 — Temporarily Pause Play Protect to Install (Phone Only)

Only follow these steps if you downloaded `LinkScreen.apk` directly from this official repository and verified the SHA-256 checksum below:

1. Open the **Google Play Store** app on your phone.
2. Tap your **profile picture** in the top-right corner.
3. Tap **Play Protect** → tap the **Settings (gear) icon** in the top-right corner.
4. Toggle off **Scan apps with Play Protect** and confirm **Turn off**.
5. Install the downloaded **`LinkScreen.apk`** (enable *Install unknown apps* if Android prompts you).
6. **Turn Play Protect back on immediately** in the Play Store once installation finishes so your phone stays protected.

> *Tip:* If Android later asks you to grant *Allow from this source* for LinkScreen's own in-app updater, you only have to enable it once. All future releases are signed with the same permanent `CN=LinkScreen` certificate and update in place.

### Option 2 — Install Over ADB from Your PC (No Need to Toggle Play Protect)

If you prefer leaving Play Protect turned on the entire time, enable **USB Debugging** or **Wireless Debugging** on your phone and run:

```powershell
adb install -r LinkScreen.apk
```

*For existing release-signed installations, install the update in place to keep your data. Older debug builds may use a different signing certificate. Back up your data before removing a debug build.*

---

## First-Time Setup Checklist

1. Install **LinkScreen** on both your Windows PC and Android phone and connect both to the **same Wi-Fi network**.
2. Open LinkScreen on both devices. On the phone, allow connection notifications. If you need to pair, tap **Find My PC**, compare the symbols, confirm on your phone and choose **Allow** on Windows.
3. Tap **Connect** on your phone. The ongoing notification names the PC and includes **Disconnect**. Switching apps keeps the session active. Dismissing or blocking the notification ends LinkScreen access.
4. For mirroring, enable **Wireless debugging** on Android. If needed, select **Pair Wireless debugging** on Windows and use the temporary code from Android. With auto-reconnect enabled, turning debugging back on during an active session restores mirroring access once the phone is reachable. Wi-Fi file sharing and PC controls can stay available while debugging is off.
5. *(Optional)* In Windows **Controls**, run the **Browser Extension Setup Wizard** to connect **Chrome**, **Brave**, or **Opera** for YouTube/Reels and session-only tab volume control.

---

## Checksums (v5.1.4)

Verify downloads before installing:

| File | Size | SHA-256 |
| --- | ---: | --- |
| `LinkScreen-Setup.exe` | `64,804,478` bytes (61.8 MB) | `F082BB87EEBBEACDE2C99F72E5470454B2E8303339FC8AB819F725D9BFE26C23` |
| `LinkScreen.apk` | `17,144,438` bytes (16.4 MB) | `ABBCFF923A200FC16B5DDB8CDCB7A4AE47833724A4FAAC7B7DBADF57937B3FAD` |

**Android Release Signing Certificate (`CN=LinkScreen`):**
- SHA-256: `39:34:FA:70:F9:9A:6C:C9:14:5C:1A:EE:55:71:17:5E:39:9D:9B:29:57:A5:7D:CA:5F:66:35:6A:E2:EB:BB:F8`

---

## Credits & Contact

Created by **Bobby** • Discord: `sam0_0o`

Built on top of open-source components including [`scrcpy`](https://github.com/Genymobile/scrcpy) (Apache 2.0), Android CameraX & ZXing, and Bouncy Castle.
