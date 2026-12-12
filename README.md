<div align="center">

# Halo, saya KangJiho

**Membangun alat kecil yang berguna: dari reverse engineering game sampai pendamping AI di desktop.**

![GitHub](https://img.shields.io/badge/GitHub-JihoStarting-181717?logo=github)
![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?logo=electron&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Windows](https://img.shields.io/badge/Windows%20%2B%20WSL2-0078D6?logo=windows&logoColor=white)

</div>

---

## Main game: Sehari Jadi KangJiho

Game teks mini tentang satu hari dalam hidup saya. Semua pilihan ada di GitHub ini, tinggal klik.

**[▶ Mulai main](https://github.com/JihoStarting/JihoStarting/blob/main/game/01-bangun.md)**

Ada 6 ending, satu di antaranya rahasia. Bisa nggak kamu temukan semuanya?

---

## Tentang saya

Proyek saya biasanya berawal dari rasa penasaran, lalu dirapikan sampai layak dipakai orang lain. Beberapa yang paling saya banggakan: pendamping AI yang hidup di desktop, toolchain untuk menerjemahkan game PSP, dan perangkat IoT untuk memantau tanaman.

- Sedang mengerjakan: **Iris**, pendamping AI desktop
- Tersendat: **Iris Zenfone**, versi Iris di perangkat Android (HP-nya kecemplung di laut dan rusak, jadi belum bisa dijalankan lagi)
- Aktif dikembangkan: **Haganai Patch Tools**, toolchain patch teks Inggris untuk game PSP
- Suka: reverse engineering, otomasi, dan dokumentasi yang rapi

## Proyek unggulan

| Proyek | Deskripsi | Teknologi |
|---|---|---|
| [**iris-desktop-companion**](https://github.com/JihoStarting/iris-desktop-companion) | Pendamping AI berbentuk avatar VRM yang tampil sebagai overlay di desktop. Bicara dengan suara VOICEVOX, mengenali suara, menerjemahkan teks di layar (OCR Jepang dan Inggris), membedah file secara statis lewat `/rea`, membuat PDF atau Word dari foto, menyediakan widget HUD (cuaca, agenda, lagu), dan menjalankan tugas di PC lewat Hermes Agent dengan konfirmasi untuk tugas yang berisiko. Dilengkapi peluncur satu klik. | Electron, FastAPI, Python, JavaScript, C#, VRM, Docker |
| [**haganai-patch-tools**](https://github.com/JihoStarting/haganai-patch-tools) | Toolchain reverse engineering untuk menyuntikkan teks dan UI bahasa Inggris ke *Boku wa Tomodachi ga Sukunai Portable* (PSP). Parser container GPDA, rebuilder seekmap, dan patcher EBOOT. | Python |
| [**iris-zenfone**](https://github.com/JihoStarting/iris-zenfone) | Mengubah ASUS Zenfone Max Pro M1 menjadi perangkat khusus Iris: avatar dan chat di HP, sementara server dan LLM berjalan di PC. Fase 0 dan 1 sudah lulus. **Status: tersendat dan belum bisa dijalankan lagi**, karena HP uji rusak kecemplung di laut. | Android, Python, JavaScript |
| [**bayam-iot**](https://github.com/JihoStarting/bayam-iot) | Sistem monitoring tanaman bayam berbasis IoT. ESP32 membaca suhu, kelembapan udara, dan kondisi cahaya, menampilkannya di layar OLED, dan mengirim laporan ke Telegram Bot. Proyek kelompok untuk UAS Pengantar IoT. | C++, ESP32, PlatformIO, Telegram Bot API |

## Teknologi

- **Bahasa:** Python, JavaScript, C#, C++, PowerShell, Dart
- **Framework dan layanan:** Electron, FastAPI, Flutter, Hermes Agent, VOICEVOX, Docker
- **Hardware dan IoT:** ESP32, sensor DHT11, OLED SSD1306, Telegram Bot API
- **Alat:** Git, Node.js, PlatformIO, WSL2, PPSSPP, HxD, QuickBMS
- **Platform kerja:** Windows dengan WSL2

## Pencapaian terbaru

- **Haganai Patch Tools:** 93,1% instruksi terjemahan (21.128 dari 22.693) berhasil diinjeksi ke game, lengkap dengan kotak teks 3 baris lewat patch EBOOT. Dikerjakan sejak 7 Agustus 2026 dan masih disempurnakan (menu judul Inggris, perbaikan teks yang meluap dari kotak).
- **Iris:** overlay desktop dengan avatar VRM, suara, terjemah layar, alat dokumen, widget HUD, dan integrasi agen, dikembangkan sejak 28 Oktober 2026 dan dipublikasikan di GitHub pada 5 November 2026. Per 12 Desember 2026 kodenya sudah mencapai iterasi v237.
- **Iris Zenfone:** Fase 0 dan 1 lulus (20 November 2026), repo publik sudah di GitHub. Pengembangan tersendat dan proyek belum bisa dijalankan lagi karena HP ujinya rusak.

---

<div align="center">

Terima kasih sudah mampir. Kalau ada proyek yang menarik, silakan buka issue.

</div>
