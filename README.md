<!-- Musik Apel project README -->
<div align="center">
  <img src="assets/musik-apel-mark.svg" width="112" height="112" alt="Musik Apel soundmark" />
  <h1>Musik Apel</h1>
  <p><strong>A thoughtful music experience, shaped by the visual language of Apple Music on iOS 18.</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white" alt="Android" />
    <img src="https://img.shields.io/badge/Language-Kotlin-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin" />
    <img src="https://img.shields.io/badge/UI-Compose%20Multiplatform-4285F4?logo=jetpackcompose&logoColor=white" alt="Compose Multiplatform" />
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0-blue.svg" alt="GPL-3.0 license" /></a>
    <a href="https://github.com/AvoluProject/MusikApel/actions/workflows/android-build.yml"><img src="https://img.shields.io/github/actions/workflow/status/AvoluProject/MusikApel/android-build.yml?branch=main&label=cloud%20build" alt="Cloud build status" /></a>
  </p>
  <p>
    <a href="#english">English</a> ·
    <a href="#bahasa-indonesia">Bahasa Indonesia</a> ·
    <a href="CHANGELOG.md">Changelog</a> ·
    <a href="TRADEMARKS.md">Trademarks</a>
  </p>
</div>

---

<a id="english"></a>

## English

### What is Musik Apel?

**Musik Apel** is an independent, open-source Android music app project focused on a carefully crafted, iOS 18-inspired music interface. The aim is not to make a skin that merely changes colors: navigation, content hierarchy, player surfaces, motion, typography, and lyrics should feel like one coherent product.

The project keeps the existing music playback foundation and concentrates development effort on the experience around it. It is not affiliated with, endorsed by, or an official product of Apple.

### Project principles

- **Design with intent:** use real iOS 18 Apple Music references, not vague “iPhone-like” styling.
- **Keep playback dependable:** prioritize preserving queue, service, audio focus, caching, and lyric synchronization while improving the UI.
- **Make every screen belong:** Home, Search, Library, album, artist, queue, mini-player, and Now Playing should share one visual system.
- **Stay open:** document changes, preserve applicable notices, and make the project buildable by contributors.
- **Batch expensive builds:** land a focused group of roughly five or six related UI changes, then run one full cloud build instead of compiling after every tiny edit.

### First implementation batch: 10 tweak groups

The first pass touched **10 application source files**, **2 app/build configuration files**, and the project README. The ten UI/UX tweak groups are:

1. Unified floating bottom navigation foundation.
2. Apple Music-inspired default accent color, while keeping dynamic and user palettes.
3. Modern Player primary playback control styling.
4. Slim Modern Player progress track.
5. Compact mini-player surface and progress indicator.
6. Modern Player artwork corner refinement on mobile.
7. Player action row spacing and touch-target refinements.
8. Lyrics typography refinement without changing synchronization timing.
9. Shared shape-radius and motion defaults.
10. Musik Apel app identity and initial cloud-build setup.

This is the foundation only. It does not mean the Home screen or full app is pixel-perfect.

### Current state

<sub>Visual progress is a manual estimate, not an automated pixel-match score.</sub>

| Area | Current status |
|---|---|
| Home / Listen Now | Top Picks carousel in place; 25-screen audit now guides the full Home hierarchy |
| Navigation | Five destinations: Listen Now, New, Radio, Library, Search |
| Bottom dock and MiniPlayer | Translucent five-tab dock enabled by default; rounded-square album-art bubble |
| Now Playing and lyrics | Modern controls and slim progress; lyric timing and word sync preserved |
| Library, Search, album, artist, Radio, queue and timer | Existing data/view-model actions retained; shared typography and surface system refined |
| App identity | Musik Apel labels and 0.3.0 product version |
| Visual similarity estimate | **About 45%** |

Update 0.3.0 is a full-screen design-system pass based on the 25 supplied screenshots. Those images are the current app screen inventory, not Apple reference images. Official iOS 18 references are documented in [Design References](docs/DESIGN_REFERENCES.md).

The update applies one visual language across Home, New, Radio, Library, Search, Now Playing, lyrics, queue, artist/album pages, account, statistics, integrations, and Appearance. Existing playback, queue, lyrics timing, and screen actions stay on their original state and view-model paths.

The app uses its own project mark and system fonts; no Apple logo or proprietary Apple artwork is bundled. It is inspired by Apple Music on iOS 18 and is not affiliated with Apple.

### Build it yourself

**Requirements**

- Git
- JDK 25
- Android SDK and platform tools
- Internet access for Gradle and Android dependencies

**Linux / macOS**

