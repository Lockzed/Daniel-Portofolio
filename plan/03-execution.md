# 03 - Execution

## Step-by-Step Execution

1. **Pembuatan Struktur Folder & File:**
   - Membuat direktori utama proyek (`Daniel-Portofolio`).
   - Membuat folder `plan/` untuk dokumentasi dan `assets/` untuk menyimpan screenshot hasil.
   - Membuat file `index.html` dan `style.css` sebagai fondasi website.

2. **Penulisan Semantic HTML (`index.html`):**
   - Menggunakan tag `<header>`, `<nav>`, `<main>`, `<section>`, dan `<footer>` untuk menstrukturkan konten secara logis.
   - Mengintegrasikan data pengalaman, proyek, dan kontak (diambil dari website Wix sebelumnya).
   - Memisahkan bagian *Experience* dan *Education* dalam sistem *grid* untuk mempermudah pembacaan.

3. **Styling dengan CSS (`style.css`):**
   - Mengadopsi pendekatan **Mobile-First**, di mana layout dioptimalkan untuk layar kecil terlebih dahulu, kemudian disesuaikan untuk *desktop* menggunakan `@media` queries.
   - Menggunakan **CSS Variables** (`:root`) untuk mengatur skema warna, sehingga mempermudah pembuatan fitur *Dark Mode* (default) dan *Light Mode*.
   - Menerapkan gaya *brutalist/minimalist* (terinspirasi dari referensi desain Jackie Zhang) dengan tipografi berukuran besar (menggunakan font *Outfit* dan *Inter*), jarak (*whitespace*) yang lega, serta efek bayangan (*drop shadow*) tebal bersudut pada kartu proyek.

4. **Interaktivitas JavaScript:**
   - Menambahkan *script* kecil untuk *Toggle Theme* (mengubah atribut `data-theme` pada tag `body`) yang disimpan di `localStorage` agar pilihan tema pengguna tidak hilang saat *refresh*.
   - Menggunakan `IntersectionObserver` untuk membuat efek *fade-in-up* yang halus ketika halaman di-scroll ke bawah.

5. **Pengujian Internal:**
   - Membuka `index.html` secara lokal di browser.
   - Memastikan semua link berfungsi, khusus link eksternal menggunakan `target="_blank"`.
   - Menguji fungsionalitas tombol *Light Mode/Dark Mode*.
