**Tabel 4.6 Kebutuhan Tugas Pertemuan 4**

| ID      | Kebutuhan tugas                                                                         |
| ------- | --------------------------------------------------------------------------------------- |
| SIA-R07 | Mahasiswa dan Dosen, sebagai Civitas Akademika, dapat melihat kalender akademik.        |
| SIA-R08 | Dosen dapat menginput nilai mata kuliah yang diampunya.                                 |
| SIA-R09 | Mahasiswa dapat melihat KHS untuk semester yang nilainya sudah dipublikasikan.          |
| SIA-R10 | Admin Akademik dapat mengelola data mahasiswa.                                          |
| SIA-R11 | Pengelolaan data mahasiswa terdiri dari tiga bentuk khusus: tambah, ubah, dan hapus data mahasiswa.|
| SIA-R12 | Model menunjukkan collaboration yang merealisasikan Input Nilai Mata Kuliah dan Lihat KHS.|


Batas dan asumsi 
• Kode kebutuhan dimulai dari SIA-R07 agar SIA-R01 dan SIA-R02 
(Pertemuan 2) serta SIA-R03 sampai SIA-R06 (Pertemuan 3) tetap 
mempunyai identitas berbeda. 
• Pengguna telah terautentikasi dan memiliki hak akses sesuai peran. 
• Kalender akademik pada tugas ini adalah agenda resmi institusi (awal 
semester, batas KRS, masa ujian, dan sejenisnya); jangan 
menyamakannya dengan jadwal kuliah pada Pertemuan 2. 
• Nilai hanya dapat diinput oleh dosen pengampu mata kuliah tersebut. Nilai 
yang diinput belum terpublikasi sebelum dinyatakan resmi oleh ketentuan 
tugas ini: KHS hanya menampilkan nilai yang sudah dipublikasikan. 
• Hapus Data Mahasiswa hanya untuk mahasiswa yang tidak memiliki data 
akademik aktif. Ketentuan ini fiktif untuk latihan. 
• Pengajuan KRS tetap digambar sebagai bagian diagram kumulatif dari 
Pertemuan 3. Pembayaran dan perancangan basis data berada di luar 
tugas ini.


Hasil Uji Konsistensi
Situasi A: Mahasiswa melihat kalender akademik tanpa garis asosiasi langsung dari Mahasiswa.
Mahasiswa tetap dapat melihat kalender akademik karena aktor Mahasiswa merupakan aktor khusus dari Civitas Akademika. Melalui hubungan generalization, Mahasiswa mewarisi fungsi yang dimiliki oleh aktor umum Civitas Akademika, termasuk fungsi Lihat Kalender Akademik (SIA-UC07). Oleh karena itu, asosiasi langsung dari Mahasiswa ke use case tersebut tidak diperlukan.

Situasi B: Dosen yang bukan pengampu mencoba menginput nilai.
Sistem harus menolak akses atau proses input nilai karena salah satu prasyarat SIA-UC08 adalah dosen harus menjadi pengampu mata kuliah yang akan diinput nilainya. Nilai tidak boleh disimpan apabila dosen tidak memiliki hak untuk mengelola nilai mata kuliah tersebut.

Situasi C: Admin Akademik menghapus data mahasiswa yang masih memiliki data akademik aktif.
Sistem harus menolak proses penghapusan data mahasiswa apabila mahasiswa masih memiliki data akademik aktif. Hal ini sesuai dengan ketentuan SIA-UC13 yang mensyaratkan bahwa tidak boleh terdapat data akademik aktif sebelum penghapusan dilakukan. Data mahasiswa tetap tersimpan di dalam sistem.