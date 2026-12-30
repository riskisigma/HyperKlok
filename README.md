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
