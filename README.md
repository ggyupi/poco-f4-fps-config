# 🎮 POCO F4 (`munch`) — Panduan Optimasi FPS Maksimal (Non-Root)

Panduan lengkap konfigurasi **POCO F4 (Snapdragon 870 • 120Hz AMOLED • MIUI / HyperOS)** untuk memaksimalkan stabilitas dan performa FPS saat gaming **tanpa Root / tanpa Unlock Bootloader**, menggunakan kombinasi 4 aplikasi utama:

1. **Shizuku** — Jembatan izin ADB/Shell untuk aplikasi lain.
2. **Canta** — Debloat aplikasi bawaan (bloatware) yang aman & bisa di-restore.
3. **Brevent** — Mematikan proses background & eksekusi perintah shell.
4. **AxManager (Axeron Manager)** — Manajemen plugin/modul non-root, *Settings Editor*, dan *QuickShell* untuk tweak performa & rendering.

> ⚠️ **Disclaimer:** Semua konfigurasi di panduan ini bersifat non-root (menggunakan izin ADB Shell) dan dapat dikembalikan ke semula. Namun, menonaktifkan pembatasan thermal atau memaksa refresh rate tinggi akan meningkatkan suhu perangkat dan konsumsi baterai. **Gunakan phone cooler / kipas eksternal** untuk sesi gaming berat dan tanggung risiko secara mandiri.

---

## 📋 Daftar Isi

