<p align="center"><img src="docs/screenshots/linkscreen-icon.png" width="76" height="76" alt=""></p>

# LinkScreen

Send files between your Android phone and Windows PC over your home Wi-Fi. You can also control music on the PC or open your phone screen in a window.

**First time here?** Install the app on both devices. Open this page on your PC for the blue button and on your phone for the green one.

[![Download LinkScreen for Windows, 64-bit installer](docs/windows.svg)](https://github.com/BOBBY0-0/LinkScreen/releases/latest/download/LinkScreen-Setup.exe)

[![Android installation guide and download](docs/android-guide.svg)](#install-on-android)

**Already installed?** [Pair your devices](#pair-your-devices) · [Connect again](#connect-from-your-phone) · [Send a file](#send-a-file) · [Mirror the phone](#mirror-your-phone) · [Get help](#troubleshooting)

## Before you start

- **PC** — Windows 10 or 11, 64-bit (x64).
- **Phone** — Android 8 or newer. Mirroring over Wi-Fi needs Android 11 or newer with Wireless debugging.
- **Network** — Connect both to the same trusted home network. A PC plugged into the same router with an Ethernet cable can work too. Guest Wi-Fi may keep devices apart.

**Only want files?** Skip Developer options and Wireless debugging. You can send files and use PC controls over the encrypted Wi-Fi connection.

## Install on Windows

1. On the PC, click **Download for Windows** above. Open **File Explorer → Downloads** and look for `LinkScreen-Setup.exe`.
2. Confirm you downloaded it from **BOBBY0-0/LinkScreen** on GitHub. This Windows installer is unsigned. If Windows or your security software blocks it, stop and [check the download](#check-your-download). Ask your administrator if the PC is managed.
3. Double-click the installer. Choose the suggested location and click **Install**. Finish setup and launch **LinkScreen**.
4. If Windows asks for firewall access, allow it only on a trusted **Private** network. Leave **Public** unchecked.
5. Leave LinkScreen running. If you see the welcome guide, you can choose **Do later** and follow this page. The browser extension is optional.

Can't see the window? Look beside the clock, click the small **^** to show hidden icons, then right-click LinkScreen and choose **Open LinkScreen**.

## Install on Android

**Read these steps first.** The green download button is at the end of this section. An **APK** is an Android installation file. This one comes from GitHub, outside Google Play.

1. **Download on your phone.** Use the button below these instructions. The file should be named `LinkScreen.apk`. Only continue if you chose this download yourself and trust its source.
2. **Open the file.** In your browser, open the menu and tap **Downloads**. Or open **Files** (called **My Files** on Samsung), go to **Downloads** and tap the APK once.
3. **Read the exact message.** If you see the normal **Install** prompt, continue to step 4. If Android asks for permission or shows a warning, match the message to the examples below first.
4. **Install and open.** Check the app name is **LinkScreen**. Tap **Install**, wait for **App installed**, then tap **Open**. If you tapped **Done**, find LinkScreen in your apps.
5. **Restore the previous permission.** If you allowed your browser or file manager to install apps just for this download, turn that permission back off. You can still use LinkScreen afterward.

### Android asks to allow this source

**Look for** “Your phone isn't allowed to install unknown apps from this source” or a similar message with a **Settings** button.

This permission belongs to the app that opened the file. Opening it in Chrome and opening it in My Files can lead to different settings.

1. Tap **Settings** on that prompt. Confirm the name at the top matches the browser or file manager you just used.
2. If you trust the download, turn on **Allow from this source**. Samsung may call it **Allow permission**. Give this permission only to that one app.
3. Tap the back arrow. If the installer doesn't return, open the same APK again from the same app.
4. After installing, open **Settings**, search for **Install unknown apps**, choose the same app and turn the switch back off if you enabled it for LinkScreen. Do this even if you cancel the installation.

<img src="docs/screenshots/install-source.png" width="348" alt="Samsung Install unknown apps page for Chrome, showing the Allow permission switch on and Android's risk warning.">

*Example with Chrome on Samsung. This shows the allowed state. The switch goes off again after a one-time install.*

On Pixel phones the path is **Settings → Apps → Special app access → Install unknown apps**. [Google's instructions for allowing and removing access](https://support.google.com/pixelphone/answer/7391672?hl=en)

### Samsung says Auto Blocker stopped installation

<img src="docs/screenshots/auto-blocker.png" width="348" alt="Auto Blocker entry in Samsung Security and privacy settings.">

On a Galaxy phone, open **Settings → Security and privacy → Auto Blocker** to check whether this is the protection named in your warning. It can stop apps from outside approved stores even when you know where the file came from.

If Auto Blocker is stopping the install, leave it enabled. The browser permission above won't resolve that block. Use an approved distribution channel if one is available, or ask the device administrator or developer for help. [Samsung's Auto Blocker guide](https://www.samsung.com/uk/support/mobile-devices/protect-your-galaxy-device-with-the-new-auto-blocker-feature/)

### Google Play Protect asks to scan

<img src="docs/screenshots/play-protect-scan.png" width="320" alt="Google Play Protect example with App scan recommended for LinkScreen.">

**App scan recommended** means Google is offering to check the app. Choose **Scan app** if you agree to send it to Google, then wait for the result. You can also cancel. If a warning or block appears, stop.

### Google Play Protect blocks the app

<img src="docs/screenshots/play-protect-block.png" width="320" alt="Google Play Protect example with App blocked to protect your device and a warning about sensitive data.">

**App blocked to protect your device**, **Harmful app blocked**, or a warning about identity theft or fraud means you should **stop the installation**. Keep Play Protect on. Changing the browser permission won't clear a security block.

Tell the developer the exact message, Android version and LinkScreen version. Leave out account details, network information and private screenshots. The developer can investigate and request a review. A matching checksum alone cannot establish safety.

*These two Play Protect examples come from an earlier LinkScreen guide. Your phone may show different wording. They don't establish why a specific download was flagged.*

[How Google Play Protect works](https://support.google.com/googleplay/answer/2812853?hl=en) · [Google's warning examples and review process](https://developers.google.com/android/play-protect/warning-dev-guidance)

### Ready to install?

Use this button on your Android phone. If a work or school policy blocks installation, contact your administrator.

[![Download the latest LinkScreen.apk for Android](docs/android-apk.svg)](https://github.com/BOBBY0-0/LinkScreen/releases/latest/download/LinkScreen.apk)

After installation, open LinkScreen on both devices.

## Pair your devices

**Pairing remembers your PC.** Usually you do this once. The phone will ask separately before starting a session.

### First launch on the phone

1. Tap **Let's Go**. On **Quick Setup**, check **Same Wi-Fi**.
2. For **Notifications**, tap **Allow** and accept Android's notification prompt. This lets LinkScreen show which PC has access and gives you a Disconnect button.
3. Decide which optional features you want. You can leave some rows unfinished and still tap **Next: Connect PC**.

<img src="docs/screenshots/allow-notifications.png" width="348" alt="LinkScreen app settings with Allow notifications turned on.">

**Which permissions do I need?**

- **Notifications** is needed to connect, even for files. If you missed the prompt, open **Settings → Apps → LinkScreen → Notifications**. Allow notifications and leave **Background connection** enabled if categories are shown.
- **Notification Sync** is optional. It can let your PC read and dismiss other apps' notifications, including private messages. You can skip this for file sharing and mirroring. If Android says **Restricted setting**, leave it off and [read Google's guidance](https://support.google.com/android/answer/12623953?hl=en).
- **Stay Awake** relates to background battery use. You can start with your normal battery settings.
- **Wireless Debugging** is for features such as mirroring. You can skip it for now.

### Confirm the same PC on both screens

1. **Windows** — Keep LinkScreen open. If you already see a request you didn't start, decline it.
2. **Android** — Tap **Find My PC**. Wait for the request to appear on the PC.
3. **Both screens** — Check the PC identity and compare the symbols in order. If anything differs, cancel. There is no LinkScreen PIN to enter.
4. **Android** — Tap **They match**. **Windows** — Click **Allow** for that phone. Complete both prompts within about a minute.
5. **Android** — Tap **Finish Setup** if shown. Seeing **Disconnected** at this point is normal. The devices are paired and waiting for you.

## Connect from your phone

Each time you want to start a new session, run LinkScreen on Windows. On the phone, open LinkScreen and tap **Connect to PC** or **Connect over Wi-Fi**. If Android asked for notification permission, return and tap Connect again.

<img src="docs/screenshots/phone-connect.png" width="310" alt="A paired phone showing Disconnected and the Connect to PC button. The computer details are covered.">

**Check that it worked.** Pull down the notification shade on Android. LinkScreen should show the connected PC and **Disconnect**. On Windows, open **Overview** and look for the connected phone app. If Windows also says **Waiting for ADB**, you can still try a file transfer.

- **Switch apps** normally. The active session can stay connected in the background.
- **End access** by tapping **Disconnect** on the phone or its ongoing notification. Closing the mirror window or leaving the app can keep Wi-Fi features active.
- **Come back later** by tapping Connect on the phone again. A remembered PC cannot start a new LinkScreen session by itself.
- **Stop trusting a PC** with **Forget** if you no longer use it. This removes the saved LinkScreen pairing. Android's separate Wireless debugging pairing has its own settings.

Keep the connection notification visible. Blocking or dismissing it ends LinkScreen access. If Android stops the background service, reopen the phone app and connect again.

## Send a file

Start with a small, non-private file. Use **Quick Share inside LinkScreen** on your connected devices.

**Phone to PC**

1. On the phone, tap **Quick Share**.
2. Choose **Photos**, **Videos** or **Files**. Select an item and confirm the selection.
3. Tap **Send 1 File to PC**. The number changes with your selection.
4. On Windows, check the incoming file name and save location. Click **Accept** for the file you expect.
5. Open **Files** in LinkScreen to check the transfer history. The default receiving folder is **Downloads → LinkScreen**.

**PC to phone**

1. On Windows, open **Files**. Look for the **Quick Share** area.
2. Drag a file from File Explorer onto **Drop files to send**.
3. On your phone, open LinkScreen and check the incoming request. Tap **Accept 1 file** for the file you expect. Decline unexpected requests.
4. Keep the session connected until the transfer finishes. On Android 10 and newer, look in **Downloads → LinkScreen**. Older phones use the app's downloads folder.

You can also open **Controls** or **PC controls** on the phone to pause or skip music on your computer. Use power controls carefully and save open work first.

## Mirror your phone

**Optional.** Mirroring shows your phone screen in a Windows control window. It uses Android's developer connection, called **ADB**. This gives the computer powerful access independently of LinkScreen. Use it only with your own trusted computer and network.

### Enable Wireless debugging on Android

1. Make sure [LinkScreen is connected](#connect-from-your-phone). On Android 11 or newer, search phone Settings for **Wireless debugging**.
2. If it's missing, open **Settings → About phone**. On Samsung, open **Software information** too. Tap **Build number** seven times. If asked, verify your screen lock privately on the phone.
3. Return to Settings and look for **Developer options**, sometimes under **System**.
4. Turn on **Wireless debugging** only on your trusted Wi-Fi. If Android asks, check the network carefully before allowing it. Tap the words **Wireless debugging** to open the full page.

<img src="docs/screenshots/wireless-debugging.png" width="348" alt="Wireless debugging row on Samsung, with the switch on the right. Tap the text to open pairing options.">

### Pair Android debugging with Windows

If Windows already shows mirroring is ready, skip to step 4.

1. **Windows** — Choose **Pair Wireless debugging** in LinkScreen.
2. **Android** — On the Wireless debugging page, tap **Pair device with pairing code**. Keep that temporary pop-up open.
3. **Windows** — Copy the **IP address & port** from that pop-up into the matching field. Use the six digits from the same pop-up for **Android debugging code** and click **Pair Device**. The main settings page can show a different port. Keep the code private.
4. **Windows** — Once ready, click **Open Control Window** or **Open Mirror**. If the mirror opened automatically, you're ready.

**For next time** — During an active phone-approved session, turning Wireless debugging off can leave files and controls available. When you turn it back on, LinkScreen can find the new port automatically with **LinkScreen → Settings → Auto-reconnect** enabled on your phone. If you ended the session, tap Connect on the phone first.

**When you're finished** — Disconnect in LinkScreen. For separate Android debugging access, turn off Wireless debugging when you no longer need it. To revoke a computer's debugging trust, open **Wireless debugging → Paired devices**, select the computer and tap **Forget**. [Android's official Wireless debugging guide](https://developer.android.com/tools/adb#connect-to-a-device-over-wi-fi)

## Troubleshooting

<details>
<summary><strong>The APK won't install</strong></summary>

Read the title of the message before changing anything.

- [Android asks for permission for this source](#android-asks-to-allow-this-source)
- [Samsung Auto Blocker stopped installation](#samsung-says-auto-blocker-stopped-installation)
- [Play Protect wants a scan](#google-play-protect-asks-to-scan)
- [Play Protect blocked the app](#google-play-protect-blocks-the-app)

If you only see **App not installed**, check free storage, Android version and whether the download completed. If an update conflicts with an existing installation, keep your current app and data. Check that both releases came from the same publisher before asking for help.

</details>

<details>
<summary><strong>Find My PC keeps searching</strong></summary>

Make sure Windows LinkScreen is running. Check both devices are on the same home network. Avoid guest Wi-Fi and networks that isolate devices. Confirm LinkScreen is allowed through the Windows firewall on your trusted private network. Return to **Find My PC** if the request expired.

For network administrators, LinkScreen uses UDP 27194 for discovery, TCP 27193 for app control and TCP 27196 for files. Keep these local. No router port forwarding is needed.

</details>

<details>
<summary><strong>Paired, but disconnected or repeatedly connecting</strong></summary>

1. Use the latest LinkScreen on both devices. Open the Windows app.
2. On Android, check that LinkScreen notifications and the **Background connection** category are allowed.
3. Tap **Connect to PC** or **Connect over Wi-Fi** on the phone. Keep both devices on the same network.
4. If switching apps ends the session, check whether Android stopped LinkScreen or the ongoing notification was dismissed. Reopen the app and reconnect. You usually won't need to forget the PC.

</details>

<details>
<summary><strong>Files work, but the mirror says Waiting for ADB</strong></summary>

Your Wi-Fi link is working. Check **Wireless debugging** on the phone and leave the devices on the same network. Allow a short time for discovery after turning it back on.

If Android no longer lists the PC under **Paired devices**, or Windows reports that Android declined access, [pair Wireless debugging](#pair-android-debugging-with-windows) with a fresh pop-up. An expired code or the main page's port can cause pairing to fail. Keep the existing LinkScreen app pairing.

</details>

## Update LinkScreen

Update both devices and keep your saved pairing. On Windows, use **Check Updates**. On Android, open **LinkScreen → Settings → Version**. Internet access is needed to check GitHub. **Offline** during an update check can happen while local Wi-Fi sharing works.

You can also run the new [Windows installer](https://github.com/BOBBY0-0/LinkScreen/releases/latest/download/LinkScreen-Setup.exe) and follow the [Android installation guide](#install-on-android) again. Choose **Update** if Android recognizes the existing app. Keep your data by updating in place. After updating, start a new session from your phone.

[Release notes](https://github.com/BOBBY0-0/LinkScreen/releases/latest) · [Update information used by the apps](version.json)

## Check your download

<details>
<summary><strong>Compare a file with the official v5.1.4 SHA-256 checksums</strong></summary>

A checksum helps detect a different or incomplete file. Only compare the same version. If a newer release is available, use its published details instead.

On Windows, open **Downloads** in File Explorer. Right-click empty space and choose **Open in Terminal** if available. In PowerShell, run the line for the file you downloaded. Adjust the filename if your browser added a number.

```powershell
Get-FileHash .\LinkScreen-Setup.exe -Algorithm SHA256
Get-FileHash .\LinkScreen.apk -Algorithm SHA256
```

**Windows installer** · 64,804,478 bytes

```text
F082BB87EEBBEACDE2C99F72E5470454B2E8303339FC8AB819F725D9BFE26C23
```

**Android APK** · 17,144,438 bytes

```text
ABBCFF923A200FC16B5DDB8CDCB7A4AE47833724A4FAAC7B7DBADF57937B3FAD
```

Compare every character. If the values differ, stop. If you suspect a security problem, contact the developer even if the values match.

</details>

## Credits and help

Created by **Bobby** · Discord `sam0_0o`

When asking for help, include your Windows and Android versions, both LinkScreen versions and the exact message you see. Remove names, account details, network addresses, pairing codes and private notifications from screenshots.

LinkScreen uses [scrcpy](https://github.com/Genymobile/scrcpy) under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0), [CameraX](https://developer.android.com/media/camera/camerax), [ZXing](https://github.com/zxing/zxing) and [Bouncy Castle](https://www.bouncycastle.org/).

This repository distributes the apps, guide and update information. The LinkScreen application source is private.
