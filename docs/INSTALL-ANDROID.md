<p align="left">
  <a href="../README.md">← Back to LinkScreen README</a>
</p>

# Install LinkScreen on Android

Follow these steps once on your Android phone (Android 8 or newer). The **Download LinkScreen.apk** button is at **Step 4** below.

> **Before you start:** LinkScreen is distributed directly on GitHub instead of the Google Play Store. Because of that, Android and Google Play Protect may warn you or block the install until you allow it temporarily. Read the short privacy note below first so you know exactly why.

---

## Why Does Android Warn or Block LinkScreen?

LinkScreen is **100% local-network only**:

- **No servers, no cloud, no tracking** — we do not collect, upload, or store any of your data. Zero ads, zero accounts, zero analytics.
- **Everything stays on your Wi-Fi** — files, controls, and notifications travel directly between your phone and your Windows PC over encrypted mutual TLS (`TLS 1.3`).
- **Why Play Protect flags it** — LinkScreen is not published on the Google Play Store, and it includes **Notification Sync** (sending your phone notifications to your PC), a persistent connection notification, and optional remote-control features. Android's automatic scanners often block unknown APKs that request notification access.

> **Safety reminder:** Only download `LinkScreen.apk` from the official **`BOBBY0-0/LinkScreen`** GitHub Releases page. **Always turn Google Play Protect back ON right after installing** (Step 5).

---

## Step 1 — Temporarily Pause Google Play Protect

If Play Protect blocks LinkScreen when you try to install it, pause scanning just long enough to install:

1. Open the **Google Play Store** app on your phone.
2. Tap your **profile picture** in the top-right corner.
3. Tap **Play Protect**.
4. Tap the **⚙ Settings gear icon** in the top-right corner *(circled in green below)*.
5. Turn **OFF** **Scan apps with Play Protect** and confirm **Turn off** if asked.

<p>
  <img src="screenshots/play-protect.png" width="340" alt="Google Play Protect screen with the Settings gear icon highlighted in the top-right corner">
</p>