- [Kenapa POCO F4 Butuh Konfigurasi Ini?](#-kenapa-poco-f4-butuh-konfigurasi-ini)
- [Tahap 0: Persiapan Awal (Wajib di MIUI / HyperOS)](#-tahap-0-persiapan-awal-wajib-di-miui--hyperos)
- [Tahap 1: Tutorial Setup Shizuku](#tahap-1-tutorial-setup-shizuku)
- [Tahap 2: Tutorial Debloat Aman dengan Canta](#tahap-2-tutorial-debloat-aman-dengan-canta)
- [Tahap 3: Tutorial Setup & Pakai Brevent](#tahap-3-tutorial-setup--pakai-brevent)
- [Tahap 4: Tutorial Setup & Tweak FPS dengan AxManager](#tahap-4-tutorial-setup--tweak-fps-dengan-axmanager)
- [Tahap 5: Pengaturan Tambahan di Sistem MIUI / HyperOS](#tahap-5-pengaturan-tambahan-di-sistem-miui--hyperos)
- [Kumpulan Command Shell Berguna & Cara Reset](#-kumpulan-command-shell-berguna--cara-reset)
- [Tutorial Rutinitas Cepat Setelah Reboot HP (~30 Detik)](#-tutorial-rutinitas-cepat-setelah-reboot-hp-30-detik)
- [Checklist Sebelum Main Game](#-checklist-sebelum-main-game)
- [Troubleshooting](#-troubleshooting)

---

## 🧠 Kenapa POCO F4 Butuh Konfigurasi Ini?

Chipset **Snapdragon 870** di POCO F4 sebenarnya masih sangat bertenaga untuk gaming 60–120 FPS. Masalah utama FPS drop di POCO F4 biasanya bukan karena hardware lemah, melainkan:
- **Bloatware & layanan background MIUI/HyperOS** yang memakan RAM dan siklus CPU.
- **Thermal throttling agresif** (termasuk kontrol dari layanan seperti *Joyose* dan *Battery & Performance*) yang menurunkan clock CPU/GPU dan mengunci layar ke 60Hz saat suhu menyentuh ~41–43°C.
- **Dynamic Refresh Rate** yang sering menurunkan refresh rate dari 120Hz ke 60Hz di beberapa game.

---

## 🛠️ Tahap 0: Persiapan Awal (Wajib di MIUI / HyperOS)

### A. Install 4 Aplikasi Utama
Unduh dan install semua aplikasi berikut terlebih dahulu:
| Aplikasi | Fungsi | Sumber Resmi |
| :--- | :--- | :--- |
| **Shizuku** | Memberikan akses ADB Shell ke aplikasi non-root | Play Store / [GitHub (`RikkaApps/Shizuku`)](https://github.com/RikkaApps/Shizuku) |
| **Canta** | Debloater modern berbasis daftar UAD | F-Droid / [GitHub (`samolego/Canta`)](https://github.com/samolego/Canta) |
| **Brevent** | Pembeku aplikasi background & eksekutor shell | Play Store |
| **AxManager** | Modul/Plugin non-root, Settings Editor, QuickShell (`axsh`) & Shizuku-compatible API | [GitHub (`fahrez182/AxManager`)](https://github.com/fahrez182/AxManager) / [Panduan Wireless](https://axmanager.app/guide/start-wireless.html) |

### B. Aktifkan Opsi Pengembang (*Developer Options*)
1. Buka **Setelan (Settings)** → **Tentang Telepon (About phone)**.
2. Ketuk **Versi MIUI / Versi OS (HyperOS)** sebanyak **7 kali** hingga muncul notifikasi *"Anda sekarang adalah pengembang"*.
3. Kembali ke **Setelan** → **Setelan Tambahan (Additional settings)** → **Opsi Pengembang (Developer options)**, lalu aktifkan:
   - ✅ **USB Debugging**
   - ✅ **Wireless Debugging (Proses debug nirkabel)** *(butuh terhubung ke Wi-Fi)*
   - ✅ **USB Debugging (Security settings)** *(wajib di Xiaomi agar Shizuku/AxManager/Brevent bisa mengubah pengaturan sistem — butuh login Akun Mi & SIM aktif)*
   - ✅ **Disable permission monitoring** *(jika tersedia di bagian paling bawah)*

### C. Cegah Aplikasi Dimatikan Sistem & Aktifkan Notifikasi
Untuk **Shizuku**, **Brevent**, dan **AxManager**, tahan ikon aplikasinya → ketuk **Info Aplikasi (App Info)**, lalu atur:
1. **Notifikasi (Notifications):** Pastikan **Aktif (Allow Notifications)** *(wajib agar kolom input kode pairing Wireless Debugging muncul)*.
2. **Penghemat Baterai (Battery saver):** Pilih **Tidak ada pembatasan (No restrictions)**.
3. **Mulai Otomatis (Autostart):** Aktifkan *(opsional untuk Brevent/AxManager)*.
4. **Kunci di Recent Apps:** Buka aplikasinya → masuk Recent Apps → tahan kartu aplikasi → ketuk ikon **Gembok (Lock)**.

> 💡 **Trik Anti-Gagal Pairing di POCO F4 (MIUI/HyperOS):**
> Saat pairing Wireless Debugging (untuk Shizuku, Brevent, maupun AxManager), kode 6 digit bisa berubah jika kamu menutup jendela *Setelan*. Gunakan **Layar Pisah (Split Screen)** atau **Jendela Mengambang (Floating Window)**: buka aplikasi (Shizuku/Brevent/AxManager) di bagian atas dan **Setelan → Wireless Debugging** di bagian bawah, lalu masukkan kode langsung lewat notifikasi!

---

## Tahap 1: Tutorial Setup Shizuku

Shizuku menjadi fondasi akses ADB Shell tanpa PC untuk **Canta** (dan aplikasi berbasis Shizuku lainnya).

1. Pastikan HP terhubung ke **Wi-Fi**.
2. Buka aplikasi **Shizuku**.
3. Pada bagian **Start via Wireless debugging**, ketuk tombol **Pairing**.
4. Jika diminta izin notifikasi, pilih **Izinkan (Allow)**.
5. Ketuk **Developer options** → gulir ke bawah → masuk ke **Wireless debugging** → nyalakan toggle-nya.
6. Ketuk **Pair device with pairing code** → akan muncul **6 digit kode pairing** di layar.
7. Tarik panel notifikasi dari atas *(jangan tutup pop-up kode)* → pada notifikasi **Shizuku ("Pairing service found")**, ketuk **Enter pairing code** → masukkan 6 digit kode → kirim.
8. Setelah muncul **"Pairing successful"**, kembali ke aplikasi **Shizuku**.
9. Ketuk tombol **Start** pada bagian *Start via Wireless debugging*.
10. Tunggu beberapa detik hingga status di paling atas berubah menjadi **"Shizuku is running"**.

> 💡 **Catatan:** Proses *Pairing* hanya perlu dilakukan **1 kali**. Setelah HP di-restart, kamu cukup menyalakan Wi-Fi + Wireless Debugging lalu buka Shizuku dan ketuk **Start**.

---

## Tahap 2: Tutorial Debloat Aman dengan Canta

Canta memakai database **Universal Android Debloater (UAD)** dengan label warna tingkat keamanan (*Recommended*, *Advanced*, *Expert*, *Unsafe*).

### Tutorial Langkah demi Langkah
1. Pastikan **Shizuku** berstatus *Running* (atau gunakan kompatibilitas Shizuku dari AxManager).
2. Buka aplikasi **Canta**.
3. Saat muncul pop-up permintaan izin akses Shizuku, pilih **Allow all the time (Selalu izinkan)**.
4. Tunggu daftar aplikasi termuat. Di bagian atas, ketuk filter/badge **Recommended** (warna hijau) agar hanya menampilkan paket yang paling aman dihapus.
5. Gunakan ikon **Cari (Search)** untuk mencari paket dari daftar di bawah, lalu **centang** satu per satu.
6. Ketuk ikon **Tempat Sampah (Uninstall)** di pojok kanan bawah → konfirmasi **OK**.
7. **Cara Mengembalikan (Restore) jika Salah Hapus:**
   - Masuk ke tab **Uninstalled** (ikon tempat sampah di bilah bawah Canta).
   - Centang aplikasi yang ingin dikembalikan → ketuk ikon **Restore / Install ulang**.
   - Aplikasi akan kembali utuh tanpa perlu reset pabrik.

### ✅ Paket MIUI/HyperOS yang Umumnya Aman Dihapus
- **Analytics & Iklan:**
  - `com.miui.analytics` (MIUI Analytics)
  - `com.miui.msa.global` (MIUI System Ads / MSA)
  - `com.miui.daemon` (MIUI Daemon — pengumpul data background)
  - `com.xiaomi.joyose` *(⚠️ lihat catatan khusus Joyose di bawah)*
- **Bloatware & Layanan Tambahan (jika tidak dipakai):**
  - `com.miui.bugreport` (Feedback / Bug Report)
  - `com.miui.yellowpage` (Yellow Pages)
  - `com.miui.hybrid` & `com.miui.hybrid.accessory` (Quick Apps)
  - `com.mi.globalbrowser` (Mi Browser — jika pakai Chrome/lainnya)
  - `com.miui.videoplayer` (Mi Video)
  - `com.miui.player` (Mi Music)
  - `com.xiaomi.mipicks` (GetApps)
  - `com.facebook.services`, `com.facebook.system`, `com.facebook.appmanager` (layanan background Meta)
  - `com.google.android.apps.wellbeing` (Digital Wellbeing — sering aktif di background)

### ⚠️ Catatan Khusus tentang `com.xiaomi.joyose`
- **Apa fungsinya?** Joyose adalah layanan Xiaomi yang mengatur cloud config game dan **pembatasan performa/thermal (FPS throttling)**.
- **Efek jika dihapus/dinonaktifkan:** FPS pada game berat (Genshin Impact, PUBG, MLBB, CODM, Wuthering Waves) menjadi jauh lebih stabil dan tidak cepat turun ke 45/60 FPS.
- **Risiko:** HP akan lebih cepat panas karena rem thermal dari Joyose hilang. **Sangat disarankan memakai phone cooler** jika menghapus Joyose. Jika terasa terlalu panas, tinggal **Restore** kembali di Canta.

### 🚫 JANGAN PERNAH HAPUS Paket Ini (Risiko Bootloop!)
- `com.miui.securitycenter` (Keamanan MIUI — menghapus ini = **bootloop**)
- `com.xiaomi.finddevice` (Find Device — menghapus ini = **bootloop**)
- `com.miui.guardprovider`
- `com.xiaomi.account` (jika masih pakai Akun Mi)
- `com.miui.powerkeeper` *(jangan dihapus permanen; cukup diatur via Battery/Brevent atau clear data jika 120Hz nge-bug, karena menghapusnya bisa menyebabkan bootloop di beberapa versi HyperOS)*

---

## Tahap 3: Tutorial Setup & Pakai Brevent

Brevent memastikan aplikasi media sosial, e-commerce, dan aplikasi non-esensial tidak mencuri CPU & RAM saat kamu bermain game.

### A. Tutorial Aktivasi Brevent (Wireless Debugging)
1. Pastikan HP terhubung ke **Wi-Fi** dan **Wireless Debugging** aktif.
2. Buka **Brevent** → geser halaman pengantar sampai habis → ketuk **Launch Brevent**.
3. Ketuk **Wireless debugging port** → pilih **Developer** jika ingin membuka pengaturan *Wireless Debugging*.
4. Di pengaturan *Wireless Debugging*, ketuk **Pair device with pairing code** → catat **6 digit kode** dan **nomor port** (5 digit di belakang tanda `:`).
5. Masukkan kode pairing & port di dialog/notifikasi Brevent → ketuk **Continue / Wireless debugging**.
6. Setelah terhubung, daftar seluruh aplikasi di HP akan muncul di layar utama Brevent.

### B. Tutorial Memilih Aplikasi yang Di-Brevent
1. Di daftar aplikasi Brevent, **ketuk ikon aplikasi** (atau tahan lalu pilih beberapa) yang sering jalan di background tapi tidak butuh notifikasi saat main game:
   - E-commerce (Shopee, Tokopedia, Lazada, dll.)
   - Media sosial berat (Instagram, TikTok, Facebook, X)
   - Aplikasi editing, banking, dan utilitas lain.
2. Ketuk ikon **Stop / Centang Brevent** di kanan atas agar aplikasi masuk daftar Brevent (ditandai ikon berhenti/standby).
3. **JANGAN** masukkan ke daftar Brevent:
   - **Shizuku**, **AxManager**, **Canta**
   - Game yang sedang kamu mainkan
   - Aplikasi chat penting (WhatsApp/Telegram) jika tetap ingin menerima notifikasi.

### C. Tutorial Pengaturan Brevent & Exec Command
1. Ketuk menu **☰ (garis tiga kiri atas)** → **Settings (Pengaturan)**:
   - **Brevent method:** Pilih **Standby (or Force-stop)** agar aplikasi otomatis dibekukan lalu dihentikan jika tidak dipakai.
   - **Standby timeout:** Atur ke `1 menit` – `5 menit` agar RAM cepat lega setelah menutup aplikasi lain.
   - **Aggressive doze / Check notification:** Sesuaikan kebutuhan harian.
2. **Cara Menjalankan Command Shell di Brevent:**
   - Ketuk menu **☰ (kiri atas)** → pilih **Exec command**.
   - Tempel (paste) perintah dari bagian [Kumpulan Command Shell](#-kumpulan-command-shell-berguna--cara-reset) → ketuk tombol **Kirim / Run (▶)**.
   - Tunggu hingga muncul output selesai (atau kosong tanpa error).

---

## Tahap 4: Tutorial Setup & Tweak FPS dengan AxManager

[**AxManager**](https://github.com/fahrez182/AxManager) (oleh `fahrez182`) menjalankan background server dengan izin ADB Shell (atau Root jika ada) untuk memasang **plugin/modul non-root**, mengedit *System Settings*, menjalankan terminal **QuickShell (`axsh`)**, mengatur **Permissions & App-Ops**, serta mendukung **Shizuku-compatible API** (sehingga aplikasi berbasis Shizuku API seperti Canta juga dapat terhubung lewat AxManager).

### A. Tutorial Aktivasi AxManager via Wireless Debugging (Android 11+ Tanpa PC)
Mengacu pada [panduan resmi AxManager](https://axmanager.app/guide/start-wireless.html):

**Syarat:** HP Android 11+ (POCO F4 sudah mendukung) dan terhubung ke jaringan **Wi-Fi** *(jika Wi-Fi mati, AxManager akan meminta membuka panel Wi-Fi terlebih dahulu)*.

1. **Aktifkan Wireless Debugging:**
   - Pastikan **Developer Options**, **USB Debugging**, dan **Wireless Debugging** sudah aktif.
   - *Tips:* Di halaman **Activate** AxManager, ketuk **`Instruction → Developer`** untuk langsung masuk ke menu *Wireless Debugging*. Jika izin *System Settings* di bagian atas layar Activate sudah berstatus **Granted**, AxManager bisa menyalakan *Developer Options*, *USB Debugging*, dan *Wireless Debugging* secara otomatis pada aktivasi berikutnya.
2. **Izinkan Notifikasi:**
   - Wajib berikan izin **Notifikasi (Allow Notifications)** untuk AxManager agar kolom input kode pairing bisa muncul di panel notifikasi.
3. **Start & Pairing (Cukup Sekali):**
   - Ketuk **Start Pairing** di dalam aplikasi AxManager.
   - Masuk ke pengaturan **Wireless Debugging** → pilih **Pair device with pairing code**.
   - Masukkan 6 digit kode pairing ke kolom pada notifikasi AxManager hingga muncul pesan **"Pairing successfully"**.
   - Kembali ke AxManager dan tunggu hingga terhubung *(di beberapa perangkat perlu ketuk **Start Pairing** sekali lagi)*.
   - Setelah pairing pertama sukses, untuk aktivasi berikutnya cukup ketuk **Start Pairing** dan AxManager akan langsung terhubung.

> ⚠️ **Peringatan Resmi AxManager:**
> - **Jangan matikan** *Developer Options* atau *USB Debugging* saat AxManager berjalan, karena server AxManager akan langsung berhenti.
> - *Wireless Debugging* otomatis mati apabila jaringan Wi-Fi berubah.
> - Alternatif aktivasi lain jika tidak ada Wi-Fi: via browser USB (`axmanager.app/activate`), ADB dari PC, atau OTG dari HP lain.

### B. Tutorial Memasang Plugin / Modul Gaming di AxManager
1. Unduh file plugin gaming berformat `.zip` yang kompatibel dengan AxManager dari sumber komunitas terpercaya.
2. Buka **AxManager** (pastikan status server sudah **Active / Running**).
3. Masuk ke tab **Plugins** di menu bawah → ketuk tombol **`+` (Install Plugin)**.
4. Pilih file `.zip` plugin yang sudah diunduh → tunggu proses instalasi selesai.
5. Aktifkan toggle plugin tersebut *(hindari memasang terlalu banyak modul performa secara bersamaan karena bisa saling bentrok dan malah membuat frame pacing kacau)*.
6. Jenis plugin yang direkomendasikan *(pilih 1–2 saja yang paling cocok)*:
   - **Performance / FPS Stabilizer Module** (mengatur SurfaceFlinger, HWUI, dan prioritas rendering game).
   - **Refresh Rate / 120Hz Enforcer** (membantu menjaga refresh rate tetap di 120Hz).
   - **Vulkan / SkiaVK Renderer Tweak** (opsional — bagus untuk game modern yang mendukung Vulkan; uji dulu karena beberapa game lama lebih stabil di OpenGL/SkiaGL).
7. **Cara Pakai WebUI Plugin:**
   - Jika plugin mendukung **WebUI** *(kompatibel dengan KernelSU WebUI API)*, ketuk tombol **WebUI / Open** pada kartu plugin di AxManager.
   - Kamu bisa **pin WebUI ke Home Screen** agar ganti profil cukup 1 ketuk sebelum main game.
   - Pilih mode **Performance / Gaming** saat bermain, dan kembalikan ke **Balance / Default** setelah selesai agar baterai awet.

### C. Tutorial Tweaking Manual via *Settings Editor* di AxManager
1. Buka **AxManager** → masuk ke menu **Settings Editor**.
2. Pilih tab tabel (**`System`** atau **`Global`**) sesuai tabel di bawah.
3. Ketuk ikon **Cari (Search)** lalu ketik nama `Key` (misal `min_refresh_rate`).
4. Ketuk item tersebut → ubah **Value** sesuai nilai target → ketuk **Save**.
5. *(Opsional)* Simpan toggle yang sering diubah (seperti `min_refresh_rate`) ke **Quick Settings** agar mudah dinyalakan/dimatikan dari panel notifikasi.

| Tabel | Key | Nilai | Fungsi |
| :--- | :--- | :--- | :--- |
| `System` | `peak_refresh_rate` | `120.0` | Mengunci batas atas refresh rate di 120Hz |
| `System` | `min_refresh_rate` | `120.0` | Memaksa refresh rate minimal 120Hz *(ubah ke `60.0` untuk harian)* |
| `System` | `user_refresh_rate` | `120` | Preferensi refresh rate MIUI/HyperOS |
| `Global` | `window_animation_scale` | `0.5` | Mempercepat respons UI |
| `Global` | `transition_animation_scale` | `0.5` | Mempercepat transisi layar |
| `Global` | `animator_duration_scale` | `0.5` | Mempercepat animasi sistem |

### D. Tutorial Menjalankan Command di *QuickShell (`axsh`)*
1. Buka **AxManager** → masuk ke menu **QuickShell** (terminal bawaan).
2. Salin & tempel perintah dari bagian [Kumpulan Command Shell](#-kumpulan-command-shell-berguna--cara-reset).
3. Tekan **Enter / Run** untuk mengeksekusi.

> 💡 **Tips:** Setelah selesai gaming, kembalikan `min_refresh_rate` ke `60.0` agar baterai tidak boros saat scrolling biasa.

---

## Tahap 5: Pengaturan Tambahan di Sistem MIUI / HyperOS

Agar kombinasi 4 tools di atas bekerja maksimal pada POCO F4, atur juga opsi bawaan berikut:

1. **Matikan Penambahan Memori (Memory Extension):**
   - **Setelan** → **Setelan Tambahan** → **Penambahan Memori** → **Matikan (Off)** → Restart.
   - *Alasan:* Swap RAM ke penyimpanan UFS justru menambah latency dan beban I/O saat gaming.
2. **Refresh Rate Layar:**
   - **Setelan** → **Tampilan (Display)** → **Rasio penyegaran (Refresh rate)** → **Kustom (Custom)** → **120 Hz**.
3. **Mode Performa (Performance Mode):**
   - **Setelan** → **Baterai** → ubah dari *Seimbang (Balanced)* ke **Performa (Performance)** saat bermain game berat.
4. **Game Turbo (Aplikasi Keamanan):**
   - Tambahkan game ke **Game Turbo**.
   - Aktifkan **Mode Performa** & optimasi sentuhan (*Touch response* & *Sensitivity*).
   - **Matikan** fitur yang membebani GPU seperti *Enhanced visuals / Pengoptimalan visual* jika lebih mengutamakan FPS mentah.
5. **Opsi Pengembang (Developer Options):**
   - **Buffer size logger (Ukuran buffer pencatat):** `Off` atau `64K` (mengurangi overhead logging).
   - **Graphics Driver Preferences (Preferensi Driver Grafis):** Ubah game target dari *Default* ke **System Graphics Driver** *(uji perbandingan FPS di game masing-masing)*.
   - **Disable HW overlays:** Biarkan **OFF** untuk harian, bisa dicoba **ON** hanya jika mengalami stuttering UI tertentu (reset otomatis setelah reboot).

---

## 💻 Kumpulan Command Shell Berguna & Cara Reset

Perintah di bawah ini bisa dijalankan melalui **AxManager → QuickShell** atau **Brevent → Exec Command**.

### 1. Kunci Refresh Rate 120Hz
```sh
settings put system peak_refresh_rate 120.0
settings put system min_refresh_rate 120.0
settings put system user_refresh_rate 120
```

### 2. Aktifkan Fixed Performance Mode (Android 11+)
Meminta sistem menjaga frekuensi CPU/GPU lebih konsisten untuk beban berat:
```sh
cmd power set-fixed-performance-mode-enabled true
```

### 3. Kompilasi Ulang Cache Aplikasi Game (AOT Speed Profile)
Membuat loading lebih cepat dan mengurangi micro-stutter/shader stutter. Ganti `<package_name>` dengan nama paket game (contoh: `com.mobile.legends`, `com.miHoYo.GenshinImpact`, `com.tencent.ig`):
```sh
cmd package compile -m speed-profile -f <package_name>
```
*(Untuk kompilasi penuh yang lebih agresif, ganti `speed-profile` menjadi `speed` — butuh ruang storage lebih besar).*

### 4. Bersihkan Cache & Paksa Idle Maintenance Ringan
```sh
pm trim-caches 999G
```

---

### 🔄 Perintah Reset ke Default (Selesai Gaming / Jika Terjadi Masalah)
```sh
# Kembalikan refresh rate dinamis
settings put system min_refresh_rate 60.0
settings put system peak_refresh_rate 120.0

# Matikan fixed performance mode
cmd power set-fixed-performance-mode-enabled false

# Kembalikan skala animasi ke default (1.0)
settings put global window_animation_scale 1.0
settings put global transition_animation_scale 1.0
settings put global animator_duration_scale 1.0
```

---

## 🔄 Tutorial Rutinitas Cepat Setelah Reboot HP (~30 Detik)

Karena ini metode **non-root**, layanan ADB/Wireless Debugging akan berhenti otomatis setiap kali HP di-restart. Kamu **tidak perlu pairing atau debloat ulang** (hasil debloat Canta & pengaturan Brevent/AxManager tetap tersimpan). Cukup lakukan 4 langkah singkat ini setelah reboot:

1. Sambungkan HP ke **Wi-Fi** dan nyalakan **Wireless Debugging** di *Developer Options*.
2. Buka **AxManager** → ketuk **Start Pairing** (akan langsung terkoneksi tanpa kode baru) → plugin aktif kembali otomatis.
3. Buka **Brevent** → ketuk **Wireless debugging** agar server Brevent aktif kembali.
4. *(Jika perlu pakai Canta lagi)* Buka **Shizuku** → ketuk **Start**.

---

## ✅ Checklist Sebelum Main Game

- [ ] **Shizuku** berstatus *Running*.
- [ ] Aplikasi background berat sudah di-**Brevent** (tidak ada aplikasi aktif di Recent Apps selain game & tools).
- [ ] Profil performa di **AxManager** sudah aktif *(jangan tumpuk banyak modul)*.
- [ ] Mode **Performa** di menu Baterai aktif & **Memory Extension** dalam kondisi OFF.
- [ ] Kecerahan layar tidak 100% terus-menerus (layar AMOLED di 100% menyumbang panas cukup besar).
- [ ] **Phone cooler** terpasang jika bermain game berat (Genshin, WuWa, Warzone, PUBGM 90/120 FPS).
- [ ] Jangan bermain sambil men-charge cepat (67W) karena mempercepat thermal throttling.

---

## 🔧 Troubleshooting

| Masalah | Penyebab Umum | Solusi |
| :--- | :--- | :--- |
| **Shizuku mati sendiri saat main game** | Dibatasi penghemat baterai MIUI/HyperOS | Set Battery Saver Shizuku ke *No restrictions* & kunci (Lock) di Recent Apps. |
| **AxManager / Canta gagal ubah pengaturan** | *USB Debugging (Security settings)* belum aktif | Aktifkan di *Developer Options* → **USB Debugging (Security settings)**. |
| **FPS mentok di 60 FPS padahal layar 120Hz** | `com.miui.powerkeeper` membatasi refresh rate aplikasi | Buka **Setelan → Aplikasi → Kelola Aplikasi → Battery and performance (`powerkeeper`) → Hapus semua data (Clear all data)**, lalu jalankan ulang perintah kunci 120Hz. |
| **FPS awal tinggi lalu drop setelah 10–15 menit** | Thermal throttling (suhu baterai > 42°C) | Gunakan phone cooler, turunkan sedikit resolusi/shadow di game, dan hindari main sambil charging. |
| **AxManager berhenti / diskonek sendiri** | *Developer Options* atau *USB Debugging* dimatikan, atau Wi-Fi berpindah | Jangan matikan *Developer Options* & *USB Debugging* selama AxManager aktif; aktifkan kembali via **Start Pairing** jika berpindah Wi-Fi. |
| **Kolom kode pairing AxManager tidak muncul** | Izin notifikasi AxManager belum diaktifkan | Buka **Info Aplikasi → AxManager → Notifikasi** lalu aktifkan *Allow Notifications*. |
| **Stutter/lag parah setelah pasang plugin AxManager** | Konflik antar modul/plugin atau renderer tidak cocok | Nonaktifkan semua modul di AxManager, reboot HP, lalu aktifkan **satu modul saja** untuk pengujian. |
| **Salah hapus aplikasi di Canta** | Paket sistem ikut tercentang | Buka **Canta → tab Uninstalled → pilih aplikasi → Restore**. |

---

*Dibuat khusus untuk konfigurasi **POCO F4 (`munch`)** — Non-Root Gaming Optimization.*
