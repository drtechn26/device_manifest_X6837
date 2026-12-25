# Panduan Build & Manifest — Infinix HOT 40 Pro (`X6837`) LineageOS 24.0 (Android 17)

Repositori ini adalah **runbook utama** sekaligus penyedia `local_manifest` untuk mem-build **LineageOS 24.0 (Android 17, `android-17.0.0_r1`)** pada **Infinix HOT 40 Pro (`X6837`, MediaTek Helio G99 / MT6789)** menggunakan stack kernel **GKI 5.10.270 prebuilt**.

> **Untuk AI di build server:** Ikuti langkah 1 sampai 9 secara berurutan. Jangan melewati verifikasi patch fenrir (Langkah 5) dan ikuti aturan branch di [AGENTS.md](./AGENTS.md) serta [BRANCH_WORKFLOW.md](./BRANCH_WORKFLOW.md).

---

## 1. Ringkasan Repositori (4 Repo Inti)

Semua repositori perangkat berada di akun **`drtechn26`**, masing-masing hanya memiliki **3 branch** (`android17-qpr0` sebagai default branch, `lineageos-24.0-staging`, dan `lineageos-24.0-release`):

| Path di Source Tree | Repositori | Fungsi |
| --- | --- | --- |
| `device/infinix/X6837` | [drtechn26/device_infinix_X6837](https://github.com/drtechn26/device_infinix_X6837) | Device tree (`BoardConfig.mk`, `device.mk`, `sepolicy/`, `rootdir/`, `vendorsetup.sh`, `lineage_X6837.mk` di `staging`) |
| `vendor/infinix/X6837` | [drtechn26/vendor_infinix_X6837](https://github.com/drtechn26/vendor_infinix_X6837) | Proprietary vendor blobs, `X6837-vendor.mk`, HAL kamera/telephony/videotelephony |
| `device/infinix/X6837-kernel` | [drtechn26/device_infinix_X6837-kernel](https://github.com/drtechn26/device_infinix_X6837-kernel) | Prebuilt kernel GKI 5.10.270 (`Image.gz`, `dtbo.img`, `dtb/`, `ramdisk/`, `vendor_dlkm/`, `kernel-headers/`) |
| `vendor/mediatek/ims` | [drtechn26/android_vendor_mediatek_ims](https://github.com/drtechn26/android_vendor_mediatek_ims) | Stack IMS / VoLTE MediaTek + 6 properti `PRODUCT_PRODUCT_PROPERTIES` |

**Repo MediaTek tambahan (ditarik langsung dari `LineageOS`):**
- `device/mediatek/sepolicy_vndr` → `LineageOS/android_device_mediatek_sepolicy_vndr` (`lineage-24.0`)
- `hardware/mediatek` → `LineageOS/android_hardware_mediatek` (`lineage-24.0`)

*(Tidak perlu ditambahkan ke local manifest karena sudah ada di `snippets/lineage.xml` bawaan LineageOS 24.0: `hardware/lineage/compat`, `hardware/google/interfaces`, `hardware/google/pixel`, `hardware/google/pixel-sepolicy`, `device/lineage/sepolicy`, `vendor/lineage`.)*

*(Tidak digunakan pada setup ini: `mt6789-transsion/hardware_transsion`, `hardware_dolby_lunaris`, `vendor_infinity`, `packages_apps_Updater`, `infinity-x-updater`.)*

---

## 2. Pilih Mode Build (Tentukan Branch)

- **Build testing / debugging / build pertama:** gunakan **`lineageos-24.0-staging`** (`manifests/X6837-staging.xml`).
  - Saat repo pertama disiapkan, file `lineage_X6837.mk` dan `AndroidProducts.mk` aktif baru ada di `lineageos-24.0-staging`.
- **Build stabil (setelah `staging` lolos uji & di-merge):** gunakan **`lineageos-24.0-release`** (`manifests/X6837-release.xml`).
- **Build ROM baru selain LineageOS 24.0:** buat branch `<nama-rom>-staging` dan `<nama-rom>-release` dari `android17-qpr0`. Detail lengkap ada di [BRANCH_WORKFLOW.md](./BRANCH_WORKFLOW.md).

---

## 3. Prasyarat Build Server

Periksa kondisi server terlebih dahulu:
- **OS:** Ubuntu 22.04 / 24.04 LTS (64-bit).
- **Disk kosong:** minimal **300–400 GB** (SSD/NVMe sangat disarankan).
- **RAM:** minimal **32 GB** (jika 16 GB, siapkan swap 32–64 GB).
- **Paket & `repo`:**
  ```bash
  sudo apt-get update && sudo apt-get install -y \
      bc bison build-essential ccache curl flex g++-multilib gcc-multilib \
      git git-lfs gnupg gperf imagemagick libelf-dev libgl1-mesa-dev \
      libncurses5-dev libssl-dev libxml2 libxml2-utils lzop pngcrush \
      python3 python-is-python3 rsync schedtool squashfs-tools xsltproc \
      zip zlib1g-dev
  git lfs install
  ```
- **Pastikan `repo` CLI terpasang** (jika belum):
  ```bash
  mkdir -p ~/.local/bin
  curl https://storage.googleapis.com/git-repo-downloads/repo > ~/.local/bin/repo
  chmod a+x ~/.local/bin/repo
  export PATH="$HOME/.local/bin:$PATH"
  ```
- **Identitas Git & `ccache`:**
  ```bash
  # Isi jika belum dikonfigurasi
  git config --global user.name "<NAMA_ANDA>"
  git config --global user.email "<EMAIL_ANDA>"

  export USE_CCACHE=1
  export CCACHE_EXEC=/usr/bin/ccache
  ccache -M 50G
  ```

---

## 4. Inisialisasi Source LineageOS 24.0 & Pasang Local Manifest

Ganti `WORKDIR` jika ingin menempatkan source di disk lain (misal `/mnt/ssd/lineage24`):

```bash
export WORKDIR="$HOME/lineage-24.0"
mkdir -p "$WORKDIR/.repo/local_manifests"
cd "$WORKDIR"

# Init manifest LineageOS 24.0 (Android 17)
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs

# Pilih salah satu: staging (default debugging) atau release (checkpoint stabil)
MANIFEST_VARIANT="staging"   # ubah ke "release" jika diminta build stabil

curl -fsSL "https://raw.githubusercontent.com/drtechn26/device_manifest_X6837/main/manifests/X6837-${MANIFEST_VARIANT}.xml" \
    -o ".repo/local_manifests/X6837.xml"

# Verifikasi isi local manifest
cat .repo/local_manifests/X6837.xml

# Sync source tree (sesuaikan -j dengan jumlah core CPU / bandwidth)
repo sync -c --no-clone-bundle --no-tags --optimized-fetch --prune -j"$(nproc)"
```

*(Jika sebelumnya Anda sudah punya source LineageOS 24.0, cukup perbarui `.repo/local_manifests/X6837.xml` lalu jalankan `repo sync -c --force-sync device/infinix/X6837 vendor/infinix/X6837 device/infinix/X6837-kernel vendor/mediatek/ims device/mediatek/sepolicy_vndr hardware/mediatek`.)*

---

## 5. Setup Environment & Verifikasi Patch Fenrir (WAJIB!)

```bash
cd "$WORKDIR"
source build/envsetup.sh
```

> [!CAUTION]
> **CEK OUTPUT `vendorsetup.sh`!**
> Saat `source build/envsetup.sh` berjalan dari root tree, `device/infinix/X6837/vendorsetup.sh` akan otomatis menambal 3 titik kompatibilitas bootloader **fenrir** di:
> 1. `system/fs/fs_mgr/libfs_avb/util.cpp`
> 2. `system/core/fastboot/Android.bp`
> 3. `system/core/fastboot/device/utility.cpp`
>
> **Wajib memastikan:**
> - Output menampilkan `OK: fenrir patches in place`
> - `echo "$FENRIR_PATCHES_FAILED"` menghasilkan string kosong.
>
> Jika ada baris `FAIL`, **HENTIKAN BUILD** dan periksa perubahan upstream pada 3 file tersebut terlebih dahulu. Build tanpa patch fenrir akan gagal verifikasi AVB / OTA pada bootloader fenrir.

---

## 6. Pilih Target Build (`breakfast`)

```bash
# Untuk build debug/testing (rekomendasi awal):
breakfast X6837 userdebug

# Untuk build user:
# breakfast X6837 user
```

`breakfast` akan membaca `vendor/lineage/vars/aosp_target_release` (saat ini `cp2a`) sehingga otomatis memilih:
```text
lineage_X6837-cp2a-userdebug
```

*(Jika di masa depan `aosp_target_release` berubah, `breakfast` akan tetap otomatis mengikuti nilai terbaru. Gunakan `lunch lineage_X6837-cp2a-userdebug` hanya sebagai fallback jika diperlukan.)*

---

## 7. Mulai Kompilasi ROM

```bash
cd "$WORKDIR"
mka bacon
```

*(Atau `brunch X6837 userdebug` untuk menjalankan `breakfast` + `mka bacon` sekaligus.)*

### Jika Build Gagal / Error
1. Baca pesan error terakhir di log (fokus pada modul pertama yang gagal, bukan cascade error).
2. Jika perlu mengubah file di salah satu dari 4 repo `drtechn26`, pastikan berada di branch **`lineageos-24.0-staging`**:
   ```bash
   git -C device/infinix/X6837 status -sb
   git -C device/infinix/X6837 checkout lineageos-24.0-staging
   ```
3. Commit perubahan dengan tag terpisah (`[device]`, `[driver]`, `[vendor]`, atau `[rom]`) sesuai [BRANCH_WORKFLOW.md](./BRANCH_WORKFLOW.md).
4. **Jangan** mengedit `lineageos-24.0-release` atau `android17-qpr0` secara langsung.

---

## 8. Verifikasi Output Hasil Build

Setelah `mka bacon` selesai tanpa error, periksa artifact di:

```bash
ls -lh "$OUT"/lineage-24.0-*.zip \
       "$OUT"/boot.img \
       "$OUT"/dtbo.img \
       "$OUT"/vendor_boot.img 2>/dev/null || ls -lh "$OUT"/*.zip "$OUT"/*.img
```

Laporkan ke pengguna:
- Lokasi & ukuran file ZIP ROM beserta `sha256sum`-nya.
- Branch & SHA commit yang dipakai di 4 repo `drtechn26`.
- Ringkasan patch / fix yang dilakukan (jika ada).

---

## 9. Setelah Pengujian di Perangkat (Alur Git)

Setelah pengguna mengonfirmasi ROM hasil `lineageos-24.0-staging` berjalan stabil:
1. Merge `lineageos-24.0-staging` → **`lineageos-24.0-release`** pada repo yang berubah.
2. **Cherry-pick hanya commit `[device]`, `[driver]`, dan `[vendor]`** dari `lineageos-24.0-release` ke **`android17-qpr0`** (jangan merge penuh agar file khusus ROM seperti `lineage_X6837.mk` tidak masuk ke `android17-qpr0`).
3. Ikuti perintah lengkapnya di [BRANCH_WORKFLOW.md](./BRANCH_WORKFLOW.md).

---

## 10. Catatan Penting & Troubleshooting Cepat

- **`vendor/keys/key.mk` tidak ada:** normal. `device.mk` memakai `-include` (opsional). Jika ingin membuat release-signed build dengan kunci pribadi, simpan signing keys secara lokal di server — **jangan** pernah commit private key ke GitHub.
- **Error `duplicate path` saat `repo sync`:** pastikan hanya `device/mediatek/sepolicy_vndr` dan `hardware/mediatek` yang ditambahkan dari `LineageOS` di `local_manifest`, bukan `hardware/lineage/compat` atau `hardware/google/pixel`.
- **Tidak ada `Dolby`:** `hardware_dolby_lunaris` sengaja tidak dimasukkan pada setup 4 repo ini dan referensinya sudah dibersihkan dari `device.mk`.
- **Play Integrity fingerprint:** `lineage_X6837.mk` di branch `lineageos-24.0-staging` sudah menyetel fingerprint stok Android 13 tersertifikasi (`Infinix/X6837-OP/Infinix-X6837:13/TP1A.220624.014/240929V1624:user/release-keys`) pada `BUILD_FINGERPRINT`, `BUILD_SYSTEM_FINGERPRINT`, dan `ro.product.build.fingerprint`.
- **Catatan `X6837-release.xml`:** pada kondisi awal repo, branch `lineageos-24.0-release` di `device_infinix_X6837` belum berisi `lineage_X6837.mk` sampai build pertama dari `lineageos-24.0-staging` selesai diuji lalu di-merge ke `release`.
