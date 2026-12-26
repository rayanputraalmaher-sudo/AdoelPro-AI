# @doelPro Studio v4.0 — TNI Edition

Dibangun ulang dari awal dengan tema **seragam TNI (Hijau Zaitun Gelap, Loreng Taktis Halus & Emas Lencana)**, **tanpa Service Worker cache** sehingga setiap perubahan di GitHub **langsung tampil otomatis** tanpa pernah install ulang APK.

## Fitur Utama v4.0
- **Live Auto-Update APK**: Install `app-debug.apk` cukup 1 kali saja.
- **Opsional AI Gemini Sungguhan**: Tekan tombol **AI Engine** di pojok kanan atas untuk memasukkan Gemini API Key (gratis dari Google AI Studio). Dengan API Key aktif, dokumen PDF/DOCX/JPG Anda benar-benar ditulis ulang dan dirapikan oleh AI setara editor profesional.
- **Ekstraksi Dokumen Asli**: PDF.js, Mammoth.js (.docx), dan OCR Tesseract.js (.jpg/.png).
- **Pedoman Makalah SLI-2023 (Badan Bahasa)** & **KBBI VI**.
- **Generator Proposal & RAB Interaktif** + Grafik + Ekspor Word, PDF & PPT.

## Cara Pakai di Repo GitHub Baru
1. Buat repository **Public** baru di GitHub (misal: `doelpro-v4`).
2. Upload seluruh isi ZIP ini ke branch `main`.
3. Buka **Settings → Pages → Build and deployment → Source: GitHub Actions**.
4. Tunggu `Deploy @doelPro Studio ke GitHub Pages` hijau.
5. Buka tab **Actions → Build APK @doelPro Studio**, jalankan & unduh **`doelPro-Studio-APK`** sekali saja.
