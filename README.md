# 叠号 (Multi-Agent Account Manager)

[![LINUX DO](https://img.shields.io/badge/Community-LINUX%20DO-0064e0?style=flat-square)](https://linux.do/)

> **Catatan Terjemahan & Kredit**  
> Repositori ini adalah fork berbahasa Indonesia dari proyek asli **[ldjx7/multi-agent-account-manager](https://github.com/ldjx7/multi-agent-account-manager/)**, berbasis **v0.5.1**. Aplikasi aslinya dikembangkan oleh [ldjx7](https://github.com/ldjx7). Bahasa default aplikasi ini adalah **Bahasa Indonesia** (Tionghoa / Inggris tetap tersedia di Pengaturan).

## Gabung Komunitas AI "叠号"

<p>
  <img src="public/community-qr.jpg" alt="Kode QR Grup QQ 叠号" width="220" />
  <img src="public/community-wechat-qr.jpg" alt="Kode QR Grup WeChat 叠号" width="220" />
</p>

> Laporan masalah · Permintaan adaptasi platform AI baru · Diskusi cara pakai multi-akun｜Grup QQ **`1134249277`** · Pindai QR WeChat untuk bergabung · [Grup Telegram](https://t.me/+MvesIGdQFGxiODk9)

Alat isolasi dan peralihan cepat multi-akun asisten AI lintas platform (macOS / Windows / Android / iOS) yang dibangun dengan Tauri 2. Nama aplikasi setelah dipasang adalah **叠号**.

## Layanan yang Didukung & Fitur Utama

| Layanan | Status | Keterangan |
| --- | --- | --- |
| **Muse · Meta** | Aktif | Isolasi sesi independen, kanal protokol Noise/Protobuf asli (termasuk pengiriman rich media), deteksi email, sinkronisasi detail kuota & kuota tambahan, pratinjau Space |
| **Hark** | Aktif | Isolasi sesi independen, kirim/terima protokol asli & login PKCE browser sistem tanpa salin-tempel, deteksi email, sinkronisasi batas kuota harian/bulanan |
| **Cue (`cue.im`)** | Aktif | Obrolan pribadi & grup protokol streaming RPC + Socket.IO asli, login Google OAuth browser sistem tanpa salin-tempel, multi-peran (sinkronisasi Agent resmi + peran kustom dengan sesi independen & ikatan grup chat), sinkronisasi poin kuota harian/tambahan |
| **小豆（Kanal asli Doubao）** | Aktif | Obrolan pribadi & kolaborasi grup murni lewat protokol asli, mendukung kode verifikasi nomor HP, scan HP, dan Cookie — tanpa perlu membuka web |
| **ChatGPT · Dot** | Aktif | OAuth PKCE resmi OpenAI (callback otomatis `localhost:1455`), kanal `aeon` asli untuk obrolan pribadi/grup, sinkronisasi real-time batas 5 jam/mingguan & kuota Credits |
| **API Eksternal / CLI / Situs Kustom** | Obrolan pribadi/grup tersedia | API kompatibel OpenAI & CLI lokal mendukung kolaborasi grup; mendukung penambahan situs web terisolasi kustom seperti ChatGPT / Claude / Gemini |

- **Tata Letak Tiga Kolom Gaya WeChat di Desktop & Tampilan Kuota Ringkas**:
  - Bagian atas mendukung lipat independen **"Navigasi"** dan **"Daftar"**, dipadukan dengan kolom kiri yang bisa diseret dan otomatis melipat saat sempit.
  - Daftar akun menampilkan **bilah progres kuota ringkas & hitung mundur reset singkat** di sisi kiri; arahkan kursor untuk memunculkan kartu detail **kuota lengkap / kuota tambahan / Credits** tanpa menutupi.
  - Bilah alat atas berisi **"Ganti Akun Pintar"** (sekali klik pindah ke akun satu platform dengan sisa kuota terbanyak), **"Urutkan Kuota"**, **"Refresh Kuota"**, **"Ringkasan"**, dan **"+ Situs Kustom"**.
- **Isolasi Multi-Akun Tingkat Asli**: macOS dan iOS (iOS 17+) menggunakan UUID `WKWebsiteDataStore` terpisah, Windows menggunakan `UserDataFolder` WebView2 terpisah, dan Android menggunakan `MULTI_PROFILE` WebView terpisah.
- **Obrolan Pribadi Ringan Asli & Kanal Koneksi Langsung Protokol (Semua Platform)**:
  - **Muse**: Koneksi langsung percakapan & pengiriman multimedia melalui gateway GraphQL dan WebSocket terenkripsi `Noise_XX_25519_AESGCM_SHA256` + protokol Protobuf, dengan fallback otomatis ke WebView jika terbatas atau terjadi kesalahan.
  - **Hark**: Kirim/terima asli & pengambilan lampiran melalui `/api/conversations/main`, `/api/sync/poll`, dan `/api/messages/send`; mendukung pembukaan browser bawaan sistem untuk otorisasi otomatis Hark PKCE + Loopback OAuth dan menulis Cookie subdomain (`.hark.com`) secara langsung tanpa perlu salin-tempel manual.
  - **Cue (`cue.im`)**: Obrolan pribadi, obrolan grup, dan sinkronisasi kuota poin asli melalui RPC `UserService` / `SessionService` dan kanal streaming Socket.IO, mendukung **bilah peran** di atas (sekali klik **"Sinkronkan Agent"** untuk mengambil Agent resmi dari cloud, atau klik **"+ Peran"** untuk membuat peran kustom lokal dengan riwayat terpisah agar tidak tercampur).
  - **小豆 / ChatGPT Dot**: Kanal asli penuh untuk koneksi langsung protokol (Dot mendukung callback OAuth resmi `localhost:1455` dan sinkronisasi batas real-time `/backend-api/wham/usage`), tanpa perlu membuka halaman web terkait untuk mengirim/menerima dan ikut grup chat.
  - **Kartu Obrolan Ringan (Peralihan Satu Klik Hark / Muse)**: Aktifkan obrolan ringan asli dari ikon ⚡ di baris akun atau di "Pengaturan Akun" (percakapan langsung, persetujuan otomatis & kartu otorisasi interaktif, tautan eksternal Markdown, ekspor percakapan & pencarian teks penuh) untuk menghemat memori WebView di sisi kanan/latar belakang; beralih kembali ke tampilan web kapan saja untuk operasi web yang kompleks.
- **Font & Skala Antarmuka & Peralihan Bahasa**:
  - Pilih **"Bahasa antarmuka"** di Pengaturan (Bahasa Indonesia / 简体中文 / English, langsung berlaku). Bahasa default aplikasi ini adalah Bahasa Indonesia.
  - Mendukung **"Font & skala antarmuka"** (`70%–150%`, ukuran umum `80% / 90% / 100% / 110% / 125%`), pratinjau real-time dan otomatis kembali jika dibatalkan, antarmuka utama dan halaman web tersemat terskala serempak tanpa celah; desktop juga mendukung `Cmd/Ctrl + +/-/0` dan `Ctrl + gulir` di halaman web kanan untuk skala halus.
- **Pemberitahuan Pesan & Suara Notifikasi**:
  - Mendukung balasan AI di obrolan pribadi & grup untuk **memunculkan notifikasi sistem**, **memutar suara notifikasi**, **volume suara (10%–100%)**, dan **hanya mengingatkan saat jendela di latar belakang atau bukan sesi aktif**.
  - Tersedia **4 set suara notifikasi orisinal bebas hak cipta** (**Kristal / Gelembung / Marimba / Piano Lembut**), serta dukungan upload audio kustom `MP3 / WAV / M4A / OGG` (maksimal `2MB`) dan uji dengar sekali klik.
- **Tata Letak Gaya WeChat / QQ di Seluler (iOS / Android)**:
  - Bilah navigasi bawah tiga tab: **"Pesan"**, **"Kontak"**, **"Saya"**, serta menu cepat `+` di pojok kanan atas; **"Kontak"** menggunakan grup yang dapat dilipat gaya QQ (Grup Saya / Muse / Hark / Cue / 小豆 / Dot / Anggota API·CLI / Situs Kustom) dan pencarian instan; obrolan pribadi dan grup menggunakan tata letak layar penuh yang imersif, avatar simetris kiri-kanan, dan pemisah waktu 5 menit/lintas hari di tengah; sinkronisasi global, pengaturan, tema, manajemen pool proxy, dan pemeriksaan pembaruan disatukan di halaman **"Saya"**.
- **Kolaborasi Obrolan Grup Multi-Akun (Semua Platform)**:
  - Desktop mendukung pencampuran anggota web dan protokol, sedangkan seluler (iOS / Android) berpartisipasi dalam obrolan grup melalui koneksi langsung protokol asli dan OpenAI API; mendukung **ikatan peran Cue** serta `@anggota(kanal)` untuk menghindari ambiguitas nama akun yang sama antar kanal, serta tampilan dan unduhan langsung lampiran multimedia pada kanal protokol.
  - Mendukung 3 mode kolaborasi: **Diskusi Paralel**, **Alur Tinjauan**, dan **Estafet A2A**, serta penyebutan `@anggota`, `@kanal`, dan `@semua`; pemilihan akun otomatis per kanal memilih secara cerdas berdasarkan sisa kuota dan mendukung peralihan cooldown otomatis saat gagal.
  - Mendukung fitur orkestrasi lanjutan seperti **Konteks Bersama & Skills**, **Pengaturan Peran Anggota**, **Simpan Kesimpulan Sesi**, **Topik Baru**, dan **Penimpaan Adaptor Pemilih Situs Kustom**; WebView2 di Windows mendukung seret-dan-lepas berkas serta pengambilalihan unduhan.
- **Sinkronisasi Terenkripsi End-to-End Lintas Perangkat (4 Platform Terhubung)**:
  - **Mendukung sinkronisasi/ekspor per akun (centang per akun)** dan sakelar independen **"Sertakan konfigurasi proxy akun"** (nonaktif secara default; disarankan nonaktif untuk lintas perangkat).
  - **Transfer Langsung LAN via Kode QR**: Menyaring antarmuka TUN proxy / kartu jaringan virtual secara otomatis dan mendeteksi IP LAN fisik yang sebenarnya, menggunakan enkripsi end-to-end `AES-256-GCM`, dan otomatis mati setelah 3 menit atau maksimal 3 kali penarikan; iOS / Android mendukung pemindaian kamera asli satu klik untuk menarik dan menggabungkan tanpa menyalin manual.
  - **Kanal Relay Terenkripsi Zero-Knowledge Cloudflare Opsional (Nonaktif Secara Default)**: Dapat diaktifkan secara manual saat berbeda jaringan atau ketika proxy menghalangi koneksi langsung LAN (terhubung ke `https://sync.ldjx7.qzz.io` secara default, atau dapat host sendiri melalui [`relay-worker/`](relay-worker)); setiap transfer menghasilkan kunci 256-bit sekali pakai secara acak di lokal yang hanya disematkan di kode QR/string sinkronisasi, tanpa mengumpulkan data pengguna, server hanya menyimpan ciphertext sementara tanpa bisa mendekripsi, dan langsung dihapus setelah 3 menit atau setelah penarikan selesai.
  - **Sinkronisasi Cloud Otomatis Multi-Backend**: Mendukung **WebDAV** (Nutstore/Nextcloud/AList/NAS), **GitHub Gist Pribadi** (kosongkan untuk dibuat otomatis), **slot persisten Cloudflare Worker self-hosted** (`relay-worker/` `/v1/cloud/:slot`), dan **endpoint HTTP kustom** (URL presigned S3/R2 atau `GET/PUT` self-hosted); mendukung **unggah otomatis 3 detik setelah login**, **tarik otomatis saat kembali ke aplikasi / koneksi putus** (digabung berdasarkan timestamp login per akun agar tidak menimpa yang terbaru), serta **kode QR konfigurasi (`maam-cloud-cfg://`) untuk ikat lintas perangkat sekali pindai**.
  - **Berkas Cadangan Terenkripsi `.maam`**: Mendukung ekspor dan impor konfigurasi akun, proxy, zona waktu, obrolan grup, dan status login Cookie wadah terisolasi; penulisan ke disk menggunakan penggabungan inkremental (hanya menambah, tidak menghapus data lokal yang sudah ada).
- **Penjagaan Koneksi Anti-Limit Proxy Sama & Kontrol Frekuensi Pemeriksaan (Dapat Dikonfigurasi di Desktop)**:
  - Mendukung pengaktifan "Hanya jaga akun aktif saat ini pada proxy yang sama" di **Pengaturan** (aktif secara default): akun platform yang sama tanpa proxy independen atau berbagi proxy yang sama hanya mempertahankan jendela aktif saat ini, dan otomatis melepaskan jendela lama saat beralih akun; matikan untuk mengembalikan pemanasan penuh di latar belakang.
  - Mendukung penyesuaian "Interval penjagaan senyap latar belakang / pemeriksaan kuota" (default 15 menit, mendukung `0–120` menit, atur `0` untuk penyegaran manual saja); saat menyegarkan beberapa akun dengan proxy independen secara manual, permintaan otomatis diberi jeda 1,2 detik.
- **Persetujuan Otomatis Izin Alat (Semua Platform)**:
  - Setelah mengaktifkan "Setujui otomatis permintaan izin" di **Pengaturan** (pojok kiri bawah desktop) atau **Saya → Pengaturan Aplikasi** (seluler), akun penjagaan web desktop dan kanal protokol Muse / Hark (termasuk obrolan pribadi dan grup) akan otomatis mengenali permintaan otorisasi, memprioritaskan izin baca/tulis yang aman, dan memblokir ketat operasi berisiko tinggi seperti hapus, tutup akun, keluar, pembayaran, dan ubah kata sandi.
- **Validasi Status Login & Pemulihan Kondisi Bermasalah**:
  - Memeriksa validitas status login secara aktif dan pasif, otomatis membersihkan sesi yang kedaluwarsa saat terputus; mengenali halaman error atau halaman terbatas lalu menandainya merah sebagai "Status Bermasalah" dengan tombol satu klik **Bersihkan & Login Ulang**, sementara obrolan grup dan pemilihan akun otomatis akan melewati akun bermasalah.
- **Proxy Lanjutan & Relay Global Dua Tingkat**:
  - Mendukung proxy HTTP / SOCKS5 independen per akun, serta **Pool Proxy Router Lintas Kanal** (mendukung langganan airport Clash/Base64 dan parsing node `vmess / vless / ss / trojan / hysteria2 / tuic`, filter wilayah, uji kecepatan nyata per pintu masuk platform target, **lewati node langsung tanpa TUN sistem**, node tetap per akun, templat Resin `{account}`, dan failover otomatis).
  - **Proxy Relay Global Dua Tingkat** baru di desktop: dapat mengaktifkan rantai ganda `jalur depan → IP landing` di pool proxy atau per akun, tanpa perlu menyalakan proxy sistem Clash / Shadowrocket, lalu mengakses IP landing lewat node perantara.
- **Peralihan Akun Cepat, Tray, Proxy & Mode Gelap**:
  - Mendukung pintasan peralihan cepat `⌘1~9` / `Ctrl+1~9` dan `⌘↑`/`⌘↓`/`⌘[`/`⌘]`, pintasan global untuk memanggil/menyembunyikan aplikasi, minimalkan ke tray sistem saat ditutup, menampilkan sisa masa berlaku Cookie dan salin Cookie akun saat ini dengan satu klik, serta mode gelap mengikuti sistem.
  - Mendukung proxy HTTP CONNECT / SOCKS5 independen per akun (tanpa autentikasi maupun dengan username/password) serta **Pool Proxy Router Lintas Kanal** (mendukung templat sesi lengket `{account}`, ekspansi rentang port, uji latensi massal, indikator ikon status, dan failover otomatis), mendukung macOS / Windows / iOS, serta pembaruan dalam aplikasi dengan verifikasi `SHA-256` dari GitHub Releases.

---

## Panduan Penggunaan Fitur Utama

### 1. Ringkasan Pengaturan Aplikasi (Desktop / Seluler)

Di desktop, klik **"Pengaturan"** di pojok kiri bawah (di seluler buka **"Saya → Pengaturan Aplikasi"**) untuk mengatur antarmuka, protokol, notifikasi, dan strategi penjagaan dalam satu tempat:

| Pengaturan | Default / Opsi | Keterangan |
| --- | --- | --- |
| **Bahasa antarmuka** | `Bahasa Indonesia` / `简体中文` / `English` | Beralih langsung berlaku, antarmuka lengkap tiga bahasa. Default aplikasi ini: Bahasa Indonesia. |
| **Font & skala antarmuka** | `70%–150%` (umum `80/90/100/110/125%`) | Pratinjau real-time untuk font antarmuka utama & halaman web tersemat (terskala serempak tanpa celah); desktop mendukung `Cmd/Ctrl + +/-/0`, halaman web kanan mendukung `Ctrl + gulir` untuk skala halus, klik "Batal" untuk kembali otomatis. |
| **Minimalkan ke tray sistem saat menutup jendela utama** (desktop) | Aktif | Menutup jendela utama tidak menghentikan proses; ikon tray tetap ada beserta penerimaan pesan protokol di latar belakang; keluar sepenuhnya lewat menu tray. |
| **Setujui otomatis permintaan izin** | Aktif | Otomatis mengizinkan otorisasi baca/tulis yang aman di obrolan pribadi/grup protokol & halaman web penjagaan, memblokir operasi berisiko tinggi seperti hapus, tutup akun, keluar, pembayaran, dan ubah kata sandi. |
| **Hanya jaga akun aktif saat ini pada proxy yang sama** (desktop) | Aktif | Akun platform yang sama tanpa proxy independen atau berbagi proxy yang sama hanya mempertahankan jendela aktif saat ini; beralih akun otomatis melepas jendela lama untuk mencegah pembatasan IP; jika masing-masing sudah punya proxy keluar independen, matikan untuk mengembalikan pemanasan penuh di latar belakang. |
| **Aktifkan akselerasi koneksi langsung protokol** | Aktif | Mencakup Hark / Muse / Cue / 小豆 (Dot selalu memakai protokol asli); jika bermasalah atau dibatasi, otomatis kembali ke WebView kanan. |
| **Pemberitahuan & suara notifikasi** | Notifikasi + `Kristal` (volume `85%`) | Mencakup balasan AI di obrolan pribadi & grup protokol; mendukung "hanya saat jendela di latar belakang atau bukan sesi aktif", 4 set suara bawaan (Kristal / Gelembung / Marimba / Piano Lembut), pengaturan volume, upload audio kustom (maksimal `2MB`), dan "Uji notifikasi / dengar". |
| **Interval penjagaan senyap latar belakang / pemeriksaan kuota** (desktop) | `15 menit` (`0–120`) | Pilihan cepat `5 menit / 15 menit / 30 menit / Manual saja (0)`; membatasi frekuensi saat kembali ke jendela & polling terjadwal. |
| **Pintasan tampil / sembunyi global** (desktop) | `CommandOrControl+Shift+M` | Memanggil/menyembunyikan jendela utama dengan cepat dari aplikasi mana pun; preset mendukung `Alt+Space`, `Cmd/Ctrl+Alt+A`, atau nonaktif. |
| **Pool proxy independen multi-akun** | Pintasan | Langsung masuk ke pengelolaan pool proxy router & jalur relay global. |
| **Diagnostik penangkapan paket antarmuka protokol** (desktop) | Nonaktif | Untuk men-debug popup izin & antarmuka upload file; klik "Ekspor hasil tangkapan" untuk otomatis menyamarkan Cookie & kunci. |

<p align="center">
  <img src="docs/screenshots/desktop-v05-settings-general.png" alt="Pengaturan desktop: bahasa, font & skala antarmuka, penjagaan & koneksi langsung protokol" width="49%" />
  <img src="docs/screenshots/desktop-v05-settings-notify.png" alt="Pengaturan desktop: pemberitahuan & suara bawaan/kustom, interval penjagaan & pintasan" width="49%" />
</p>

### 2. Akses Protokol Asli ChatGPT Dot & 小豆

1. **ChatGPT · Dot**: Klik `+ Tambah` di samping `ChatGPT · Dot`, pilih **Login OAuth Resmi** untuk membuka browser sistem dan menyelesaikan otorisasi OpenAI, lalu callback otomatis ke `localhost:1455` untuk masuk ke kanal asli `aeon`; kolom akun otomatis menyinkronkan **batas 5 jam, batas mingguan, dan saldo Credits** (arahkan kursor ke baris akun untuk melihat detail lengkap), mendukung obrolan pribadi langsung atau ikut grup chat multi-AI.
2. **小豆 (Kanal Asli Doubao)**: Klik `+ Tambah`, lalu masuk lewat **kode verifikasi nomor HP (membuka jendela verifikasi keamanan resmi)**, **scan via aplikasi Douyin / Doubao / 小豆**, atau **tempel Cookie**. Koneksi langsung murni lewat protokol, tanpa perlu memuat halaman web Doubao.

### 3. Multi-Peran Cue (Sinkronisasi Agent + Peran Kustom) & Ikatan Grup Chat

1. **Agent Resmi vs Peran Kustom**: Buka sesi Cue apa pun, di bagian atas akan terlihat **bilah peran**:
   - **"Sinkronkan Agent"**: Mengambil daftar Agent resmi yang dikonfigurasi di akun tersebut dari cloud Cue (setiap Agent resmi memakai percakapan cloud independen masing-masing).
   - **"+ Peran"**: Membuat peran kustom lokal (tentukan nama & pengaturan sistem/kepribadian). Setiap peran kustom punya **riwayat pesan & Topik lokal yang sepenuhnya terisolasi**; beralih peran tidak akan tercampur dengan sesi utama atau peran lain.
2. **Ikatan Peran di Grup Chat**: Saat membuat atau mengedit grup chat multi-AI, anggota Cue yang sudah login dapat mengikat Agent resmi atau peran kustom tertentu di pengaturan peran anggota, sehingga satu akun Cue yang sama dapat berpartisipasi dalam kolaborasi paralel/tinjauan/estafet A2A dengan identitas profesional tertentu.

<p align="center">
  <img src="docs/screenshots/desktop-v05-cue-roles.png" alt="Bilah multi-peran Cue: Agent resmi & peran kustom dengan sesi independen (privasi disamarkan)" width="84%" />
</p>

### 4. Kolaborasi Obrolan Grup Multi-Akun

1. Di desktop, klik **"Obrolan Grup" → "+ Buat Obrolan Grup"** di bilah kiri (di seluler, mulai dari **"Kontak → Grup Saya +"** atau menu `+` di atas), centang anggota yang berpartisipasi atau tambahkan model eksternal melalui **"API/CLI"**.
2. Pada bilah alat atas, Anda dapat mengatur **Konteks Bersama & Skills**, mengedit peran anggota, **Simpan Kesimpulan Sesi**, memulai **Topik Baru**, atau mengonfigurasi **Adaptor Situs**.
3. Di bawah kotak input, pilih mode **Paralel / Alur Tinjauan / Estafet A2A**, ketik pesan, dan gunakan `@anggota`, `@kanal`, atau `Semua Anggota` untuk memulai pertanyaan kolaboratif.

### 5. Pool Proxy, Uji Kecepatan & Relay Global Dua Tingkat (Desktop / Seluler)

#### Cara 1: "Pool Proxy Router" Bawaan (Disarankan, Mendukung Pemetaan Banyak-ke-Banyak & Routing Lengket)

1. Di bilah kiri, beralih ke **"Pool Proxy"** atau buka lewat **Pengaturan → Kelola Pool Proxy**, klik **"+ Pool Baru"**. Mendukung dua sumber node:
   - **Node langganan (desktop)**: Tempel langsung tautan langganan airport (Clash YAML / Base64) atau tautan node `vmess://` / `vless://` / `ss://` / `trojan://` / `hysteria2://` / `tuic://`, lalu klik **"Tarik & Urai"**; mendukung filter kata kunci/wilayah (mis. `Amerika|Jepang|Singapura`), centang node yang diaktifkan, dan diteruskan lewat port lokal acak bawaan yang terisolasi tanpa mengubah proxy sistem.
   - **Node manual**: Mendukung satu node HTTP / SOCKS5 per baris, ekspansi rentang port, dan templat sesi lengket Resin `{account}`:

     ```text
     http://{account}:TOKEN@127.0.0.1:2260
     http://127.0.0.1:17891-17895
     socks5://user:pass@1.2.3.4:1080
     ```

2. Klik **"Uji Kecepatan"** untuk mengukur latensi nyata berdasarkan pintu masuk layanan yang dipilih saat ini, mendukung urutkan berdasarkan latensi atau "hanya yang tersedia"; centang **"Lewati Node Langsung Tanpa TUN Sistem"** untuk menghindari loop ganda dengan Shadowrocket/Clash di perangkat; di sisi kanan, centang akun yang ditautkan secara massal dan opsional **"Ikut Zona Waktu Default"**.
3. Akun juga dapat mengunci satu node tertentu di pool lewat **"Pengaturan Akun → Node Tertentu di Pool"**, atau mengaktifkan failover otomatis saat node bermasalah di dalam pool; dipadukan dengan templat `http://{account}:TOKEN@host:port` dari [Resin](https://github.com/Resinat/Resin), alokasi IP lengket dapat berjalan tanpa perlu mengelola port.

#### Cara 2: Proxy Relay Global (Rantai Dua Tingkat: Jalur Depan → IP Landing)

1. Saat IP landing dari internet rumahan / residensial statis perlu diakses lewat jalur transit cepat, sementara perangkat tidak ingin menyalakan proxy global sistem, centang **"Proxy Relay Global (rantai dua tingkat, tanpa perlu proxy sistem perangkat)"** di bagian atas **"Pool Proxy Router"**.
2. Pilih satu pool transit (atau node tertentu di dalam pool) atau isi langsung alamat node depan (mis. `http://127.0.0.1:7890` / `socks5://...`); centang **"Lewati Node Langsung Tanpa TUN Sistem"** sesuai kebutuhan, lalu klik **"Simpan Jalur Depan"**.
3. Buka **"Pengaturan Akun"** pada akun terkait, centang **"Lewat Relay Global (rantai dua tingkat: jalur depan → IP landing)"**; 叠号 akan otomatis membangun terowongan berantai di lokal untuk menyelesaikan akses dua lapis "jalur depan → IP landing".

<p align="center">
  <img src="docs/screenshots/desktop-v05-proxy-pool.png" alt="Pool proxy router & pengaturan relay global dua tingkat (langganan & privasi node disamarkan)" width="84%" />
</p>

#### Cara 3: Menautkan Multi-Port Clash Verge per Akun (Windows / macOS)

1. **Tambahkan Skrip Ekstensi Global**: Buka **Clash Verge**, masuk ke halaman **"Langganan"** di sebelah kiri, temukan **"Skrip Ekstensi Global"**, klik kanan dan pilih **"Edit File"**, lalu masukkan skrip berikut:

   <p align="center">
     <img src="docs/screenshots/clash-verge-script.jpg" alt="Edit skrip ekstensi global Clash Verge" width="76%" />
   </p>

   ```js
   function main(config) {
     const count = 5;          // Jumlah proxy dapat diubah sesuai kebutuhan
     const startPort = 17891;  // Nomor port awal dapat diubah sesuai kebutuhan
     const allNames = (config.proxies || []).map(p => p.name);

     const accGroups = [];
     const accListeners = [];
     for (let i = 1; i <= count; i++) {
       const name = `Akun${i}Keluar`;
       accGroups.push({ name, type: "select", proxies: [...allNames] });
       accListeners.push({
         name: `acc${i}`,
         type: "http",
         port: startPort + i - 1,
         listen: "127.0.0.1",
         proxy: name,
       });
     }

     config["proxy-groups"] = [...accGroups, ...(config["proxy-groups"] || [])];
     config.listeners = [...(config.listeners || []), ...accListeners];
     return config;
   }
   ```

2. **Pilih Node untuk Setiap Grup Keluar**: Setelah menyimpan dan mengaktifkan skrip, di halaman **"Proxy"** sebelah kiri Clash Verge akan muncul grup kebijakan seperti `Akun1Keluar`, `Akun2Keluar`, dst. Pilih node proxy yang berbeda untuk masing-masing grup.

   <p align="center">
     <img src="docs/screenshots/clash-verge-groups.jpg" alt="Pilih node berbeda untuk setiap grup kebijakan akun di Clash Verge" width="76%" />
   </p>
3. **Tautkan Port di 叠号 dan Uji**: Buka **"Pengaturan Akun"** pada akun terkait di 叠号, isi alamat proxy lokal pada **"Proxy Independen (HTTP / SOCKS5)"** (misalnya `http://127.0.0.1:17891` – `http://127.0.0.1:17895`), lalu klik **"Uji Kecepatan & Cek IP"** hingga berhasil; Anda juga dapat mengatur **"Zona Waktu Kustom"** di bawahnya sesuai kebutuhan.

> **Catatan Platform**: Karena batasan mekanisme sistem Android, konfigurasi proxy terpisah per akun belum didukung di Android; Shadowrocket di macOS / iOS tidak mendukung pemisahan traffic berdasarkan port, sehingga disarankan menggunakan klien berbasis Clash yang mendukung multi `listeners` inbound dengan logika konfigurasi yang serupa.

<p align="center">
  <img src="docs/screenshots/proxy-muse1.jpg" alt="Konfigurasi proxy independen Muse1" width="240" />
  <img src="docs/screenshots/proxy-muse2.jpg" alt="Konfigurasi proxy independen Muse2" width="240" />
  <img src="docs/screenshots/proxy-muse3.jpg" alt="Konfigurasi proxy independen Muse3" width="240" />
</p>

### 6. Impor Cookie untuk Login (Mengatasi Google OAuth yang Tidak Bisa Disematkan)

1. **Perbedaan Dua Cara Impor Cookie (Muse · Meta)**:
   - **Hanya mengimpor Cookie `muse.ai`** (misalnya menyalin header permintaan `Cookie:` atau hanya mengekspor domain tunggal `muse.ai`): Anda dapat **login dan menggunakan obrolan Muse, Space, dan sinkronisasi kuota secara normal**; namun karena halaman `muse.ai` sendiri tidak mengembalikan email dan tidak memiliki kredensial `.meta.com`, **email tidak dapat dikenali secara otomatis** (mengklik "Akun Meta" di pengaturan Muse juga akan berstatus belum login). Akun akan ditampilkan sebagai "Akun Sudah Login", dan Anda dapat mengisi nama catatan saat menambahkan atau mengklik **"Ubah nama manual"** di bawah kartu akun.
   - **Mengimpor Cookie `muse.ai` + `meta.com` sekaligus (Disarankan)**: Selain dapat menggunakan Muse secara normal, aplikasi juga akan **mengenali dan memperbarui email asli secara otomatis dari Meta Accounts Center (`accountscenter.meta.com`)**, dan status "Akun Meta" akan tetap login.
2. **Cara Ekspor Cookie Multi-Domain**: Disarankan menggunakan ekstensi Chrome **Get cookies.txt LOCALLY**, klik **Export All Cookies** (atau klik **Copy** di pojok kanan atas pada halaman `muse.ai` dan `accountscenter.meta.com` lalu gabungkan atas-bawah) untuk mendapatkan Netscape `cookies.txt` atau array JSON, lalu tempel langsung; aplikasi akan menyaring secara otomatis dan hanya mengimpor Cookie dari domain yang diizinkan oleh layanan terkait (`.muse.ai`, `.meta.com`, dll.), sehingga tidak perlu khawatir tercampur situs lain.
3. **Akses Impor**: Klik **"+ Tambah"** di pojok kanan atas bilah layanan, tempel pada bagian **"Impor Cookie (Opsional)"** lalu klik **"Buat dan Buka"** untuk langsung masuk dalam keadaan login; Anda juga dapat menempelkannya di **"Pengaturan Akun (ikon edit)"** pada akun yang sudah ada dan mengklik **"Impor Cookie"** untuk menimpa/memperbarui.

### 7. Sinkronisasi Terenkripsi Lintas Perangkat (Desktop ↔ iOS / Android)

1. **Kontrol Cakupan Sinkronisasi**: Di bagian atas panel sinkronisasi, buka **"Pilih Akun"** untuk mencentang anggota yang disinkronkan, dan centang **"Sertakan konfigurasi proxy akun saat sinkronisasi / ekspor"** sesuai kebutuhan (nonaktif secara default untuk lintas perangkat).
2. **Transfer Langsung LAN via Kode QR (Default)**:
   - Di sisi pengirim, klik **"Buka Berbagi"** pada menu **"Sinkronisasi"** di desktop atau **"Saya → Sinkronisasi Terenkripsi Lintas Perangkat"** di seluler. Aplikasi akan melewati TUN proxy lokal/kartu jaringan virtual dan otomatis memilih IP LAN fisik yang sebenarnya, lalu membuat kode QR berisi sandi (otomatis tutup setelah 3 menit atau maksimal 3 kali penarikan).
   - Di iOS / Android pada LAN yang sama, klik **"Pindai QR untuk Sinkronisasi Langsung"** untuk mengenali, menarik, mendekripsi, dan menggabungkan secara inkremental; di desktop Anda juga dapat menempelkan string sinkronisasi `maam-sync://...` secara langsung.
3. **Kanal Relay Terenkripsi Resmi / Cloudflare (Nonaktif Secara Default, Aktifkan Sesuai Kebutuhan)**:
   - Saat berbeda jaringan atau proxy membatasi koneksi langsung LAN, centang **"Aktifkan Kanal Relay Terenkripsi Resmi / Cloudflare"** secara manual di sisi pengirim (kanal bawaan `https://sync.ldjx7.qzz.io`, atau isi alamat Worker yang di-host sendiri).
   - Setiap sinkronisasi membuat kunci 256-bit sekali pakai secara acak di lokal untuk enkripsi end-to-end `AES-256-GCM`. Kunci hanya ada di fragmen `#` kode QR/string sinkronisasi dan tidak pernah diunggah ke server; server relay tidak mengumpulkan data pengguna, tidak dapat mendekripsi ciphertext, dan otomatis menghapus data secara permanen setelah masa berlaku (3 menit) atau batas penarikan tercapai.
   - Jika ingin host layanan relay sendiri, jalankan `npx wrangler deploy` di direktori `relay-worker/` untuk men-deploy instance Cloudflare Workers + Durable Objects.
4. **Sinkronisasi Cloud Otomatis Multi-Backend (WebDAV / GitHub Gist Pribadi / Cloudflare Self-Hosted / HTTP Kustom)**:
   - Beralih ke tab **"Sinkronisasi Cloud Otomatis"** dan pilih salah satu backend penyimpanan pribadi (`WebDAV`, `GitHub Gist` — PAT boleh kosong agar Gist pribadi dibuat otomatis, slot persisten `Cloudflare Worker` self-hosted, atau endpoint `GET/PUT` HTTP kustom / S3/R2); masukkan kata sandi enkripsi end-to-end minimal 4 karakter untuk mengunggah atau menarik.
   - Di **"Sinkronisasi Otomatis"**, Anda dapat mengaktifkan **tarik otomatis saat aplikasi dibuka**, **kirim otomatis begitu login / impor Cookie**, **tarik otomatis saat kembali ke aplikasi / menemui akun yang sudah logout**, dan **kirim terjadwal di latar belakang** (digabung berdasarkan timestamp login per akun agar tidak menimpa yang terbaru); mendukung pembuatan **kode QR konfigurasi `maam-cloud-cfg://`** agar perangkat lain cukup memindai untuk langsung terikat.
5. **Berkas Cadangan Terenkripsi `.maam`**:
   - Beralih ke tab **"Berkas Cadangan Terenkripsi"**, atur sandi untuk mengekspor/mengimpor paket terenkripsi `.maam`. Saat penggabungan, data ditulis secara inkremental berdasarkan akun, obrolan grup, dan Agent eksternal tanpa menghapus data yang sudah ada di perangkat penerima.

### 8. Penjagaan Koneksi Proxy Sama & Pengaturan Frekuensi (Desktop)

1. Klik **"Pengaturan"** di pojok kiri bawah untuk mengonfigurasi **"Hanya jaga akun aktif saat ini pada proxy yang sama (mencegah limit multi-akun di IP yang sama)"** (aktif secara default) dan **"Interval penjagaan senyap latar belakang / pemeriksaan kuota (menit)"** (default 15 menit, mendukung `5 / 15 / 30 / Manual saja (0)`).
2. Saat beberapa akun Muse berbagi proxy yang sama atau menggunakan proxy sistem default, membiarkan opsi ini aktif secara default dapat mencegah permintaan bersamaan dari banyak instance memicu pembatasan IP; jika setiap akun sudah dikonfigurasi dengan proxy keluar independen, Anda dapat mematikan sakelar isolasi untuk mengembalikan pemanasan penuh di latar belakang.
3. Perangkat seluler iOS / Android hanya membuka satu sesi akun aktif setiap kali digunakan dan langsung menutupnya saat kembali, tanpa penjagaan latar belakang maupun polling terjadwal, sehingga tidak perlu konfigurasi tambahan.

---

## Pratinjau Antarmuka

### Desktop — Tampilan Nyata v0.5 (informasi sensitif disamarkan)

<p align="center">
  <img src="docs/screenshots/desktop-v05-overview.png" alt="Antarmuka utama desktop v0.5: tata letak tiga kolom gaya WeChat, daftar semua platform & baris kuota ringkas" width="90%" />
</p>

<p align="center">
  <img src="docs/screenshots/desktop-v05-settings-general.png" alt="Pengaturan desktop: bahasa, font & skala antarmuka, tray, persetujuan otomatis & koneksi langsung protokol" width="49%" />
  <img src="docs/screenshots/desktop-v05-settings-notify.png" alt="Pengaturan desktop: pemberitahuan & suara notifikasi, interval penjagaan & pintasan" width="49%" />
</p>

<p align="center">
  <img src="docs/screenshots/desktop-v05-proxy-pool.png" alt="Pool proxy router: uraian node langganan & relay global dua tingkat" width="49%" />
  <img src="docs/screenshots/desktop-v05-cue-roles.png" alt="Bilah multi-peran Cue: sinkronisasi Agent resmi & sesi independen peran kustom" width="49%" />
</p>

### Grup Chat & Impor Login (Desktop)

<p align="center">
  <img src="docs/screenshots/desktop-group-chat.png" alt="Kolaborasi obrolan grup multi-akun (Estafet A2A & Agent Eksternal)" width="49%" />
  <img src="docs/screenshots/desktop-cookie-import.png" alt="Impor Cookie langsung saat menambah akun" width="49%" />
</p>

### macOS

<p align="center">
  <img src="docs/screenshots/macos-muse.png" alt="Manajemen multi-akun Muse & sinkronisasi kuota di macOS" width="49%" />
  <img src="docs/screenshots/macos-hark.png" alt="Akun Hark & batas kuota ganda di macOS" width="49%" />
</p>

### Windows

<p align="center">
  <img src="docs/screenshots/windows-muse.png" alt="Manajemen multi-akun Muse & sinkronisasi kuota di Windows" width="49%" />
  <img src="docs/screenshots/windows-hark.png" alt="Akun Hark & batas kuota ganda di Windows" width="49%" />
</p>

### Android

<p align="center">
  <img src="docs/screenshots/android-muse-accounts.png" alt="Multi-akun Muse & kuota di Android" width="210" />
  <img src="docs/screenshots/android-hark-accounts.png" alt="Akun Hark & batas kuota ganda di Android" width="210" />
  <img src="docs/screenshots/android-muse-chat.png" alt="Antarmuka isolasi sesi independen di Android" width="210" />
  <img src="docs/screenshots/android-update-modal.png" alt="Pemeriksaan pembaruan dalam aplikasi di Android" width="210" />
</p>

---

## Unduh & Pemasangan

Buka [GitHub Releases](https://github.com/rusdyXBT/multi-agent-account-manager/releases) untuk mengunduh paket pemasangan sesuai platform Anda:

| Platform | Berkas Unduhan | Arsitektur / Persyaratan Sistem |
| --- | --- | --- |
| macOS | `account-manager-macos-universal.dmg` | Apple Silicon & Intel (macOS 14.0+) |
| Windows | `account-manager-windows-x64-setup.exe` | x64 (Windows 10 / 11) |
| Android | `account-manager-android-universal-release.apk` | ABI Universal (Android 7.0+) |
| iOS | `account-manager-ios-unsigned.ipa` | Paket arm64 belum ditandatangani (iOS 17.0+, perlu self-sign) |

> `account-manager-macos-universal.app.tar.gz` hanya digunakan untuk pembaruan otomatis dalam aplikasi macOS. Untuk pemasangan pertama kali, silakan unduh `.dmg`.

### Catatan Pemasangan macOS

1. **Seret ke Folder Applications**: Setelah membuka `account-manager-macos-universal.dmg`, pastikan untuk menyeret `叠号.app` ke folder `/Applications` sebelum menjalankannya. Jangan menjalankan langsung dari image DMG yang ter-mount, karena pembaruan otomatis dalam aplikasi tidak dapat menulis penggantian dan akan membuka folder hasil ekstrak untuk penggantian manual.
2. **Peringatan `"叠号" is damaged and can't be opened` atau `Developer cannot be verified`**:
   - Karena tidak ditandatangani dengan sertifikat developer berbayar Apple dan Notarization, macOS Gatekeeper menambahkan atribut karantina `com.apple.quarantine` pada aplikasi yang diunduh dari browser sehingga memicu peringatan "rusak".
   - **Solusi 1 (Disarankan, hapus atribut karantina via Terminal)**:

     ```bash
     xattr -rd com.apple.quarantine /Applications/叠号.app
     ```

     Jika muncul pesan izin tidak mencukupi, gunakan:

     ```bash
     sudo xattr -rd com.apple.quarantine /Applications/叠号.app
     ```

   - **Solusi 2 (Izinkan melalui Pengaturan Sistem)**: Klik "Batal" terlebih dahulu, lalu buka **Pengaturan Sistem → Privasi & Keamanan**, gulir ke bagian bawah untuk menemukan peringatan yang diblokir, dan klik **"Tetap Buka"**.
   - Jika membuka `.dmg` langsung juga memunculkan peringatan, jalankan `xattr -d com.apple.quarantine ~/Downloads/account-manager-macos-universal.dmg` di Terminal terlebih dahulu.
3. **Penyimpanan Data**: Konfigurasi akun disimpan di `~/Library/Application Support/com.ldjx.accountmanager/`, dan status login Web disimpan di `WKWebsiteDataStore` sistem. Pemasangan ulang atau pembaruan dalam aplikasi tidak akan menghapus akun yang sudah login.

### Catatan Pemasangan Windows

1. **Pemblokiran Keamanan SmartScreen ("Windows protected your PC")**:
   - Karena paket pemasangan tidak ditandatangani dengan sertifikat EV/OV berbayar, saat pertama kali menjalankan `account-manager-windows-x64-setup.exe`, Microsoft Defender SmartScreen mungkin menampilkan jendela peringatan.
   - Klik **"More info" (Info selengkapnya)**, lalu klik **"Run anyway" (Tetap jalankan)** untuk memasang secara normal.
2. **Positif Palsu Antivirus & Verifikasi Hash**:
   - Jika antivirus memblokir secara keliru, periksa hash resmi pada `platforms.windows.sha256` di `latest.json` pada halaman Release, lalu cocokan dengan berkas lokal sebelum mengizinkannya:

     ```powershell
     Get-FileHash .\account-manager-windows-x64-setup.exe -Algorithm SHA256
     ```

3. **Ketergantungan WebView2 Runtime**:
   - Bergantung pada Microsoft Edge WebView2 Runtime bawaan sistem. Windows 11 sudah menyertakannya secara default; untuk sebagian Windows 10 versi lama atau yang dipangkas, jika layar kosong atau gagal terbuka saat pertama kali dijalankan, silakan unduh "Evergreen Standalone Installer (x64)" dari [halaman resmi Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/).
4. **Izin Pemasangan & Penyimpanan Data**:
   - Jika memasang ke direktori yang dilindungi sistem, diperlukan otorisasi UAC. Konfigurasi akun dan direktori data WebView2 independen masing-masing akun disimpan di `%APPDATA%\com.ldjx.accountmanager\`, sehingga pemasangan ulang atau pembaruan dalam aplikasi tidak akan menghapus status login yang ada.

### Catatan Pemasangan Android

1. **Izinkan Pemasangan Aplikasi dari Sumber Tidak Dikenal**: Saat pertama kali memasang `.apk` maupun saat menggunakan pembaruan dalam aplikasi, sistem akan meminta izin "Izinkan pemasangan dari sumber tidak dikenal". Setelah diizinkan, kembali untuk memicu installer sistem.
2. **Persyaratan Kernel WebView**: Isolasi multi-akun bergantung pada kemampuan `MULTI_PROFILE` dari Android System WebView; jika muncul pesan tidak didukung, perbarui Android System WebView (atau Chrome) melalui toko aplikasi atau pembaruan sistem.
3. **Konsistensi Tanda Tangan**: Semua Release APK ditandatangani dengan kunci rilis tetap, sehingga dapat langsung menimpa/memperbarui versi lama dan mempertahankan semua status login multi-akun.

### Catatan Pemasangan iOS

1. **Pemasangan Self-Sign**: `account-manager-ios-unsigned.ipa` adalah build tanpa tanda tangan; Anda dapat menggunakan **Sideloadly / SideStore / AltStore** dengan Apple ID pribadi untuk menandatangani dan memasangnya ke iPhone (memerlukan iOS 17.0+).
2. **Percayai Sertifikat Saat Pertama Kali Dibuka**: Jika muncul pesan "Untrusted Developer" saat pertama kali dibuka, buka **Pengaturan → Umum → VPN & Manajemen Perangkat** untuk mempercayai sertifikat developer terkait (untuk iOS 16+ jika diminta mengaktifkan Mode Pengembang, buka **Pengaturan → Privasi & Keamanan → Mode Pengembang**, aktifkan lalu mulai ulang perangkat).
3. **Perpanjangan 7 Hari & Penyimpanan Data**: Masa berlaku tanda tangan Apple ID gratis adalah 7 hari. Sebelum kedaluwarsa, tanda tangani ulang/perpanjang menggunakan alat dan akun yang sama di tempat yang sama untuk mempertahankan akun lokal dan status login (dapat juga diperpanjang secara nirkabel melalui SideStore).
4. **Keterangan Izin**: Saat menggunakan fitur sinkronisasi transfer langsung via pindai QR, berikan izin **"Kamera"** dan **"Jaringan Lokal"** sesuai dialog sistem.

---

## Pembaruan Dalam Aplikasi & Rilis

- **Pemeriksaan Pembaruan di Klien**: Di desktop, klik tombol **"Perbarui"** di bagian bawah bilah kiri; di seluler, buka **"Saya → Periksa Pembaruan"** untuk memeriksa versi terbaru, mengunduh, memverifikasi, dan memasang dengan satu klik (iOS mengarahkan ke halaman rilis untuk mengunduh IPA terbaru); aplikasi juga melakukan pemeriksaan senyap sekali saat dimulai dan menampilkan titik merah jika ada pembaruan.
- **Merilis Versi Baru bagi Pengelola**:
  1. Perbarui nomor versi aplikasi secara bersamaan di `package.json`, `package-lock.json`, `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock`, dan `src-tauri/tauri.conf.json`.
  2. Commit dan push tag `v*` (GitHub Actions akan otomatis mengompilasi paket untuk keempat platform: macOS / Windows / Android / iOS, membuat `latest.json`, dan membuat Release):

     ```bash
     git tag v0.5.1
     git push origin v0.5.1
     ```

---

## Pengembangan Lokal

Persyaratan lingkungan: Node.js 22+, Rust 1.85+; build Android memerlukan konfigurasi Android SDK dan NDK 26+; build iOS memerlukan Xcode di macOS.

```bash
npm ci
npm run tauri -- dev
npm run tauri -- build
bash scripts/build-ios-ipa.sh
cd relay-worker && npx wrangler deploy
```

---

## Referensi & Ucapan Terima Kasih

- [qybaihe/botark](https://github.com/qybaihe/botark): Menjadi referensi konsep workbench koneksi langsung protokol asli untuk menyempurnakan kemampuan Muse (Noise + Protobuf), kirim/terima sesi asli Hark, dan pengiriman protokol rich media.
- [Resinat/Resin](https://github.com/Resinat/Resin): Menjadi referensi desain routing lengket (Sticky Session) gateway pool proxy dan pemisahan sesi `{account}` untuk membangun pool proxy router bawaan 叠号 serta mekanisme failover otomatis.
- Proyek ini bergabung dengan dan berterima kasih kepada komunitas sumber terbuka [LINUX DO](https://linux.do/), serta dirilis di bawah lisensi [Apache-2.0](LICENSE).
