# Portofolio — Fadhil Faith Al Abrisam Dewanto

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap%205-7952B3?logo=bootstrap&logoColor=white)

Portofolio pribadi **Fadhil Faith Al Abrisam Dewanto**, siswa Rekayasa Perangkat Lunak SMKN 1 Mejayan. Berisi riwayat pendidikan, pengalaman organisasi, dan kanal kontak — tersedia dalam dua versi halaman: `index.html` dengan CSS mandiri, dan `ujian.html` yang dibangun di atas Bootstrap 5.

## Latar Belakang

Proyek ini adalah situs web portofolio pribadi yang **saya buat sendiri saat ujian jurusan RPL kelas 10** di SMKN 1 Mejayan. Seluruh halaman dirancang dan dikodekan dari nol: `index.html` ditulis dengan HTML, CSS, dan JavaScript tanpa framework, sedangkan `ujian.html` menggunakan Bootstrap 5 sebagai versi alternatif dengan tampilan yang berbeda.

## Fitur

- **Responsif** — tata letak nyaman dari layar ponsel 360 px sampai desktop lebar.
- **Navbar sticky** — menu hamburger di layar kecil, tautan navigasi aktif mengikuti posisi scroll.
- **Sapaan berputar** — rotator teks ringan tanpa library tambahan.
- **Kartu konten** — 3 jenjang pendidikan, 3 pengalaman organisasi, dan 4 kanal kontak.
- **Aksesibel** — skip link, atribut `aria-*`, dan dukungan `prefers-reduced-motion`.
- **Dua versi halaman** — `index.html` (CSS kustom) dan `ujian.html` (Bootstrap 5).
- **Tanpa build step** — cukup HTML, CSS, dan JavaScript; Bootstrap sudah disertakan lokal.

## Struktur Proyek

```text
my-portofolio/
├── index.html                    # Halaman portofolio utama (CSS kustom)
├── ujian.html                    # Versi biodata berbasis Bootstrap 5
├── style.css                     # Gaya untuk index.html
├── style/
│   ├── bootstrap.min.css         # Bootstrap 5 (lokal)
│   ├── bootstrap.bundle.js       # Bootstrap JS + Popper (lokal)
│   └── ujian.css                 # Gaya untuk ujian.html
├── image/
│   ├── foto.jpg                  # Foto utama halaman beranda
│   ├── (Logo SD).png             # Logo SDN Banjarsari 02
│   ├── smplogo.png               # Logo SMPN 1 Nglames
│   ├── smk.png                   # Logo SMKN 1 Mejayan + favicon
│   ├── osis.jpg                  # Dokumentasi kegiatan OSIS
│   ├── remas.jpg                 # Dokumentasi kegiatan Remas
│   ├── pramuka.jpg               # Dokumentasi kegiatan Pramuka
│   ├── bcgrnd.png                # Latar belakang hero ujian.html
│   ├── background.png            # Latar belakang tambahan
│   ├── esdeh.png                 # Logo SD (varian ujian.html)
│   ├── pp saya.png               # Foto profil ujian.html
│   ├── pp.jpg                    # Foto profil tambahan
│   ├── profiel.jpg               # Foto profil tambahan
│   ├── kuliah-removebg-preview.png # Ilustrasi tanpa latar
│   ├── whatsapp.png / wa.png     # Ikon WhatsApp
│   ├── instagram.png / ig.png    # Ikon Instagram
│   ├── tiktok.png                # Ikon TikTok
│   ├── twitter (1).png           # Ikon X / Twitter
│   └── facebook.png / fb.png     # Ikon Facebook
├── .gitignore                    # Berkas sementara & arsip lokal
└── README.md                     # Dokumentasi proyek
```

## Cara Menjalankan

Buka `index.html` langsung di browser, atau jalankan static server dari folder proyek:

```bash
npx serve .
```

Lalu buka alamat yang ditampilkan (mis. `http://localhost:3000`).

## Halaman

| Berkas | Keterangan |
| --- | --- |
| `index.html` | Portofolio utama: beranda, pendidikan, pengalaman, dan kontak. Memakai `style.css`. |
| `ujian.html` | Versi biodata dengan nuansa berbeda, memakai Bootstrap 5 dan `style/ujian.css`. |

Kedua halaman saling bertaut: tombol di `ujian.html` mengarah ke `index.html`, dan sebaliknya.

## Lisensi

Dirilis di bawah [MIT License](LICENSE).

## Kredit

Dibuat oleh [fadhilfaith48](https://github.com/fadhilfaith48).
