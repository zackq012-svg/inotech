# Inotech Adhesives — Website Latihan Deploy

Website latihan sederhana (satu file `index.html`) untuk praktik deploy:
komputer lokal → GitHub → Vercel → domain `inotech-adhesives.com` (Rumahweb).
Halaman ini sengaja diberi `noindex` karena masih tahap belajar, belum
company profile resmi.

- Repo GitHub: https://github.com/zackq012-svg/inotech
- Domain: inotech-adhesives.com (Rumahweb, kedaluwarsa 30 Desember 2027)
- Hosting: Vercel Hobby (login dengan GitHub yang sama)

## Alur kerja (yang sedang dipelajari)

1. Ubah file di folder ini (`C:\project\inotech`) di komputer.
2. Simpan perubahan ke Git: `git add .` lalu
   `git commit -m "jelaskan perubahan"`.
3. Kirim ke GitHub: `git push`.
4. Vercel otomatis men-deploy ulang dari GitHub, website berubah sendiri
   tanpa upload manual.

## Setup pertama kali (sekali saja)

Git harus terpasang di komputer. Di folder ini jalankan:

```powershell
git init
git branch -M main
git remote add origin https://github.com/zackq012-svg/inotech.git
git add .
git commit -m "Website latihan pertama"
git push -u origin main
```

Saat `git push` pertama, browser akan membuka login GitHub untuk izin.
Itu normal; kata sandi GitHub tidak diketik di terminal.

Lalu di Vercel: **Add New → Project → Import** repo `inotech`.
Framework preset biarkan **Other**, tidak perlu build command.
Setelah deploy, cek alamat sementara `*.vercel.app`.

## Menghubungkan domain

1. Di project Vercel: **Settings → Domains → Add Existing**, masukkan
   `inotech-adhesives.com`, terima saran menambahkan `www` juga.
   Jadikan `www.inotech-adhesives.com` alamat utama.
2. Catat record DNS yang ditampilkan Vercel (nilainya spesifik per project):
   A record untuk domain utama (`@`) dan CNAME untuk `www`.
3. Di Rumahweb Clientzone → Domain → `inotech-adhesives.com` → Pengaturan →
   **Manajemen DNS** → klik **DAFTAR** (gratis). Nameserver tidak diganti.
4. Tambahkan A record dan CNAME persis seperti dari Vercel. Jika ada record
   bawaan untuk `@`/`www` yang bertabrakan, ganti/hapus record bawaan itu.
5. Kembali ke Vercel dan verifikasi. Tunggu propagasi DNS, SSL otomatis.
6. Tes `https://inotech-adhesives.com` dan
   `https://www.inotech-adhesives.com`.

## Catatan

- Domain tetap di Rumahweb; GitHub menyimpan kode; Vercel meng-hosting.
- Jangan pernah commit kata sandi/API key ke GitHub. Kunci rahasia nanti
  disimpan sebagai Environment Variables di Vercel.
- Paket Hobby untuk belajar/personal. Jika nanti website resmi dipakai
  untuk usaha, nilai lagi Vercel Pro vs hosting gratis lain.
- Perpanjang otomatis domain masih mati; ingat kedaluwarsa 30 Des 2027.
