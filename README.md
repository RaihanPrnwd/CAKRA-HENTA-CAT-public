# Bimbel Cakra Henta — Standalone CAT Platform (Showcase)

<p align="center">
  <img src="assets/og-thumbnail.png" alt="Bimbel Cakra Henta — Portal Ujian CAT Resmi" width="760" />
</p>

<p align="center">
  <strong>Portal Resmi Simulasi Computer Assisted Test (CAT) — TNI, Polri &amp; Sekolah Kedinasan</strong><br/>
  Web Strict Mode Anti-Cheat • Real-Time Live Spectate • Native Word (<code>.docx</code>) Importer • All-Device Responsive
</p>

<p align="center">
  <a href="https://cakrahenta.cat.wadiweb.my.id/"><strong>Buka Portal Ujian Resmi →</strong></a>
</p>

---

## Tentang Proyek

**Bimbel Cakra Henta CAT** adalah sistem ujian berbasis komputer (*Computer Assisted Test*) mandiri yang dikembangkan khusus untuk simulasi seleksi **TNI, Polri, dan Sekolah Kedinasan**. Dirancang ringan tanpa dependensi eksternal (*zero-dependency Node.js*), aman dengan autentikasi server-side, dan nyaman diakses dari PC, Laptop, Tablet, maupun Smartphone.

> **Catatan**: Repository publik ini merupakan **dokumentasi & showcase resmi**. Source code produksi dikelola pada repository privat demi keamanan sistem dan integritas data peserta.

---

## Fitur Utama

| Modul | Kemampuan |
| --- | --- |
| **Portal Ujian Siswa** | Masuk dengan Token Sesi unik, timer presisi, navigasi nomor soal interaktif, penanda Ragu-ragu, dan pembahasan instan pasca-ujian. |
| **Web Strict Mode Anti-Cheat** | Auto-fullscreen saat ujian dimulai, kunci layar otomatis jika keluar fullscreen (`Esc`), pindah tab, atau minimize, serta auto-submit saat batas pelanggaran tercapai. |
| **Live Monitoring & Spectate** | Pengawas memantau status online, progres pengerjaan, skor sementara, dan log pelanggaran peserta secara real-time, dengan kontrol jarak jauh (`Unlock`, `Reset Pelanggaran`, `Force Submit`). |
| **Import Soal & KJ Word (`.docx`)** | Impor paket soal dan kunci jawaban langsung dari Microsoft Word (`.docx`), mendukung teks, tabel, gambar figural, dan grup bacaan bersama (*shared passage*). |
| **Auto-Shuffle Cerdas** | Acak urutan soal (tetap menjaga urutan soal dalam satu wacana) serta acak pilihan ganda A–E otomatis per peserta. |
| **Rekap & Ekspor Laporan** | Filter, pencarian, paginasi (20/50/100/200), seleksi massal, dan ekspor ke **Excel (`.xls`)**, **Cetak/PDF A4 Landscape**, serta **CSV**. |
| **Keamanan Produksi** | Password hashing `scrypt` + `timingSafeEqual`, token sesi `HMAC-SHA256`, rate-limiting login per IP, pembatasan CORS, HSTS & security headers Nginx, serta sandboxing `systemd`. |

---

## Arsitektur Ringkas

```mermaid
flowchart LR
    S["Peserta (PC / Tablet / HP)"] -->|HTTPS| N["Nginx + SSL + Rate Limit"]
    A["Admin & Pengawas"] -->|HTTPS + Bearer Token| N
    N --> P["Static Portal & Admin UI"]
    N --> API["Node.js Native CAT API"]
    API --> D["Atomic JSON Store & Scrypt Auth"]
    API --> L["In-Memory Live Telemetry & Proctor Queue"]
```

---

## Lisensi & Hak Cipta

Hak Cipta © 2026 **Bimbel Cakra Henta**. Lihat berkas [LICENSE](./LICENSE).
