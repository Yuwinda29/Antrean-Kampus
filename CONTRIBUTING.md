# Panduan Kontribusi Tim – Layanan Antrean Kampus

## Anggota Tim
* **Yuwinda Sari** (`yuwinda1`)
* **Syarifah** (`syarifah1`)
* **Friska** (`friska1`)
* **Rakib** (`rakib1`)

## Strategi Branching
Tim proyek **Layanan Antrean Kampus** menggunakan **GitHub Flow**, dengan branch `main` dijaga agar selalu dalam kondisi stabil.

## Aturan Branch
1. Setiap anggota (**Yuwinda**, **Syarifah**, **Friska**, dan **Rakib**) bekerja di branch masing-masing.
2. Format nama branch: `tipe/deskripsi`, contoh:
   * `docs/profil-yuwinda1`
   * `docs/catatan-syarifah1`
   * `feat/antrean-friska1`
   * `fix/validasi-rakib1`
3. Jangan mengubah atau melakukan `push` ke branch `main` secara langsung.

## Konvensi Commit
Gunakan format `tipe: deskripsi` atau `tipe(lingkup): deskripsi`:
* Contoh: `docs: tambah profil yuwinda1 pada catatan tim`
* Contoh: `docs(anggota): lengkapi profil syarifah1, friska1, dan rakib1`
* Contoh: `feat(app): tambah fitur ambil nomor antrean kampus`

## Aturan Kolaborasi
1. Setiap anggota menggunakan akun GitHub dan SSH key masing-masing.
2. Perubahan ke `main` wajib melalui **Pull Request (PR)** dengan minimal **satu persetujuan (approval)** dari anggota tim lain sebelum di-merge.
3. Dilarang menyimpan password, token, file `.env`, dan private key (`id_ed25519`, `.pem`, `.key`) di dalam repository.
