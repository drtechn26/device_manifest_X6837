# Instruksi AI Agent — Build & Maintenance Infinix X6837 (Android 17)

Saat pengguna meminta mem-build, men-debug, atau memodifikasi ROM untuk **Infinix HOT 40 Pro (`X6837`)**, ikuti aturan wajib di bawah sebelum menjalankan perintah apa pun.

## Aturan Wajib
1. **Baca [README.md](./README.md) dan [BRANCH_WORKFLOW.md](./BRANCH_WORKFLOW.md) secara lengkap terlebih dahulu.**
2. **Pemilihan branch:**
   - Default untuk debugging, fix error build, atau build uji coba pertama: **`lineageos-24.0-staging`** (`manifests/X6837-staging.xml`).
   - Gunakan **`lineageos-24.0-release`** (`manifests/X6837-release.xml`) **hanya** jika pengguna secara eksplisit meminta build stabil/release — dan periksa apakah `device/infinix/X6837` pada branch `release` sudah memiliki `lineage_X6837.mk` dan `AndroidProducts.mk` aktif (jika belum, build dari `staging`, jangan langsung edit `release`).
   - Untuk ROM lain di masa depan: buat `<nama-rom>-staging` dan `<nama-rom>-release` dari `android17-qpr0`.
3. **Verifikasi patch bootloader fenrir wajib lolos:**
   - `source build/envsetup.sh` **harus** dijalankan dari root source tree.
   - Pastikan output memuat `OK: fenrir patches in place` dan variabel `FENRIR_PATCHES_FAILED` kosong.
   - **Dilarang** mematikan pengecekan `FENRIR_PATCHES_FAILED` atau memaksa build lanjut jika ada baris `FAIL` — perbaiki patch tersebut terlebih dahulu karena akan merusak boot/OTA pada bootloader fenrir.
4. **Dilarang mem-duplicate repo yang sudah ada di manifest LineageOS 24.0:**
   - `hardware/lineage/compat`, `hardware/google/interfaces`, `hardware/google/pixel`, `hardware/google/pixel-sepolicy`, `device/lineage/sepolicy`, dan `vendor/lineage` sudah masuk lewat `snippets/lineage.xml`.
   - Hanya tambahkan `device/mediatek/sepolicy_vndr` dan `hardware/mediatek` dari `LineageOS` (`lineage-24.0`).
5. **Aturan Git saat memperbaiki error:**
   - Edit & commit **hanya** di branch `<rom>-staging` (jangan edit langsung di `release` maupun `android17-qpr0`).
   - Pisahkan commit memakai prefix tag: `[device]`, `[driver]`, `[vendor]`, atau `[rom]`.
   - **Jangan** jalankan `git merge <rom>-release` langsung ke `android17-qpr0`; gunakan **`git cherry-pick`** hanya untuk commit `[device]`, `[driver]`, dan `[vendor]`.
   - Jangan push atau merge ke `<rom>-release` / `android17-qpr0` tanpa konfirmasi hasil pengujian atau permintaan eksplisit dari pengguna.
6. **Repo yang tidak digunakan (jangan di-sync):**
   - `mt6789-transsion/hardware_transsion` tidak diperlukan (maksimal `lineage-23.0`).
   - `hardware_dolby_lunaris`, `vendor_infinity`, `packages_apps_Updater`, dan `infinity-x-updater` tidak termasuk dalam setup 4 repo ini.
