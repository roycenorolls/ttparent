# TT App Comm — Tanggapan Developer atas Hasil UAT (Putaran 2)

**Proyek:** Tutor Time Communication App — Update<br>
**Menanggapi:** Hasil retest Parent Mobile App versi 1.0.30 (build 32) — iPhone 13 (iOS 26.5.2) & Samsung Galaxy Note 10+ (Android 12)<br>
**Tanggal tanggapan:** 3 Desember 2026<br>
**Versi aplikasi untuk retest:** **1.0.33 (build 35)**

---

## 1. Ringkasan

| No. | Temuan | Hasil UAT | Status | Tindakan |
|---|---|---|---|---|
| 1 | Urutan feed | Attention | **Diperbaiki** | Post terbaru kini tampil paling atas |
| 2 | Tombol WhatsApp ke halaman *Send to* | Need Confirmation | **Penjelasan + pengaturan** | Kelas belum memiliki nomor WhatsApp sekolah; perlu diatur oleh Admin |
| 3 | Save PDF — Android | Partial Fail | **Diperbaiki** | Tombol Save membuka dialog *Simpan sebagai* (folder Download) |
| 4 | Save PDF — iOS | Partial Fail | **Diperbaiki** | Tombol Save membuka dialog *Simpan ke File* |
| 5 | Post image, PDF, video | Pass | — | — |
| 6 | Save video (iOS & Android) | Fail | **Diperbaiki — perlu retest** | Layanan server untuk menyiapkan file video sudah diperbaiki; ada cadangan simpan ke File |
| 7 | Komentar, edit, hapus | Pass | — | — |
| 8 | Identitas komentar kedua parents | Fail | **Diperbaiki** | Setiap komentar kini menyimpan dan menampilkan nama parent yang menulisnya |
| 9 | Face Matching di Profile | Need Confirmation | **Penjelasan** | Lihat No. 9 |

---

## 2. Persiapan Sebelum Retest

1. Pasang **aplikasi Parents versi 1.0.33 (build 35)** di iOS dan Android. Perbaikan No. 3, 4 dan 6 hanya ada di versi ini.
2. Perbaikan No. 1 dan No. 8 juga berlaku di versi lama setelah server diperbarui. Meski begitu, mohon tetap gunakan versi 1.0.33.
3. Refresh Web Dashboard (Ctrl+F5) sebelum menguji fitur Teacher.

---

## 3. Detail Perbaikan & Cara Retest

### No. 1 — Urutan Feed

**Yang diubah**
- Timeline hari ini di halaman Home kini diurutkan dari yang **terbaru di atas**.
- Status *Waiting for pick-up* / *Home safe* adalah kejadian terakhir hari itu, sehingga tampil paling atas pada timeline. Post terbaru ada tepat di bawahnya.
- Kartu status kedatangan anak tetap berada di bagian paling atas halaman.
- Post dari hari-hari sebelumnya sudah berurutan dari yang terbaru.

**Cara retest**
1. Teacher membuat 2–3 post untuk kelas yang sama dengan jeda beberapa menit.
2. Di aplikasi Parents, buka Home lalu tarik layar ke bawah (*refresh*).
3. ✅ Diharapkan: post yang paling baru tampil paling atas.

---

### No. 2 — Tombol WhatsApp ke Halaman *Send to*

**Penyebab**
- Tombol WhatsApp membuka chat langsung **hanya jika kelas memiliki nomor WhatsApp sekolah**.
- Kelas yang diuji belum memiliki nomor tersebut. Karena itu, aplikasi membuka halaman *Send to* agar Parents dapat memilih kontak sendiri.
- Hal ini sesuai desain: aplikasi **tidak menggunakan nomor HP pribadi Teacher**, hanya nomor WhatsApp resmi sekolah.

**Pengaturan oleh Admin**
1. *Setup → WhatsApp Numbers* — pastikan nomor WhatsApp sekolah sudah terdaftar dan berstatus *enabled*.
2. *Setup → Class Arrangement* — pilih nomor WhatsApp tersebut untuk setiap kelas.

**Mohon konfirmasi**
> Apakah desain ini sudah sesuai (WhatsApp ke nomor resmi sekolah per kelas)? Atau tombol WhatsApp perlu diarahkan ke **nomor HP pribadi Teacher**?

