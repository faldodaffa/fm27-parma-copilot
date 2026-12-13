# FM27 Tactical & Moneyball Co-Pilot (Universal Edition)

Pendamping manajerial dan taktis berbasis web tunggal (*single-file HTML*) untuk **Football Manager 2027**. Dirancang **100% offline**, ringan di laptop saat *match engine* berjalan, dan responsif untuk digunakan sebagai layar kedua di iPad maupun iPhone.

Dilengkapi **Parma Calcio 1913 (Serie A)** sebagai profil bawaan (*default preset*) dengan fondasi taktik **WeserSaft 3-4-1-2**, namun tetap bersifat **universal** untuk klub dan liga mana saja.

---

## Fitur Utama

1. **Multi-Save & Universal Club Switcher**
  - Beralih antar profil *save* klub dalam satu klik.
  - Sudah terisi profil **Parma Calcio 1913** secara bawaan serta tombol **+ Profil Baru** untuk klub dan liga lain.
2. **Matchday War Room & Decision Tree (Plan A / B / C)**
  - Panduan penyesuaian taktik *real-time* berdasarkan situasi di lapangan (menit ke-60 buntu, menit ke-70+ mempertahankan keunggulan, kebobolan dari umpan silang, atau *wing-back* kelelahan).
  - Checklist pra-pertandingan untuk menjaga 4 pilar *Tactical Effectiveness* (*Understanding, Ability, Buy-In, Next Match Info*) dan log evaluasi siklus 5 laga.
3. **Impor Data FM27 (`Ctrl + P` HTML Parser)**
  - Mendukung *drag & drop* file ekspor bawaan FM27 (*Print to Web Page* `.html`) dari layar **Squad** maupun **Scouting / Shortlist** tanpa perlu mengetik data secara manual.
4. **Dynamic Moneyball & League Compliance Engine**
  - Pemeriksaan otomatis regulasi pendaftaran skuad (**Serie A, Premier League, La Liga, Bundesliga, dan Custom Ruleset**).
  - Kalkulator audit kelayakan transfer berdasarkan usia, *wage cap*, kuota pemain domestik/Non-EU, serta metrik performa per 90 menit.
5. **Shadow Squad & Contract Radar**
  - Pemetaan kedalaman skuad (1 Inti + 1 Suksesor + 1 Prospek *Loan Farm*) serta peringatan otomatis untuk pemain dengan sisa kontrak $\le 18$ bulan atau pemain pinjaman berisiko tinggi.
6. **Local AI Bridge (Opsional)**
  - *1-Click Context Builder* untuk menyalin ringkasan kondisi *save* secara instan, serta dukungan koneksi langsung ke server AI lokal (**LM Studio / Ollama**) di jaringan lokal (LAN) tanpa batas token dan tanpa internet.

---

## Cara Menggunakan

### Opsi A: Jalankan Langsung Secara Lokal (100% Offline)

1. Unduh file `index.html` (atau ubah nama `fm27_copilot.html` menjadi `index.html`).
2. Buka langsung di browser laptop (Chrome, Edge, Firefox) atau simpan ke aplikasi *Files* / iCloud Drive untuk dibuka lewat Safari di iPad/iPhone.

### Opsi B: Deploy ke GitHub Pages (Akses Lintas Perangkat)

1. Unggah `index.html` dan `README.md` ke *repository* GitHub Anda.
2. Buka **Settings > Pages** pada *repository* tersebut.
3. Pada bagian **Build and deployment**, pilih sumber **Deploy from a branch**, lalu pilih branch **`main`** dan folder **`/(root)`**, kemudian klik **Save**.
4. Akses aplikasi melalui tautan `https://<username>.github.io/<nama-repository>/`.

---

## Alur Impor Data dari FM27

1. Di dalam Football Manager 2027, buka layar **Squad** atau **Scouting > Shortlist**.
2. Pastikan kolom penting terlihat (Nama, Usia, Posisi, Kebangsaan, Status *Home-Grown*, Gaji, Kontrak, Valuasi, *Average Rating*).
3. Tekan **`Ctrl + P`** (Windows) atau **`Cmd + P`** (Mac), pilih **Web Page**, lalu simpan file `.html`.
4. Tarik dan lepas (*drag & drop*) file `.html` tersebut ke dalam tab **Skuad & Regulasi Liga** atau **Audit Moneyball** pada aplikasi.

> **Catatan Privasi & Sinkronisasi:** Seluruh data yang Anda impor disimpan secara lokal di browser masing-masing perangkat (`localStorage`), bukan di server GitHub. Gunakan tombol **Export JSON** dan **Import JSON** di bagian atas aplikasi untuk memindahkan progres *save* antara laptop dan iPad/iPhone.

---

## Teknologi

- **Frontend:** HTML5, CSS3 (Tema Gelap & Terang), Vanilla JavaScript (*Zero-Dependency*, tanpa CDN eksternal).
- **Data Parsing:** Browser native `DOMParser` & `FileReader` API.
