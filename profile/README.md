<p align="center">
  <img src="https://raw.githubusercontent.com/Maamoru/Mamoru-FE/main/src/assets/brand/logo-full.png" alt="Mamoru Logo" width="220" />
</p>

<h1 align="center">Mamoru — Interactive Physical Play System for Early Childhood</h1>

<p align="center">
  <strong>Mengubah <em>Passive Screen Time</em> Menjadi Stimulasi Fisik Aktif untuk Anak Usia 3–6 Tahun</strong><br />
  Dikembangkan untuk <strong>SEVENT X — Software Development National Competition</strong> (HMSE Telkom University Purwokerto)
</p>

<p align="center">
  <a href="https://maamoru.my.id">Live Website</a> ·
  <a href="https://youtu.be/e2guijHJPCM">Video Demo (YouTube)</a> ·
  <a href="https://api.maamoru.my.id/health">Backend Health</a> ·
  <a href="https://github.com/Maamoru/Mamoru-FE">Frontend</a> ·
  <a href="https://github.com/Maamoru/Mamoru-BE">Backend</a> ·
  <a href="https://github.com/Maamoru/Mamoru-Game-1-2">IoT Game 1 &amp; 2</a> ·
  <a href="https://github.com/Maamoru/Mamoru-Game-3">IoT Game 3</a>
</p>

---

## Latar Belakang & Keselarasan SDGs

Paparan gawai pasif (*passive screen time*) pada anak usia dini (3–6 tahun) menurunkan aktivitas motorik, rentang atensi, serta interaksi dua arah antara anak dan orang tua. **Mamoru** hadir sebagai sistem bermain fisik terpandu (*guided physical play*) yang menghubungkan **permainan web interaktif** dengan **perangkat IoT fisik modular** berbasis ESP32 dan MQTT.

Selaras dengan tema **SEVENT X: *"Tech for Society: Building Smart, Scalable and Intuitive Solutions"*** dan sub-tema **Sustainable Development Goals (SDGs)**:

- **SDG 3 — Good Health and Well-Being:** Mengganti konsumsi layar pasif menjadi aktivitas gerak motorik halus & kasar yang sehat, dengan batas durasi bermain harian (*screen time limit*) yang dikontrol orang tua.
- **SDG 4 — Quality Education:** Menyediakan stimulasi kognitif usia dini yang terstruktur melalui 4 pilar (**Motorik Halus**, **Atensi & Fokus**, **Kognisi Warna**, dan **Sinkronisasi Mata-Tangan**), lengkap dengan panduan suara ramah anak dan catatan observasi pendamping.

---

## Arsitektur Sistem

```mermaid
flowchart LR
  ESP32["ESP32 4-Button IoT<br/>(Mamoru-Game-1-2)"] -- "MQTT (PRESS/RELEASE & Heartbeat)" --> Broker["MQTT Broker"]
  Broker -- "Subscribe mamoru/device/+/button" --> BE["Mamoru-BE<br/>Express 5 + Prisma 7 + PostgreSQL"]
  BE -- "Server-Sent Events (SSE)<br/>/api/game/events" --> FE["Mamoru-FE<br/>React 19 + Vite 7 + Tailwind CSS v4"]
  FE -- "REST API (Sessions, Children, PIN, Settings)" --> BE
  BE -- "Publish mamoru/session/+/completed" --> Broker
```

---

## Mode Runtime (`demo` vs `production`)

Mamoru mendukung dua mode operasi melalui 1 environment variable (`VITE_APP_MODE` pada frontend dan `APP_MODE` pada backend):

| Mode | Tujuan | Perilaku Sistem |
| --- | --- | --- |
| **`demo`** *(Default di `maamoru.my.id`)* | Penilaian juri online & simulasi tanpa alat fisik | Koneksi perangkat disimulasikan otomatis, ketiga permainan (**Kedai Teaji**, **Pesta Makan**, **Gerbong Warna**) dapat langsung dimainkan dengan klik/keyboard maupun auto-demo. |
| **`production`** | Operasional dengan perangkat keras IoT fisik | **Kedai Teaji** & **Pesta Makan** menunggu heartbeat real-time dari **ESP32 4-Tombol** via MQTT → SSE dan menerima event `PRESS`/`RELEASE` fisik. **Gerbong Warna** menampilkan status *Segera Hadir* hingga modul fisik Game 3 siap. |

---

## Daftar Permainan

1. **Kedai Teaji (`PRESS` Mode):** Anak menekan dan menahan tombol warna fisik (Stroberi, Mangga, Biru Telang, Matcha) hingga minuman boba terisi tepat di garis target across 5 ronde berbatas waktu.
2. **Pesta Makan (`SELECT` Mode):** Anak mencocokkan tombol warna makanan (**Daging**, **Air**, **Pisang**, **Daun**) sesuai permintaan tiga maskot (**Jerapah**, **Dino**, **Koala**) across 3 ronde dengan sistem *carry-over time* dan 4 efek suara makan berbeda.
3. **Gerbong Warna (`MOVE` Mode):** Anak menyortir bola warna (Merah, Hijau, Biru) ke 5 gerbong kereta berjalan across 3 kereta (*playable* di mode `demo`; modul fisik direncanakan di `Mamoru-Game-3`).

---

## Ekosistem Repository

| Repository | Stack Utama | Peran | Status |
| --- | --- | --- | --- |
| [Maamoru/Mamoru-FE](https://github.com/Maamoru/Mamoru-FE) | React 19, TypeScript, Vite 7, Tailwind CSS v4, Framer Motion, TanStack Query | Landing page, Dashboard Orang Tua (PIN, Screen Time, Peta Tumbuh Kembang, Leaderboard), 3 Game Layar Penuh, ElevenLabs Audio | Aktif & Live di `maamoru.my.id` |
| [Maamoru/Mamoru-BE](https://github.com/Maamoru/Mamoru-BE) | Node.js, Express 5, TypeScript, Prisma 7, PostgreSQL, Better Auth, MQTT | REST API, autentikasi (Email & Google OAuth), agregasi skor & 4 pilar, serta bridge MQTT → SSE real-time | Aktif & Live di `api.maamoru.my.id` |
| [Maamoru/Mamoru-Game-1-2](https://github.com/Maamoru/Mamoru-Game-1-2) | PlatformIO, C++ (Arduino), ESP32, PubSubClient, ArduinoJson | Firmware kontroler fisik 4 tombol warna dengan debouncing, heartbeat, LWT offline detection, dan LED selebrasi | Siap Flash ke ESP32 |
| [Maamoru/Mamoru-Game-3](https://github.com/Maamoru/Mamoru-Game-3) | ESP32 + Sensor Warna/IR (Planned) | Repository persiapan modul fisik sortir bola warna untuk Gerbong Warna | Direncanakan (*Scaffolded*) |

---

## Catatan Non-Klinis

Mamoru dirancang untuk mendukung bermain aktif terpandu dan pencatatan pola bermain di rumah bersama orang tua/pendamping. Mamoru **bukan** perangkat medis, alat diagnosis klinis, maupun pengganti evaluasi profesional tumbuh kembang anak.
