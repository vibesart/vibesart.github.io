# ModWAWeb: Catatan Fitur

Versi 1.1.7 · Ekstensi WhatsApp Web untuk Brave, Chrome, dan browser berbasis Chromium lainnya (versi 111 ke atas).

ModWAWeb menambahkan mode privasi, template pesan bermedia, auto-reply, dan perekam panggilan ke WhatsApp Web. Buka menunya lewat ikon **M** di tepi kanan halaman atau ikon ekstensi di toolbar browser.

**Daftar isi:** [Catatan](#1-catatan-template-pesan) · [Auto-reply](#2-auto-reply) · [Privasi](#3-privasi) · [Tampilan](#4-tampilan) · [Alat](#5-alat) · [Perekam panggilan](#6-perekam-panggilan) · [Variabel pesan](#7-variabel-pesan) · [Pembaruan](#8-pembaruan) · [Data dan privasi](#9-data-dan-privasi) · [Batasan](#10-batasan) · [Memasang](#11-memasang-dan-memperbarui)

---

## 1. Catatan (template pesan)

Simpan pesan yang sering dikirim, lengkap dengan lampirannya.

- **Lampiran:** foto, video, audio, atau berkas apa pun, bisa lebih dari satu, maksimal 32 MB per berkas. Teks menjadi keterangan lampiran pertama.
- **Pratinjau sebelum kirim:** teks bisa diubah dulu, dan penerimanya ditampilkan. Pindah chat saat pratinjau terbuka tidak mengubah penerima.
- **Sisipkan teks:** memasukkan teks ke kotak pesan tanpa mengirimnya. Lampiran hanya ikut lewat tombol **Kirim**.
- **Balasan cepat:** catatan tampil sebagai tombol di atas kotak pesan.
- **Pencarian** berdasarkan judul dan isi.
- **Isian otomatis** seperti `{{nama}}` dan `{{jam}}`. Lihat [Variabel pesan](#7-variabel-pesan).
- **Teks acak:** `{Halo|Hai|Selamat datang}` memilih salah satu setiap kali dipakai.

## 2. Auto-reply

Membalas pesan masuk secara otomatis selama tab WhatsApp Web terbuka. Nyalakan **Auto-reply aktif**, lalu buat aturan. Kalau beberapa aturan cocok, yang dipakai adalah yang **paling atas**.

### Kapan membalas

| Pengaturan | Pilihan |
|---|---|
| Kata kunci | Satu atau beberapa, dipisah koma. `*` berarti semua pesan |
| Cara mencocokkan | Memuat kata kunci, kata utuh, diawali kata kunci, atau sama persis |
| Hari dan jam | Hari tertentu dan rentang jam, termasuk yang melewati tengah malam |

### Siapa yang dibalas

- **Jenis chat:** chat pribadi, grup, atau keduanya.
- **Hanya jika saya disebut** (grup): membalas kalau Anda di-tag dengan @, nama panggilan Anda ditulis, atau pesan Anda dibalas. Tag @semua tidak dihitung.
- **Pengirim:** semua orang, hanya kontak tersimpan, atau hanya nomor yang belum disimpan.
- **Kecuali Nomor:** pengecualian yang mengikuti pilihan Pengirim.

  | Pengirim | Nomor di daftar Kecuali Nomor |
  |---|---|
  | Semua orang | Tidak dibalas |
  | Hanya kontak tersimpan | Tetap dibalas, walaupun belum tersimpan |
  | Hanya nomor yang belum disimpan | Tetap dibalas, walaupun sudah tersimpan |

- **Nomor Tertentu:** hanya membalas nomor di **Batasi Nomor Tertentu**.

Nomor boleh ditulis `0812…` atau `62812…`, dipisah koma atau baris baru.

### Cara membalas

- Isi balasan berupa teks atau **catatan beserta lampirannya**.
- Waktu tunggu acak antara batas minimum dan maksimum.
- **Jeda per chat** supaya orang atau grup yang sama tidak dibalas berulang kali.
- Pilihan menampilkan "sedang mengetik", mengutip pesan pengirim, dan tidak membalas chat yang sedang dibuka.

### Pengaman

- Tidak membalas pesan sendiri, status, saluran, atau pesan yang sudah lebih dari 2 menit.
- Paling banyak 20 balasan per menit, supaya tidak saling membalas tanpa henti dengan bot lain.

### Riwayat balasan

Halaman tersendiri dengan 20 balasan per halaman, termasuk yang gagal beserta alasannya. Bisa dihapus satu per satu atau semuanya. Menyimpan paling banyak 2.000 balasan terakhir.

## 3. Privasi

**Buramkan tampilan.** Arahkan kursor ke baris atau pesannya untuk melihat isinya.

- Nama kontak
- Foto kontak
- Cuplikan pesan terakhir
- Isi percakapan
- Kotak ketik

**Sembunyikan aktivitas**

- Status mengetik
- Status merekam
- Status online
- Tanda sudah dibaca
- Tanda sudah melihat status orang lain
- Tanda sudah memutar pesan suara

**Lainnya**

- **Matikan panggilan web.**
- **Sembunyikan jumlah notifikasi** di judul tab.
- **Tampilkan pesan yang dihapus:** berlaku untuk pesan yang masuk setelah opsi ini aktif dan selama tab terbuka. Media di atas 5 MB tidak ikut disimpan.

## 4. Tampilan

**Tema menu:** Bawaan (hijau, mengikuti terang atau gelapnya WhatsApp), Gelap, Terang, atau Warna sendiri.

**Tombol tambahan**

| Tombol | Kegunaan |
|---|---|
| Balasan cepat dari catatan | Tombol catatan di atas kotak pesan |
| Tombol suka 👍 | Mengirim 👍 dengan sekali klik |
| Sematkan chat | Menyematkan atau melepas chat |
| Tandai dibaca / belum dibaca | Mengubah tanda baca chat |
| Simpan kontak | Menyimpan nomor yang sedang dibuka |
| Info chat | Nomor, nama WhatsApp, dan aktivitas terakhir |
| Terjemahkan pesan | Menerjemahkan pesan masuk ke bahasa Indonesia |
| Perekam panggilan | Lihat [Perekam panggilan](#6-perekam-panggilan) |
| Chat baru tanpa simpan kontak | Tombol di sebelah titik tiga. Pintasan: **Ctrl+Alt+S** |

**Penyesuaian**

- Pemberitahuan saat kontak online, mengetik, atau merekam suara.
- Menahan posisi daftar chat setelah mengirim pesan.
- Gambar latar chat sendiri, maksimal 4 MB.

## 5. Alat

- **Link chat langsung:** membuat link `wa.me` dengan pesan awal, atau langsung membuka chatnya.
- **Ekspor CSV:** semua kontak, orang yang pernah chat, nomor yang belum disimpan, atau anggota grup. Berkasnya bisa dibuka di Excel.
- **Statistik:** jumlah kontak, chat, dan grup.
- **Unduh status (cara lama):** daftar status foto dan video, dengan nama berkas sesuai nama kontak. Cara barunya ada di bawah.
- **Ekspor dan impor:** lihat di bawah.
- **Pembaruan:** memeriksa versi terbaru.
- **Selector WhatsApp:** mengambil daftar selector terbaru dari server, supaya fitur buram tetap bekerja saat tampilan WhatsApp berubah.

### Unduh status dari penampil status

Buka status seseorang, lalu klik menu titik tiga di kanan atas:

- **Unduh:** status yang sedang dilihat.
- **Unduh Semua:** semua status orang itu yang masih tayang.

Nama berkasnya `modwawe-status-nama-nomor-tanggal-jam`, misalnya `modwawe-status-Budi Santoso-6281234567890-20261231-090507.jpg`. Tanggal dan jam adalah waktu status dibuat. Status teks disimpan sebagai `.txt`. Kalau nomornya tidak diberikan WhatsApp, tertulis `tanpa nomor`.

Saat pertama memakai Unduh Semua, browser bisa meminta izin mengunduh banyak berkas. Pilih **Izinkan**.

### Ekspor dan impor

Tiap jenis punya file sendiri, jadi template bisa dibagikan ke tim tanpa membawa pengaturan pribadi.

| File | Isi |
|---|---|
| `modwawe-catatan-….json` | Semua catatan beserta lampirannya |
| `modwawe-auto-reply-….json` | Semua aturan auto-reply, termasuk daftar nomornya |
| `modwawe-pengaturan-….json` | Privasi, tampilan, tema, tombol, dan gambar latar |

**Menyeragamkan template dalam tim**

1. Ketua tim mengekspor catatan dan auto-reply, lalu membagikan kedua file.
2. Anggota mengimpor **catatan dulu**, lalu auto-reply.
3. Kalau ada perubahan, ketua mengekspor lagi dan anggota mengimpor file yang baru.

**Milik pribadi tidak tertimpa**

- Catatan dan aturan buatan sendiri tidak berubah saat mengimpor.
- Template tim yang belum diubah anggota diperbarui, tidak digandakan.
- Template tim yang sudah diubah anggota disimpan sebagai salinan berakhiran "(versi saya)".
- Status aktif aturan, nama panggilan, dan pilihan balasan cepat mengikuti pilihan masing-masing anggota.
- Aturan tim ditaruh di atas aturan pribadi, jadi didahulukan. Urutannya bisa diubah dengan **Naikkan**.
- Template yang dihapus ketua tidak ikut terhapus di anggota.

Impor **pengaturan** berbeda: isinya menggantikan pengaturan yang ada. File auto-reply bisa berisi nomor telepon, jadi bagikan hanya ke orang yang berhak.

## 6. Perekam panggilan

Mati secara bawaan. Nyalakan **Perekam panggilan** di menu **Alat** atau **Tampilan**.

- **Panggilan suara** direkam sebagai audio, **panggilan video** sebagai gambar dan suara.
- Bar rekam muncul sendiri saat ada panggilan, dan rekaman berhenti otomatis saat panggilan selesai.
- Video dipotong pas ke jendela panggilan dan mengikutinya saat digeser. Kalau tidak pas, pakai **Atur area**.
- Mikrofon Anda bisa dimatikan khusus di rekaman.
- Nama berkas memakai nama kontak, jenis panggilan, dan waktu.
- Hasilnya M4A atau MP4. Browser yang tidak mendukungnya menghasilkan WebM.

**Perhatikan**

- Browser meminta izin setiap kali mulai merekam. Aktifkan opsi berbagi audio tab, karena suara lawan bicara diambil dari situ.
- Jangan menutup tab sebelum rekaman dihentikan.
- Mematikan mikrofon di WhatsApp tidak mematikannya di rekaman.
- **Beri tahu lawan bicara bahwa panggilan direkam.** Di banyak tempat, izin mereka diwajibkan.

## 7. Variabel pesan

Berlaku di catatan dan auto-reply. Klik variabelnya untuk menyisipkan, atau arahkan kursor untuk melihat penjelasannya.

| Variabel | Diganti dengan | Contoh |
|---|---|---|
| `{{nama}}` | Nama kontak; kalau belum disimpan, nama WhatsApp, lalu nomornya | Budi Santoso |
| `{{nama_depan}}` | Kata pertama dari namanya | Budi |
| `{{nama_wa}}` | Nama di profil WhatsApp-nya | Budi S. |
| `{{nomor}}` | Nomor dengan kode negara | 6281234567890 |
| `{{grup}}` | Nama grup; kosong di chat pribadi | Keluarga Besar |
| `{{pesan}}` | Isi pesan yang diterima; hanya pada auto-reply | Berapa harganya? |
| `{{salam}}` | pagi, siang, sore, atau malam | siang |
| `{{hari}}` | Nama hari | Kamis |
| `{{tanggal}}` | Tanggal | 31 Desember 2026 |
| `{{jam}}` | Jam | 12.00 |

Contoh: `Selamat {{salam}} {{nama_depan}}, {terima kasih|makasih} sudah menghubungi kami.`

## 8. Pembaruan

ModWAWeb memeriksa versi baru sekitar setiap 6 jam selama WhatsApp Web terbuka. Kalau ada, muncul pemberitahuan berisi daftar perubahan dan titik merah di ikon menu. **Tidak ada yang dipasang otomatis.** Pengguna mengunduh dan memasangnya sendiri.

## 9. Data dan privasi

- Catatan, lampiran, aturan, riwayat, dan pengaturan disimpan di browser Anda, tidak dikirim ke server ModWAWeb.
- Server `vibesart.github.io` hanya dipakai untuk mengambil daftar selector dan info versi.
- Isi pesan dikirim ke Google Translate **hanya** saat Anda mengklik **Terjemahkan**.
- Bagian yang berat dimuat hanya kalau ada fitur yang memakainya. Matikan fitur yang tidak dipakai supaya tetap ringan.

## 10. Batasan

- ModWAWeb bukan produk resmi WhatsApp. Penggunaan alat tidak resmi atau balasan otomatis berlebihan **bisa membuat akun dibatasi** oleh WhatsApp.
- Auto-reply dan pemberitahuan berhenti saat tab WhatsApp Web ditutup.
- Beberapa fitur bisa berhenti bekerja saat WhatsApp mengubah sistemnya, sampai ada versi baru ModWAWeb. Pembaruan selector dari server hanya memperbaiki fitur buram.
- WhatsApp kadang menyembunyikan nomor pengirim, terutama di grup. Penyaringan berdasarkan nomor tidak bisa mengenali pengirim seperti itu.

## 11. Memasang dan memperbarui

**Memasang**

1. Ekstrak ZIP ke folder yang tidak akan dipindah atau dihapus.
2. Buka `brave://extensions` (atau `chrome://extensions`), lalu aktifkan **Mode pengembang**.
3. Klik **Muat yang belum dikemas** dan pilih folder `modwawe`.
4. Muat ulang WhatsApp Web.

**Memperbarui**

1. Timpa isi folder lama dengan isi ZIP baru.
2. Klik muat ulang di kartu ModWAWeb.
3. Muat ulang WhatsApp Web.

> Jangan menghapus ekstensinya saat memperbarui. Catatan, lampiran, dan aturan akan ikut terhapus.

---

Memakai pustaka [wa-js](https://github.com/wppconnect-team/wa-js) dari WPPConnect (lisensi Apache 2.0).
