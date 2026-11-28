# Menteri Cafe POS — GitHub Pages PWA

PWA shell responsif untuk membuka aplikasi Menteri Cafe yang backend-nya tetap berjalan di Google Apps Script.

## URL aplikasi (Google Apps Script)

`https://script.google.com/macros/s/AKfycby05d26XpqHga8TSMOjJg6rdtsx80Ioq2YMgjRyxmfSFnQro6HlBp5l1l4729KPJN1y/exec`

## Isi repository

- `index.html` — shell web responsif; menampilkan aplikasi GAS dalam iframe dan menyediakan tautan buka langsung.
- `manifest.webmanifest` — metadata instalasi PWA.
- `sw.js` — service worker untuk cache shell statis saja.
- `icons/` — ikon PWA 192 dan 512 piksel.
- `Index_GAS_REFERENCE.html` — salinan frontend Google Apps Script sebagai referensi; bukan entrypoint GitHub Pages.

## Deploy ke GitHub Pages

1. Buat repository GitHub, misalnya `menteri-cafe-pos`.
2. Upload seluruh isi folder ini ke root repository (pastikan `index.html` berada di root).
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main`, folder `/ (root)`, lalu **Save**.
6. Tunggu proses publikasi. URL biasanya berbentuk `https://USERNAME.github.io/menteri-cafe-pos/`.
7. Buka URL GitHub Pages melalui HTTPS untuk menguji PWA.

## Instalasi di perangkat

- **Android (Chrome):** buka URL GitHub Pages → menu ⋮ → Install app / Add to Home screen.
- **iPhone/iPad (Safari):** buka URL → Share → Add to Home Screen.
- **Windows/macOS/Linux (Chrome/Edge):** buka URL → ikon Install di address bar atau menu browser → Install.
- **Tablet:** prosedurnya sama dengan perangkat Android atau iPad.

## Responsif

Shell menggunakan viewport dinamis, safe-area inset, header adaptif, dan iframe dengan lebar/tinggi 100%. Antarmuka aplikasi di dalam iframe tetap mengikuti desain dan CSS dari Google Apps Script.

## Batasan teknis penting

1. GitHub Pages hanya meng-host shell PWA. Fungsi POS, login, transaksi, database, QR, reservasi, payroll, dan seluruh `google.script.run` tetap dijalankan oleh deployment Google Apps Script.
2. Beberapa deployment Google Apps Script dapat menolak ditampilkan di iframe karena kebijakan keamanan (`X-Frame-Options`/CSP). Jika terjadi, gunakan tombol **Buka aplikasi** untuk membuka URL GAS langsung. PWA tetap dapat dipasang, tetapi aplikasi akan berjalan di tab/jendela Google Apps Script.
3. Service worker sengaja **tidak** menyimpan respons Google Apps Script, API, login, atau data transaksi. Ini untuk menghindari cache data sensitif dan mencegah aplikasi menampilkan data transaksi lama. PWA ini bukan mode offline POS.
4. Jangan mengubah URL GAS kecuali deployment aplikasi memang diperbarui. Untuk versi backend/frontend terbaru, perbarui deployment Google Apps Script sesuai prosedur Apps Script.
5. `Index_GAS_REFERENCE.html` disimpan sebagai referensi. Jangan menggantinya dengan `index.html` shell GitHub Pages; keduanya memiliki fungsi berbeda.

## Uji sebelum digunakan operasional

- Uji login dari Android, iPhone/iPad, tablet Android, dan desktop.
- Uji tombol buka langsung jika iframe ditolak.
- Uji transaksi, cetak nota, QR order, reservasi, dan logout pada URL GAS.
- Pastikan domain GAS tetap menggunakan HTTPS.
