# SalmanPasFoto

Pas foto resmi langsung di browser — gratis, tanpa login, tanpa watermark.

**Live:** https://riccohsaputra.github.io/salmanpasfoto/

Unggah foto wajah, latar belakang diganti warna resmi (merah, biru, putih, atau warna bebas) dengan bantuan AI, atur posisi dalam bingkai ukuran baku **2×3, 3×4, atau 4×6 cm** (@300 DPI), lalu unduh:

- **JPG satuan** siap unggah, dengan opsi target ukuran maks (mis. 200 KB untuk SSCASN/CPNS).
- **Lembar cetak 4R** (1181×1772 piksel) siap dibawa ke tempat cetak foto.

Preset cepat: CPNS/SSCASN, Lamaran Kerja, Ijazah/Sekolah, dan e-KTP (latar otomatis dari tahun lahir: ganjil merah, genap biru). Mendukung JPG, PNG, WebP, dan HEIC (iPhone).

## Privasi

Seluruh pemrosesan berjalan **100% di perangkat pengguna**. Foto tidak pernah diunggah atau disimpan di server mana pun, dan otomatis hilang saat tab ditutup. Ada tombol **Hapus Sesi** untuk membersihkan sesi kapan saja.

## Batas jujur

- Hasil akhir bergantung pada foto awal: pencahayaan, ketajaman, dan posisi wajah menentukan kualitas. Aplikasi tidak bisa mengubah foto buram atau gelap menjadi setajam studio.
- Tepi rambut hasil potong AI bisa kalah rapi dibanding pemotongan manual di studio, terutama rambut keriting/mengembang atau latar foto awal yang ramai.
- Beberapa instansi mewajibkan foto studio asli atau syarat khusus lainnya — selalu cek ketentuan resmi instansi tujuan. Preset di aplikasi ini hanya bantuan, bukan jaminan berkas diterima.
- Gunakan hanya untuk foto diri sendiri atau anggota keluarga atas izin yang bersangkutan, bukan untuk memalsukan identitas.

## Teknologi

Satu file `index.html` statis tanpa build step: Canvas 2D untuk komposisi, `@imgly/background-removal` untuk hapus latar AI di browser, dan heic2any untuk foto HEIC.

## Lisensi

Open Source di bawah Lisensi MIT — lihat [LICENSE](LICENSE).

created by Ricco Abu Salman
