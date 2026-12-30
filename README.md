<div align="center">
  <img src="./assets/header.svg" alt="Fajar Rafsan, fullstack developer di Jakarta. Java, Spring Boot, Go, React, TypeScript." width="100%" />
</div>

<br />

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Segoe+UI&weight=600&size=20&duration=3400&pause=1100&color=38BDF8&center=true&vCenter=true&width=760&lines=Fullstack+Developer+based+in+Jakarta;Java+%C2%B7+Spring+Boot+%C2%B7+Go+%C2%B7+React+%C2%B7+TypeScript;Accounting+precision%2C+engineering+system" alt="Judul berjalan: fullstack developer di Jakarta" />
</div>

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=fajarrafsan&label=Profile%20views&color=38bdf8&style=flat-square" alt="Profile views" />
  <img src="https://img.shields.io/badge/location-Jakarta%2C%20ID-0ea5e9?style=flat-square&labelColor=070B12" alt="Jakarta" />
  <img src="https://img.shields.io/badge/status-open%20to%20work%20%26%20freelance-34d399?style=flat-square&labelColor=070B12" alt="Open to work" />
</div>

<p align="center">
  <a href="https://fajarrafsan.my.id"><img src="https://img.shields.io/badge/Portfolio-Visit-38BDF8?style=for-the-badge&logo=cloudflare&logoColor=white&labelColor=070B12" alt="Portfolio" /></a>
  <a href="mailto:fajar.rafsan02@gmail.com"><img src="https://img.shields.io/badge/Gmail-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=070B12" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/fajar-rafsan-80822b394"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&labelColor=070B12" alt="LinkedIn" /></a>
</p>

<img src="./assets/divider.svg" alt="" width="100%" />

## Tentang saya

Saya **Fajar Rafsan**, fullstack developer di Jakarta. Saya membangun aplikasi dari database sampai tampilan: REST API dengan Java/Spring Boot dan Go, lalu antarmuka dengan React dan TypeScript.

Latar belakang saya **akuntansi**, jadi saya terbiasa dengan data yang harus seimbang dan bisa ditelusuri. Dua proyek di bawah, GlowMarket dan SIA, mencatat transaksi ke jurnal double-entry.

Saya terbuka untuk pekerjaan backend atau fullstack, dan juga proyek website lepas.

<img src="./assets/now.svg" alt="Fokus saat ini: backend Java dan Go, terbuka untuk pekerjaan dan proyek website" width="100%" />

### Cara saya membangun

| Batas | Prinsip |
| --- | --- |
| **Auth** | Keputusan otorisasi tetap di gateway dan service. Front end hanya membawa identitas. |
| **Kontrak** | Tipe di klien mengikuti REST, bukan sebaliknya — UI tidak menebak bentuk data. |
| **Event** | Setiap request punya jalur. Setiap event (RabbitMQ / WebSocket) punya tujuan. |
| **Data** | PostgreSQL + migrasi Flyway. Cache Redis untuk yang sering dibaca, bukan untuk yang harus benar. |

<img src="./assets/divider.svg" alt="" width="100%" />

## Proyek yang saya bangun

