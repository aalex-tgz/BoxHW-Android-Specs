<div align="center">

# BoxHW

**Your hardware, read properly.**

Android hardware specifications and live telemetry, built with Jetpack Compose and Material 3 Expressive.

[Kotlin](https://img.shields.io/badge/Kotlin-100%25-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
[Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203%20Expressive-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
[Android](https://img.shields.io/badge/Android-17%20ready-3DDC84?style=flat-square&logo=android&logoColor=white)

`io.github.aalextgz.boxhw`

</div>

## Screenshots

<table>
  <tr>
    <th>Dashboard</th>
    <th>SoC & GPU</th>
    <th>Battery</th>
  </tr>
  <tr>
    <td valign="top"><img src="screenshots/dashboard.PNG" width="260" alt="BoxHW Dashboard screen" /></td>
    <td valign="top"><img src="screenshots/cpugpu.PNG" width="260" alt="BoxHW SoC and GPU screen" /></td>
    <td valign="top"><img src="screenshots/battery.PNG" width="260" alt="BoxHW Battery screen" /></td>
  </tr>
</table>

## What it reads

- **Dashboard**: device, SoC, 【entity-Android¦canonical_name=Android】 version, security patch, RAM, storage and temperature at a glance
- **SoC & GPU**: chip and board identifiers, core count, ABIs, live per-core frequencies and GPU renderer with Vulkan version
- **Display**: resolution, density, physical DPI, current and supported refresh rates, and HDR formats
- **Battery**: live current, power draw, voltage and temperature, plus health, cycle count and compatibility alerts when 【entity-Android¦canonical_name=Android】 hides a reading
- **Cameras**: every logical camera with pixel array, focal length, aperture, sensor size, ISO range, stabilization and flash

## Design

BoxHW follows a clean, expressive Material 3 look with a floating blurred dock, rounded cards and wavy live indicators. It ships with light, dark and pure black themes, dynamic color, and a few accent colors of its own, including BoxHW Blue.

There may or may not be something hidden inside the box.

## Built with

- Kotlin
- Jetpack Compose
- Material 3 Expressive

Built one reading at a time by aalex-tgz, a young developer exploring hardware telemetry and clean UI design on Android.

## Support & Feedback

Found a wrong reading, a device that reports something weird, or have an idea for a new screen? Open an issue. Screenshots of the affected screen help a lot, especially the raw values your device reports.
