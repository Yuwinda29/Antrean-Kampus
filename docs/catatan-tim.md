cat << 'EOF' > docs/catatan-tim.md
# Catatan Pembagian Peran Tim — Layanan Antrean Kampus

Dokumen ini mencatat pembagian peran dan tanggung jawab setiap anggota tim selama pengembangan proyek **Layanan Antrean Kampus**.

## Rincian Pembagian Peran

1. **Syarifah — Project Lead & Repository Maintainer**
   - Mengoordinasikan pembagian tugas, jadwal pengerjaan, dan progres tim.
   - Mengelola struktur repositori utama, meninjau (*review*) Pull Request, dan menjaga stabilitas branch `main`.

2. **Friska — Backend Developer**
   - Merancang alur logika antrean, struktur data, dan layanan sisi server di dalam folder `app/`.
   - Memastikan proses pengambilan, pemanggilan, dan pembaruan status nomor antrean berjalan akurat.

3. **Yuwinda — Frontend Developer**
   - Merancang antarmuka pengguna (halaman ambil antrean, tampilan monitor antrean, dan dashboard petugas) di dalam folder `app/`.
   - Memastikan tampilan responsif dan mudah digunakan oleh mahasiswa maupun petugas layanan.

4. **Rakib — Dokumentasi & Quality Assurance (QA)**
   - Menyusun dan memperbarui dokumentasi teknis maupun panduan penggunaan di dalam folder `docs/` dan `README.md`.
   - Melakukan pengujian alur aplikasi untuk memastikan tidak ada fitur yang bermasalah sebelum digabung ke branch utama.
EOF
