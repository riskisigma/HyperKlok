# HyperKlok

LSPosed module that adds 5 big lock screen clocks to HyperOS 3. They sit in the **Classic** row, next to the built-in clocks, and also work on the always-on display.

[English](#english) | [Bahasa Indonesia](#bahasa-indonesia)

> **Status:** the first release, 4.0, is coming soon. / Rilis pertama, 4.0, segera nyusul.

## English

### Features

- 5 styles: Bold, Tall, Slim, Stacked bold, Stacked thin
- Works on the lock screen, the always-on display and in the style library
- Depth effect: the subject of your wallpaper can stand in front of the digits
- Move the clock up or down in the editor
- 3 sizes for the Tall clock: Small, Medium, Large
- Fonts, thickness and colours from the normal HyperOS editor
- Shrinks to one row when there are notifications
- The built-in clocks stay as they are

### Requirements

- HyperOS 3 on Android 16
- Root or Temproot(KernelSU, Magisk or similar)
- Zygisk and LSPosed

You do not need a module that disables signature verification, and no system app is replaced.

Tested on POCO M6 Pro 4G. An earlier version also ran on Redmi Note 13 4G. Other phones are untested.

### Install

1. Download `HyperKlok.apk` from [Releases](../../releases) and install it. Updating? Install over the old version.
2. Open LSPosed > Modules > HyperKlok and enable it.
3. Tick these 3 apps:
   - System UI (`com.android.systemui`)
   - Always-on display (`com.miui.aod`)
   - Themes (`com.android.thememanager`)
4. Restart System UI.

### How to use

1. Open Settings > Personalisation, then tap **New set** or edit the current one.
2. Pick a HyperKlok card in the Classic row, or tap the clock to change its style.
3. To move the clock, hold the digits until it vibrates, then drag up or down.
4. To change the size, choose the Tall clock, tap it and open the **Fonts** tab.
5. Tap **Apply**.

### ScreenShoot
<img width="720" height="1600" alt="WhatsApp Image 2026-12-30 at 11 42 22 (1)" src="https://github.com/user-attachments/assets/3cdd4c14-f708-4737-9397-2e013334a8e5" />
<img width="720" height="1600" alt="WhatsApp Image 2026-12-30 at 11 42 21" src="https://github.com/user-attachments/assets/d37a24a7-7fd4-4e66-8c97-697e75c338b9" />
<img width="720" height="1600" alt="WhatsApp Image 2026-12-30 at 11 42 21 (2)" src="https://github.com/user-attachments/assets/45124218-65a1-48ce-a67d-bd8b295abd52" />
<img width="720" height="1600" alt="WhatsApp Image 2026-12-30 at 11 42 21 (1)" src="https://github.com/user-attachments/assets/885de220-6ee4-4eac-82a1-92568f4cec30" />
<img width="720" height="1600" alt="WhatsApp Image 2026-12-30 at 11 42 18" src="https://github.com/user-attachments/assets/8f63321a-b185-49b9-ae2a-28c0d73bd482" />
<img width="720" height="1600" alt="WhatsApp Image 2026-12-30 at 11 41 58" src="https://github.com/user-attachments/assets/963d9446-cfbc-4292-87a6-cc0c3d9a6a45" />
<img width="720" height="1600" alt="WhatsApp Image 2026-12-30 at 11 41 57" src="https://github.com/user-attachments/assets/a8389a1f-adac-4f04-9ee8-36a09ea6359c" />
<img width="720" height="1600" alt="WhatsApp Image 2026-12-30 at 11 41 57 (1)" src="https://github.com/user-attachments/assets/35c37aba-fed0-499a-b4b8-6a0ce68a5f00" />
<img width="720" height="1600" alt="WhatsApp Image 2026-12-30 at 11 41 56" src="https://github.com/user-attachments/assets/a690f134-d2b3-4151-9976-91d572306070" />
<img width="720" height="1600" alt="WhatsApp Image 2026-12-30 at 11 41 56 (1)" src="https://github.com/user-attachments/assets/dc06b6ea-0333-4f0b-b5cf-890eb32903f4" />
<img width="720" height="1600" alt="WhatsApp Image 2026-12-30 at 11 42 22" src="https://github.com/user-attachments/assets/30857eae-eeb2-414e-89d6-09bd98ff2391" />
<img width="720" height="1600" alt="WhatsApp Image 2026-12-30 at 11 42 22 (2)" src="https://github.com/user-attachments/assets/c6877777-62a7-44e4-8778-ee2dab086c28" />


### If something goes wrong

- If System UI restarts 4 times in quick succession, the module turns itself off. Wait 2 minutes, then restart the phone to try again.
- To remove it, disable the module in LSPosed and reboot. The clock goes back to normal Classic.
- If the Personalisation cards still show the old clock after an update, reboot.
- When you report a bug, include your phone model, HyperOS version and the output of:

```
adb shell settings get global riskigma_big_clock_salah
```

## Credits

Made by [riskisigma](https://github.com/riskisigma).
Telegram [module-Tmproot](https://t.me/module_temproot)

Not affiliated with Xiaomi. Use at your own risk.DWYOR
