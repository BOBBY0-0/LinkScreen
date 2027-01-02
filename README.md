<p align="center">
  <img src="docs/screenshots/linkscreen-icon.png" width="84" height="84" alt="LinkScreen app icon">
</p>

<h1 align="center">LinkScreen</h1>

<p align="center">
  <strong>Connect your Android phone and Windows PC over your own home Wi-Fi.</strong><br>
  Send files in seconds, control PC media, sync notifications, and mirror your phone screen — with zero cloud, zero accounts, and zero tracking.
</p>

<p align="center">
  <a href="https://github.com/BOBBY0-0/LinkScreen/releases/latest/download/LinkScreen-Setup.exe">
    <img src="docs/btn-windows.svg" width="320" height="68" alt="Download LinkScreen for Windows (64-bit Setup.exe)">
  </a>
  &nbsp;&nbsp;
  <a href="docs/INSTALL-ANDROID.md">
    <img src="docs/btn-android.svg" width="320" height="68" alt="Install LinkScreen on Android — Open step-by-step setup guide and APK">
  </a>
</p>

<p align="center">
  <sub>
    <strong>v5.1.4</strong> &nbsp;·&nbsp;
    Windows 10/11 (64-bit) &amp; Android 8+ &nbsp;·&nbsp;
    100% Local Wi-Fi &nbsp;·&nbsp;
    Zero Telemetry
  </sub>
</p>

<p align="center">
  <a href="#install-on-windows">Windows Setup</a> ·
  <a href="docs/INSTALL-ANDROID.md">Android Guide</a> ·
  <a href="#pair-your-devices">Pair &amp; Connect</a> ·
  <a href="#send-files--control-media">Send Files</a> ·
  <a href="#mirror-your-phone-screen">Screen Mirroring</a> ·
  <a href="#troubleshooting">Troubleshooting</a>
</p>

---

## What It Looks Like

<table>
  <tr>
    <td align="center" width="66%">
      <img src="docs/screenshots/windows-app.png" width="100%" alt="LinkScreen on Windows 11"><br>
      <sub><strong>Windows app</strong> — clean dark dashboard, Overview &amp; Settings tabs</sub>
    </td>
    <td align="center" width="34%">
      <img src="docs/screenshots/android-connect.png" width="210" alt="LinkScreen on Android"><br>
      <sub><strong>Android app</strong> — one-tap connect to your PC</sub>
    </td>
  </tr>
</table>

---

## Why LinkScreen?

| Feature | How it works |
| :--- | :--- |
| **100% local Wi-Fi** | Your phone and PC talk directly on your home router. Nothing goes to the cloud or any third-party server. |
| **No data collected** | No login, no analytics, no ads, and no telemetry. Files, clipboard, and notifications stay strictly between your two devices. |
| **Encrypted connection** | Traffic between Windows and Android uses mutual TLS (TLS 1.3 preferred) with keys stored securely on each device. |
| **You control every session** | A remembered PC cannot connect on its own — you tap **Connect** on your phone, and an ongoing notification always lets you **Disconnect** in one tap. |
| **Mirroring is optional** | Just want to send files and control music? You can skip Developer options and Wireless debugging completely. |

---

## Before You Start

- **PC:** Windows 10 or 11 (64-bit / x64). The .NET 8 desktop runtime is already bundled inside the installer.
- **Phone:** Android 8 or newer. Screen mirroring over Wi-Fi needs **Android 11+** with Wireless debugging.
- **Network:** Put both devices on the **same home Wi-Fi** (a PC plugged into the same router via Ethernet works too). Avoid Guest Wi-Fi — it usually blocks devices from seeing each other.

---

## Install on Windows

