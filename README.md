# contoh-project-uas-python

# **Deskripsi Proses Bisnis:**
Sistem ini dapat digunakan oleh dosen maupun admin dalam mencatat nilai mahasiswa untuk satu mata kuliah. Untuk mendapatkan nilai akhir, input yang perlu dilakukan diantaranya:
1. Dua nilai tugas (Bobot 20%)
2. Nilai UTS, dan (Bobot 30%)
3. Nilai UAS (Bobot 50%)

Kemudian, setelah dilakukan penginputan sistem dapat menghitung nilai akhir secara otomatis berdasarkan total nilai menggunakan *conditional statement* dengan ketentuan sebagai berikut:
1. Jika total nilai mahasiswa lebih besar atau sama dengan 80 maka nilai akhir dari mahasiswa nya "A".
2. Jika total nilai mahasiswa lebih besar atau sama dengan 70 maka nilai akhir dari mahasiswa nya "B"
3. Jika total nilai mahasiswa lebih besar atau sama dengan 60 maka nilai akhir dari mahasiswa nya "C"
4. Jika total nilai mahasiswa lebih besar atau sama dengan 50 maka nilai akhir mahasiswa nya "D"
5. Jika total nilai tidak memenuhi beberapa ketentuan diatas maka nilai akhir mahasiswa nya "E"

Sistem menampilkan 5 pilihan menu diantaranya ada:
1. Input Data Mahasiswa: Menambahkan data mahasiswa berupa nama, dua nilai tugas, nilai UTS, dan nilai UAS. Sistem langsung menghitung total nilai dan grade, lalu menampilkan hasil penilaian. Jumlah mahasiswa maksimal 5. Setelah satu mahasiswa selesai diinput, sistem menanyakan apakah ingin lanjut ke mahasiswa berikutnya (jawab "y" atau "ya" untuk lanjut).
2. Edit Nilai Mahasiswa: Mengubah nilai mahasiswa yang sudah diinput. Pengguna memilih nomor mahasiswa dari rekap, lalu memasukkan ulang nilai tugas, UTS, dan UAS. Nama mahasiswa tidak dapat diubah. Total nilai dan grade dihitung ulang otomatis.
3. Hapus Data Mahasiswa: Menghapus data mahasiswa berdasarkan nomor yang dipilih dari rekap. Setelah dihapus, slot yang kosong dapat diisi kembali lewat menu Input Data Mahasiswa.
4. Tamplkan Rekap Nilai: Menampilkan daftar bernomor berisi nama, total nilai, dan grade seluruh mahasiswa yang sudah diinput.
5. Keluar: Menampilkan daftar bernomor berisi nama, total nilai, dan grade seluruh mahasiswa yang sudah diinput.
