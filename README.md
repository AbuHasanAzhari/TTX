# TTX Live

Aplikasi web untuk menjalankan latihan tabletop (Table Top Exercise) yang dipandu fasilitator. Setiap unit kerja masuk dari ponselnya sendiri, menjawab pertanyaan per inject dengan batas waktu, lalu fasilitator membahas jawabannya bersama di layar proyektor. Skor dan jam dipegang server.

Dipakai untuk Table Top Exercise 2026. Build terakhir: **b48**.

## Daftar isi

1. [Gambaran singkat](#1-gambaran-singkat)
2. [Cara pakai](#2-cara-pakai)
3. [Cara develop](#3-cara-develop)
4. [Cara deploy](#4-cara-deploy)
5. [Defect pada sistem penilaian](#5-defect-pada-sistem-penilaian)
6. [Masalah lain yang diketahui](#6-masalah-lain-yang-diketahui)
7. [Riwayat build](#7-riwayat-build)

---

## 1. Gambaran singkat

| Rute | Untuk | Isi |
|---|---|---|
| `/` | Peserta (unit kerja) | Masuk dengan kode unit, membaca kondisi, menjawab |
| `/host` | Fasilitator | Memuat sheet, membuka ruangan, mengatur fase, menilai esai, laporan |
| `/screen#<id-ruangan>` | Proyektor | Kondisi, pertanyaan, rekap jawaban, papan skor |

**Model inti**

- **Satu unit, satu kode, satu kursi.** Perangkat pertama yang memakai kode memegang kursi itu. Perangkat kedua ditolak, kecuali mengambil alih kursi.
- **Server yang memegang skor dan jam.** Ponsel hanya menampilkan. Jawaban yang tiba setelah waktu habis ditolak server.
- **Tanpa basis data.** Ruangan ada di memori proses Node dan disalin berkala ke `rooms.json`. Begitu sesi diakhiri atau server dimatikan, datanya hilang. Lihat [D8](#d8-tidak-ada-arsip-hasil-di-server).
- **Dua bahasa.** Antarmuka berbahasa Indonesia dengan pilihan English per perangkat. Isi sheet bisa ditulis duaaa bahasa dalam sel yang sama.

**Teknologi:** React 18 (satu berkas `src/App.jsx`), Vite 5, Express 4, `ws` 8, `xlsx` 0.18 (dimuat saat dibutuhkan). Node 18 ke atas.

---

## 2. Cara pakai

### 2.1 Menyiapkan sheet (Excel)

Satu baris per pertanyaan. Nama kolom tidak peka huruf besar kecil.

| Kolom | Wajib | Isi |
|---|---|---|
| `Inject No.` | Ya | Nomor inject. Cukup diisi di baris pertama inject itu. |
| `Siklus` | Ya | Nama siklus, misalnya `Siklus 1 Deteksi`. |
| `Kondisi` | Ya | Narasi skenario inject. Alt+Enter di dalam sel tampil sebagai ganti baris. |
| `Peran` | Ya | Unit yang menjawab. Beberapa unit sekaligus dipisah koma: `SOC, IT Operations`. |
| `Pertanyaan` | Ya | Teks pertanyaan. |
| `Jawaban` | Ya | Opsi jawaban, satu opsi per baris di dalam sel. Kosong berarti esai. |
| `Waktu` | Tidak | Batas waktu dalam menit. Di baris pertama inject: waktu inject itu. Di baris unit lain dengan angka berbeda: jam khusus unit itu. |
| `Tipe` | Tidak | `pg`, `checkbox`, atau `esai`. Kalau kosong, bentuk sel Jawaban yang menentukan. |
| `Sorot` | Tidak | Isi `ya`, `x`, atau `1` untuk menandai unit yang perlu dibahas di inject itu. Kosong, `tidak`, `0`, atau `-` berarti tidak disorot. |

**Menulis sel Jawaban**

```
A. Menunggu alert kedua sebelum bertindak
*B. Verifikasi alert, nonaktifkan akun vendor, beri tahu IR lead
C. Menelepon vendor dan menanyakan aktivitas mereka
```

- `*` di depan opsi menandai kunci jawaban.
- Dua opsi atau lebih bertanda `*` membuat pertanyaan menjadi **Pilih semua yang sesuai** (checkbox).
- Bintang bertingkat membuat **Pilihan berbobot**: `***` terbaik, `**` masih bisa diterima, `*` lemah, tanpa bintang salah. Poin sebanding dengan tingkat tertinggi di soal itu.
- Bobot manual dalam kurung siku, di awal atau akhir baris: `[3] B. Verifikasi alert`. Bobot manual menang atas bintang. `[0]` berarti tidak bernilai.

**Sel dua bahasa.** Tulis bahasa Indonesia di atas, satu baris berisi `---`, lalu bahasa Inggris di bawah. Berlaku untuk Kondisi, Pertanyaan, dan Jawaban. Di sel Jawaban, urutan opsi blok kedua mengikuti blok pertama, dan tanda bintang atau bobot cukup ditulis di blok pertama.

Di layar fasilitator ada tombol untuk memuat **contoh latihan**, berguna untuk melihat format yang benar.

### 2.2 Fasilitator

1. Buka `/host`, masukkan kata sandi fasilitator (kalau server memasang `HOST_KEY`).
2. Muat sheet, periksa pratinjau inject, atur pengaturan:
   - **Mode penilaian:** Otomatis (pilihan dinilai server berdasarkan kebenaran dan kecepatan) atau Manual (tanpa skor otomatis).
   - Waktu menjawab, waktu esai, poin per pertanyaan, bonus kecepatan.
   - Kode tiap unit bisa diisi sendiri atau dibuat otomatis.
3. **Buka ruangan.** Bagikan kode ke tiap unit. Pantau siapa yang sudah masuk lewat tombol **Kursi**.
4. Jalankan tiap inject melalui empat fase: **Menunggu → Briefing → Menjawab → Diskusi**.
5. Saat diskusi: jawaban tiap unit terlihat, kunci bisa ditampilkan, esai dinilai 1 sampai 10, dan catatan fasilitator bisa ditulis.
6. Buka **Proyektor** (tombol atau tombol `P`) di layar besar.
7. Di akhir, buka **Laporan**, lalu **Unduh CSV jawaban** dan **Unduh statistik inject** **sebelum** menekan **Akhiri sesi**. Mengakhiri sesi menghapus ruangan untuk semua orang.

**Tim fasilitator.** Pemilik ruangan bisa membagikan kode tim dengan peran:

| Peran | Bisa |
|---|---|
| Kendali penuh | Memajukan fase, membuka jawaban, menampilkan kunci, menilai esai |
| Penilai | Menilai esai dan menulis catatan |
| Pemantau | Hanya melihat |

**Fitur lain di bar atas:** Rekap (membuka lagi inject yang sudah dijalankan), Susulan (unit yang tertinggal bisa menyelesaikan inject lama dengan sisa waktunya), Jeda (menghentikan semua jam), ID/EN, tema terang/gelap.

**Pintasan keyboard (layar fasilitator)**

| Tombol | Fungsi |
|---|---|
| `Spasi` | Lanjut ke fase berikutnya |
| `R` | Buka jawaban (masuk diskusi) |
| `K` | Tampilkan kunci |
| `←` `→` | Pindah inject |
| `C` | Daftar kursi |
| `P` | Buka proyektor |
| `S` | Saat diskusi: pindah ke unit yang disorot (kolom `Sorot`) berikutnya |
| `W` | Saat diskusi: tandai unit yang punya jawaban salah dan pindah ke sana. Tekan lagi untuk unit salah berikutnya, setelah yang terakhir tandanya mati. |

Saat diskusi, unit yang punya jawaban salah otomatis ditaruh paling atas.

### 2.3 Peserta

1. Buka alamat aplikasi di ponsel, masukkan kode unit, tekan **Ambil kursi**.
2. Pilih bahasa ID atau EN di pojok layar kalau perlu. Pilihan ini hanya berlaku di perangkat itu.
3. Baca kondisi saat briefing. Begitu fase menjawab dibuka, jam berjalan.
4. Menjawab:
   - **Pilihan berbobot** (huruf A, B, C, D): ketuk satu opsi. Masih bisa diganti selama waktu ada. Waktu dihitung dari pilihan terakhir.
   - **Pilih semua yang sesuai** (bentuk segitiga, belah ketupat, lingkaran, kotak): centang atau lepas kapan saja. Setiap perubahan langsung terkirim.
   - **Esai:** ketik jawaban lalu **wajib menekan Kirim jawaban**. Teks yang belum dikirim tidak tersimpan. Lihat [D2](#d2-esai-yang-belum-dikirim-hilang).
5. Kalau ruangan sudah lanjut sementara unit belum selesai, inject lama muncul sebagai tab **tertinggal** dan masih bisa dijawab selama sisa waktunya ada.
6. Setelah diskusi dibuka, peserta melihat hasil dan kunci untuk pertanyaannya sendiri.

### 2.4 Cara skor dihitung

Untuk pertanyaan pilihan di mode Otomatis:

```
poin = poin_per_soal × akurasi × (0,5 + 0,5 × kecepatan)
kecepatan = max(0, 1 − waktu_terpakai / batas_waktu)
```

| Tipe | Akurasi |
|---|---|
| Pilihan biasa | 1 kalau benar, 0 kalau salah |
| Pilihan berbobot | bobot opsi dibagi bobot tertinggi |
| Pilih semua yang sesuai | max(0, (benar − salah) / jumlah kunci) |
| Esai | nilai fasilitator 1 sampai 10, dibagi 10 |

- Jawaban paling cepat dan benar mendapat poin penuh. Jawaban benar di detik terakhir mendapat separuh.
- **Persentase unit** = total poin dibagi maksimum unit itu. Maksimum hanya dari inject yang **benar-benar dibuka**, dan setiap esai ikut dihitung di maksimum.
- Pertanyaan pilihan tanpa kunci di sheet tidak dinilai dan tidak masuk maksimum.

### 2.5 Isi berkas ekspor

**CSV jawaban** memuat satu baris per pertanyaan per unit: siklus, inject, peran, pertanyaan, tipe, jawaban model, unit, jawaban unit, benar, akurasi, nilai esai, poin, total unit, maksimum unit, persentase, waktu, dan catatan fasilitator. Pertanyaan yang tidak punya jawaban di server tetap ditulis satu baris dengan kolom unit dan jawaban kosong.

**Statistik inject** memuat ringkasan per inject: berapa unit menjawab, berapa yang benar, dan rata-rata waktunya.

---

## 3. Cara develop

### 3.1 Menjalankan di komputer sendiri

```bash
npm install
npm run build      # membangun tampilan ke dist/
npm start          # server di http://localhost:3000
```

Untuk mengubah tampilan dengan hot reload, jalankan dua terminal:

```bash
npm start          # terminal 1: server WebSocket di :3000
npm run dev        # terminal 2: Vite dev server, /ws diteruskan ke :3000
```

Buka `/host` di satu jendela dan `/` di jendela lain (atau jendela penyamaran) untuk mensimulasikan fasilitator dan peserta.

**Windows dengan `&` di path folder.** Kalau path folder memuat `&` (misalnya `Semester 6 & 7`), `npm run build` gagal dengan `Cannot find module ...\vite\bin\vite.js`. Panggil Vite langsung:

```bat
node node_modules\vite\bin\vite.js build
```

### 3.2 Struktur berkas

```
index.html             halaman induk Vite
vite.config.js         proxy /ws ke server saat dev
src/main.jsx           titik masuk React
src/App.jsx            seluruh tampilan: peserta, fasilitator, proyektor, importer sheet, kamus EN
server.js              Express + WebSocket: ruangan, kursi, jam, penilaian, snapshot
deploy/                konfigurasi VM: systemd, Apache, contoh env, panduan
DEPLOY.md              panduan deploy ke Railway (cara lama)
```

Bagian penting di `server.js`:

| Fungsi | Peran |
|---|---|
| `scoreAnswer` | menilai jawaban pilihan |
| handler `grade`, `gradeToPoints` | menilai esai |
| `possibleFor`, `retally` | maksimum dan total tiap unit |
| `sweepCarry`, `holdersOf`, `stopAllCarry` | jendela susulan |
| handler `answer` | menerima atau menolak jawaban |
| `snapshot`, `restore` | menyimpan dan memulihkan `rooms.json` |

Bagian penting di `src/App.jsx`: `buildModel` (membaca sheet), `Host`, `Participant`, `Screen`, `QuestionResult`, `Report`, `exportCSV`, dan kamus `EN` di akhir berkas.

### 3.3 Aturan saat mengubah kode

- **Naikkan nomor build** di dua tempat sekaligus: `BUILD` di `src/App.jsx` dan `SBUILD` di `server.js`. Nomor ini tampil di pojok kanan atas layar fasilitator dan dipakai untuk memastikan yang ter-deploy adalah versi terbaru.
- **Teks antarmuka** ditulis dalam bahasa Indonesia lewat `t("...")` atau `tf("...", nilai)`, lalu tambahkan terjemahannya di kamus `EN`. Teks tanpa terjemahan tetap tampil dalam bahasa Indonesia saat mode EN.
- **Penilaian hanya di server.** Jangan menghitung skor di tampilan.
- Setiap perubahan pada handler `answer` perlu diuji dengan beberapa klien sekaligus, termasuk skenario susulan, jeda, dan waktu habis.

### 3.4 Menguji

Belum ada test suite di repo. Pengujian selama pengembangan dilakukan dengan:

- skrip Node yang membuka beberapa koneksi WebSocket sebagai fasilitator dan unit, lalu memeriksa balasan server;
- Playwright untuk alur layar penuh: fasilitator memuat contoh latihan, unit masuk dan menjawab, lalu CSV laporan diunduh dan diperiksa.

Kalau mengembangkan lagi, skrip semacam ini sebaiknya dimasukkan ke repo sebagai `npm test`.

---

## 4. Cara deploy

Aplikasi ini memegang koneksi WebSocket terus-menerus, jadi **tidak bisa** di-host di Netlify atau Vercel. Yang terakhir dipakai adalah VM Google Cloud. Panduan lengkap ada di `deploy/README.md`.

### 4.1 Susunan di VM

```
Peserta / fasilitator
        │  HTTP :80
        ▼
     Apache  (deploy/ttx-live.conf)    meneruskan / dan /ws
        │
        ▼
 Node 127.0.0.1:3000  (deploy/ttx-live.service, systemd)
        │
        ▼
 /var/lib/ttx-live/rooms.json          snapshot ruangan
```

### 4.2 Variabel lingkungan

Disimpan di `/etc/ttx-live/ttx-live.env`, dibaca systemd. Contohnya di `deploy/ttx-live.env.example`. **Jangan commit berkas yang sudah terisi.**

| Variabel | Default | Fungsi |
|---|---|---|
| `PORT` | `3000` | Port internal Node |
| `HOST_KEY` | kosong | Kata sandi fasilitator. **Wajib diisi** di alamat publik. |
| `SNAPSHOT_PATH` | `./rooms.json` | Lokasi snapshot ruangan |

### 4.3 Pemasangan pertama (ringkas)

```bash
sudo apt install -y nodejs npm apache2 git          # Node 18 ke atas
sudo git clone <repo> /opt/ttx-live && cd /opt/ttx-live
npm install && npm run build

sudo cp deploy/ttx-live.service /etc/systemd/system/
sudo install -d -m 750 /etc/ttx-live
sudo cp deploy/ttx-live.env.example /etc/ttx-live/ttx-live.env   # lalu isi HOST_KEY
sudo systemctl daemon-reload && sudo systemctl enable --now ttx-live

sudo a2enmod proxy proxy_http proxy_wstunnel headers
sudo cp deploy/ttx-live.conf /etc/apache2/sites-available/
sudo a2dissite 000-default && sudo a2ensite ttx-live && sudo systemctl reload apache2
```

Buka port 80 di firewall GCP hanya selama periode latihan, dan hapus aturannya setelah selesai.

### 4.4 Memperbarui aplikasi

```bash
cd /opt/ttx-live            # atau folder aplikasi di VM
git fetch origin
git reset --hard origin/main
npm install
npm run build
sudo systemctl restart ttx-live
```

- **Baris terakhir wajib.** `server.js` dimuat sekali saat proses dijalankan. Tanpa restart, tampilan baru berjalan di atas server lama. Penandanya: nomor build di pojok kanan atas layar fasilitator berwarna kuning dan diikuti versi server, misalnya `b48 · server b47` atau `b48 · server lama`.
- `git reset --hard` dipakai karena riwayat `main` pernah ditulis ulang, sehingga `git pull` biasa bisa gagal.
- Kalau build gagal karena kehabisan memori, `dist` tertinggal kosong dan situs mati (`ENOENT ... dist/index.html`). Tambahkan swap 2 GB lalu build ulang.

### 4.5 Sebelum hari latihan

- Uji dari ruangan dan jaringan yang akan dipakai, minimal seminggu sebelumnya: laptop dan ponsel di WiFi kantor, serta ponsel dengan data seluler. Kalau WebSocket diblokir proxy, halaman terbuka tetapi layar berhenti di **Menyambung ulang**.
- Pastikan `HOST_KEY` terisi.
- Dengan IP publik saja tidak ada HTTPS. Pertimbangkan nama host gratis (misalnya DuckDNS) dan certbot.

### 4.6 Setelah latihan

1. Unduh CSV jawaban dan statistik dari layar Laporan **sebelum** mengakhiri sesi.
2. **Salin `rooms.json` dari VM** sebelum VM dimatikan. Ini satu-satunya salinan lengkap semua jawaban dan skor.
3. Baru matikan layanan dan tutup aturan firewall.

---

## 5. Defect pada sistem penilaian

Bagian ini mencatat masalah yang ditemukan sebelum dan sesudah latihan, supaya tidak terulang.

### Insiden setelah latihan

Setelah latihan, CSV laporan memuat banyak baris yang kolom **Unit kerja** dan **Jawaban unit**-nya kosong, terutama esai, padahal unit menyatakan sudah menjawab. Final score yang dihitung dari CSV juga tidak sesuai harapan. Saat masalah ini diperiksa, VM sudah dimatikan dan `rooms.json` sudah terhapus, jadi tidak ada data untuk memastikan penyebabnya.

Simulasi latihan penuh dengan contoh latihan menunjukkan bahwa CSV terisi lengkap kalau jawaban diterima server. Jadi baris kosong berarti **server tidak pernah menerima jawaban itu**, bukan karena datanya hilang saat diekspor. Dari pembacaan kode, penyebab yang paling mungkin adalah D1 dan D2. Untuk persentase yang tidak sesuai, penyebabnya D4 dan D5. Yang membuat semuanya tidak bisa dipulihkan adalah D8.

### Daftar defect

| ID | Defect | Status di b48 |
|---|---|---|
| D1 | Centang yang ditolak server tetap terlihat terjawab | Belum diperbaiki |
| D2 | Esai yang belum dikirim hilang | Belum diperbaiki |
| D3 | Penolakan jawaban hanya muncul sekilas | Belum diperbaiki |
| D4 | Esai yang tidak dinilai menurunkan persentase | Belum diperbaiki |
| D5 | Skor checkbox bergantung pada waktu centang terakhir | Perilaku desain, perlu ditinjau |
| D6 | Susulan hanya menerima jawaban pertama | Diperbaiki di b48 |
| D7 | CSV rusak saat dibuka di Excel berbahasa Indonesia | Belum diperbaiki |
| D8 | Tidak ada arsip hasil di server | Belum diperbaiki |
| D9 | Selisih jam ponsel dan server | Belum diperbaiki |
| D10 | Fasilitator bisa menutup waktu saat unit belum selesai | Ada peringatan, belum dicegah |

#### D1. Centang yang ditolak server tetap terlihat terjawab

- **Gejala:** unit mencentang opsi di pertanyaan *Pilih semua yang sesuai*, centangnya terlihat, tetapi jawaban tidak tercatat.
- **Penyebab:** layar peserta menampilkan centang sebelum server mengonfirmasi (`ticks[qid] ?? sent.picks`). Kalau server menolak, misalnya karena waktu sudah ditutup, waktu habis, atau koneksi terputus lalu tersambung saat waktu sudah lewat, centang lokal tidak dikembalikan. Pertanyaan pilihan berbobot tidak terkena, karena pilihannya baru tampil setelah server menerima.
- **Dampak:** baris kosong di CSV dan skor 0, sementara unit yakin sudah menjawab.
- **Perbaikan yang disarankan:** tampilkan centang dari jawaban yang dikonfirmasi server. Kalau ditolak, kembalikan tampilannya dan tampilkan peringatan yang menetap.

#### D2. Esai yang belum dikirim hilang

- **Gejala:** unit sudah mengetik esai, tetapi jawaban kosong di laporan.
- **Penyebab:** esai hanya terkirim saat tombol **Kirim jawaban** ditekan. Draf hanya ada di memori tab browser (`drafts`), tidak disimpan di ponsel, dan tidak dikirim otomatis saat waktu habis. Setelah waktu habis, kotak teks terkunci dan draf hilang begitu tab ditutup.
- **Dampak:** esai yang diketik tetapi belum dikirim tidak bisa dipulihkan dari mana pun.
- **Perbaikan yang disarankan:** simpan draf ke `localStorage` setiap mengetik, kirim otomatis secara berkala dan saat waktu habis, dan beri penanda jelas "belum terkirim".

#### D3. Penolakan jawaban hanya muncul sekilas

- **Gejala:** unit tidak sadar jawabannya ditolak.
- **Penyebab:** penolakan hanya ditampilkan sebagai teks kecil ("Jawaban sudah ditutup" atau "Waktu ... sudah habis") di bawah pertanyaan. Fasilitator tidak diberi tahu sama sekali.
- **Perbaikan yang disarankan:** tampilkan peringatan menetap di layar peserta, dan catat jumlah penolakan per unit di layar fasilitator.

#### D4. Esai yang tidak dinilai menurunkan persentase

- **Penyebab:** setiap esai di inject yang dibuka ikut masuk maksimum unit (`possibleFor`), tetapi bernilai 0 sampai fasilitator memberi nilai. Esai yang tidak terkirim (D2) juga tetap masuk maksimum.
- **Dampak:** persentase unit turun karena hal yang bukan kesalahan unit, dan nilai esai tidak bisa diberikan lagi setelah sesi diakhiri.
- **Perbaikan yang disarankan:** tampilkan peringatan di Laporan kalau masih ada esai yang belum dinilai, dan sediakan dua angka: persentase apa adanya dan persentase tanpa esai yang belum dinilai.

#### D5. Skor checkbox bergantung pada waktu centang terakhir

- **Penyebab:** setiap centang mengirim ulang seluruh jawaban dan server mencatat ulang waktunya. Unit yang memperbaiki jawaban di akhir mendapat bonus kecepatan lebih kecil. Akurasi juga dikurangi oleh opsi salah yang dicentang (`(benar − salah) / kunci`).
- **Dampak:** angka di CSV tidak bisa dicocokkan dengan hitungan manual yang hanya memakai benar atau salah.
- **Catatan:** ini perilaku yang disengaja, tetapi perlu dijelaskan ke peserta dan pembaca laporan, atau ditinjau ulang.

#### D6. Susulan hanya menerima jawaban pertama (diperbaiki di b48)

- **Gejala saat uji coba:** unit di inject yang tertinggal mencentang satu opsi, layarnya langsung pindah ke inject berjalan, dan centang berikutnya ditolak.
- **Penyebab:** jendela susulan hanya menerima jawaban pertama, dan layar peserta menganggap inject selesai setelah satu jawaban masuk.
- **Perbaikan:** jendela menjawab diberi nomor (`win`). Selama jendela unit masih berjalan, termasuk sebagai susulan, unit boleh menjawab dan mengubah jawaban. Jawaban dari jendela yang sudah lewat tetap terkunci.

#### D7. CSV rusak saat dibuka di Excel berbahasa Indonesia

- **Penyebab:** CSV memakai koma sebagai pemisah kolom. Excel dengan pengaturan regional Indonesia memakai titik koma, sehingga kolom bergeser atau terlihat kosong. Teks dua bahasa yang mengandung ganti baris memperparah tampilannya.
- **Cara membuka yang benar:** di Excel, Data → From Text/CSV, pilih pemisah koma dan encoding UTF-8.
- **Perbaikan yang disarankan:** ekspor langsung ke `.xlsx` (pustaka `xlsx` sudah ada di proyek).

#### D8. Tidak ada arsip hasil di server

- **Penyebab:** satu-satunya penyimpanan adalah memori proses dan `rooms.json`. **Akhiri sesi** menghapus ruangan, dan mematikan VM menghapus `rooms.json`.
- **Dampak:** setelah latihan, satu-satunya sumber data adalah CSV yang diunduh fasilitator. Kalau CSV itu tidak lengkap, tidak ada yang bisa dicocokkan ulang.
- **Perbaikan yang disarankan:** simpan arsip JSON hasil akhir setiap kali sesi diakhiri, sediakan tombol unduh arsip lengkap, dan masukkan "salin `rooms.json`" ke daftar langkah penutupan.

#### D9. Selisih jam ponsel dan server

- **Penyebab:** jam di ponsel dihitung dari waktu perangkat, sedangkan batas waktu ditegakkan oleh server. Ponsel yang jamnya tertinggal masih menampilkan sisa waktu padahal server sudah menolak.
- **Perbaikan yang disarankan:** kirim waktu server saat bergabung dan hitung selisihnya di klien.

#### D10. Fasilitator bisa menutup waktu saat unit belum selesai

- **Penyebab:** menekan Spasi pada fase menjawab menampilkan dialog yang menyebut unit yang belum selesai, tetapi satu tekanan Spasi lagi langsung menutupnya.
- **Perbaikan yang disarankan:** butuh konfirmasi berbeda (misalnya ketik atau klik khusus) kalau masih ada unit yang belum selesai.

### Prioritas perbaikan untuk latihan berikutnya

1. D8, karena tanpa arsip semua masalah lain tidak bisa diperiksa.
2. D2 dan D1, penyebab utama jawaban kosong.
3. D3 dan D4, supaya masalah terlihat saat latihan, bukan sesudahnya.
4. D7, supaya laporan bisa langsung dibaca.

---

## 6. Masalah lain yang diketahui

Bukan bagian dari penilaian, tetapi perlu ditutup sebelum dipakai lagi untuk materi yang sifatnya rahasia:

- **Kode unit adalah satu-satunya kunci.** Kode empat karakter, tanpa batas percobaan, dan pengambilalihan kursi tidak butuh persetujuan fasilitator. Kode juga tampil di proyektor saat fase menunggu.
- **Proyektor hanya butuh ID ruangan** di alamatnya.
- **Tanpa HTTPS** kalau hanya memakai IP publik, sehingga kata sandi fasilitator terkirim terbuka.
- **`HOST_KEY` opsional.** Tanpa variabel ini siapa pun bisa membuka ruangan.

Usulan perbaikannya: pengambilalihan kursi harus disetujui fasilitator, tombol kunci ruangan, kode lebih panjang dengan batas percobaan, notifikasi setiap kursi diisi, dan kode terpisah untuk proyektor.

---

## 7. Riwayat build

| Build | Perubahan utama |
|---|---|
| b35 | Sel Excel dua bahasa dengan pemisah `---` |
| b36 | Seluruh antarmuka dua bahasa, tombol ID/EN |
| b37 | Ganti baris di sel Kondisi dan Pertanyaan |
| b38 | Kartu kode lebar, kode besar di proyektor saat menunggu |
| b43 | Penanda versi server di layar fasilitator |
| b44 | Jendela waktu per unit |
| b46 | Jeda jam, peringatan di tengah layar, dua inject terbuka |
| b47 | Jam baca dan jam diskusi |
| b48 | Membuka jawaban menghentikan susulan; halaman mulai dari atas saat ganti inject; pilihan berbobot huruf A sampai D; kolom `Sorot` dan tombol `S`; tombol `W` dan unit salah di paling atas; susulan bisa diubah selama waktu ada (D6) |