1. Click **[Download for Windows](https://github.com/BOBBY0-0/LinkScreen/releases/latest/download/LinkScreen-Setup.exe)** at the top of this page.
2. Open **File Explorer → Downloads** and double-click **`LinkScreen-Setup.exe`**.
3. If Windows SmartScreen says *"Windows protected your PC"*:
   - This is normal because the installer is self-published and **unsigned**.
   - Click **More info → Run anyway** only if you downloaded it from **`BOBBY0-0/LinkScreen`** on GitHub.
   - *(Want to double-check the file first? Compare the SHA-256 checksum under [Verify your download](#verify-your-download).)*
4. Follow the installer prompts using the default location, then launch **LinkScreen**.
5. If Windows Firewall pops up, check **Private networks** and leave **Public networks** unchecked.
6. Leave LinkScreen running in the background.

> **Can't find the window later?** Click the small **`^`** arrow next to your taskbar clock, right-click the **LinkScreen** icon, and choose **Open LinkScreen**.

---

## Install on Android

Because LinkScreen is installed directly from GitHub instead of Google Play, Android shows extra security prompts (like **Google Play Protect**, **Auto Blocker** on Samsung, and **Install unknown apps**).

We put the complete, step-by-step guide — with screenshots for every screen and the direct APK download button — on its own clean page:

### → **[Open the Android Installation Guide](docs/INSTALL-ANDROID.md)**

---

## Pair Your Devices

You only need to pair **once**. Both apps remember each other afterward.

1. Open **LinkScreen** on both your Windows PC and Android phone (same Wi-Fi).
2. On your phone, tap **Let's Go**. On **Quick Setup**, allow **Notifications** (required so Android can show which PC is connected and give you a Disconnect button).
   - *Optional permissions:* **Notification Sync** lets your PC see phone notifications. **Stay Awake** helps keep background Wi-Fi steady. **Wireless debugging** is only for mirroring. You can skip any of these for now.
3. Tap **Find My PC** on Android.
4. Wait a moment for the request to appear on Windows.
5. **Compare the symbols on both screens** in exact order. If anything doesn't match, cancel immediately. *(There is no PIN to type.)*
6. Tap **They match** on Android and click **Allow** on Windows within **60 seconds**.
7. Tap **Finish Setup** if shown.

Seeing **Disconnected** right after pairing is completely normal — it just means your devices trust each other and are waiting for you to start a session.

---

## Connect Anytime

Whenever you want to use LinkScreen:

1. Make sure **LinkScreen** is running on your Windows PC.
2. Open **LinkScreen** on your phone and tap **Connect to PC** (or **Connect over Wi-Fi**).
3. Check that it worked:
   - **Android:** Pull down the notification shade — you should see your PC name and a **Disconnect** button.
   - **Windows:** Status changes from *Phone disconnected* to connected inside **Overview**.

**Good to know:**
- **Switching apps is fine** — LinkScreen stays active in the background.
- **Keep the connection notification on** — blocking or swiping it away ends PC access immediately.
- **Ending a session** — tap **Disconnect** on the phone or notification. To stop trusting a PC completely, use **Forget**.
- **Waiting for ADB?** You can still send files and use PC controls over Wi-Fi even when mirroring is off.

---

## Send Files & Control Media

### Phone → PC
1. Open **LinkScreen** on your phone and tap **Quick Share**.
2. Pick **Photos**, **Videos**, or **Files**, then select what you want to send.
3. Tap **Send to PC**.
4. On Windows, check the filename and click **Accept**.
5. Saved files appear in **`Downloads\LinkScreen`** (and inside the **Files** history tab).

### PC → Phone
1. On Windows, open the **Files** tab and find **Quick Share**.
2. Drag and drop any file onto **Drop files to send**.
3. On your phone, check the incoming request and tap **Accept**.
4. Saved files appear in **`Downloads/LinkScreen`** (Android 10+).

### PC Controls
Open **Controls** on your phone to pause, play, or skip media on your Windows PC. Save open work before using power controls.

---

## Mirror Your Phone Screen

> **Optional.** Only needed if you want to view and control your phone screen inside a Windows window. If you just want file transfers and PC controls, you can stop here.

Mirroring uses Android's built-in **Wireless debugging (ADB)** over your home Wi-Fi.

### 1. Turn on Wireless debugging on Android

1. Make sure **LinkScreen is already connected** on Wi-Fi.
2. Open phone **Settings** and search for **Wireless debugging**.
   - **Don't see it?** Open **Settings → About phone** (on Samsung, tap **Software information** first) and tap **Build number** 7 times to unlock **Developer options**.
3. Turn **Wireless debugging** **ON** *(only on your trusted home Wi-Fi)*.
4. Tap the **words** *"Wireless debugging"* (not just the switch) to open the pairing page.

<p>
  <img src="docs/screenshots/wireless-debugging.png" width="380" alt="Wireless debugging toggle in Android Developer options">
</p>

### 2. Pair Wireless debugging with Windows (once)

1. On **Windows**, click **Pair Wireless debugging**.
2. On **Android**, tap **Pair device with pairing code**. Leave that pop-up open.
3. Copy the **IP address & port** from that pop-up into Windows *(note: the main Wireless debugging screen shows a different port — always use the pop-up's port)*.
4. Type the **6-digit code** from the pop-up into Windows and click **Pair Device**.
5. Once ready, click **Open Control Window** (or **Open Mirror**).

**Next time:** Leave **Auto-reconnect** enabled in LinkScreen Settings on your phone. Whenever you turn Wireless debugging back on during an active session, LinkScreen automatically finds the new port.

**Done mirroring?** Disconnect in LinkScreen, and turn off Wireless debugging when you don't need it. To remove your PC's debugging trust, go to **Wireless debugging → Paired devices → your PC → Forget**.

---

## Troubleshooting

<details>
<summary><strong>The Android APK won't install or says blocked</strong></summary>

Check the exact prompt title and follow our **[Android Installation Guide](docs/INSTALL-ANDROID.md)** — it covers:
- **Google Play Protect** blocking installation (with step-by-step Play Store instructions)
- **Samsung Auto Blocker** blocking sideloaded APKs
- **Install unknown apps** permission for Chrome / My Files
- **App not installed** (check storage space, Android 8+, and whether the APK finished downloading)

</details>

<details>
<summary><strong>"Find My PC" keeps searching forever</strong></summary>

- Confirm **LinkScreen** is running on Windows and both devices are on the **same home Wi-Fi** (not Guest Wi-Fi, not mobile data).
- Allow `LinkScreen.exe` through **Windows Firewall** on **Private networks**.
- Check that your router doesn't have **AP / Client Isolation** enabled.
- *For network admins:* LinkScreen uses **UDP 27194** (discovery), **TCP 27193** (control), and **TCP 27196** (file transfers) on the local LAN only. No port forwarding is needed.

</details>

<details>
<summary><strong>Paired, but keeps disconnecting in the background</strong></summary>

- Update both Windows and Android to the latest version (**v5.1.4**).
- On Android, make sure **Notifications** and the **Background connection** category are allowed for LinkScreen.
- On **Samsung Galaxy** phones: **App info → Battery → Unrestricted**, and add LinkScreen to **Never auto sleeping apps** under *Device care → Battery → Background usage limits*.
- Reopen LinkScreen on your phone and tap **Connect to PC** again. You usually don't need to forget your PC.

</details>

<details>
<summary><strong>Files work, but mirroring says "Waiting for ADB"</strong></summary>

Your Wi-Fi link is healthy! Just confirm **Wireless debugging** is switched ON on the phone and wait a few seconds for auto-discovery. If your PC is no longer listed under **Wireless debugging → Paired devices**, pair again using a fresh **Pair device with pairing code** pop-up.

</details>

---

## Update LinkScreen

Always update **both** Windows and Android to keep everything working smoothly. Your existing pairing is preserved.

- **Windows:** Open LinkScreen → **Check Updates** (or run the latest `LinkScreen-Setup.exe`).
- **Android:** Open **LinkScreen → Settings → Version** (or download the latest APK via the **[Android Guide](docs/INSTALL-ANDROID.md)** and choose **Update**).

See **[Latest Release Notes](https://github.com/BOBBY0-0/LinkScreen/releases/latest)** · **[version.json](version.json)**

---

## Verify Your Download

<details>
<summary><strong>Official v5.1.4 SHA-256 checksums</strong></summary>

In PowerShell inside your `Downloads` folder:

```powershell
Get-FileHash .\LinkScreen-Setup.exe -Algorithm SHA256
Get-FileHash .\LinkScreen.apk -Algorithm SHA256
```

| File | Size | SHA-256 |
| :--- | ---: | :--- |
| **`LinkScreen-Setup.exe`** | 64,804,478 bytes | `F082BB87EEBBEACDE2C99F72E5470454B2E8303339FC8AB819F725D9BFE26C23` |
| **`LinkScreen.apk`** | 17,144,438 bytes | `ABBCFF923A200FC16B5DDB8CDCB7A4AE47833724A4FAAC7B7DBADF57937B3FAD` |

Compare every character. If a value doesn't match, delete the file and re-download from official GitHub Releases.

</details>

---

## Credits & Support

Created by **Bobby** · Discord: **`sam0_0o`**

When asking for help, share your Windows version, Android version, both LinkScreen versions, and the exact message shown on screen. **Remove personal PC names, IP addresses, pairing codes, and private notifications before sharing screenshots.**

Built with [scrcpy](https://github.com/Genymobile/scrcpy) (Apache 2.0), [CameraX](https://developer.android.com/media/camera/camerax), [ZXing](https://github.com/zxing/zxing), and [Bouncy Castle](https://www.bouncycastle.org/).

<sub>This repository distributes the official LinkScreen releases, documentation, and update metadata. Application source code is private.</sub>
