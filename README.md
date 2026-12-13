# FM27 Tactical & Moneyball Co-Pilot (v2.1)

Menang di Football Manager 2027 dengan klub kuda hitam atau tim papan tengah tidak harus bergantung pada taktik unduhan yang belum tentu cocok dengan skuad, anggaran, maupun aturan liga. **FM27 Tactical & Moneyball Co-Pilot v2.1** adalah asisten manajer berbasis web satu file (`index.html`) yang **100% offline, gratis, tanpa batas token, dan ringan dijalankan bersamaan saat pertandingan FM27 berlangsung**.

Dirancang dengan **Parma Calcio 1913 (Serie A)** sebagai profil bawaan (*WeserSaft 3-4-1-2*, proyek *Gli Azzurri*, dan manajemen rekrutan hemat ala *Moneyball*), aplikasi ini juga bersifat **universal** sehingga bisa dipakai untuk klub dan liga mana saja, serta terintegrasi langsung dengan file hasil ekspor plugin komunitas **FM View Exporter (`F9`)**.

## Pembaruan Terbaru di v2.1

- **Sinkronisasi Preset Skuad & Target Parma FM27:** Skuad bawaan profil Parma telah diperbarui agar selaras dengan database FM27 (Edoardo Corvi, Giovanni Daffara, Enrico Delprato, Sascha Britschgi, Mariano Troilo, Abdoulaye Ndiaye, Emanuele Valeri, Mandela Keita, Christian Ordoñez, Adrián Bernabé, Hans Nicolussi Caviglia, Giovanni Fabbian, Simone Lontani, El Bilal Touré, serta target *Moneyball* seperti Laciné Megnan, Winsley Boteli, dan Leonardo Bovio).
- **Alur Kerja Lintas-Tab Terhubung (Tanpa Silo):**
  - **War Room ke Gap Analysis & AI Bridge:** Strip status langsung di *War Room* menampilkan jumlah pemain cedera, item radar kontrak/pinjaman, dan lini yang butuh perhatian beserta tombol akses cepat.
  - **Gap Analysis ke Shortlist & Shadow Squad:** Setiap kartu lini (`GK`, `DC`, `WB`, `DM`, `AM`, `ST`) memiliki tombol **Filter Shortlist** untuk menyaring kandidat posisi terkait dan tombol **Cek Shadow Squad**.
  - **Shortlist ke Skuad & Penetapan Shadow Squad:** Kandidat di *Shortlist* bisa langsung dimasukkan ke daftar skuad (**Masuk Skuad**), dan pemain skuad aktif dapat ditetapkan langsung ke matriks **Shadow Squad** (`Pemain Inti`, `Suksesor`, atau `Prospek Loan Farm`).
- **Parser Kolom Bergeser FM27 (`FM View Exporter`):** Mendeteksi otomatis susunan *header* bergeser pada hasil ekspor tabel FM27 (`Effectiveness`, `Potential`, `Ability`, `Age`, `Best Role`, `Best Pos`, `Style`, `Player`, `Inf`, `Picked`) sehingga usia asli, posisi, *best role*, bintang *Ability/Potential*, dan status pemain (`Inj`, `nEU`, `Loa`, `Lst`) terbaca akurat.
- **Radar Kontrak, Pinjaman & Cedera Terpisah:** Pemain berstatus cedera (`Inj`) mendapat rekomendasi pemantauan medis & rotasi pelapis secara terpisah dari evaluasi pinjaman (`Loa`) maupun daftar jual/kontrak kritis (`Lst`).
- **Migrasi Penyimpanan Otomatis (`v2.1`):** Menggunakan kunci `fm27_copilot_state_v2_1` di `localStorage` sambil tetap membaca data tersimpan dari versi `v2` maupun `v1` secara otomatis.

## Kenapa Memakai Co-Pilot Ini?

- **100% Offline & Tanpa Langganan:** Tidak butuh koneksi internet, akun berbayar, atau kuota harian. Seluruh data tersimpan langsung di browser perangkat kamu (`localStorage`).
- **Ringan di Laptop & Nyaman di Layar Kedua:** Berjalan sebagai satu file HTML murni tanpa *backend* berat, sehingga sumber daya laptop tetap fokus ke *match engine* FM27, sementara layar kedua atau iPad/iPhone bisa dipakai memantau taktik dan skuad.
- **Kompatibel Langsung dengan FM View Exporter (`F9`):** Mendukung impor file `.html` dan `.csv` hasil ekspor tabel FM27 (baik format kolom standar maupun tata letak *header* bergeser khas *FM View Exporter*), namun tetap bisa dipakai penuh secara manual tanpa plugin.
- **Universal untuk Klub & Liga Lain:** Mulai dari profil bawaan Parma FM27 atau buat profil baru kapan saja dengan aturan liga dan batas gaji sendiri.

## Fitur Utama

