# DFP40443 – MK01
## Bahagian 3: Latihan Formatif

### Soalan 1 (Struktur)
**Huraikan peranan Model, View dan Controller apabila seorang pengguna menghantar borang kemas kini profil.**

- **Model:** Mengurus data pengguna dan menyimpan maklumat profil yang telah dikemas kini ke dalam pangkalan data.
- **View:** Memaparkan borang kemas kini profil kepada pengguna.
- **Controller:** Menerima maklumat daripada borang, memproses input dan memanggil Model untuk mengemas kini data.

### Soalan 2 (Keselamatan)
**Mengapakah HTTPS wajib digunakan berbanding HTTP bagi borang log masuk dan transaksi perbankan?**

HTTPS lebih selamat kerana menggunakan penyulitan TLS untuk melindungi data semasa penghantaran. Ini mengelakkan pihak ketiga daripada membaca atau mengubah maklumat sensitif seperti kata laluan dan maklumat perbankan.

### Soalan 3 (Senario)
**Seluruh halaman terhenti seketika apabila pengguna menekan butang "Simpan Rekod". Jelaskan bagaimana pendekatan tak segerak menyelesaikan masalah ini.**

Pendekatan tak segerak membolehkan data dihantar dan diproses di latar belakang tanpa perlu memuat semula seluruh halaman. Hanya bahagian yang diperlukan akan dikemas kini. Ini menjadikan sistem lebih lancar dan pengguna tidak perlu menunggu keseluruhan halaman dimuat semula.

### Soalan 4 (Alat)
**Apakah fungsi utama Composer dalam projek PHP moden, dan mengapakah fail composer.json penting?**

Composer berfungsi sebagai pengurus pustaka PHP yang membantu memasang dan mengurus library yang diperlukan dalam projek. Fail composer.json penting kerana menyenaraikan pustaka yang diperlukan oleh projek, manakala composer.lock merekodkan versi pustaka yang telah dipasang supaya versi yang digunakan lebih konsisten.