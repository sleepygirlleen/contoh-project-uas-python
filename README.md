# contoh-project-uas-python

## Deskripsi Proses Bisnis

Sistem ini dapat digunakan oleh dosen maupun admin dalam mencatat nilai mahasiswa untuk satu mata kuliah. Untuk mendapatkan nilai akhir, input yang perlu dilakukan diantaranya:

1. Dua nilai tugas, yang dirata-ratakan (Bobot 20%)
2. Nilai UTS, dan (Bobot 30%)
3. Nilai UAS (Bobot 50%)

Kemudian, setelah dilakukan penginputan sistem dapat menghitung nilai akhir secara otomatis berdasarkan total nilai menggunakan *conditional statement* dengan ketentuan sebagai berikut:

1. Jika total nilai mahasiswa lebih besar atau sama dengan 80 maka nilai akhir dari mahasiswa nya "A".
2. Jika total nilai mahasiswa lebih besar atau sama dengan 70 maka nilai akhir dari mahasiswa nya "B"
3. Jika total nilai mahasiswa lebih besar atau sama dengan 60 maka nilai akhir dari mahasiswa nya "C"
4. Jika total nilai mahasiswa lebih besar atau sama dengan 50 maka nilai akhir mahasiswa nya "D"
5. Jika total nilai tidak memenuhi beberapa ketentuan diatas maka nilai akhir mahasiswa nya "E"

Sistem menampilkan 5 pilihan menu diantaranya ada:

1. **Input Data Mahasiswa**: Sistem menanyakan jumlah mahasiswa yang ingin diinput. Jumlah harus berupa angka dan memenuhi batas minimal agar total data mencapai 5 (tidak ada batas maksimal). Setelah itu, sistem meminta data tiap mahasiswa satu per satu berupa nama, dua nilai tugas, nilai UTS, dan nilai UAS. Untuk setiap mahasiswa, sistem langsung menghitung total nilai dan grade, menyimpannya ke file JSON, lalu menampilkan hasil penilaian.
2. **Edit Nilai Mahasiswa**: Mengubah nilai mahasiswa yang sudah diinput. Pengguna memilih nomor mahasiswa dari rekap, lalu memilih nilai yang ingin diubah (nilai tugas, UTS, UAS, atau semua nilai). Nilai yang tidak dipilih tetap memakai nilai lama. Nama mahasiswa tidak dapat diubah. Total nilai dan grade dihitung ulang otomatis, lalu perubahan disimpan ke file JSON.
3. **Hapus Data Mahasiswa**: Sistem menampilkan 2 pilihan penghapusan:
   - Hapus salah satu data mahasiswa: pengguna memilih nomor mahasiswa dari rekap, lalu data tersebut dihapus.
   - Hapus semua data mahasiswa (Clear All): sistem meminta konfirmasi terlebih dahulu (jawab "y" atau "ya" untuk melanjutkan). Jika dibatalkan, tidak ada data yang dihapus.

   Setiap penghapusan langsung disimpan ke file JSON. Jika setelah penghapusan data kurang dari 5, pada input berikutnya sistem meminta pengguna menambah data hingga total kembali mencapai 5.
4. **Tampilkan Rekap Nilai**: Menampilkan daftar bernomor berisi nama, total nilai, dan grade seluruh mahasiswa yang sudah diinput.
5. **Keluar**: Mengakhiri program. Data tetap tersimpan di file JSON dan dimuat kembali otomatis saat program dijalankan lagi.

## Alur Proses Bisnis

### 1. Pencatatan Nilai Mahasiswa

1. Dosen memilih aktivitas input data.
2. Sistem menanyakan jumlah mahasiswa yang akan diinput.
3. Dosen memasukkan jumlah. Sistem memeriksa bahwa jumlah berupa angka dan memenuhi batas minimal. Jika tidak, dosen diminta mengulang.
4. Untuk setiap mahasiswa, dosen memasukkan nama, dua nilai tugas, nilai UTS, dan nilai UAS. Sistem memeriksa setiap input dan meminta pengulangan jika tidak valid.
5. Sistem menghitung rata-rata tugas, total nilai, dan grade.
6. Sistem menyimpan data dan menampilkan hasil penilaian mahasiswa tersebut.
7. Langkah 4 sampai 6 diulang sampai seluruh mahasiswa sesuai jumlah yang dimasukkan selesai dicatat.