**Cara retest**
1. Admin mengatur nomor WhatsApp untuk kelas yang diuji (langkah di atas).
2. Di aplikasi Parents, tekan **WhatsApp** di kartu Teacher pada Home, dan **Ask Ms. …** pada sebuah post.
3. ✅ Diharapkan: chat WhatsApp dengan nomor sekolah langsung terbuka. Pada *Ask Ms. …*, pesan sudah terisi.

---

### No. 3 & No. 4 — Save PDF (Android & iOS)

**Penyebab**
- Sebelumnya tombol **↓ Save** membuka menu *share* HP. Di Android, menu ini tidak menyediakan opsi simpan langsung ke HP. Di iOS, menu ini mengalami error.

**Yang diubah**
- Tombol **↓ Save** kini membuka dialog penyimpanan bawaan HP:
  - **Android:** dialog *Simpan sebagai* terbuka di folder **Download**. Tekan **Simpan / Save**.
  - **iPhone:** dialog *Simpan ke File* terbuka. Pilih folder, misalnya *Di iPhone → Downloads*, lalu tekan **Simpan / Save**.
- Setelah tersimpan muncul pesan **"Saved"**. Jika dialog ditutup tanpa menyimpan, tidak ada pesan apa pun.
- **Open document** tidak berubah: PDF dibuka dengan browser atau aplikasi PDF di HP.

**Cara retest**
1. Buka Announcement atau Regular Post yang memiliki PDF.
2. Tekan **↓ Save** → simpan melalui dialog.
3. ✅ Diharapkan: muncul pesan *"Saved"*, dan file PDF ada di aplikasi **Files / File Saya** (folder Download).
4. Lakukan di iOS dan Android.

---

### No. 6 — Save Video (iOS & Android)

**Penyebab** (dari screen recording IMG_0038.MOV)
- Video yang diputar di aplikasi berbentuk *streaming*, sehingga tidak dapat langsung disimpan. Saat **↓ Save** ditekan, aplikasi meminta server menyiapkan **salinan file MP4**. Selama proses ini, tombol menampilkan **"Preparing… N%"**.
- Pada saat pengujian, layanan server untuk menyiapkan file MP4 belum aktif. Karena itu tombol langsung menampilkan **"Try again later"** pada 0%.
- Layanan video (Cloudflare Stream) sudah dicek dan berfungsi: salinan MP4 dari video uji siap dalam ±15 detik.

**Yang diubah**
- Layanan server untuk menyiapkan file MP4 sudah diaktifkan. Setiap kegagalan kini tercatat lengkap dengan penyebabnya, sehingga dapat ditelusuri.
- Setelah file MP4 siap, muncul pesan **"Downloading video…"** sampai video selesai diunduh.
- Jika Galeri/Photos menolak video, dialog **Simpan sebagai / Simpan ke File** akan terbuka sebagai cadangan, sehingga video tetap dapat disimpan ke HP.

**Catatan**
- Saat sebuah video disimpan untuk **pertama kali**, salinan MP4 perlu disiapkan terlebih dahulu. Proses ini dapat memakan waktu hingga beberapa menit untuk video yang panjang. Mohon tunggu hingga angka persentase selesai; tidak perlu menekan Save berulang kali.
- Penyimpanan berikutnya untuk video yang sama langsung berjalan tanpa menunggu.

**Cara retest**
1. Teacher membuat post berisi video, sebaiknya **satu video dari iPhone** dan **satu dari Android**.
2. Di aplikasi Parents, buka video → tekan **↓ Save**. Saat diminta izin akses Foto/Galeri, pilih **Izinkan / Allow**.
3. ✅ Diharapkan: tombol menampilkan *"Preparing… N%"* hingga 100%, lalu pesan *"Downloading video…"*, lalu *"Saved to your photos"*. Video tersedia di Galeri/Photos.
   Jika dialog *Simpan sebagai / Simpan ke File* muncul, simpan file. ✅ Muncul *"Saved"* dan video ada di aplikasi Files.
4. Tekan **↓ Save** sekali lagi pada video yang sama.
   ✅ Diharapkan: tanpa menunggu *"Preparing…"* lagi.
