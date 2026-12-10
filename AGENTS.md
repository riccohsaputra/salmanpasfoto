# AGENTS.md — Invarian Proyek SalmanPasFoto

Dokumen ini menjadi pegangan wajib bagi setiap agen atau kontributor yang menyentuh folder `salmanpasfoto`. Sumber kebenaran konsep produk ada di `Konsep-SalmanPasFoto.md`.

## 1. Invarian Proyek (Wajib Dijaga)

- **100% Client-Side & Privasi**: Seluruh pemrosesan foto (konversi HEIC, hapus latar belakang AI, komposisi canvas, kompresi JPG, dan penyusunan lembar cetak 4R) wajib berjalan sepenuhnya di browser pengguna. Foto **tidak pernah** diunggah, dikirim, atau disimpan di server mana pun.
- **Sesi Sementara & Tombol Hapus Sesi**: Data foto hanya ada di memori tab aktif, otomatis hilang saat tab ditutup, dan wajib tersedia tombol **Hapus Sesi** (`#btnHapusSesi`) yang mencabut semua `ObjectURL`, mengosongkan state & `<input type="file">`, menonaktifkan tombol unduh, dan mengembalikan pengguna ke Langkah 1.
- **Satu File Statis Tanpa Build Step**: Aplikasi dibangun dalam satu file `index.html` dengan CSS dan JS inline. Tidak ada bundler, tidak ada framework, dan tidak ada gradasi pada tampilan (keluarga SalmanPDF: latar `#FAF9F7`, aksen `#E5322D`, desain flat, ringan, mobile-first, seluruh tap target `>= 44px`).
- **Bahasa UI**: Bahasa Indonesia saja (istilah teknis baku seperti JPG, PNG, WebP, HEIC, KB, DPI, 4R, AI, CPNS/SSCASN, e-KTP, DANA, MIT diperbolehkan). Jangan mencampur teks antarmuka berbahasa Inggris, kecuali teks tombol fallback eksplisit `"Pakai foto asli tanpa hapus background"` bila diminta spesifikasi.
- **Kredit & Lisensi (Persis)**:
  - Credit line wajib persis: `created by Ricco Abu Salman`
  - Footer wajib persis memuat: `Open Source di bawah Lisensi MIT`
- **Batas Jujur Wajib Tampil di UI**: Poin-poin batas kejujuran dari `Konsep-SalmanPasFoto.md` §7 (ketergantungan kualitas foto awal, keterbatasan tepi rambut AI, kewajiban cek ketentuan resmi instansi karena preset bukan jaminan diterima, serta larangan pemalsuan identitas) wajib tetap tampil jelas di halaman.
- **QR DANA Traktir Kopi**: Modal memakai QR DANA asli yang sama dengan SalmanPDF (data URI WebP tertanam, disuntikkan supervisor 2026-12-10 dari `salmanpdf-web-pages/index.html`). Jangan mengganti/mengarang QR lain tanpa kata Ricco.
- **Verifikasi File Final Sebelum Klaim Selesai**: Sebelum menyatakan rilis siap/selesai, wajib melakukan verifikasi hasil unduhan nyata di browser:
  - Ukur dimensi piksel JPG satuan (`2x3` = `236×354`, `3x4` = `354×472`, `4x6` = `472×709` px) dan lembar cetak 4R (`1181×1772` px).
  - Uji cetak fisik lembar 4R dan ukur hasil cetaknya dengan penggaris sebelum pengumuman rilis.
- **Larangan Publish Tanpa ACC**: Jangan membuat repo, melakukan `git init`/`push`, atau mempublikasikan ke GitHub Pages maupun ke luar folder staging ini tanpa ACC eksplisit dari Ricco.

## 2. Catatan Cek Bahasa & Arsitektur

- **Pertimbangan Rust/WASM vs JavaScript**: Rust/WASM ditimbang terhadap pendekatan JavaScript Canvas 2D + `@imgly/background-removal@1.5.5` yang sudah terbukti berjalan live di SalmanPDF.
- **Keputusan (berbasis cek, bukan asumsi)**: Memilih **JavaScript satu-file** (`index.html`) karena seluruh kebutuhan aplikasi sudah ditangani langsung oleh ekosistem API browser (Canvas 2D, Pointer Events, File/Blob API, `canvas.toBlob`) dan mesin `@imgly/background-removal` yang di dalamnya sudah menjalankan inferensi ONNX/WASM secara teruji. Menulis modul Rust/WASM kustom tidak menambah kemampuan maupun kualitas hasil di sini, justru menambah langkah build dan menyalahi prinsip satu-file statis tanpa build step.

