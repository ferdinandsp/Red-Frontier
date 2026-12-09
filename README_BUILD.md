# RDR 2 — panduan build

Project Android WebView hasil PJS ke APK Engine v1.

## Spesifikasi

- Package: com.contoh.rdr2
- Version: 1.0.0 (1)
- URL awal: https://perchance.org/ewuqqinx17
- minSdk 24, targetSdk 34, AGP 8.5.2, Gradle 8.7, JDK 17

## Opsi A — GitHub Actions (tanpa install)

1. Buat repo GitHub baru, upload semua isi ZIP ini, push.
2. Buka tab Actions, workflow Build APK akan berjalan otomatis (3-8 menit pertama kali).
3. Unduh app-debug.apk dari Artifacts. Install di HP (izinkan sumber tak dikenal).

## Opsi B — Android Studio

1. Ekstrak ZIP, buka folder di Android Studio (JDK 17).
2. Tunggu sync Gradle, lalu Run. Jika Studio meminta wrapper: jalankan `gradle wrapper --gradle-version 8.7` sekali di root.

## Signing rilis (Play Store)

Debug APK tidak bisa diunggah ke Play Store. Buat keystore: `keytool -genkeypair -keystore rilis.keystore -alias kunci -keyalg RSA -keysize 2048 -validity 9125`. Build `gradle :app:assembleRelease`, lalu: `apksigner sign --ks rilis.keystore --out aplikasi-rilis.apk app/build/outputs/apk/release/app-release-unsigned.apk`. Jaga keystore baik-baik.
