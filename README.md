# Michael Brian Bagaskara

Fullstack Web Developer yang berfokus pada pengembangan aplikasi web yang andal—mulai dari perancangan REST API, pengelolaan basis data relasional, hingga antarmuka frontend modern.

- Portofolio: [brianbagas.my.id](https://brianbagas.my.id)
- LinkedIn: [linkedin.com/in/michael-brian-bagaskara](https://www.linkedin.com/in/michael-brian-bagaskara)

## Keahlian Teknis

| Layer | Teknologi |
| :--- | :--- |
| **Backend** | PHP, Laravel, REST API, Sanctum, Passport (OAuth2), Zod |
| **Frontend** | TypeScript, JavaScript, Vue.js, Nuxt, Tailwind CSS, Vuetify |
| **Basis Data** | MySQL (Skema Relasional, Transaksi, Trigger) |
| **Pengujian & Perkakas** | PHPUnit, Vite, pnpm, Git, Postman, Nginx |

## Proyek Pilihan

### 1. Clarista Homestay — Sistem Reservasi & Operasional
Sistem reservasi dan manajemen *front-desk* berarsitektur terpisah (*decoupled*) yang dibangun dengan **Laravel 12**, **Vue 3**, dan **MySQL**.
- Mencegah *overbooking* dan *race condition* kuota promo menggunakan `DB::transaction` dengan *pessimistic locking* (`lockForUpdate`), terverifikasi melalui 24 *feature test* PHPUnit.
- Mengembangkan ketersediaan kamar dinamis hingga level unit fisik, siklus *check-in/check-out* dan *housekeeping*, penjadwalan pembatalan pesanan kedaluwarsa otomatis, penggunaan ULID, serta ekspor laporan keuangan PDF.
- Repositori: [Backend API](https://github.com/brianbagas/ta_backend_clarista) · [Frontend SPA](https://github.com/brianbagas/ta_fe_clarista)

### 2. brianbagas.my.id — Situs Portofolio
Situs portofolio *skills-first* berbasis *Static Site Generation* (SSG) yang dibangun dengan **Nuxt 4**, **TypeScript**, **Tailwind CSS v4**, dan **Zod**, serta dijalankan di atas **Nginx**.
- Menerapkan validasi *environment variable* ketat tanpa nilai *fallback* (*fail-fast*) menggunakan Zod dan lapisan akses data berbasis *Repository Pattern* agar siap dimigrasi ke basis data.
- Situs aktif: [brianbagas.my.id](https://brianbagas.my.id)

### 3. Atma Jogja Rental (AJR) — Sistem Armada & Penyewaan
Platform manajemen penyewaan mobil multi-peran yang dibangun dengan **Laravel 9**, **Vue 2**, dan **MySQL**.
- Mengimplementasikan 3 *guard* autentikasi Laravel Passport (OAuth2) terpisah (Customer, Pegawai, Driver) disertai *middleware* hak akses berbasis peran (RBAC) dan *trigger* `BEFORE INSERT` MySQL untuk pembuatan ID bisnis otomatis.
- Menyediakan alur pemesanan bertahap, validasi aturan jadwal *shift* pegawai, endpoint analitik pendapatan bulanan berbasis SQL, serta cetak nota PDF di sisi klien.
- Repositori: [Backend API](https://github.com/brianbagas/backend_AJR) · [Frontend SPA](https://github.com/brianbagas/frontend_AJR)
