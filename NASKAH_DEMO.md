# NASKAH & PANDUAN DEMO PRESENTASI
## Tugas Kriptografi: Diffie-Hellman + ElGamal (Tanpa Library)

---

## 📋 CHECKLIST PERSIAPAN (1 Menit Sebelum Demo)

1. **Jalankan Aplikasi Web:**
   - Dobel-klik file `dh_elgamal.html` di File Explorer, **atau**
   - Buka terminal dan ketik `python jalankan_web.py`.
2. **Atur Identitas Kelompok:**
   - Di bagian atas web, isi **Nama Kelompok** dan **Nama Anggota + NIM**.
3. **Parameter Default:**
   - Biarkan ukuran bit tetap **32 bit** agar proses simulasi instan saat tombol ditekan di depan dosen.

---

## 🎙️ NASKAH PRESENTASI (SPEAKING SCRIPT)
*(Estimasi waktu: 3 – 5 menit)*

### 1. Pembukaan (± 30 Detik)
> *"Selamat pagi/siang Bapak/Ibu dosen dan rekan-rekan sekalian.*  
> *Kami dari [Sebutkan Nama Kelompok] hari ini akan mempresentasikan dan mendemokan implementasi proyek Kriptografi Kunci Publik kami.*  
>  
> *Topik yang kami bawakan adalah penggabungan protokol **Diffie-Hellman** untuk pertukaran kunci sesi dengan algoritma **ElGamal** untuk enkripsi dan dekripsi pesan.*  
>  
> *Poin penting dari program kami adalah: **semua perhitungan matematika kami buat secara manual dari nol tanpa menggunakan library kriptografi pihak ketiga**, meliputi modular exponentiation dengan metode square-and-multiply, extended Euclidean algorithm untuk invers modulo, uji prima Miller-Rabin, hingga pencarian akar primitif."*

---

### 2. Demo Alur Studi Kasus (± 2 Menit)
*(Aksi: Buka tab **"Studi kasus"**, biarkan pesan contoh atau ketik pesan baru, lalu klik tombol **"Jalankan studi kasus"**)*

> *"Studi kasus yang kami simulasikan adalah: **Bob ingin mengirimkan pesan rahasia kepada Alice** melalui jaringan terbuka yang berpotensi disadap.*  
>  
> *Sistem kami memprosesnya secara runtut dalam 5 tahapan:*
>
> 1. **Tahap 0 – Parameter Publik:**  
>    *Program membangkitkan bilangan prima besar $p$ (safe prime) dan generator atau akar primitifnya $g$. Kedua parameter ini bersifat publik dan diketahui kedua belah pihak maupun pihak ketiga.*
>
> 2. **Tahap 1 – Kesepakatan Kunci Sesi (Diffie-Hellman):**  
>    *(Tunjukkan kartu Tahap 1 di layar)*  
>    *Alice memilih kunci privat $x$, dan Bob memilih kunci privat $y$. Mereka saling bertukar nilai publik $X$ dan $Y$. Dari pertukaran tersebut, keduanya menghitung kunci sesi rahasia $K$. Dapat kita lihat di layar, nilai kunci sesi $K$ Alice dan Bob **sama persis**. Pihak penyadap tidak bisa memperoleh $K$ karena terhalang oleh kesulitan komputasi Logaritma Diskrit (DLP).*
>
> 3. **Tahap 2 – Pembangkitan Kunci ElGamal (Alice):**  
>    *(Tunjukkan kartu Tahap 2 di layar)*  
>    *Alice sebagai penerima pesan menyiapkan kunci privatnya $x$ dan mempublikasikan kunci publiknya $y = g^x \bmod p$.*
>
> 4. **Tahap 3 – Enkripsi Pesan oleh Bob (ElGamal):**  
>    *(Tunjukkan kartu Tahap 3 di layar)*  
>    *Bob menyematkan kunci sesi Diffie-Hellman ke dalam awal pesan sebagai token sesi: `[SESI:K]`. Teks kemudian diubah menjadi blok angka ASCII 3 digit dengan aturan ukuran blok harus selalu lebih kecil dari nilai $p$. Setiap blok dienkripsi secara probabilistik dengan bilangan acak $k$ baru, menghasilkan pasangan cipherteks $(a, b)$.*
>
> 5. **Tahap 4 – Dekripsi & Verifikasi Integritas (Alice):**  
>    *(Tunjukkan kartu Tahap 4 di layar)*  
>    *Alice menerima pasangan cipherteks $(a, b)$, kemudian mendekripsinya menggunakan kunci privatnya dengan Teorema Fermat Kecil: $m = b \cdot a^{p-1-x} \bmod p$. Setelah pesan terbaca kembali utuh, program memeriksa apakah token sesi cocok dengan nilai $K$ awal. Karena statusnya **COCOK**, pesan dipastikan asli, utuh, dan berasal dari sesi yang sah."*

