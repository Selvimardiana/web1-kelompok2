# Logbook Proyek Tim (16–31 Desember 2026)

## Minggu ke-1 (16–22 Desember 2026)

| Anggota | Yang dikerjakan | Kendala | Rencana minggu depan |
| :--- | :--- | :--- | :--- |
| **A** | **Website: `index.html` (Beranda) & Setup**<br>- Judul dan foto utama lab<br>- Penjelasan singkat lab<br>- Tombol menuju halaman lain<br>- Footer dengan link "Admin"<br>- Buat repository, kerangka menu/footer, dan persiapan GitHub Pages & README | Penyesuaian awal kerangka navigasi/footer antarhalaman dan perapian struktur index.html (termasuk potensi tag <p> bersarang di bagian deskripsi) saat menyelaraskan tata letak awal | Dashboard `admin/index.html` (4 kartu: jumlah komputer, komputer dipakai, alat dipinjam, pengembalian terlambat; 1 list group "Peminjaman terbaru"), JS tombol menu hamburger untuk HP, gabungkan kerjaan teman, GitHub Pages, dan README |
| **B** | **Website: `tentang.html` & `style.css`**<br>- Profil lab, visi dan misi<br>- Tata tertib lab (tab atau accordion dengan JavaScript)<br>- Buat `style.css` (warna, font, tampilan HP/tablet/laptop) | Menyesuaikan tata letak responsif pada style.css agar bagian visi-misi dan tab/accordion tata tertib lab di tentang.html tidak bertumpuk di layar HP berukuran kecil. | Dashboard `admin/laporan.html` (rekap peminjaman per bulan, tabel atau grafik sederhana) |
| **C** | **Website: `fasilitas.html`**<br>- Minimal 6 foto (ruang lab, komputer, proyektor, jaringan, dll.) lengkap dengan deskripsi<br>- 1 video atau audio (misalnya tur lab, dengan teks transkrip)<br>- 1 tabel jadwal praktikum (hari, jam, mata kuliah, ruang) | - | Dashboard `admin/peminjaman.html` (tabel peminjaman ruang & alat minimal 8 baris: nama peminjam, alat/ruang, tanggal, status Dipinjam/Dikembalikan/Terlambat; pencarian & filter status; modal tambah; modal hapus/detail; toast berhasil & alert data ganda), JS (pencarian, filter, tambah, hapus), dan `admin.css` (warna dashboard) |
| **D** | **Website: `kontak.html` & Logbook**<br>- Formulir permohonan peminjaman: nama, email, nomor HP, tanggal, alat/ruang<br>- Alamat dan jam buka lab (fiktif)<br>- Validasi formulir JS (pesan error di halaman)<br>- Logbook minggu ke-1 | - | Dashboard `admin/profil.html` (data admin lab: nama, email, foto; form ubah profil atau pengaturan), logbook minggu ke-2, laporan, tes (W3C Validator, Lighthouse, Console), dan screenshot |

**Keputusan tim minggu ini:** Menyelesaikan kode halaman utama website publik (`index.html`, `tentang.html`, `fasilitas.html`, `kontak.html`), kerangka navigasi/footer, dan `style.css`.

---

## Minggu ke-2 (23–31 Desember 2026)

| Anggota | Yang dikerjakan | Kendala | Rencana minggu depan |
| :--- | :--- | :--- | :--- |
| **A** | **Dashboard: `admin/index.html` & Integrasi**<br>- 4 kartu: jumlah komputer, komputer dipakai, alat dipinjam, pengembalian terlambat<br>- 1 list group "Peminjaman terbaru"<br>- JavaScript: tombol menu hamburger untuk HP<br>- Gabungkan kerjaan teman, GitHub Pages, dan README | Penyesuaian menu dropdown Admin di admin/index.html untuk menambahkan tautan laporan.html, sinkronisasi hasil gabungan kode rekan tim, serta menunggu proses rebuild GitHub Pages setelah push terakhir | Penyelesaian akhir dan pengecekan ulang tampilan publik serta dashboard admin |
| **B** | **Dashboard: `admin/laporan.html`**<br>- Rekap peminjaman per bulan<br>- Tabel atau grafik sederhana | Mengatur ukuran tabel atau grafik pada admin/laporan.html supaya tidak terpotong atau terlalu sempit saat dibuka di layar HP dan tablet. | Penyelesaian akhir dan pengecekan ulang tata letak responsif di HP/tablet/laptop |
| **C** | **Dashboard: `admin/peminjaman.html` & `admin.css`**<br>- Tabel peminjaman ruang dan alat minimal 8 baris<br>- Kolom: nama peminjam, alat/ruang, tanggal, status (Dipinjam / Dikembalikan / Terlambat)<br>- Pencarian dan filter status<br>- Modal Tambah peminjaman<br>- Modal Hapus atau Detail<br>- Toast (berhasil) dan alert (data ganda)<br>- JavaScript: pencarian, filter, tambah, hapus<br>- Buat `admin.css` (warna dashboard) | - | Penyelesaian akhir dan pengujian alur tambah, cari, filter, serta hapus data peminjaman |
| **D** | **Dashboard: `admin/profil.html`, Dokumentasi & Tes**<br>- Data admin lab (nama, email, foto)<br>- Form ubah profil atau pengaturan<br>- Logbook minggu ke-2, laporan, tes (W3C Validator, Lighthouse, Console), dan screenshot | - | Pengumpulan hasil akhir, dokumentasi, dan tautan GitHub Pages |

**Keputusan tim minggu ini:** Menyelesaikan seluruh halaman dashboard admin, fitur JavaScript, penggabungan kode di repository, pengujian (W3C Validator, Lighthouse, Console), dan publikasi GitHub Pages.
