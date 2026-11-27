# KosSpace — Preloved Market Anak Kos UNSIKA

Tempat jual-beli barang kos bekas, khusus mahasiswa UNSIKA. Project **#REACT(1)** — Study Club Web Development.

🔗 **Demo:** [preloved-market-kosspace.vercel.app](https://preloved-market-kosspace.vercel.app/)

---

## Latar Belakang

- Pindah kos bikin barang menumpuk dan repot dibawa.
- Barang masih layak pakai, tapi bingung mau dijual ke siapa.
- Beli barang baru cukup menguras uang saku anak kos.

**Solusinya: KosSpace** — tempat sesama mahasiswa UNSIKA saling jual-beli barang kos.

## Fitur Utama

| Fitur | Keterangan | Status |
|---|---|---|
| Katalog & filter | Cari barang berdasarkan kategori, kondisi, dan harga | ✅ Terhubung database |
| Detail produk | Foto, harga, deskripsi, dan nama penjual | ✅ Terhubung database |
| Masuk / daftar akun | Email + kata sandi (Supabase Auth) | ✅ Terhubung database |
| Dashboard penjual | Tambah, ubah, dan hapus barang milik sendiri | ✅ Terhubung database |
| Keranjang & checkout | COD di titik temu atau dikirim ke kos | 🟡 Masih tampilan |
| Detail pesanan | Lacak status pesanan | 🟡 Masih tampilan |
| Panel admin | Moderasi barang & pesanan | 🟡 Masih tampilan |

## Teknologi

- **Frontend:** HTML, CSS, JavaScript (tanpa framework, tanpa build)
- **Backend:** [Supabase](https://supabase.com/) — Auth, Database (PostgreSQL), Storage foto
- **Hosting:** Vercel

## Struktur Folder

```
preloved-market-/
├── KosSpace/                  # Semua halaman website
│   ├── index.html             # Beranda
│   ├── katalog.html           # Katalog + filter
│   ├── detail-produk.html     # Detail barang (?id=...)
│   ├── masuk.html             # Masuk & daftar akun
│   ├── dashboard-penjual.html # Panel penjual
│   ├── tambah-produk.html     # Tambah / ubah barang (?id=... untuk ubah)
│   ├── keranjang.html, checkout.html, detail-pesanan.html   # (masih tampilan)
│   ├── panel-admin.html, daftar-penjual.html                # (masih tampilan)
│   ├── *.js / *.css           # Script & gaya tiap halaman
│   └── icon/, icon2/, icon3/, images/   # Aset gambar
└── supabase/                  # Skrip SQL untuk database
```

### File JavaScript

| File | Fungsi |
|---|---|
| `supabase.js` | Koneksi Supabase, cek sesi login, ganti navbar Masuk/Daftar → Nama/Keluar, konversi format data DB |
| `app.js` | Dipakai semua halaman (mis. placeholder kalau foto gagal dimuat) |
| `produk.js` | Satu-satunya sumber data barang dari tabel `products` (beranda, katalog, detail) |
| `script.js` | Khusus beranda |
| `katalog.js` | Filter, urutan, dan daftar barang di katalog |
| `detail-produk.js` | Isi halaman detail sesuai `?id=` |
| `auth.js` | Proses masuk & daftar di `masuk.html` |
| `dashboard-penjual.js` | Daftar barang milik penjual + ubah/hapus |
| `tambah-produk.js` | Simpan barang baru / ubah barang + upload foto |

> Urutan `<script>` di HTML wajib: **CDN supabase-js → `supabase.js` → file halaman**.

## Menjalankan di Lokal

Tidak perlu `npm install`. Cukup:

1. Clone repo:
   ```bash
   git clone https://github.com/JUNDAY2026/preloved-market-.git
   ```
2. Buka folder `KosSpace` dengan **Live Server** (VS Code) atau server statis lain, lalu buka `index.html`.

> Jangan buka file langsung lewat `file://` — beberapa fitur (login, ambil data) bisa gagal.

## Setup Database (Supabase)

Koneksi ada di **`KosSpace/supabase.js`** (`SUPABASE_URL` dan `SUPABASE_KEY`). Kalau project Supabase berganti, cukup ubah di sana.

Kalau membuat project Supabase baru, jalankan skrip di **SQL Editor** sesuai urutan:

| Urutan | File | Fungsi |
|---|---|---|
| 1 | `supabase/schema.sql` | Tabel `users` + trigger profil saat daftar |
| 2 | `supabase/products.sql` | Tabel `products` + aturan akses (RLS) |
| 3 | `supabase/02-storage-foto.sql` | Bucket Storage `produk-foto` untuk foto barang |
| 4 | `supabase/03-perbaiki-daftar.sql` | Perbaikan error "Database error saving new user" |
| 5 | `supabase/04-users-id-otomatis.sql` | ID `users` otomatis + buat profil yang belum ada |
| 6 | `supabase/05-edit-hapus-produk.sql` | Izin penjual mengubah & menghapus barangnya sendiri |

### Catatan

- **Semua akun bisa langsung berjualan** setelah daftar/masuk.
- Daftar/masuk saat ini **boleh pakai email apa saja** (`WAJIB_EMAIL_UNSIKA = false` di `supabase.js`). Ubah ke `true` untuk membatasi ke email `@student.unsika.ac.id`.
- Verifikasi email dimatikan selama tahap pengembangan.
- Data di database memakai format backend (kategori `Kitchen`, kondisi `Bekas - layak pakai`), lalu di tampilan diubah jadi `Dapur`, `Baik`, dst.
- *Publishable/anon key* memang aman ada di frontend; keamanan data diatur lewat RLS.

## Kelebihan & Kekurangan

**Kelebihan**
- Khusus mahasiswa UNSIKA, jual-beli terasa lebih aman.
- Pilihan serah terima fleksibel: COD atau kirim ke kos.
- Harga barang bekas ramah di kantong.
- Pencarian cepat dengan filter.

**Kekurangan / Rencana Pengembangan**
- [ ] Keranjang, checkout, dan pesanan terhubung ke database
- [ ] Moderasi admin dan verifikasi KTM penjual
- [ ] Ulasan / rating penjual
- [ ] Fitur chat pembeli–penjual
- [ ] Aktifkan kembali verifikasi email

## Tim

1. Aqila Al Jundy
2. Anissa Ramadhani
3. Fahri Syah Reza
4. Abdur Rahman Firdaus
5. Muhammad Rayhan Jabbar

## Lisensi

[MIT](LICENSE)