Delapan proyek pribadi. Semua kodenya terbuka, dan cara menjalankannya ada di README masing-masing.

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/fajarrafsan/REST-API-Hotel-Booking">
        <img src="./assets/card-roomly.svg" alt="Roomly" width="100%" />
      </a>
      <p>
        <a href="https://github.com/fajarrafsan/REST-API-Hotel-Booking"><img src="https://img.shields.io/badge/Backend-REST--API--Hotel--Booking-38bdf8?style=flat-square&labelColor=0f2436" alt="Roomly backend" /></a>
        <a href="https://github.com/fajarrafsan/RoomlyHotel"><img src="https://img.shields.io/badge/Frontend-RoomlyHotel-38bdf8?style=flat-square&labelColor=0f2436" alt="Roomly frontend" /></a>
      </p>
      Pemesanan hotel dengan 11 service Spring Cloud yang terhubung lewat RabbitMQ. Pemesanan ganda dicegah dengan penguncian baris di database, dan webhook Midtrans diverifikasi di server.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/fajarrafsan/REST-API-GLOWMARKET">
        <img src="./assets/card-glowmarket.svg" alt="GlowMarket" width="100%" />
      </a>
      <p>
        <a href="https://github.com/fajarrafsan/REST-API-GLOWMARKET"><img src="https://img.shields.io/badge/Backend-REST--API--GLOWMARKET-e8b84a?style=flat-square&labelColor=241c0c" alt="GlowMarket backend" /></a>
        <a href="https://github.com/fajarrafsan/GLOWMARKET"><img src="https://img.shields.io/badge/Frontend-GLOWMARKET-e8b84a?style=flat-square&labelColor=241c0c" alt="GlowMarket frontend" /></a>
      </p>
      Toko online perhiasan emas: pembayaran Xendit, ongkir RajaOngkir, chat real-time, poin loyalitas, retur, dan jurnal double-entry otomatis untuk setiap transaksi.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/fajarrafsan/TiketKilatBE">
        <img src="./assets/card-tiketkilat.svg" alt="TiketKilat" width="100%" />
      </a>
      <p>
        <a href="https://github.com/fajarrafsan/TiketKilatBE"><img src="https://img.shields.io/badge/Backend-TiketKilatBE-fb923c?style=flat-square&labelColor=2a1608" alt="TiketKilat backend" /></a>
        <a href="https://github.com/fajarrafsan/TiketKilatFE"><img src="https://img.shields.io/badge/Frontend-TiketKilatFE-fb923c?style=flat-square&labelColor=2a1608" alt="TiketKilat frontend" /></a>
      </p>
      Pemesanan tiket pesawat dari pencarian, pilih kursi, dan pembayaran Midtrans sampai e-tiket PDF dengan kode QR. Dilengkapi 155 kasus uji otomatis di server dan klien.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/fajarrafsan/SIA-SISTEM_INFORMASI_AKUNTANSI">
        <img src="./assets/card-sia.svg" alt="SIA Akuntansi" width="100%" />
      </a>
      <p>
        <a href="https://github.com/fajarrafsan/SIA-SISTEM_INFORMASI_AKUNTANSI"><img src="https://img.shields.io/badge/Kode-SIA--SISTEM__INFORMASI__AKUNTANSI-34d399?style=flat-square&labelColor=0c241c" alt="SIA Akuntansi kode" /></a>
      </p>
      Sistem akuntansi double-entry: jurnal, buku besar, neraca saldo, laba rugi, neraca, perubahan modal, dan tutup periode. Dilengkapi 114 kasus uji otomatis.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/fajarrafsan/warta-backend">
        <img src="./assets/card-warta.svg" alt="Warta" width="100%" />
      </a>
      <p>
        <a href="https://github.com/fajarrafsan/warta-backend"><img src="https://img.shields.io/badge/Backend-warta--backend-22d3ee?style=flat-square&labelColor=0b2430" alt="Warta backend" /></a>
        <a href="https://github.com/fajarrafsan/warta-frontend"><img src="https://img.shields.io/badge/Frontend-warta--frontend-22d3ee?style=flat-square&labelColor=0b2430" alt="Warta frontend" /></a>
      </p>
      Platform artikel dengan Go dan PostgreSQL: tiga peran pengguna, jadwal terbit otomatis, riwayat revisi, dan pencarian full-text. Pengujian berjalan otomatis lewat GitHub Actions.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/fajarrafsan/AURUMKALA">
        <img src="./assets/card-aurumkala.svg" alt="AURUMKALA" width="100%" />
      </a>
      <p>
        <a href="https://github.com/fajarrafsan/AURUMKALA"><img src="https://img.shields.io/badge/Kode-AURUMKALA-fbbf24?style=flat-square&labelColor=241c0c" alt="AURUMKALA kode" /></a>
      </p>
      Pemantau harga emas resmi Antam dan UBS: pengambilan terjadwal Senin sampai Sabtu, cache, riwayat harga, API berdokumentasi OpenAPI, dan ekspor CSV.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/fajarrafsan/kuis-interaktif-go">
        <img src="./assets/card-kuis.svg" alt="Kuis Akademik" width="100%" />
      </a>
      <p>
        <a href="https://github.com/fajarrafsan/kuis-interaktif-go"><img src="https://img.shields.io/badge/Kode-kuis--interaktif--go-f472b6?style=flat-square&labelColor=2c0f20" alt="Kuis Akademik kode" /></a>
      </p>
      Platform kuis untuk kelas dengan Go dan React: bank soal, penugasan, penilaian di server, dan ekspor nilai. Masih dalam pengembangan.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/fajarrafsan/REST-API-ANISTREASM-BE">
        <img src="./assets/card-anistream.svg" alt="ANISTREAM" width="100%" />
      </a>
      <p>
        <a href="https://github.com/fajarrafsan/REST-API-ANISTREASM-BE"><img src="https://img.shields.io/badge/Backend-REST--API--ANISTREASM--BE-a78bfa?style=flat-square&labelColor=1a1630" alt="ANISTREAM backend" /></a>
        <a href="https://github.com/fajarrafsan/ANISTREAM-FE"><img src="https://img.shields.io/badge/Frontend-ANISTREAM--FE-a78bfa?style=flat-square&labelColor=1a1630" alt="ANISTREAM frontend" /></a>
      </p>
      Katalog anime dengan Node.js dan Express: metadata dari AniList GraphQL, cache Redis, login email dan Google, wishlist, dan riwayat tontonan.
    </td>
  </tr>
</table>

<details>
<summary><strong>Proyek lain</strong></summary>