## 3. ID Elemen & Atribut Stabil untuk Pengujian

Jangan mengubah ID dan atribut `data-*` berikut tanpa memperbarui rangkaian uji:
- Elemen: `#fileInput`, `#dropZone`, `#previewCanvas`, `#btnDownloadSingle`, `#btnDownloadSheet`, `#btnHapusSesi`, `#zoomRange`, `#brightRange`, `#contrastRange`, `#targetKb`, `#targetKbEnabled`, `#birthYear`, `#statusMsg`, `#customColor`.
- Tombol ukuran: `data-size="2x3"`, `data-size="3x4"`, `data-size="4x6"`.
- Tombol latar: `data-bg="merah"`, `data-bg="biru"`, `data-bg="putih"`.
- Tombol preset: `data-preset="cpns"`, `data-preset="lamaran"`, `data-preset="ijazah"`, `data-preset="ektp"`.

## 4. Status Rilis (Live)

Ricco memberi ACC publish 2026-12-10. Repo publik: https://github.com/riccohsaputra/salmanpasfoto — live di https://riccohsaputra.github.io/salmanpasfoto/ (GitHub Pages dari branch `main`, folder root). Sumber kebenaran file rilis: folder staging `~/workspace/salmanpasfoto/` (`index.html`, `og-image.png`, `LICENSE`, `README.md`, `AGENTS.md`, `robots.txt`, `sitemap.xml`). Folder `uji/` (foto uji Ricco) dan `pratinjau-*.png` TIDAK boleh ikut ter-push. Setiap push berikutnya wajib menyertakan `LICENSE`.

1. **GoatCounter**: Site code belum ada — Ricco akan menambahkannya sendiri dari akun GoatCounter SalmanPDF lalu memberikan kodenya. **Jangan** memasang kode pelacak palsu atau skrip analytics apa pun sebelum site code resmi diberikan.
2. **`og:image`**: `og-image.png` (1200×630) live; meta `og:image`/`twitter:image`/`og:url` di `index.html` menunjuk URL live di atas.
3. **Repo GitHub Pages**: SELESAI saat rilis pertama (lihat URL di atas).
4. ~~QR DANA Traktir Kopi~~: SELESAI 2026-12-10 (QR asli SalmanPDF tertanam, terverifikasi termuat 520×520 di modal).
5. **Uji Runtime Browser**: SELESAI sebagian 2026-12-10 — uji end-to-end Playwright/Chromium dengan 3 foto uji Ricco (RICCO.jpg, photo_4x6-BLUE.png, photo_4x6.jpg; hasil di `uji/`, foto uji TIDAK boleh masuk aset publik): hapus latar AI nyata (@imgly), ganti latar silang merah/biru/putih, unduhan satuan persis 236×354/354×472/472×709 dan lembar 4R persis 1181×1772 terukur PIL, preset CPNS ≤200 KB tercapai (42,4 KB), e-KTP ganjil/genap benar, Hapus Sesi bekerja, console error 0, viewport desktop+mobile. Catatan QC: AI sempat membuat jas gelap setengah transparan (warna latar tembus) — awalnya diatasi `hardenAlpha()`, lalu 2026-12-10 malam diganti `refineCutout(cutout, origBlob)` setelah Ricco menemukan fringe warna latar lama di tepi kemeja/lengan jas. Teknik tepi final (jangan regresi): estimasi warna latar asli B (median piksel alpha<=12); hapus patch latar jenuh yang terhubung tepi gambar; isi lubang alpha interior aturan lama (komponen alpha<=64 tidak menyentuh tepi atas) + guard kantong latar; paksa alpha interior (jarak ke latar sejati >3px, alpha>=40) jadi 255 warna asli; erosi alpha 1–2px + feather + remap hanya membentuk pita tepi; warna pita tepi (<=3px dari latar sejati) diganti warna inti subjek terdekat via propagasi BFS. JANGAN pakai unmix F=(C-(1-a)B)/a pada warna asli — terbukti menciptakan fringe warna baru (alpha AI = keyakinan model, bukan coverage). Terverifikasi ulang 3 foto uji: fringe merah kemeja hilang, sisa biru lengan/sudut jas hilang, jas tidak tembus/tint, piksel & CPNS <=200 KB tetap persis, console error 0; hasil perbandingan di `uji/*-v2.jpg` + crop `uji/tepi-*-sebelum/sesudah.png`. BELUM teruji: unggah HEIC nyata, pinch sentuh di perangkat fisik, dan cetak fisik 4R diukur penggaris (wajib sebelum pengumuman rilis).