- **Matchday War Room & Decision Tree Dua Fase:** Panduan penyesuaian taktik real-time yang memisahkan instruksi **In Possession** (saat menguasai bola) dan **Out of Possession** (saat bertahan) untuk situasi menit ke-60 buntu, unggul tipis di menit ke-70+, kebobolan umpan silang, atau *wing-back* kelelahan, lengkap dengan *checklist* empat pilar kesiapan laga dan log evaluasi lima pertandingan.
- **Skuad, Role Fit Score & Regulasi Liga:** Impor file `.html` atau `.csv` hasil **FM View Exporter (`F9`)**, hitung otomatis **Role Fit Score (0–100)** tiap pemain berdasarkan rating dan usia, serta audit kepatuhan kuota liga (**Serie A, Premier League, La Liga, Bundesliga, atau Custom Ruleset**) mencakup slot senior, slot U-22/U-21 gratis, HGC, HGN, kuota Non-EU, dan *wage cap*.
- **Positional Gap Analysis & Audit Moneyball:** Pindai kedalaman 6 lini (`GK`, `DC`, `WB`, `DM`, `AM`, `ST`) secara otomatis untuk mendeteksi lini yang kekurangan pelapis (`CELAH KRITIS`) atau menua/bertumpu pada pemain cedera/pinjaman (`BUTUH REGENERASI`), serta uji kelayakan target transfer sebelum mengajukan tawaran.
- **Shadow Squad, Radar Kontrak & Riwayat Snapshot:** Petakan dan kelola kedalaman tiap posisi (inti, suksesor, dan prospek *loan farm*), pantau kontrak kritis, pinjaman, atau cedera, serta rekam riwayat *snapshot* perkembangan skuad setiap kali melakukan impor data baru.
- **Local AI Bridge (Opsional):** Salin ringkasan konteks *save* (termasuk temuan *Gap Analysis*, radar kontrak/cedera, dan *Shortlist*) dalam satu klik atau hubungkan ke server AI lokal (**LM Studio** atau **Ollama**) di jaringan lokal tanpa batas token.

## Panduan Penggunaan

### 1. Membuka Aplikasi

- **Akses Langsung via GitHub Pages:** Buka tautan GitHub Pages *repository* ini dari browser di laptop, iPad, atau iPhone.
- **Jalankan Offline dari File Lokal:** Simpan `index.html` ke komputer atau aplikasi *Files* / iCloud Drive di iPad/iPhone, lalu buka langsung di browser.

### 2. Membuat atau Memilih Profil Klub

- Pilih profil **Parma Calcio 1913** di bagian atas untuk langsung mencoba preset bawaan, atau klik **Buat Profil Baru** untuk membuat profil *save* klub lain beserta batas gaji, batas usia beli, dan target negara.
- Gunakan tombol **Export JSON** dan **Import JSON** kapan saja untuk memindahkan data progres dan riwayat *snapshot* antar perangkat (misalnya dari laptop ke iPad).

### 3. Mengimpor Data dari Football Manager 2027 (Opsional)

Karena Sports Interactive menghapus fitur *Print / Export* bawaan sejak FM26, ekspor tabel pemain di FM27 dilakukan menggunakan plugin gratis **FM View Exporter** (oleh ElectroHugin):

1. Pasang **FM View Exporter** di folder instalasi FM27.
  - *Catatan Mode Offline:* Jika kamu menjalankan FM27 selalu dalam mode offline dan BepInEx gagal mengunduh *Unity base libraries* saat *startup* pertama, unduh manual `6000.3.18.zip` dari `unity.bepinex.dev` pada perangkat yang terhubung internet lalu letakkan di dalam folder `Football Manager 27\BepInEx\unity-libs\`.
2. Di dalam game FM27, buka layar **Squad**, **Player Database**, atau **Shortlist**, lalu tekan **`F9`** dan tunggu proses *auto-scroll* selesai tanpa mengklik apa pun.
3. Ambil file `.html` atau `.csv` hasilnya dari folder `Documents\Sports Interactive\FM View Exporter\`.
4. Buka tab **Skuad & Regulasi Liga** atau **Audit Moneyball** pada aplikasi ini, lalu tarik dan lepas (*drag & drop*) file tersebut ke area impor.

> **Catatan Kolom Ekspor:** Jika tampilan (*view*) FM27 yang diekspor tidak menyertakan kolom gaji (`Wage`) dan status *Home-Grown* (`HGC`/`HGN`), aplikasi tetap membaca usia, posisi, *role*, bintang *Ability/Potential*, dan status `nEU`/`Inj`/`Loa`/`Lst` dengan akurat, sementara gaji ditampilkan sebagai `£0`.

### 4. Menggunakan Saat Hari Pertandingan (*Matchday*)

1. Selesaikan **Checklist 4 Pilar Tactical Effectiveness** sebelum laga dimulai.
2. Buka **Decision Tree Pertandingan**, pilih mode fase (**Kedua Fase**, **In Possession**, atau **Out of Possession**), formasi aktif, dan kondisi laga di lapangan, lalu terapkan penyesuaian yang disarankan.
3. Catat skor dan *xG* setelah pertandingan selesai pada **Log Evaluasi Siklus 5 Pertandingan** untuk memantau tren performa tim.

## Deploy ke GitHub Pages

1. Pastikan file `index.html` dan `README.md` berada di *branch* utama (`main`) *repository* GitHub.
2. Masuk ke **Settings > Pages** pada *repository*.
3. Pilih **Deploy from a branch**, atur *branch* ke **`main`** dan folder ke **`/(root)`**, lalu simpan.
4. Tunggu proses *build* selesai dan buka alamat `https://<username>.github.io/<nama-repository>/`.
