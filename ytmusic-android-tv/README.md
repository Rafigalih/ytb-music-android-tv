# YT Music TV (Android TV / Google TV)

Repositori terpisah khusus varian Android TV. Source player/WebView berasal dari proyek YT Music Android yang diberikan, dengan konfigurasi TV-only.

## Fitur dan konfigurasi

- Android TV / Google TV launcher melalui `LEANBACK_LAUNCHER`.
- Orientasi landscape.
- Touchscreen tidak diwajibkan.
- Navigasi remote/D-pad dan tombol OK/Enter melalui skrip navigasi pada WebView.
- Banner aplikasi untuk launcher TV.
- Application ID `com.example.ytmusic.tv`, sehingga dapat dipasang berdampingan dengan APK HP yang memakai ID berbeda.
- Build otomatis melalui GitHub Actions.

## Cara membangun APK

### GitHub Actions
1. Buat repositori GitHub baru, misalnya `ytmusic-android-tv`.
2. Ekstrak ZIP ini di komputer.
3. Unggah **isi folder** ini ke root repositori baru (file `README.md`, `settings.gradle.kts`, `build.gradle.kts`, folder `app`, dan `.github` harus terlihat langsung di halaman utama repositori).
4. Commit ke branch `main`.
5. Buka tab **Actions**, pilih workflow **Build Android TV APK**, lalu unduh artifact `ytmusic-android-tv-apk` setelah workflow berhasil.

### Build lokal
Butuh JDK 17 dan Gradle 8.7. Dari root proyek jalankan:

```bash
gradle assembleDebug
```

APK debug akan berada di:

`app/build/outputs/apk/debug/app-debug.apk`

## Catatan

- Proyek ini khusus Android TV / Google TV yang mendukung aplikasi Android. Tidak ditujukan untuk Samsung Tizen atau LG webOS.
- Source ini belum diverifikasi dengan build Gradle atau perangkat TV pada saat arsip dibuat. Jalankan GitHub Actions terlebih dahulu; setelah build berhasil, uji navigasi, login, playback, dan perilaku WebView di perangkat target.
- Aplikasi ini bukan aplikasi resmi YouTube Music. Kompatibilitas situs dan akun mengikuti layanan serta ketentuan YouTube.