---

### 3. Pembuktian Validasi Rumus Materi Kuliah (± 1 Menit)
*(Aksi: Klik tab **"Uji contoh angka"**, lalu klik tombol **"Verifikasi"**)*

> *"Untuk membuktikan bahwa algoritma manual kami benar dan tidak ada kekeliruan logika:*  
> *Pada tab 'Uji contoh angka' ini, kami mencocokkan perhitungan kode program dengan contoh angka yang ada pada **Slide Materi Pertemuan 9**:*  
> - *Pada **Diffie-Hellman (Slide 11)** dengan $n=251, g=6$: nilai publik $X=209$, $Y=197$, dan kunci sesi bersama $K=79$ terbukti **cocok 100%** dengan slide.*  
> - *Pada **ElGamal (Slide 14–19)** untuk pesan `'HALO'`: pasangan cipherteks $c_1=(1439, 74)$ dan $c_2=(1220, 1682)$ serta hasil dekripsinya juga **cocok persis**."*

---

### 4. Penutup (± 15 Detik)
> *"Selain antarmuka visual berbasis web ini, seluruh fungsi juga dapat dijalankan dalam mode teks interaktif melalui terminal dengan file `diffie_hellman_elgamal.py`. Halaman web ini juga mendukung cetak PDF untuk lampiran laporan.*  
> *Sekian presentasi dari kelompok kami. Kami siap menjawab pertanyaan dari Bapak/Ibu dosen. Terima kasih."*

---

## 🎯 CHEAT SHEET TANYA JAWAB DOSEN (Q&A)

### Q1: Mengapa protokol Diffie-Hellman digabungkan dengan ElGamal?
> **Jawaban:**  
> *"Diffie-Hellman berfungsi untuk menyepakati **kunci sesi bersama (shared session key)** tanpa mengirimkan kunci tersebut secara langsung. Nilai kunci $K$ ini kami sematkan sebagai header `[SESI:K]` di dalam payload. Sedangkan ElGamal berfungsi sebagai **algoritma enkripsi asimetris** untuk mengamankan isi pesan. Dengan cara ini, Alice dapat memverifikasi bahwa pesan yang didekripsi benar-benar berasal dari sesi komunikasi yang valid dengan Bob, bukan pesan rekayasa atau replay attack."*

### Q2: Mengapa blok plainteks $m$ harus lebih kecil dari $p$ ($m < p$)?
> **Jawaban:**  
> *"Karena semua operasi ElGamal dilakukan di dalam gelanggang bilangan modulo $p$ ($\mathbb{Z}_p^*$). Jika $m \ge p$, nilai $m$ akan tereduksi menjadi $m \bmod p$, sehingga informasi asli akan terpotong dan pesan tidak dapat didekripsi kembali dengan benar. Oleh karena itu, panjang digit blok diatur menjadi kelipatan 3 terbesar yang nilainya dijamin selalu $< p$."*

### Q3: Mengapa ukuran cipherteks ElGamal menjadi dua kali lipat dari panjang plainteks?
> **Jawaban:**  
> *"Karena setiap satu blok pesan $m_i$ menghasilkan sepasang nilai $(a, b)$, di mana $a = g^k \bmod p$ sebagai komponen kunci efemeral dan $b = y^k \cdot m \bmod p$ sebagai pesan terselubung. Penggandaan ukuran ini merupakan konsekuensi sifat probabilistik ElGamal untuk mencegah serangan pola cipherteks yang sama."*

### Q4: Fungsi matematika apa saja yang dibuat manual dalam kode ini?
> **Jawaban:**  
> 1. `modpow()`: Perpangkatan modulo dengan algoritma *Square-and-Multiply* ($O(\log e)$).  
> 2. `modinv()` / `egcd()`: Invers modulo menggunakan *Extended Euclidean Algorithm* dan *Fermat's Little Theorem*.  
> 3. `is_prima()`: Pengujian bilangan prima deterministik/probabilistik menggunakan *Miller-Rabin*.  
> 4. `cari_akar_primitif()`: Pengecekan kondisi generator modulo prima aman $p = 2q + 1$.