5. ❗ Jika masih muncul *"Try again later"*: mohon catat **jam dan tanggal** pengujian, judul post, dan sertakan screen recording. Penyebabnya dapat ditelusuri dari catatan server pada jam tersebut.

---

### No. 8 — Identitas Komentar Kedua Parents

**Penyebab**
- Kedua parents (kontak utama dan kontak kedua) login ke akun keluarga yang sama. Sebelumnya, komentar hanya tercatat atas nama **keluarga**, tidak atas nama **orang** yang menulisnya. Karena itu, Teacher hanya melihat nama kontak utama.

**Yang diubah**
- Setiap komentar baru kini mencatat **parent yang menulisnya**.
- **Web Dashboard → Parent Comments:** judul percakapan menampilkan nama kedua parents yang berkomentar, misalnya *"Ana Demo & Budi Demo · parent of …"*. Setiap komentar diawali nama penulisnya.
- **Dashboard Teacher (ringkasan komentar):** nama yang tampil sesuai penulis komentar.
- **Aplikasi Parents:** komentar dari parent lain dalam keluarga ditandai dengan namanya. Setiap parent hanya dapat **Edit/Delete komentar miliknya sendiri**.
- Balasan Teacher tetap terlihat oleh kedua parents dalam keluarga tersebut.

**Keterbatasan**
- Komentar yang dibuat **sebelum** pembaruan ini tidak memiliki data penulis. Komentar tersebut tetap ditampilkan atas nama kontak utama.

**Cara retest**
1. Login sebagai **Parent 1** (email kontak utama) di satu HP, dan **Parent 2** (email kontak kedua) di HP lain.
2. Keduanya berkomentar pada post yang sama.
3. Buka **Web Dashboard → Parent Comments**.
   ✅ Kedua nama tampil di judul percakapan, dan setiap komentar menampilkan nama penulisnya.
4. Di HP Parent 1, buka komentar post tersebut.
   ✅ Komentar Parent 2 diberi nama Parent 2 dan tidak memiliki tombol Edit/Delete.

---

### No. 9 — Face Matching di Profile

**Fungsi**
- Ini adalah **persetujuan (consent) Parents** untuk fitur saran tagging foto berbasis wajah, diatur per anak.
- **On:** foto registrasi anak digunakan untuk **menyarankan** kepada Teacher di foto kelas mana anak tersebut muncul. Teacher selalu meninjau dan mengonfirmasi setiap saran sebelum tag diterapkan. Tidak ada foto yang otomatis ditandai.
- **Off (default):** wajah anak tidak dicocokkan, dan data wajah yang tersimpan langsung dihapus.
- Anak yang memiliki *photo restriction* di data sekolah tidak dapat mengaktifkan fitur ini.

**Mohon konfirmasi**
> Apakah fitur saran tagging berbasis wajah ini perlu disertakan pada rilis ini? Jika tidak, pengaturan Face Matching dapat disembunyikan dari halaman Profile.

**Cara retest (jika fitur disertakan)**
1. Di Profile, aktifkan Face Matching untuk anak yang memiliki foto registrasi.
   ✅ Status berubah menjadi *Face matching on*.
2. Matikan kembali.
   ✅ Status berubah menjadi *Face matching off*.

---

## 4. Hal yang Memerlukan Konfirmasi dari Tim UAT

1. **WhatsApp (No. 2):** WhatsApp ke nomor resmi sekolah per kelas, atau ke nomor HP pribadi Teacher?
2. **Face Matching (No. 9):** apakah fitur ini disertakan pada rilis ini, atau pengaturannya disembunyikan?
3. Konfirmasi dari tanggapan sebelumnya (9 November 2026) yang belum dijawab: tagging & visibility post, push notification untuk Regular Post, dan hak Teacher menghapus komentar Parents.

---

## 5. Catatan untuk Retest

Mohon setiap hasil retest dilengkapi dengan:
- Jenis HP dan versi OS
- Versi aplikasi (harus **1.0.33 build 35**)
- Browser dan versinya (untuk Web Dashboard)
- Screenshot atau screen recording untuk setiap temuan yang masih gagal, termasuk teks error lengkap
- Langkah reproduksi
