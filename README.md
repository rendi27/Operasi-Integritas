# Operasi Integritas — Arcade 2.5D (Starter v3)

Game browser bertema investigasi antikorupsi dengan seluruh karakter dan kasus fiktif.

## Isi project
- `index.html` — struktur halaman, menu, HUD, slot sponsor.
- `style.css` — UI responsif dan ilustrasi CSS.
- `game.js` — game loop Canvas, joystick, keyboard, puzzle, pengejaran, progres.
- `ads.js` — konfigurasi placeholder monetisasi (belum ada iklan live).

## Menjalankan
Buka `index.html` di browser modern. Untuk pengujian lokal yang lebih stabil, jalankan static server:
```bash
python -m http.server 8000
```
Lalu buka `http://localhost:8000`.

## Kontrol
- Desktop: WASD / tombol panah untuk bergerak, Space untuk interaksi.
- Mobile: joystick kiri, tombol HINDAR dan INTERAKSI.
- Kumpulkan 3 bukti, jawab puzzle, dekati target, lalu selesaikan prosedur penangkapan.

## GitHub Pages
1. Upload isi folder ini ke repository.
2. Buka Settings → Pages.
3. Pilih Deploy from a branch → `main` → `/ (root)`.
4. Simpan dan tunggu deployment.

## Monetisasi — penting
Slot `AREA IKLAN` hanyalah placeholder visual, bukan iklan aktif. Jangan mengisi ID iklan secara asal.
- Google AdSense memerlukan konten orisinal, navigasi yang jelas, kepatuhan kebijakan, dan persetujuan situs.
- Jauhkan iklan dari joystick, tombol aksi, menu, dan area game agar tidak memicu klik tidak sengaja.
- Jangan meminta pemain mengklik iklan atau memberi reward karena klik iklan.
- Pertimbangkan domain sendiri dan hosting yang mengizinkan model monetisasi yang direncanakan. GitHub Pages ditujukan terutama untuk showcase proyek; ketentuan GitHub membatasi penggunaan sebagai hosting gratis untuk situs yang terutama menjalankan bisnis.
- Alternatif awal: sponsor langsung dengan banner berlabel “Sponsor”, setelah ada kesepakatan tertulis.

## Catatan versi
Ini adalah starter prototype. Visual karakter dan kota masih dibuat secara prosedural di Canvas/CSS, bukan sprite art final. Audio memakai Web Audio sederhana dan tidak memerlukan file musik eksternal.
