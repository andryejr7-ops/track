# CPNS Opportunity Tracker 2026

## Publikasikan dengan GitHub Pages
1. Login ke GitHub dan buat repository baru bernama `cpns-opportunity-tracker`.
2. Pilih Public (atau Private jika paket dan pengaturan Pages akun mendukungnya), lalu Create repository.
3. Klik **Add file → Upload files**.
4. Upload `index.html` dari folder ini, lalu **Commit changes**.
5. Buka **Settings → Pages**.
6. Pada **Build and deployment**, pilih **Deploy from a branch**.
7. Pilih branch `main`, folder `/ (root)`, lalu **Save**.
8. Tunggu proses deployment. URL biasanya `https://USERNAME.github.io/cpns-opportunity-tracker/`.

## Catatan pembaruan
- File ini adalah dashboard statis; tidak otomatis mengambil data dari BKN atau kementerian.
- Entri yang ditambahkan melalui formulir tersimpan di localStorage browser/perangkat tersebut, bukan tersimpan ke GitHub dan tidak tersinkron lintas perangkat.
- Untuk memperbarui semua pengunjung, edit data pada `initial` di `index.html`, upload versi baru ke repository, lalu commit.
- Ekspor CSV sebagai cadangan data lokal.
- Status awal sebagian formasi adalah catatan sementara dari diskusi dan harus diverifikasi pada pengumuman/lampiran resmi. Kuota bertanda * perlu dicek ulang.
