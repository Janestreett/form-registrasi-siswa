# form-registrasi-siswa
# Form Registrasi Siswa — Tugas 2

File: `form-pendaftaran.html`

## Apa isinya

Form registrasi siswa satu halaman, bertema hitam-emas elegan (senada dengan
website sebelumnya), berisi elemen sesuai instruksi tugas:

| Elemen    | Tipe input             | Keterangan                                    |
|-----------|-------------------------|------------------------------------------------|
| Nama      | `text`                  | Input teks biasa                                |
| Password  | `password`               | Karakter disembunyikan otomatis oleh browser    |
| Gender    | `radio`                  | Laki-laki / Perempuan                           |
| Hobi      | `checkbox` (multiple)   | Membaca, Olahraga, Investasi & Saham, Desain, Programming, Musik |
| Kelas     | `select` (dropdown)      | X PPLG, XI RPL, XII PPLG, XII RPL                |
| Alamat    | `textarea`                | Kotak teks multi-baris                          |
| Tombol submit | `button type="submit"` | Label "Daftar"                                |

## Cara kerja

Form ini **tidak terhubung ke server/database mana pun**. Saat tombol
"Daftar" ditekan, JavaScript di bagian bawah file (`<script>`) mengambil
nilai-nilai yang diisi lalu menampilkannya sebagai "Ringkasan Pendaftaran"
di bawah form — semuanya berjalan di browser, tidak ada data yang terkirim
ke mana pun. Password ditampilkan sebagai titik-titik (bukan teks asli) di
ringkasan, supaya tidak bocor ke layar meski cuma demo lokal. Ini cukup
untuk keperluan latihan/tugas sekolah.

## Cara pakai

1. Buka `form-pendaftaran.html` dengan double-click, atau seret ke jendela
   browser (Chrome/Firefox/Edge).
2. Isi semua field, lalu tekan **Daftar**.
3. Ringkasan data yang diisi akan muncul di bawah form.
4. Screenshot hasilnya untuk dikumpulkan sesuai instruksi tugas.

## Kalau mau ubah pilihan

- **Hobi**: tambah/hapus baris `<label class="option-item"><input type="checkbox" ...>`
  di dalam `<fieldset>` bagian "Hobi".
- **Kelas**: tambah/hapus `<option value="...">...</option>` di dalam `<select id="kelas">`.
- **Warna**: semua warna diatur lewat variabel CSS di bagian atas file
  (`--bg`, `--gold`, `--text`, dst.) di dalam tag `<style>`.