*(You'll turn this right back ON in Step 5 once LinkScreen finishes installing.)*

---

## Step 2 — Check Samsung Auto Blocker *(Samsung Galaxy only)*

On Samsung Galaxy phones, **Auto Blocker** can block sideloaded APKs even if you already allowed your browser to install apps.

1. Open **Settings → Security and privacy**.
2. Scroll down to **Additional security settings** and check **Auto Blocker** *(highlighted below)*.
3. If it is blocking the APK, temporarily toggle **Auto Blocker** **OFF** just to install LinkScreen.

<p>
  <img src="screenshots/auto-blocker.png" width="340" alt="Samsung Security and privacy screen highlighting Auto Blocker">
</p>

*(You can turn Auto Blocker right back ON after installation — LinkScreen will keep working normally.)*

---

## Step 3 — Allow "Install unknown apps"

Android requires permission for the **exact app that opens the APK** (for example, **Chrome** or **My Files**).

1. When Android shows *"Your phone isn't allowed to install unknown apps from this source"*, tap **Settings**.
2. Check that the app name at the top matches the browser or file manager you used to open `LinkScreen.apk`.
3. Turn **ON** **Allow from this source** *(called **Allow permission** on Samsung)*.
4. Press **Back** to return to the installer.

<p>
  <img src="screenshots/install-unknown-apps.png" width="340" alt="Samsung Install unknown apps screen for Chrome with Allow permission turned on">
</p>

**Manual path if you don't see the pop-up:**
- **Samsung:** `Settings → Apps → ⋮ → Special access → Install unknown apps → Chrome (or My Files)`
- **Pixel / Stock Android:** `Settings → Apps → Special app access → Install unknown apps`

---

## Step 4 — Download & Install `LinkScreen.apk`

1. Tap the green button below on your **Android phone**.
2. Wait for **`LinkScreen.apk`** (16.4 MB) to finish downloading.
3. Open it from your browser's **Downloads** menu, or open **My Files / Files → Downloads** and tap **`LinkScreen.apk`**.
4. Verify the app name says **LinkScreen**, then tap **Install**.
5. Wait for **App installed**, then tap **Open** *(or **Done** and open it from your app drawer)*.

<p>
  <a href="https://github.com/BOBBY0-0/LinkScreen/releases/latest/download/LinkScreen.apk">
    <img src="btn-android-apk.svg" width="328" height="68" alt="Download LinkScreen.apk for Android 8+ (v5.1.11, 16.4 MB)">
  </a>
</p>

<sub>
  <strong>Official v5.1.11 SHA-256:</strong>
  <code>3548624FB6F4ADAC4D29B398C05AAED48B5313E06A31CFF3B2746E30EF0EEA22</code>
</sub>

---

## Step 5 — Turn Security Settings Back ON

Don't skip this! Once LinkScreen is installed, restore your phone's protections:

- [ ] **Google Play Protect:** Play Store → Profile icon → Play Protect → **⚙** → turn **Scan apps with Play Protect** back **ON**.
- [ ] **Auto Blocker** *(Samsung)*: Settings → Security and privacy → turn **Auto Blocker** back **ON** if you use it.
- [ ] **Install unknown apps:** Settings → search *Install unknown apps* → turn **OFF** permission for Chrome / My Files.

LinkScreen continues working normally after all three are restored.

---

## Step 6 — Allow Notifications on First Launch

When you open LinkScreen for the first time, tap **Allow** on the **Notifications** prompt. Android requires this so LinkScreen can show which PC is connected and give you a quick **Disconnect** button.

<p>
  <img src="screenshots/allow-notifications.png" width="340" alt="Samsung notification settings for LinkScreen with Allow notifications enabled">
</p>

| Permission | Required? | What it does |
| :--- | :---: | :--- |
| **Notifications** | **Yes** | Keeps the local Wi-Fi session alive and shows a **Disconnect** button with your PC name. |
| **Notification Sync** | Optional | Sends notifications from other apps to your PC (skip if you only want files or mirroring). |
| **Stay Awake / Unrestricted Battery** | Optional | Stops Samsung One UI from putting LinkScreen to sleep in the background. |
| **Wireless Debugging** | Optional | Only needed for screen mirroring &amp; remote control. |

---

## Next Step → Pair With Your PC

Now that LinkScreen is installed on both devices, head back to the main guide to pair them in under a minute:

### → **[Pair your devices](../README.md#pair-your-devices)**

---

## Android Install Troubleshooting

<details>
<summary><strong>It says "App not installed"</strong></summary>

- Make sure the APK finished downloading completely (`17,160,823 bytes` for v5.1.11).
- Check that your phone has enough free storage and is running **Android 8 or newer**.
- If you previously installed a different unofficial build of LinkScreen with a different signature, back up what you need, uninstall the old copy, and install the official GitHub APK.

</details>

<details>
<summary><strong>"Restricted setting" when turning on Notification Sync</strong></summary>

For sideloaded apps on Android 13+, Android restricts sensitive permissions until you allow them once:
1. Open **Settings → Apps → LinkScreen**.
2. Tap the **⋮** menu (top-right corner).
3. Tap **Allow restricted settings** and verify with your fingerprint or PIN.
4. Go back to LinkScreen and enable Notification Sync if you want it.

*(You can skip Notification Sync entirely if you only need file transfers and screen mirroring.)*

</details>

<details>
<summary><strong>Samsung stops reconnecting in the background</strong></summary>

1. Long-press the **LinkScreen** icon → **App info (i)** → **Battery** → choose **Unrestricted**.
2. Open **Settings → Device care → Battery → Background usage limits → Never auto sleeping apps** and add **LinkScreen**.

</details>

---

<p align="center">
  <a href="../README.md">← Back to LinkScreen README</a> &nbsp;·&nbsp;
  <a href="https://github.com/BOBBY0-0/LinkScreen/releases/latest">Latest Release Notes</a>
</p>
