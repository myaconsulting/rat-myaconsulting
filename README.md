# Website RAT Koperasi, MYA Consulting

Website satu halaman untuk layanan penyusunan Laporan RAT Koperasi.
Alamat: https://rat.myaconsulting.xyz

## Isi repository

| File | Fungsi |
|---|---|
| `index.html` | Seluruh halaman website |
| `CNAME` | Menghubungkan GitHub Pages dengan domain `rat.myaconsulting.xyz`. Jangan dihapus. |
| `og-image.png` | Gambar pratinjau saat link dibagikan (1200×630 px) |
| `favicon.ico`, `favicon-16.png`, `favicon-32.png` | Ikon kecil di tab browser |
| `apple-touch-icon.png` | Ikon saat website disimpan ke layar utama iPhone/iPad |
| `icon-192.png`, `icon-512.png` | Ikon cadangan ukuran besar (logo MYA) |
| `README.md` | Panduan ini |

## Cara mengubah harga, kontak, dan teks promosi

Buka `index.html`, lalu cari bagian **PENGATURAN** di bagian paling atas. Semua yang sering berubah ada di sana.

| Yang ingin diubah | Bagian yang diedit |
|---|---|
| Harga paket | `harga` pada tiap paket, ditulis angka tanpa titik (contoh `5500000`) |
| Nama atau deskripsi paket | `nama` dan `deskripsi` |
| Paket yang diberi penanda utama | `populer: true` (hanya satu paket) |
| Diskon, waktu pengerjaan, syarat bayar | bagian `info` |
| Catatan PPN, notaris, dan sebagainya | `catatanHarga` |
| Nomor WhatsApp | `whatsapp` (awali 62) dan `whatsappTampil` |
| Email, alamat, website | `email`, `alamat`, `website` |
| Pesan awal WhatsApp | `pesanWhatsapp` |

Aturan penulisan: jangan hapus tanda kutip `"` dan koma `,`. Jika ingin menambah paket, salin satu blok `{ ... }` lengkap, tambahkan koma di antara blok, lalu ubah isinya.

Cara mengubah lewat GitHub:
1. Buka `index.html` di repository, klik ikon pensil (**Edit**).
2. Ubah nilai yang diperlukan.
3. Klik **Commit changes**.
4. Tunggu 1 sampai 2 menit, lalu muat ulang website.

## Link untuk promosi

Tambahkan `?utm_source=` agar pesan WhatsApp otomatis mencantumkan asal pengunjung:

| Platform | Link |
|---|---|
| Instagram | `https://rat.myaconsulting.xyz/?utm_source=instagram` |
| TikTok | `https://rat.myaconsulting.xyz/?utm_source=tiktok` |
| Facebook | `https://rat.myaconsulting.xyz/?utm_source=facebook` |
| WhatsApp | `https://rat.myaconsulting.xyz/?utm_source=whatsapp` |

Pesan yang masuk akan berakhiran, misalnya, "(Info dari instagram)".

## Pemasangan (GitHub Pages)

1. Repository harus **Public**.
2. **Settings → Pages**: Source `Deploy from a branch`, branch `main`, folder `/ (root)`.
3. Custom domain: `rat.myaconsulting.xyz`, lalu centang **Enforce HTTPS** setelah DNS aktif.
4. DNS di pengelola domain: record **CNAME**, nama `rat`, nilai `USERNAME.github.io`.

## Gambar pratinjau (og-image.png)

Gambar ini tampil saat link dibagikan di WhatsApp dan Facebook. Jika setelah diganti pratinjau lama masih muncul, tambahkan `?v=2` di akhir link saat membagikan, atau ubah nama file dan sesuaikan alamatnya di `index.html` pada baris `og:image`.
