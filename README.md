# Beam

Your wearable's health data on the Light Phone III: sleep, heart rate, Body Battery, stress and
workouts, in the Light Phone's own visual language. Read-only, everything stays on the phone, no
account.

The name comes from a light beam, and from beaming the data to the phone.

**Latest: [0.10.0](https://github.com/keegantaylor518/beam/releases)** · pre-release, tested on the
emulator, not yet on Light Phone hardware.

## What it does

- **The board.** Five lines, one number each: sleep, heart rate, Body Battery, stress, time
  trained. Pick any five from what your device records under Settings → Edit board.
- **A page behind every number.** Tap a line for the day: the number, a graphic that fills the
  screen (sleep stages, the day's heart rate, stress readings, hour-by-hour steps), and the figures.
  The corner switches to WEEK: the 7-day average, the days as bars, avg / high / low.
- **Workouts.** The route (or the exercises, for strength) with distance, pace, heart rate and
  calories. DETAILS has splits or sets, every recorded stream as a chart (heart rate, pace, power,
  cadence, elevation), and every other figure the device saved.
- **LightOS controls.** ‹ › in the bottom bar steps through days or workouts; tap the day for the
  calendar. One word in the top-right corner switches views. No color, no dividers, no menus inside
  menus.

## Devices

Anything [Gadgetbridge supports](https://gadgetbridge.org/gadgets/wearables/) works: Garmin,
Amazfit/Zepp, Xiaomi, Huawei/Honor, Fossil, Pebble, Withings, Coros, Bangle.js, Colmi rings and
more. Built and tested first with a Garmin Fenix 7X.

Not supported: Oura, Whoop and Fitbit. They keep their data in their own cloud services, which
Gadgetbridge can't reach.

## Install

1. Pair your device in LightOS Bluetooth settings.
2. Download `Beam-<version>.apk` from [Releases](https://github.com/keegantaylor518/beam/releases)
   and install it with the LightOS Tool Manager (Developer → Upload Tools) or adb.
3. Optional: in Tool Manager → Developer Keys, upload `beam-signing-key-sha256.txt` from the same
   release so LightOS treats Beam as a trusted build.
4. Open Beam. The first run asks for Bluetooth and goes straight to pairing.

On LightOS, Bluetooth pairing belongs to the operating system: Beam can't pair a device by itself.
Pair it in LightOS Bluetooth settings first, then come back to Beam and pick it from the list
(Menu → Device → Pair a device). On a regular Android phone, Beam can scan and pair on its own.

Beam has its own app ID (`io.github.keegantaylor518.beam`), so it installs next to Gadgetbridge or
Gadgetbridge Light. Releases are signed with one key; its SHA-256 is
`f383bdc854d37e21b9273ee675c3526b5834a2d705a94362a585e91abf89272b`.

## Why it isn't in the LightOS tool store

The [Light SDK](https://github.com/lightphone/light-sdk) doesn't give tools Bluetooth access yet,
so Beam is a regular Android app built in Light's style and sideloaded. The interface follows the
SDK's rules (type scale, grid, top and bottom bars, scroll view, haptics) so it can move into the
SDK when Bluetooth arrives.

## Develop

Requirements: JDK 21 and the Android SDK (platform 37, build-tools 36).

```text
./gradlew :app:assembleMainlineDebug      # debug build
./gradlew :app:assembleMainlineRelease \
  -Drelease_store_file=… -Drelease_store_password=… \
  -Drelease_key_alias=beam -Drelease_key_password=…   # signed release
```

Debug builds have Menu → Load sample data: a test device with generated sleep, heart rate,
stress, Body Battery and workouts (a GPS run with splits, a strength session with sets), so every
screen can be checked without a device. The Android Studio emulator with a 1080×1240 Light Phone
III profile is the closest thing to the real screen.

Where Beam's code lives:

| Path (under `app/src/main/java/nodomain/freeyourgadget/gadgetbridge/`) | What |
| --- | --- |
| `ui/light/` | The Light component kit: type, top and bottom bars, lists, charts, scroll view |
| `activities/beam/` | Beam's screens: day pages, workouts, calendar, Edit board, first run |
| `widgets/impl/` | The board's lines (each stat's number and which page it opens) |
| `activities/LightSettingsActivity.kt`, `activities/BeamMenuActivity.kt` | Settings and Menu |

Everything else is Gadgetbridge: device drivers, sync, the database. Gadgetbridge's
[developer documentation](https://gadgetbridge.org/internals/development/project-overview/) covers
that side.

Release builds are signed with a keystore that is never committed to this repository.

See [CHANGELOG.md](CHANGELOG.md) for what changed in each release.

## Problems and feedback

Open an issue on [this repository](https://github.com/keegantaylor518/beam/issues). Say which
device you use and what you expected to see. For crashes or sync trouble, a log helps: with the
phone on USB and adb set up, run

```text
adb logcat --pid=$(adb shell pidof io.github.keegantaylor518.beam) > beam.log
```

reproduce the problem, then attach `beam.log`. If the phone crashes during device discovery,
turn off any "privacy guard" style feature while pairing.

Problems in a device driver itself (a watch that won't sync at all, or wrong numbers from the
device) usually belong upstream in
[Gadgetbridge's issue tracker](https://codeberg.org/Freeyourgadget/Gadgetbridge/issues), where
support for new devices is also added. Beam picks those changes up when it updates its
Gadgetbridge base.

## History

Beam started as a fork of Gadgetbridge Light in
[keegantaylor518/Beamforked](https://github.com/keegantaylor518/Beamforked) (branch `beam`), which
keeps the full history up to 0.10.0, including Gadgetbridge's. This repository starts from the
0.10.0 source.

## License and credits

AGPL-3.0, like the projects it's built on. See [LICENSE](LICENSE).

- [Gadgetbridge](https://codeberg.org/Freeyourgadget/Gadgetbridge) does the Bluetooth, the device
  protocols and the data. Beam wouldn't exist without it.
- [Gadgetbridge Light](https://github.com/jbriones95/GadgetbridgeLight) by jbriones95 first brought
  it to LightOS.
- Interface pieces are ported from the [Light SDK](https://github.com/lightphone/light-sdk)
  (MIT, see [LICENSE-light-sdk](LICENSE-light-sdk)).

### Gadgetbridge authors
#### Core Team (in order of first code contribution)

* Andreas Shimokawa
* Carsten Pfeiffer
* Daniele Gobbetti
* Petr Vaněk

#### Additional contributors
* João Paulo Barraca (HPlus)
* Vitaly Svyastyn (NO.1 F1)
* Sami Alaoui (Teclast H30)
* "ladbsoft" (XWatch)
* Sebastian Kranz (ZeTime)
* Vadim Kaushan (ID115)
* "maxirnilian" (Lenovo Watch 9)
* "ksiwczynski", "mkusnierz", "mamutcho" (Lenovo Watch X Plus)
* Andreas Böhler (Casio)
* Jean-François Greffier (Mi Scale 2)
* Johannes Schmitt (BFH-16)
* Lukas Schwichtenberg (Makibes HR3)
* Daniel Dakhno (Fossil Q Hybrid, Fossil Hybrid HR)
* Gordon Williams (Bangle.js)
* Pavel Elagin (JYou Y5)
* Taavi Eomäe (iTag)
* Erik Bloß (TLW64)
* Yukai Li (Lefun)
* José Rebelo (Roidmi, Sony Headphones, Miband 7)
* Arjan Schrijver (Fossil Hybrid HR watchfaces)

### Third-party code

* Gadgetbridge is licensed under the [AGPLv3](LICENSE)
* Files in app/src/main/java/net/osmand/ and app/src/main/aidl/net/osmand/ are taken from the [OsmAnd](https://osmand.net/) project, licensed under the GPLv3 by OsmAnd BV
* Files in app/src/main/java/org/bouncycastle are taken from the [Bouncy Castle](https://www.bouncycastle.org/java.html) project, licensed under the MIT license by The Legion of the Bouncy Castle Inc.
* Files in app/src/main/java/com/android/nQuant are taken from the [nQuant.android](https://github.com/mcychan/nQuant.android/) project, licensed under the Apache license by Miller Cy Chan
* Files in app/src/main/java/lineageos/ are taken from the [LineageOS](https://lineageos.org/) platform (formerly CyanogenMod), licensed under the Apache license by The CyanogenMod Project and LineageOS contributors
* Files in app/src/main/java/org/concentus are taken from the [Concentus](https://github.com/lostromb/concentus) project, licensed under the BSD-3 license by various holding parties
* Files in GBDaoGenerator/src/de/greenrobot are taken from the [greenDAO](https://codeberg.org/Freeyourgadget/greenDAO) project (Gadgetbridge's fork), licensed under the GPLv3 by Markus Junginger, greenrobot
* File app/src/main/java/nodomain/freeyourgadget/gadgetbridge/util/SearchPreferenceHighlighter.java is taken from [SearchPreference](https://github.com/ByteHamster/SearchPreference), licensed under the MIT license by ByteHamster
