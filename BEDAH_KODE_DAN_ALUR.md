# BEDAH ALUR & PENJELASAN KODE PROGRAM
## Proyek: Diffie-Hellman + ElGamal (Tanpa Library Kriptografi)

Dokumen ini menjelaskan **secara detail apa yang dilakukan di setiap tahapan alur (Tahap 0 – 4)** dan **fungsi/baris kode mana yang bertanggung jawab**, lengkap dengan rumus dan cara menjelaskannya saat ditanya dosen/penguji.

---

## DAFTAR ISI
1. [Fondasi Matematika Dasar](#1-fondasi-matematika-dasar)
2. [Tahap 0: Pembangkitan Parameter Publik (p, g)](#tahap-0-pembangkitan-parameter-publik-p-g)
3. [Tahap 1: Diffie-Hellman (Kunci Sesi K)](#tahap-1-diffie-hellman-kesepakatan-kunci-sesi-k)
4. [Tahap 2: Pembangkitan Kunci ElGamal (Alice)](#tahap-2-pembangkitan-kunci-elgamal-alice)
5. [Tahap 3: Enkripsi Pesan oleh Bob (+ Token Sesi)](#tahap-3-enkripsi-pesan-oleh-bob--token-sesi)
6. [Tahap 4: Dekripsi & Verifikasi Integritas (Alice)](#tahap-4-dekripsi--verifikasi-integritas-alice)
7. [Pengubahan Teks ke Blok Bilangan](#pengubahan-teks-ke-blok-bilangan)

---

## 1. FONDASI MATEMATIKA DASAR

Semua operasi kriptografi dalam program ini dibangun manual tanpa library kriptografi.

### A. Perpangkatan Modulo (`modpow`)
* **Baris Kode (Python):** baris 32–41
```python
def modpow(basis, eksp, mod):
    hasil = 1
    basis %= mod
    while eksp > 0:
        if eksp & 1:                      # Jika bit paling belakang = 1 (ganjil)
            hasil = (hasil * basis) % mod
        basis = (basis * basis) % mod     # Kuadratkan basis (square)
        eksp >>= 1                        # Geser bit ke kanan (eksp // 2)
    return hasil
```
* **Alur ini ngapain?**
  Menghitung nilai $b^e \bmod m$ untuk angka ratusan hingga ribuan digit dengan cepat.
* **Cara kerja:**
  Menggunakan algoritma **Square-and-Multiply**. Kompleksitasnya hanya $O(\log e)$, bukan mengalikan berulang sebanyak $e$ kali (yang butuh $O(e)$).

---

### B. Invers Modulo (`egcd` & `modinv`)
* **Baris Kode (Python):** baris 44–60
```python
def egcd(a, b):
    s0, s1, t0, t1 = 1, 0, 0, 1
    while b:
        q = a // b
        a, b = b, a - q * b
        s0, s1 = s1, s0 - q * s1
        t0, t1 = t1, t0 - q * t1
    return a, s0, t0

def modinv(a, mod):
    g, s, _ = egcd(a % mod, mod)
    if g != 1:
        raise ValueError("invers tidak ada")
    return s % mod
```
* **Alur ini ngapain?**
  Mencari bilangan $x$ sedemikian rupa sehingga $a \cdot x \equiv 1 \pmod m$.
* **Cara kerja:**
  Memakai **Extended Euclidean Algorithm (Algoritma Euclid Diperluas)** untuk menemukan kombinasi Bézout $a \cdot s + m \cdot t = \gcd(a, m) = 1$. Koefisien $s \bmod m$ adalah inversnya.

---

### C. Uji Keprimaan (`is_prima` - Miller-Rabin)
* **Baris Kode (Python):** baris 66–90
```python
def is_prima(n):
    # Cek cepat bilangan prima kecil (2..47)
    ...
    # Tulis n - 1 = 2^r * d dengan d ganjil
    d, r = n - 1, 0
    while d % 2 == 0:
        d //= 2
        r += 1
    # Uji dengan beberapa basis acak a
    for a in basis:
        x = modpow(a, d, n)
        if x in (1, n - 1): continue
        for _ in range(r - 1):
            x = (x * x) % n
            if x == n - 1: break
        else:
            return False
    return True
```
* **Alur ini ngapain?**
  Memastikan bilangan $p$ yang dipilih adalah bilangan prima sejati, bukan komposit.
* **Cara kerja:**
  Memakai algoritma probabilistik **Miller-Rabin**. Jika suatu bilangan lolos uji beberapa basis acak, probabilitasnya menjadi prima mendekati 100%.

---

## TAHAP 0: PEMBANGKITAN PARAMETER PUBLIK (p, g)

* **Baris Kode (Python):** baris 106–128
```python
def bangkitkan_parameter(bits):
    while True:
        q = _rng.getrandbits(bits - 1) | (1 << (bits - 2)) | 1
        if is_prima(q) and is_prima(2 * q + 1):
            p = 2 * q + 1
            return p, cari_akar_primitif(p, {2, q})
```

### 🔍 Alur ini ngapain?
Alice dan Bob harus menyepakati dua angka publik sebelum komunikasi dimulai:
1. $p$: Bilangan prima besar.
2. $g$: Akar primitif (generator) modulo $p$.

### 💡 Penjelasan Kode Penting:
* **Mengapa memakai `p = 2 * q + 1` (Safe Prime)?**  
  Karena pada prima biasa, mencari faktor prima dari $p - 1$ sangat berat untuk angka besar. Dengan prima aman di mana $q$ juga prima, maka faktor prima dari $p - 1 = 2q$ **pasti hanya dua angka: $\{2, q\}$**.
* **Pencarian Akar Primitif (`cari_akar_primitif`):**  
  Suatu angka $g$ adalah akar primitif jika dan hanya jika untuk setiap faktor prima $q_i$ dari $p-1$:
  $$g^{\frac{p-1}{q_i}} \not\equiv 1 \pmod p$$
  Karena faktornya cuma $\{2, q\}$, program hanya perlu mengecek:
  $$g^{(p-1)/2} \not\equiv 1 \pmod p \quad \text{dan} \quad g^{(p-1)/q} \not\equiv 1 \pmod p$$
  Ini membuat proses pencarian $g$ sangat cepat.

---

## TAHAP 1: DIFFIE-HELLMAN (KESEPAKATAN KUNCI SESI K)

* **Baris Kode (Python):** baris 132–140, baris 211–230
```python
def dh_publik(g, privat, p):
    return modpow(g, privat, p)

def dh_kunci_sesi(publik_lawan, privat_sendiri, p):
    return modpow(publik_lawan, privat_sendiri, p)
```

### 🔍 Alur ini ngapain?
Alice dan Bob ingin memiliki satu kunci rahasia bersama ($K$) tanpa pernah mengirimkan kunci tersebut melalui jaringan.

### 💡 Penjelasan Alur Matematika & Kode:
1. **Alice** memilih angka rahasia $x$ ($1 < x < p-1$).  
   Alice menghitung nilai publik miliknya:  
   $$X = g^x \bmod p \quad \rightarrow \text{lewat fungsi } \texttt{dh\_publik}(g, x, p)$$
   Alice mengirim $X$ ke Bob.
2. **Bob** memilih angka rahasia $y$ ($1 < y < p-1$).  
   Bob menghitung nilai publik miliknya:  
   $$Y = g^y \bmod p \quad \rightarrow \text{lewat fungsi } \texttt{dh\_publik}(g, y, p)$$
   Bob mengirim $Y$ ke Alice.
3. **Keduanya menghitung Kunci Sesi Bersama ($K$):**  
   - Alice menghitung: $K = Y^x \bmod p = (g^y)^x \bmod p = g^{xy} \bmod p$
   - Bob menghitung: $K' = X^y \bmod p = (g^x)^y \bmod p = g^{xy} \bmod p$
   - Hasilnya **pasti sama** ($K = K'$).
4. **Keamanan:**  
   Penyadap di jaringan hanya melihat $p, g, X,$ dan $Y$. Untuk mencari $x$ dari $X = g^x \bmod p$, penyadap harus memecahkan **Discrete Logarithm Problem (DLP)** yang secara komputasi mustahil diselesaikan dalam waktu wajar untuk $p$ besar.

---

## TAHAP 2: PEMBANGKITAN KUNCI ELGAMAL (ALICE)

* **Baris Kode (Python):** baris 145–150, baris 232–237
```python
def eg_bangkitkan_kunci(p, g, x=None):
    if x is None:
        x = _rng.randrange(2, p - 1)
    return x, modpow(g, x, p)
```

### 🔍 Alur ini ngapain?
Alice sebagai penerima pesan menyiapkan pasangan kunci asimetris ElGamal agar siapapun (termasuk Bob) bisa mengirim pesan rahasia kepadanya.

### 💡 Penjelasan Alur & Kode:
* Alice memilih bilangan acak rahasia $x$ ($1 < x < p-1$) sebagai **Kunci Privat**.
* Alice menghitung:
  $$y = g^x \bmod p$$
* Alice mengumumkan **Kunci Publik ElGamal**: tripel $(y, g, p)$.

---

## TAHAP 3: ENKRIPSI PESAN OLEH BOB (+ TOKEN SESI)

* **Baris Kode (Python):** baris 152–160, baris 239–257
```python
def eg_enkripsi_blok(m, y, g, p, k=None):
    if not (0 <= m < p):
        raise ValueError("blok m harus pada rentang [0, p-1]")
    if k is None:
        k = _rng.randrange(2, p - 1)
    a = modpow(g, k, p)
    b = (modpow(y, k, p) * m) % p
    return a, b, k
```

### 🔍 Alur ini ngapain?
Bob ingin mengirim pesan plainteks ke Alice. Pesan diamankan dengan kunci publik Alice $(y, g, p)$, dan disisipi kunci sesi $K$ dari Diffie-Hellman sebagai jaminan keaslian.

### 💡 Penjelasan Alur & Kode:
1. **Penggabungan Token Sesi:**  
   Pesan asli dibungkus dengan token:  
   `payload = f"[SESI:{K}] {pesan}"`
2. **Pemecahan ke Blok Bilangan ($m_i$):**  
   Pesan teks diubah menjadi blok-blok angka $m_1, m_2, \dots$ di mana setiap nilai $m_i < p$.
3. **Enkripsi per Blok:**  
   Untuk setiap blok $m_i$, Bob memilih bilangan acak baru $k$ ($1 < k < p-1$) yang disebut *ephemeral key*.  
   Lalu Bob menghitung dua nilai:
   $$a = g^k \bmod p$$
   $$b = (y^k \cdot m) \bmod p$$
4. **Cipherteks:**  
   Setiap blok menghasilkan pasangan $(a, b)$. Seluruh pasangan cipherteks ini dikirimkan ke Alice. Karena setiap blok punya sepasang $(a, b)$, ukuran cipherteks menjadi dua kali lipat.

---

## TAHAP 4: DEKRIPSI & VERIFIKASI INTEGRITAS (ALICE)

* **Baris Kode (Python):** baris 163–167, baris 259–275
```python
def eg_dekripsi_blok(a, b, x, p):
    inv = modpow(a, p - 1 - x, p)     # a^(p - 1 - x) mod p
    return (b * inv) % p, inv
```

### 🔍 Alur ini ngapain?
Alice menerima cipherteks $(a, b)$. Alice mendekripsinya menggunakan kunci privat $x$ miliknya, lalu memverifikasi apakah pesan tersebut benar-benar dari sesi yang sah dengan Bob.

### 💡 Penjelasan Matematika Dekripsi:
Mengapa rumus `b * inv % p` menghasilkan pesan asli $m$?
1. Berdasarkan enkripsi:  
   $$b = y^k \cdot m \bmod p$$  
   Karena $y = g^x \bmod p$, maka:  
   $$b = (g^x)^k \cdot m \bmod p = g^{xk} \cdot m \bmod p$$
2. Sementara itu:  
   $$a = g^k \bmod p \implies a^x = (g^k)^x = g^{xk} \bmod p$$
3. Untuk mendapatkan $m$, kalikan $b$ dengan invers dari $a^x$:  
   $$m = b \cdot (a^x)^{-1} \bmod p$$
4. **Optimasi Fermat:**  
   Berdasarkan Teorema Fermat Kecil ($a^{p-1} \equiv 1 \pmod p$), maka:  
   $$(a^x)^{-1} \equiv a^{-x} \equiv a^{p-1-x} \pmod p$$  
   Sehingga program cukup menghitung `modpow(a, p - 1 - x, p)` tanpa perlu memanggil algoritma Extended Euclid yang lebih lambat!
5. **Verifikasi Token Sesi:**  
   Alice memeriksa apakah teks hasil dekripsi diawali oleh `[SESI:{K}]`. Jika ya, berarti pesan tidak pernah dimanipulasi di tengah jalan dan valid.

---

## PENGUBAHAN TEKS KE BLOK BILANGAN

* **Baris Kode (Python):** baris 170–191
```python
def panjang_blok(p):
    # Kelipatan 3 terbesar di bawah jumlah digit p
    d = ((len(str(p)) - 1) // 3) * 3
    return d

def teks_ke_blok(teks, p):
    d = panjang_blok(p)
    # Ubah tiap karakter jadi 3 digit ASCII (A -> 065)
    digit = "".join("%03d" % ord(c) for c in teks)
    # Padding angka 0 di ujung jika tidak pas kelipatan d
    while len(digit) % d: digit += "0"
    return [int(digit[i:i + d]) for i in range(0, len(digit), d)]
```

### 💡 Penjelasan Logika:
1. **Kenapa harus 3 digit per karakter?**  
   Karena tabel ASCII mencakup nilai 0 sampai 255. Dengan 3 digit terformat (`%03d`), huruf `A` (ASCII 65) menjadi `065`, dan spasi (ASCII 32) menjadi `032`. Panjangnya seragam sehingga tidak akan tertukar saat dipotong kembali.
2. **Kenapa panjang blok `d` harus kelipatan 3?**  
   Agar setiap blok memuat sejumlah karakter utuh tanpa memotong 3 digit di tengah huruf.
3. **Kenapa `len(str(p)) - 1`?**  
   Jika nilai $p$ memiliki misalnya 10 digit, maka blok dibuat 9 digit ($d=9$). Angka 9 digit terbesar adalah `999.999.999`, yang dijamin pasti lebih kecil dari bilangan prima $p$ 10 digit terkecil sekalipun ($1.000.000.000$). Ini memenuhi syarat mutlak ElGamal: $m < p$.
