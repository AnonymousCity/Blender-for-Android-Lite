# Blender for Android Lite (unofficial fork)

Fork tidak resmi dari [simfeo/blender](https://github.com/simfeo/blender)
(port komunitas Blender 5.3.0 untuk Android, branch `android`), dengan
fokus build **Lite** untuk HP kelas bawah:

- Target uji utama: Tecno Spark Go 3 — Android 15, arm64-v8a,
  Unisoc T7250, GPU Mali-G57 MP1, RAM 4 GB.
- Profil Lite: modeling, sculpting, animasi, EEVEE + Workbench,
  Python dan add-on bawaan.
- Tanpa Cycles, video ffmpeg, USD, Alembic, OpenVDB, MaterialX, LLVM,
  simulasi fluid/ocean, dan motion tracking.
- Syarat perangkat: Android 12+, arm64-v8a, GPU Vulkan.

Ini **bukan** rilis resmi Blender Foundation. Blender adalah merek dan
karya Blender Foundation beserta komunitasnya; port Android aslinya oleh
@idimus (simfeo) dengan kontribusi komunitas. Kode berlisensi GPL-3.0,
sama seperti Blender, dan source fork ini tetap terbuka.

## Build

Di GitHub: tab **Actions → Build Blender Android Lite → Run workflow**.
Hasilnya artifact `blender-android-lite-apk` berisi `blender-lite.apk`
(debug-signed, sideload).

Lokal (Linux): ikuti `build_files/android/BUILDING.md`, intinya
NDK r30 wajib, lalu:

```bash
build_files/android/build_apk.sh lite
```

Paralelisme ninja bisa dibatasi untuk mesin RAM kecil:

```bash
BLENDER_BUILD_JOBS=2 build_files/android/build_apk.sh lite
```
