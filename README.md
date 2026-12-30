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
- Root (KernelSU, Magisk or similar)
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
4. Reboot.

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

## Bahasa Indonesia

### Fitur

- 5 gaya: Tebal, Tinggi, Ramping, Tumpuk tebal, Tumpuk tipis
- Jalan di layar kunci, always-on display, dan pustaka gaya
- Efek depth: objek di wallpaper bisa ada di depan angkanya
- Jam bisa digeser ke atas atau bawah lewat editor
- 3 ukuran buat jam Tinggi: Small, Medium, Large
- Font, ketebalan, dan warna diatur dari editor HyperOS biasa
- Mengecil jadi satu baris kalau ada notifikasi
- Jam bawaan nggak diubah

### Yang dibutuhin

- HyperOS 3 dengan Android 16
- Root (KernelSU, Magisk, atau sejenisnya)
- Zygisk dan LSPosed

Nggak butuh modul disable signature verification, dan nggak ada app sistem yang diganti.

Udah dites di POCO M6 Pro 4G. Versi sebelumnya juga jalan di Redmi Note 13 4G. HP lain belum dites.

### Cara pasang

1. Download `HyperKlok.apk` dari [Releases](../../releases), terus pasang. Kalau update, timpa aja versi lamanya.
2. Buka LSPosed > Modul > HyperKlok, terus aktifin.
3. Centang 3 app ini:
   - System UI (`com.android.systemui`)
   - Always-on display (`com.miui.aod`)
   - Themes (`com.android.thememanager`)
4. Reboot.

### Cara pakai

1. Buka Settings > Personalisation, terus pilih **New set** atau edit yang lagi dipakai.
2. Pilih kartu HyperKlok di baris Classic, atau tap jamnya buat ganti gaya.
3. Buat geser jam, tahan angkanya sampai geter, terus tarik ke atas atau bawah.
4. Buat ganti ukuran, pilih jam Tinggi, tap jamnya, terus buka tab **Fonts**.
5. Tap **Apply**.

### Kalau ada masalah

- Kalau System UI restart 4 kali berturut-turut dalam waktu dekat, modulnya mati sendiri. Tunggu 2 menit, terus restart HP buat nyoba lagi.
- Buat ngehapus, matiin modulnya di LSPosed terus reboot. Jamnya balik ke Classic biasa.
- Kalau kartu di Personalisation masih nampilin jam lama habis update, reboot.
- Kalau lapor bug, sertain tipe HP, versi HyperOS, dan hasil perintah ini:

```
adb shell settings get global riskigma_big_clock_salah
```

## Credits

Made by [riskisigma](https://github.com/riskisigma).

Not affiliated with Xiaomi. Use at your own risk.
