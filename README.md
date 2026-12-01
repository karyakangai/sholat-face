# Sholat Face — Islamic prayer-times watch face for Garmin

A glanceable, full-screen prayer-times watch face for **42 round Garmin watches** (MIP and AMOLED), written in Monkey C (Connect IQ). Designed on a Forerunner 955 Solar. The UI is in Bahasa Indonesia.

<p align="center">
  <img src="docs/on-wrist.jpg" width="320" alt="Sholat Face on a Forerunner 955 Solar">
  <img src="docs/preview.png" width="520" alt="Theme and style variants">
</p>

## Features
- **Rotating prayer ring.** The next prayer always sits at 12 o'clock in the accent colour, with the two prayers before and after it curving along the bezel. On Fridays, Dzuhur shows as JUM/JUMAT.
- **Big, glanceable layout with no empty space.** It shows the date, very large digits (solid or outline style, following the watch's 12/24 h setting), a countdown such as `ASHAR 1j 39m`, and a progress ring from the previous prayer to the next.
- **"Waktu masuk" state.** For the first N minutes after a prayer starts (15 by default), the countdown line shows `ASHAR 5m lalu`.
- **3 configurable data fields with vector icons:** heart rate, battery, steps, calories, Body Battery, stress, distance, floors, notifications, solar intensity, intensity minutes.
- **Hijri date along the bottom edge.** It uses the tabular (Kuwaiti) algorithm, rolls over at Maghrib, and can be adjusted by ±2 days. On watches without rotating fonts (vivoactive 5, Venu 2/2S/2 Plus, Forerunner 255 family, Instinct 3 AMOLED) the Hijri date is hidden so the prayer rows fit.
- **8 colour themes** tuned for the 64-colour MIP display.
- **Multi-device (v1.1).** The layout is designed at 260×260 px and scaled to every screen (218–454 px), with digit fonts pre-rendered per resolution.
- **AMOLED Always-On.** In sleep mode, burn-in-protected screens show only the outline time and the next prayer, shifted a few pixels every minute.

### Supported devices
Forerunner 165/165 Music, 255/255S (Music), 265/265S, 570, 955, 965, 970 · fēnix 7/7S/7X (Pro), fēnix 8 (AMOLED & Solar), fēnix E · epix (Gen 2) & epix Pro · Enduro 3 · Instinct 3 AMOLED · MARQ (Gen 2) & Aviator · Venu 2/2S/2 Plus, Venu 3/3S, Venu 4 · vívoactive 5/6

## How prayer times are computed
- **On the watch, offline.** The watch face uses a Monkey C port of the PrayTimes.org v2.3 astronomical algorithm, the same family of algorithm used by api.aladhan.com. All maths is done in `Double`, because a Julian date needs about 15 significant digits.
- **11 methods:** Kemenag RI (default), JAKIM, MUIS, MWL, ISNA, Egypt, Umm al-Qura, Karachi, Diyanet, Gulf, UOIF. Asr can use Shafi'i or Hanafi, and each prayer has its own minute adjustment.
- **Validated against api.aladhan.com.** Tested across 15 cities and all 11 methods, Fajr, Dhuhr, Maghrib and Isha match to the minute.
- **Asr quirk in api.aladhan.com.** The API's Asr drifts by about ±2 minutes depending on the time of day the request is made, because the library takes the sun's declination from the request clock rather than the prayer date. The watch uses the astronomically correct value.
- **Background calibration.** A background service compares the watch's times with api.aladhan.com through the phone: weekly by default, or every 3 days, daily, or off. It stores small per-prayer offsets (up to ±10 min) so that method-specific tunes, such as Diyanet's, are reproduced. Asr differences of ±2 minutes or less are ignored. The only data sent is the coordinates, the method and the Asr school.
- **Location.** Taken from the phone's weather location, then the last GPS fix, then the last activity location, so GPS is never switched on. Coordinates can also be entered manually. Jakarta is used until the first sync.
- **Battery use.** The schedule is computed once a day and the screen redraws once a minute.

## Project structure
```
source/
  SholatFaceApp.mc      app entry, background data handler, on-watch settings hook
  SholatFaceView.mc     layout & drawing (radial text, fit-to-width text, icons)
  PrayerTimes.mc        astronomical prayer-time + Hijri calculations
  Calibration.mc        aladhan.com calibration scheduling and offsets
  SholatService.mc      background web request (api.aladhan.com)
  SholatSettings.mc     on-watch Menu2 settings (works for sideloaded apps)
resources/              properties, phone settings, strings, bitmap fonts
tools/mkfont.py         generates the AngelCode BMFont digit fonts (Bebas Neue)
tools/preview.py        renders the 260×260 layout preview used during design
store/                  Connect IQ Store icon and screenshots
```

## Build
Requirements: the Connect IQ SDK (tested with 9.3), the Forerunner 955 device files, and your own developer key.
```bash
monkeyc -f monkey.jungle -d fr955 -o bin/SholatFace.prg -y developer_key.der -r   # sideload build
monkeyc -f monkey.jungle -e -o bin/SholatFace.iq -y developer_key.der -r          # store package
```

## Install (sideload)
1. Connect the watch to a Mac and open it with [OpenMTP](https://openmtp.ganeshrvel.com). On Windows, use File Explorer.
2. Copy `SholatFace.prg` into `GARMIN/APPS`, then unplug the watch.
3. On the watch, hold **UP** → **Watch Face** → **Sholat Face**.
4. To change settings, hold **UP** → **Watch Face** → **Sholat Face** → **Customize**.

## Limitations
Garmin does not let watch faces vibrate or sound alarms, so reminders are visual only: the countdown, the colour, and the "WAKTU …" state.

## Ringkasan (ID)
Watch face jadwal sholat untuk Garmin Forerunner 955 Solar:
- Sholat berikutnya selalu tampil di atas, dengan hitung mundur besar dan angka jam besar.
- Waktu sholat dihitung offline di jam dengan metode Kemenag RI (default) dan 10 metode lain.
- Kalibrasi mingguan otomatis ke api.aladhan.com lewat HP.
- Ada koreksi menit untuk tiap waktu sholat, tanggal Hijriah, dan 3 data pilihan.
- Semua setelan bisa diubah langsung dari jam.

## Credits & license
- Code © 2026 Febi Hariadi, released under the [MIT License](LICENSE).
- Prayer-time algorithm based on [PrayTimes.org](http://praytimes.org) by Hamid Zarrabi-Zadeh.
- Digit font: [Bebas Neue](https://fonts.google.com/specimen/Bebas+Neue), SIL Open Font License ([docs/OFL-BebasNeue.txt](docs/OFL-BebasNeue.txt)).
- Calibration data: [api.aladhan.com](https://aladhan.com/prayer-times-api). See [PRIVACY.md](PRIVACY.md).