- [ARUNIKA](https://github.com/fajarrafsan/ARUNIKA): situs pemesanan kopi dengan HTML, CSS, dan JavaScript tanpa framework, responsif dari 320px. [Lihat situsnya](https://arunika-livid.vercel.app)
- [Shopify-Console-C](https://github.com/fajarrafsan/Shopify-Console-C): aplikasi toko di terminal yang ditulis dari nol dengan C.
- [fajar-creative-portfolio](https://github.com/fajarrafsan/fajar-creative-portfolio): kode situs portofolio [fajarrafsan.my.id](https://fajarrafsan.my.id).

</details>

<img src="./assets/divider.svg" alt="" width="100%" />

## Stack

Alat yang saya pakai untuk membangun aplikasi.

**Backend & data**

<p>
  <img src="https://skillicons.dev/icons?i=java,spring,go,nodejs,express,postgres,mysql,redis,rabbitmq" alt="Java, Spring, Go, Node.js, Express, PostgreSQL, MySQL, Redis, RabbitMQ" />
</p>

**Frontend**

<p>
  <img src="https://skillicons.dev/icons?i=react,ts,js,html,css,tailwind,vite" alt="React, TypeScript, JavaScript, HTML, CSS, Tailwind, Vite" />
</p>

**Runtime & tools**

<p>
  <img src="https://skillicons.dev/icons?i=docker,git,githubactions,postman,vscode" alt="Docker, Git, GitHub Actions, Postman, VS Code" />
</p>

| Lapisan | Yang saya kerjakan |
| --- | --- |
| **Java & Spring Boot** | REST, Spring Security, JWT / OAuth2, service layer, Flyway |
| **Go** | REST API dengan net/http, PostgreSQL, JWT, akses per peran, unit dan integration test |
| **Microservices** | Eureka, API Gateway, RabbitMQ, Docker Compose |
| **Data** | PostgreSQL, Redis, transaksi, penguncian baris, indexing, cache |
| **Interface** | React 19, TypeScript, Tailwind v4, Vite, WebSocket/STOMP |
| **Pembayaran** | Xendit (GlowMarket), Midtrans (Roomly, TiketKilat) |
| **Data eksternal** | Pengambilan data terjadwal dengan jsoup, cache, dan riwayat harga (AURUMKALA) |

<img src="./assets/divider.svg" alt="" width="100%" />

## Pengalaman & pendidikan

| Periode | Peran | Tempat |
| --- | --- | --- |
| Sep 2024 — Jun 2026 | **Asisten Dosen Akuntansi**: mendampingi 30 mahasiswa di Pengantar Akuntansi dan Akuntansi Sektor Publik | Universitas Nasional Pasim |
| Sep 2025 — Des 2025 | **Instruktur Java Fundamental**: mengajar lima mahasiswa dari logika dasar dan OOP sampai Spring Boot | Program Beasiswa PUB, Universitas Nasional Pasim |
| Sep 2024 — Mar 2025 | **Mentor Pemrograman C**: pointer, manajemen memori, struct, dan operasi file | Program Beasiswa PUB, Universitas Nasional Pasim |
| 2023 — 2027 (perkiraan) | **S1 Akuntansi**, IPK 3,64. Penerima beasiswa penuh PUB | Universitas Nasional Pasim |

*Accounting trained my precision. Engineering gave it a system.*

<img src="./assets/divider.svg" alt="" width="100%" />

## Aktivitas GitHub

Grafik di bawah ini diperbarui otomatis tiap 12 jam oleh workflow di repositori ini.

<div align="center">
  <img height="150" src="./assets/stats.svg" alt="Ringkasan statistik GitHub: jumlah commit, repositori publik, bahasa, dan pengikut" />
  <img height="150" src="https://raw.githubusercontent.com/fajarrafsan/fajarrafsan/languages-output/languages.svg" alt="Bahasa pemrograman yang paling sering dipakai" />
</div>

<p align="center">
  <img src="https://raw.githubusercontent.com/fajarrafsan/fajarrafsan/activity-graph-output/activity-graph.svg" alt="Grafik kontribusi setahun terakhir" width="100%" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/fajarrafsan/fajarrafsan/snake-output/snake.svg" alt="Animasi ular memakan grafik kontribusi" />
</p>

<img src="./assets/divider.svg" alt="" width="100%" />

## Hubungi saya

Terbuka untuk pekerjaan backend atau fullstack, dan proyek website lepas.

<p align="center">
  <a href="mailto:fajar.rafsan02@gmail.com"><img src="https://img.shields.io/badge/fajar.rafsan02%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=070B12" alt="Email Fajar Rafsan" /></a>
  <a href="https://fajarrafsan.my.id"><img src="https://img.shields.io/badge/Portfolio-fajarrafsan.my.id-38BDF8?style=for-the-badge&logo=cloudflare&logoColor=white&labelColor=070B12" alt="Portfolio" /></a>
</p>

<a href="https://fajarrafsan.my.id">
  <img src="./assets/footer.svg" alt="Let's build reliable systems." width="100%" />
</a>