```bash
git clone https://github.com/AvoluProject/MusikApel.git
cd MusikApel
./gradlew :androidApp:assembleDebug
```

**Windows PowerShell**

```powershell
git clone https://github.com/AvoluProject/MusikApel.git
cd MusikApel
.\gradlew.bat :androidApp:assembleDebug
```

The debug APK is generated under:

```
androidApp/build/outputs/apk/debug/
```

A debug APK is intended for testing. It is not a signed production release.

### Build in the cloud

1. Open the repository's **Actions** tab.
2. Select **Android Cloud Build**.
3. Choose **Run workflow**.

The workflow supports manual runs, version tags beginning with `v`, and pushes to `main`. To avoid repeated expensive builds, group related UI work into one batch and push or merge it as one commit.

The latest successful baseline build is available in [GitHub Actions run #7](https://github.com/AvoluProject/MusikApel/actions/runs/47522206558). Its `musik-apel-debug-7` artifact is about 47.4 MB and is retained by GitHub for a limited period.

### Contributing

Contributions are welcome. Before opening a pull request:

- Describe the screen and behavior being changed.
- Include before/after screenshots for visual work.
- Keep playback behavior and lyric timing intact unless the change specifically targets them.
- Run the relevant Gradle checks and explain anything that could not be tested.
- Do not include Apple-owned logos, artwork, or other assets without permission.

### License and project identity

Musik Apel is distributed under **GNU GPL v3.0**. The full license text is in [LICENSE](LICENSE). Preserve copyright and license notices when redistributing source or modified versions.

The project is based on an existing GPL-3.0 open-source music client; its upstream credit is kept briefly in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

**Musik Apel™** and the custom soundmark are project identifiers of **AvoluProject**. The ™ symbol denotes an asserted, unregistered project mark; it does not claim formal trademark registration. Apple, Apple Music, and iOS are trademarks of Apple Inc. and are referenced only to describe the design inspiration. Musik Apel is an independent project.

---

<a id="bahasa-indonesia"></a>

## Bahasa Indonesia

### Tentang Musik Apel

**Musik Apel** adalah proyek aplikasi musik Android open-source independen yang berfokus pada antarmuka terinspirasi Apple Music iOS 18. Tujuannya bukan sekadar mengganti warna agar terlihat seperti iPhone. Navigasi, susunan konten, pemutar, animasi, tipografi, dan lirik harus terasa sebagai satu produk yang konsisten.

Fondasi pemutaran musik yang sudah ada tetap dipertahankan. Pengembangan difokuskan pada pengalaman pengguna dan tampilan di sekelilingnya. Proyek ini tidak berafiliasi dengan, tidak disponsori oleh, dan bukan produk resmi Apple.

### Prinsip proyek

- **Desain berdasarkan referensi:** gunakan referensi Apple Music iOS 18 yang nyata, bukan sekadar gaya “mirip iPhone”.
- **Pemutaran tetap andal:** jaga antrean, service, audio focus, cache, dan sinkronisasi lirik saat UI diperbarui.
- **Semua layar satu keluarga:** Beranda, Cari, Koleksi, album, artis, antrean, mini-player, dan Now Playing harus memakai sistem desain yang sama.
- **Terbuka dan transparan:** dokumentasikan perubahan, pertahankan pemberitahuan lisensi, dan sediakan langkah build untuk kontributor.
- **Build secara berkelompok:** kumpulkan sekitar lima atau enam perubahan UI yang saling berkaitan, lalu jalankan satu cloud build penuh. Tidak perlu kompilasi setiap perubahan kecil.

### Batch implementasi pertama: 10 kelompok tweak

Tahap pertama menyentuh **10 file source aplikasi**, **2 file konfigurasi aplikasi/build**, dan README proyek. Sepuluh kelompok perubahan UI/UX:

1. Fondasi navigasi bawah mengambang yang menyatu.
2. Warna aksen default terinspirasi Apple Music, tanpa menghapus palet dinamis dan pilihan pengguna.
3. Gaya tombol kontrol pemutaran di Modern Player.
4. Progress track Modern Player yang lebih tipis.
5. Permukaan mini-player dan indikator progress yang lebih ringkas.
6. Penyempurnaan radius artwork Modern Player di perangkat mobile.
7. Jarak antar tombol dan area sentuh pada baris aksi player.
8. Tipografi lirik, tanpa mengubah timing sinkronisasi.
9. Radius bentuk dan motion default yang lebih konsisten.
10. Identitas aplikasi Musik Apel dan konfigurasi awal cloud build.

Ini baru fondasi. Bukan berarti Home atau seluruh aplikasi sudah pixel-perfect.

### Kondisi saat ini

<sub>Progres visual adalah estimasi manual, bukan skor pixel-match otomatis.</sub>

| Area | Status saat ini |
|---|---|
| Home / Dengarkan | Carousel Pilihan Utama sudah diterapkan; audit 25 layar menjadi panduan hierarki Home |
| Navigasi | Lima tujuan: Dengarkan, Baru, Radio, Koleksi, Cari |
| Dock bawah dan MiniPlayer | Dock translusen lima tab aktif secara default; bubble artwork kotak membulat |
| Now Playing dan lirik | Kontrol Modern dan progress tipis; timing dan sinkronisasi lirik dipertahankan |
| Koleksi, Cari, album, artis, Radio, antrean, dan timer | Aksi data/view-model tetap dipertahankan; tipografi dan permukaan bersama dirapikan |
| Identitas aplikasi | Label Musik Apel dan versi produk 0.3.0 |
| Estimasi kemiripan visual | **Sekitar 45%** |

Update 0.3.0 adalah pembaruan sistem desain lintas layar berdasarkan 25 screenshot yang kamu kirim. Screenshot tersebut menjadi inventaris layar aplikasi saat ini, bukan gambar referensi Apple. Referensi resmi iOS 18 dicatat di [Design References](docs/DESIGN_REFERENCES.md).

Pembaruan ini menerapkan satu bahasa visual pada Home, Baru, Radio, Koleksi, Cari, Now Playing, lirik, antrean, halaman artis/album, akun, statistik, integrasi, dan Appearance. Mesin pemutaran, antrean, timing lirik, serta aksi layar tetap memakai alur state dan view-model aslinya.

Aplikasi memakai logo proyek dan font sistem sendiri. Tidak ada logo Apple atau artwork proprietary Apple yang disertakan. Antarmuka terinspirasi Apple Music iOS 18 dan bukan produk resmi atau afiliasi Apple.

### Build sendiri

**Persyaratan**

- Git
- JDK 25
- Android SDK dan platform tools
- Koneksi internet untuk mengunduh dependency Gradle dan Android

**Linux / macOS**

```bash
git clone https://github.com/AvoluProject/MusikApel.git
cd MusikApel
./gradlew :androidApp:assembleDebug
```

**Windows PowerShell**

```powershell
git clone https://github.com/AvoluProject/MusikApel.git
cd MusikApel
.\gradlew.bat :androidApp:assembleDebug
```

APK debug akan muncul di:

```
androidApp/build/outputs/apk/debug/
```

APK debug ditujukan untuk pengujian, bukan rilis produksi yang sudah ditandatangani.

### Build melalui cloud

1. Buka tab **Actions** di repository.
2. Pilih workflow **Android Cloud Build**.
3. Tekan **Run workflow**.

Workflow juga mendukung tag versi dengan awalan `v`. Build tidak dijalankan pada setiap commit biasa. Tujuannya agar satu batch desain diselesaikan dahulu, kemudian baru menjalankan pemeriksaan dan build APK satu kali.

Build baseline terbaru berhasil pada [GitHub Actions run #3](https://github.com/AvoluProject/MusikApel/actions/runs/47515840726). Artifact `MusikApel-debug` berukuran sekitar 47,4 MB dan disimpan GitHub untuk waktu terbatas.

### Kontribusi

Kontribusi terbuka untuk siapa pun. Sebelum membuat pull request:

- Jelaskan layar dan perilaku yang diubah.
- Sertakan screenshot sebelum/sesudah untuk perubahan visual.
- Pertahankan perilaku pemutaran dan timing lirik kecuali memang sedang diubah secara khusus.
- Jalankan pemeriksaan Gradle yang relevan dan jelaskan bagian yang belum bisa diuji.
- Jangan menyertakan logo, artwork, atau aset milik Apple tanpa izin.

### Lisensi dan identitas proyek

Musik Apel menggunakan **GNU GPL v3.0**. Teks lisensi lengkap tersedia di [LICENSE](LICENSE). Pertahankan pemberitahuan hak cipta dan lisensi saat membagikan source atau versi modifikasi.

Proyek ini dibangun dari fondasi klien musik open-source berlisensi GPL-3.0; kredit upstream dicantumkan secara singkat di [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

**Musik Apel™** dan soundmark khusus proyek merupakan identitas proyek **AvoluProject**. Simbol ™ menunjukkan klaim sebagai merek proyek yang belum terdaftar secara resmi. Apple, Apple Music, dan iOS adalah merek dagang Apple Inc. dan hanya disebut untuk menjelaskan inspirasi desain. Musik Apel adalah proyek independen.

---

<div align="center">
  <sub>Built in the open by AvoluProject · Music first, pixels with purpose.</sub>
</div>
