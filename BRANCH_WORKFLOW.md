# Alur Kerja Git Branch — Infinix HOT 40 Pro (`X6837`) Android 17

Dokumentasi ini menjelaskan arsitektur branch untuk keempat repositori inti X6837 di akun **`drtechn26`**:
- [drtechn26/device_infinix_X6837](https://github.com/drtechn26/device_infinix_X6837)
- [drtechn26/vendor_infinix_X6837](https://github.com/drtechn26/vendor_infinix_X6837)
- [drtechn26/device_infinix_X6837-kernel](https://github.com/drtechn26/device_infinix_X6837-kernel)
- [drtechn26/android_vendor_mediatek_ims](https://github.com/drtechn26/android_vendor_mediatek_ims)

---

## 1. Struktur Branch

Setiap repositori memiliki **1 branch utama netral** ditambah **2 branch per ROM**:

| Jenis Branch | Nama Branch | Fungsi | Boleh Diedit Langsung? |
| --- | --- | --- | --- |
| **Utama (Base Device & Driver)** | `android17-qpr0` *(default)* | Source code device tree, konfigurasi kernel, vendor blob umum, HAL, sepolicy, dan patch perangkat **netral** (tanpa file khusus 1 ROM). | Tidak; hanya menerima *cherry-pick* commit `[device]`, `[driver]`, dan `[vendor]` dari branch `<rom>-release`. |
| **ROM — Debugging** | `<nama-rom>-staging` *(mis. `lineageos-24.0-staging`)* | Ruang kerja aktif untuk debugging, testing, porting, dan penyesuaian build. | **Ya** (tempat seluruh edit harian). |
| **ROM — Checkpoint Stabil** | `<nama-rom>-release` *(mis. `lineageos-24.0-release`)* | Checkpoint stabil yang sudah teruji dan siap build. | Tidak; hanya menerima merge dari `<nama-rom>-staging`. |

Saat nanti Anda ingin membangun ROM baru (misalnya `infinityx` atau `crdroid`), cukup buat 2 branch baru (`<rom-baru>-staging` dan `<rom-baru>-release`) dari `android17-qpr0` tanpa menyentuh branch LineageOS 24.0.

---

## 2. Diagram Alur Kerja

```mermaid
flowchart TD
    A["Pilih ROM yang ingin di-build"] --> B{"Branch ROM sudah ada?"}
    B -- "Sudah ada" --> C["Checkout &lt;rom&gt;-staging"]
    B -- "Belum ada" --> D["Buat &lt;rom&gt;-staging &amp; &lt;rom&gt;-release dari android17-qpr0"]
    D --> C
    C --> E["Editing, debugging &amp; testing build di &lt;rom&gt;-staging"]
    E --> F{"Build &amp; fitur sudah stabil?"}
    F -- "Belum" --> E
    F -- "Sudah siap build" --> G["Merge &lt;rom&gt;-staging ke &lt;rom&gt;-release"]
    G --> H{"Ada fix driver / device / vendor umum?"}
    H -- "Tidak (hanya khusus ROM)" --> I["Selesai: perubahan tetap di &lt;rom&gt;-release"]
    H -- "Ya" --> J["Cherry-pick commit device/driver/vendor SAJA ke android17-qpr0"]
    J --> K["Update base selesai &amp; siap dipakai ROM lain"]
```

---

## 3. Konvensi Pesan Commit (Wajib Dipisah!)

Selalu awali pesan commit dengan salah satu tag berikut dan **jangan** mencampur perubahan umum dengan perubahan khusus ROM dalam satu commit:

- `[device] ...` — perubahan umum device tree (`BoardConfig.mk`, `device.mk`, `rootdir/`, `sepolicy/`, `overlay/`, `configs/`)
- `[driver] ...` — perubahan kernel, modul, DTB, bypass charging, battery proxy
- `[vendor] ...` — perubahan vendor blobs, `X6837-vendor.mk`, HAL IMS/VoLTE, kamera, NFC
- `[rom] ...` — perubahan khusus ROM (`lineage_X6837.mk`, `AndroidProducts.mk` target ROM, fingerprint ROM, OTA updater, branding)

---

## 4. Perintah Git Lengkap

### A. Mulai Mengerjakan ROM Baru (Branch Belum Ada)
```bash
git checkout android17-qpr0
git pull origin android17-qpr0

git checkout -b <nama-rom>-release
git push -u origin <nama-rom>-release

git checkout -b <nama-rom>-staging
git push -u origin <nama-rom>-staging
```

### B. Editing & Debugging di `staging`
```bash
git checkout lineageos-24.0-staging
git pull origin lineageos-24.0-staging

# ... edit file ...
git add <file-device-atau-driver>
git commit -m "[device] Deskripsi singkat fix umum"

git add <file-khusus-rom>
git commit -m "[rom] Deskripsi singkat penyesuaian LineageOS 24.0"

git push origin lineageos-24.0-staging
```

### C. Promosi Checkpoint Stabil (`staging` → `release`)
```bash
git checkout lineageos-24.0-release
git pull origin lineageos-24.0-release

git merge --no-ff lineageos-24.0-staging -m "release: checkpoint stabil lineageos-24.0"
git push origin lineageos-24.0-release

# Opsional: tag untuk rollback mudah
git tag lineageos-24.0-build-$(date +%Y%m%d)
git push origin --tags
```

### D. Mengembalikan Fix Umum ke `android17-qpr0` (Cherry-Pick!)

> [!WARNING]
> **Jangan** jalankan `git merge lineageos-24.0-release` langsung ke `android17-qpr0` karena akan ikut memasukkan file khusus ROM (`lineage_X6837.mk`, `AndroidProducts.mk`, dll.). Gunakan `git cherry-pick` hanya pada commit bertag `[device]`, `[driver]`, dan `[vendor]`.

```bash
# Lihat commit baru di release yang belum ada di android17-qpr0
git log --oneline android17-qpr0..lineageos-24.0-release

git checkout android17-qpr0
git pull origin android17-qpr0

# Ambil commit umum (dari paling lama ke paling baru)
git cherry-pick <SHA_1> <SHA_2>

# Pastikan tidak ada file khusus ROM yang ikut masuk
git status
git push origin android17-qpr0
```

### E. Sinkronisasi Update `android17-qpr0` ke ROM Lain
```bash
git checkout <rom-lain>-staging
git merge android17-qpr0
# atau cherry-pick commit spesifik bila terjadi konflik pada makefile produk
git push origin <rom-lain>-staging
```

---

## 5. Dasar Pemilihan Stack (Ringkasan Asal Repo)

Keempat repo di `drtechn26` di-fork dari branch terbaru `god-dark-z` (yang lebih baru dari branch `lineage-24.0` / `main` lamanya):
- **`device_infinix_X6837`:** berasal dari `god-dark-z@infinityX` (`a346049`, adaptasi `mmetem55@lineage-24.0` + `vendorsetup.sh` fenrir + GKI 5.10 prebuilt + `AudioPackage14` + NXP NFC + `zstd`). Di `android17-qpr0` (`fba03bf`), file khusus Infinity-X & Dolby (`infinity_X6837.mk`, `vendor/sony/dolby/setup.mk`, `ro.infinity.camera`) telah dibersihkan. Di `lineageos-24.0-staging` (`5cc439d`), ditambahkan `lineage_X6837.mk` dan `AndroidProducts.mk`.
- **`vendor_infinix_X6837`:** berasal dari `god-dark-z@infinityX` (`b17d04a`, sudah mencakup perbaikan bentrok `videotelephony@1.0_vendor`).
- **`device_infinix_X6837-kernel`:** berasal dari `god-dark-z@main` (`77ed855`, prebuilt GKI 5.10.270).
- **`android_vendor_mediatek_ims`:** berasal dari `god-dark-z@infinityX` (`78493bf`, +6 properti IMS/VoLTE).
