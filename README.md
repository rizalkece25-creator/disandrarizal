# Undangan Pernikahan - Vercel

Halaman statis di Vercel. Isi undangan dan ucapan/RSVP disimpan di Google Sheets lewat Google Apps Script.

## 1. Apps Script (backend)
1. Buka project Apps Script yang dipakai `apiUrl` sekarang di https://script.google.com.
2. Ganti isi `Code.gs` dengan `apps-script/Code.gs`, lalu cek `SPREADSHEET_ID`.
3. Pilih fungsi `setupSheet`, klik **Run**, izinkan akses. Tab yang sudah ada tidak ditimpa.
4. Cek isi tab Pengaturan, Acara, Ayat, Galeri, dan Rekening.
5. Deploy > Manage deployments > Edit > Version: **New version** > Deploy.
   Execute as: **Me**, Who has access: **Anyone**. URL tetap sama.

Jika memakai project baru: Deploy > New deployment > Web app, lalu salin URL `/exec` ke `config.js`.

## 2. Vercel (frontend)
- GitHub: upload isi folder ini ke repo, lalu Vercel > Add New Project > Import. Framework: **Other**, tanpa build command.
- CLI: `npm i -g vercel`, lalu `vercel --prod` di folder ini.

## Mengubah data
Edit di Spreadsheet, lalu muat ulang halaman. Tidak perlu deploy ulang.
Pratinjau saat link dibagikan (judul dan foto di WhatsApp) diatur di `<head>` pada `index.html`.

## Link tamu
`https://domain-kamu.vercel.app/?to=Nama+Tamu`
