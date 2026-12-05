# Changelog

## [0.3.0] — Full-screen iOS 18 design-system pass

### Added / Ditambahkan
- Five-tab navigation follows iOS 18: Listen Now, New, Radio, Library, and Search / Nama lima tab mengikuti iOS 18.
- Floating translucent dock is the fresh-install default / Dock translusen menjadi default instalasi baru.
- New uses its localized page title while retaining live browse data / Tab Baru memakai judul terjemahan dan tetap memakai data browse aktif.
- MiniPlayer artwork uses a rounded-square treatment, translucent surface, and subtle border / Artwork MiniPlayer memakai kotak membulat, permukaan translusen, dan garis tepi halus.
- Typography tracking and shared surface radii refined across the app / Tracking tipografi dan radius permukaan bersama dirapikan lintas layar.
- Fresh-install theme defaults use the Musik Apel red seed rather than wallpaper Material You colors / Tema instalasi baru memakai warna merah Musik Apel, bukan warna wallpaper Material You.
- Visible app identity and product version updated to Musik Apel 0.3.0 / Identitas aplikasi dan versi produk diperbarui.

### Preserved / Dipertahankan
- Playback service, audio focus, queue, caching, retries, and audio routing / Service playback, audio focus, antrean, cache, retry, dan audio routing.
- Synced lyric timing, word highlighting, translation, romanization, and seeking / Timing lirik, sorotan kata, terjemahan, romanisasi, dan seek.
- Existing screen actions and their underlying state / view-model paths / Aksi layar dan alur state / view-model tetap dipertahankan.

### Verification
- One full cloud build is triggered for this complete batch. The APK is only available after compile, verification, and artifact upload pass / Satu cloud build penuh dijalankan untuk batch ini. APK baru tersedia setelah compile, verifikasi, dan upload artifact lolos.


All notable project changes are recorded here. The Indonesian section follows each release entry.

## [0.2.0] — Home and navigation redesign

### Added / Ditambahkan

1. **Listen Now Home identity:** the Home app bar now uses the localized Listen Now label / App bar Home sekarang memakai label Dengarkan yang sudah diterjemahkan.
2. **Top Picks carousel:** the mobile Speed dial tile grid is replaced with a horizontal artwork carousel, while retaining the existing item click and long-press handlers / Grid Speed dial di mobile diganti carousel artwork horizontal tanpa menghilangkan aksi klik dan long-press.
3. **Wrapped placement:** the Wrapped promotion moves below Home recommendations instead of occupying the first prominent slot / Banner Wrapped dipindahkan ke bawah rekomendasi Home.
4. **Five navigation destinations:** Listen Now, Browse, Radio, Library, and Search / Lima tujuan navigasi: Dengarkan, Telusuri, Radio, Koleksi, dan Cari.
5. **Existing functional Browse routes:** Browse and Radio tabs reuse the existing Browse screen and browse view model instead of introducing placeholder screens / Tab Browse dan Radio menggunakan layar Browse dan view model yang sudah ada, bukan layar kosong.
6. **Translucent bottom dock:** refined spacing, a soft border, and a lighter dock surface / Dock bawah dengan jarak lebih rapi, border halus, dan permukaan lebih ringan.
7. **Floating mini-player bubble:** more separation from the dock, rounder corners, and reduced height / Mini-player memiliki jarak lebih jelas dari dock, sudut lebih bulat, dan tinggi lebih ringkas.
8. **Home spacing and hierarchy:** added more breathing room between recommendation shelves / Menambah ruang antarbagian rekomendasi Home.

### Build

- This batch is configured to run the full Android verification and debug APK build on GitHub Actions / Batch ini dikonfigurasi untuk menjalankan verifikasi Android penuh dan build APK debug melalui GitHub Actions.
- Build outcome will be recorded in the Actions history after the workflow completes / Hasil build dicatat di riwayat Actions setelah workflow selesai.

### Remaining work / Pekerjaan lanjutan

- Full Now Playing layout and synchronized lyrics presentation still need more detailed visual refinement / Tampilan Now Playing penuh dan presentasi lirik tersinkron masih perlu penyempurnaan visual.
- Library, Search, album, artist, queue, loading, and empty states still need a screen-by-screen comparison / Koleksi, Cari, album, artis, antrean, loading, dan empty state masih perlu dibandingkan satu per satu.
- Visual progress is an estimate, not an automated pixel-match measurement / Persentase visual merupakan estimasi, bukan hasil pengukuran pixel-match otomatis.

## [0.1.0] — Initial UI foundation

### Added / Ditambahkan

- Unified floating bottom navigation foundation / Fondasi navigasi bawah mengambang.
- Apple Music-inspired default accent while preserving dynamic and user palettes / Aksen default terinspirasi Apple Music tanpa menghapus palet dinamis.
- Modern Player primary control styling / Gaya kontrol utama Modern Player.
- Slim Modern Player progress track / Progress track Modern Player yang lebih tipis.
- Compact mini-player surface and progress indicator / Permukaan mini-player dan indikator progress yang lebih ringkas.
- Modern Player artwork corner refinement on mobile / Penyempurnaan radius artwork Modern Player di mobile.
- Player action row spacing and touch-target refinements / Penyempurnaan jarak dan area sentuh tombol aksi player.
- Lyrics typography refinement without changing synchronization timing / Tipografi lirik diperhalus tanpa mengubah timing sinkronisasi.
- Shared shape-radius and motion defaults / Penyesuaian radius bentuk dan motion default.
- Musik Apel app identity and initial cloud-build setup / Identitas aplikasi Musik Apel dan konfigurasi awal cloud build.

### Build

- GitHub Actions run [#3](https://github.com/AvoluProject/MusikApel/actions/runs/47515840726) completed successfully / Build GitHub Actions [#3](https://github.com/AvoluProject/MusikApel/actions/runs/47515840726) berhasil.
- Debug APK artifact: `MusikApel-debug`, approximately 47.4 MB / Artifact APK debug: `MusikApel-debug`, sekitar 47,4 MB.

### Known gaps at 0.1.0 / Kekurangan pada 0.1.0

- The Home screen still differs significantly from Apple Music on iOS 18 / Tampilan Home masih berbeda cukup jauh dari Apple Music iOS 18.
- The three-tab navigation, Speed dial grid, large promo card, and opaque mini-player remain in the baseline screenshot / Navigasi tiga tab, grid Speed dial, banner besar, dan mini-player solid masih terlihat pada screenshot baseline.
- The iOS 18 frosted dock and floating now-playing bubble are not implemented yet / Dock frosted glass dan bubble Now Playing iOS 18 belum diterapkan.

---

Progress percentages in the README are visual estimates, not automated pixel comparisons.
Persentase progres pada README merupakan estimasi visual, bukan hasil perbandingan pixel otomatis.