### 2. Perubahan Nilai Mahasiswa

1. Dosen memilih aktivitas edit nilai.
2. Sistem menampilkan rekap mahasiswa.
3. Dosen memilih nomor mahasiswa.
4. Dosen memilih nilai yang diubah: nilai tugas, UTS, UAS, atau semua nilai.
5. Dosen memasukkan nilai baru. Nilai yang tidak dipilih tetap memakai nilai lama.
6. Sistem menghitung ulang total nilai dan grade, lalu menyimpan perubahan.

### 3. Penghapusan Data Mahasiswa

1. Dosen memilih aktivitas hapus data.
2. Dosen memilih jenis penghapusan:
   - Hapus satu mahasiswa: dosen memilih nomor dari rekap, lalu sistem menghapus data tersebut.
   - Hapus semua data: sistem meminta konfirmasi. Jika dosen menyetujui, seluruh data dihapus. Jika tidak, penghapusan dibatalkan.
3. Sistem menyimpan kondisi data terbaru.
4. Jika data setelah penghapusan kurang dari 5, penambahan berikutnya diminta hingga total kembali mencapai 5.

### 4. Melihat Rekap Nilai

1. Dosen memilih aktivitas tampilkan rekap.
2. Sistem menampilkan daftar bernomor berisi nama, total nilai, dan grade seluruh mahasiswa.

### 5. Mengakhiri Program

1. Dosen memilih keluar.
2. Sistem menghentikan program. Data tetap tersimpan dan dimuat kembali otomatis saat program dijalankan lagi.

## Penanganan Kesalahan

1. Jika memilih menu di luar angka 1-5, sistem menampilkan pesan "Pilihan tidak valid. Masukkan angka 1-5." lalu menampilkan menu kembali.
2. Jika jumlah mahasiswa yang diinput bukan angka, sistem menampilkan pesan "Input harus berupa angka! Silakan masukkan kembali." dan meminta input diulang.
3. Jika jumlah mahasiswa yang diinput kurang dari batas minimal, sistem menampilkan pesan "Jumlah minimal ... mahasiswa! Silakan masukkan kembali." dan meminta input diulang.
4. Jika nama kosong, sistem menampilkan pesan "Nama tidak boleh kosong! Silakan masukkan kembali."
5. Jika nama mengandung angka atau simbol, sistem menampilkan pesan "Nama hanya boleh berisi huruf dan spasi! Silakan masukkan kembali."
6. Jika nilai tugas, UTS, atau UAS bukan angka, sistem menampilkan pesan "Input harus berupa angka! Silakan masukkan kembali." dan meminta input diulang sampai valid.
7. Jika nomor mahasiswa yang dipilih saat edit atau hapus di luar rentang, sistem menampilkan pesan "Nomor mahasiswa tidak valid."
8. Jika nomor mahasiswa saat edit atau hapus bukan angka, sistem menampilkan pesan kesalahan dan kembali ke menu utama.
9. Jika pilihan opsi edit bukan 1-4, sistem menampilkan pesan "Pilihan tidak valid. Edit dibatalkan." dan data tidak berubah.
10. Jika pilihan jenis penghapusan bukan 1 atau 2, sistem menampilkan pesan "Pilihan tidak valid."
11. Jika data masih kosong saat memilih edit, hapus, atau rekap, sistem memberi pemberitahuan agar pengguna menginput data mahasiswa terlebih dahulu.
12. Jika file JSON gagal dibaca atau ditulis, sistem menampilkan pesan kesalahan ("Gagal memuat data lama" atau "Gagal menyimpan data ke file") dan program tetap berjalan. Jika gagal dibaca, program dimulai dengan data kosong.
