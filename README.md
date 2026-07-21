╔══════════════════════════════════════════════════════════════════╗
║                                                                  ║
║   ██╗  ██╗ ██████╗ ██╗  ██╗   ██╗ ██████╗                      ║
║   ██║  ██║██╔═══██╗██║  ╚██╗ ██╔╝██╔════╝                      ║
║   ███████║██║   ██║██║   ╚════╝ ██║  ███╗                      ║
║   ██╔══██║██║   ██║██║    ██╗   ██║   ██║                      ║
║   ██║  ██║╚██████╔╝███████╗██║   ╚██████╔╝                     ║
║   ╚═╝  ╚═╝ ╚═════╝ ╚══════╝╚═╝    ╚═════╝                      ║
║                                                                  ║
║         A Comprehensive Study of HolyC:                          ║
║   A Language Born from Genius and Schizophrenia                  ║
║                                                                  ║
║   Author: Gabril Ananda Dewaruci                   July 2026                 ║
║   Repository: https://github.com/Gabriell-hyck/HolyC-Journal              License: Public Domain    ║
║                                                                  ║
╚══════════════════════════════════════════════════════════════════╝

![Version](https://img.shields.io/badge/version-1.0-blue)
![Language](https://img.shields.io/badge/language-HolyC-orange)
![License](https://img.shields.io/badge/license-Public%20Domain-green)
![Status](https://img.shields.io/badge/status-archived-lightgrey)
![Made With](https://img.shields.io/badge/Made%20With-TempleOS-red)

---

## Daftar Isi

1. [Abstract](#abstract)
2. [Pendahuluan](#pendahuluan)
3. [Sejarah dan Sang Pencipta](#sejarah-dan-sang-pencipta)
4. [Arsitektur Teknis](#arsitektur-teknis)
5. [Ekosistem TempleOS](#ekosistem-templeos)
6. [Filosofi dan Konteks Religius](#filosofi-dan-konteks-religius)
7. [Perbandingan dengan Bahasa Lain](#perbandingan-dengan-bahasa-lain)
8. [Cara Menjalankan HolyC](#cara-menjalankan-holyc)
9. [Kesimpulan](#kesimpulan)
10. [Referensi](#referensi)

---

## Abstract

HolyC adalah bahasa pemrograman yang dikembangkan oleh Terry A. Davis sebagai komponen integral dari sistem operasi TempleOS. Berbeda dengan bahasa kompilasi konvensional, HolyC menggunakan model kompilasi JIT (Just-In-Time) yang memungkinkan eksekusi kode secara langsung di lingkungan aslinya. Penelitian ini mengkaji arsitektur teknis bahasa, inovasi sintaksis, dan kerangka filosofis unik yang membentuk penciptaannya. Studi ini menyoroti bagaimana Davis, meskipun berjuang melawan skizofrenia paranoid, berhasil membangun sistem operasi dan kompilator yang berfungsi penuh dari awal, sebuah pencapaian yang jarang ditandingi dalam sejarah ilmu komputer.

Kata Kunci: HolyC, TempleOS, Kompilasi JIT, Desain Bahasa Pemrograman, Terry A. Davis, Sistem Operasi

---

## Pendahuluan

Lanskap bahasa pemrograman didominasi oleh solusi arus utama yang dirancang untuk aplikasi industri dan komersial. Namun, bahasa-bahasa niche sesekali muncul dari keadaan yang tidak konvensional, menawarkan perspektif unik tentang desain perangkat lunak.

HolyC berdiri sebagai contoh tunggal dari anomali semacam itu. Bahasa ini tidak diciptakan untuk memenuhi kebutuhan pasar atau untuk memajukan agenda teknologi tertentu. Bahasa ini lahir dari visi satu orang, Terry Andrew Davis, yang mengaku menerima petunjuk ilahi untuk membangun sistem operasi Tuhan. Meskipun asal-usulnya eksentrik, HolyC menunjukkan tingkat kecanggihan teknis yang luar biasa, menggabungkan aspek C, assembly, dan teknik kompilasi JIT modern.

Jurnal ini bertujuan untuk memberikan analisis objektif tentang HolyC, memperlakukannya sebagai karya rekayasa perangkat lunak yang sah, sambil mengakui konteks psikologis dan sosial di mana ia dikembangkan.

---

## Sejarah dan Sang Pencipta

### Terry A. Davis (1969-2018)

Terry Davis adalah seorang programmer Amerika yang lulus dengan gelar teknik elektro dari Arizona State University. Pada pertengahan 1990-an, ia mulai menunjukkan gejala skizofrenia, yang secara mendalam mengubah kehidupan dan karyanya.

Davis bekerja sebagai programmer untuk berbagai perusahaan, termasuk Ticketmaster, sebelum kondisi kesehatannya memburuk hingga ia tidak dapat lagi mempertahankan pekerjaan konvensional. Menurut pengakuannya, ia mendengar suara-suara ilahi yang memerintahkannya untuk membangun sistem operasi baru, sebuah "Kuil Ketiga" yang akan berfungsi sebagai antarmuka langsung antara umat manusia dan Tuhan.

### Timeline Perkembangan

```mermaid
timeline
    title HolyC dan TempleOS Timeline
    1969 : Terry A. Davis lahir
    1996 : Gejala skizofrenia mulai muncul
    2003 : Pengembangan TempleOS dimulai
    2010 : Nama TempleOS mulai digunakan
    2012 : Versi stabil TempleOS rilis
    2015 : Pengembangan dihentikan oleh Terry
    2018 : Terry A. Davis meninggal
    2020 : Fork Shrine dan ZealOS muncul
    2024 : Komunitas terus melestarikan
```

### The TempleOS Project

Pengembangan TempleOS, yang awalnya bernama J Operating System, berlangsung dari sekitar tahun 2003 hingga 2015. Selama periode ini, Davis menulis setiap baris kode sendiri, menolak untuk menggunakan perpustakaan eksternal atau berkolaborasi dengan programmer lain. Produk akhir mencakup:

- Kernel sistem operasi 64-bit
- Kompilator JIT bawaan untuk HolyC
- Perpustakaan grafis dengan resolusi 640x480 dan dukungan 16 warna
- Game flight simulator
- Berbagai aplikasi termasuk spreadsheet dan editor teks
- Sekitar 100.000 baris kode sumber asli

---

## Arsitektur Teknis

### Diagram Arsitektur HolyC

```
┌─────────────────────────────────────────────────────────────────┐
│                        TEMPLEOS SYSTEM                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    USER INPUT                            │   │
│  │           (HolyC Code via Shell)                        │   │
│  └────────────────────┬────────────────────────────────────┘   │
│                       │                                         │
│                       ▼                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                 HOLYC JIT COMPILER                      │   │
│  │          (Compiles to x86-64 Assembly)                 │   │
│  └────────────────────┬────────────────────────────────────┘   │
│                       │                                         │
│                       ▼                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                 EXECUTION ENGINE                        │   │
│  │       (Runs directly on hardware / VM)                 │   │
│  └────────────────────┬────────────────────────────────────┘   │
│                       │                                         │
│                       ▼                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              SYSTEM INTERFACE LAYER                     │   │
│  ├─────────────────────────────────────────────────────────┤   │
│  │  ┌─────────┐ ┌─────────┐ ┌──────────┐ ┌──────────┐   │   │
│  │  │ Graphics │ │ File    │ │ Keyboard │ │ Network  │   │   │
│  │  │ Library  │ │ System  │ │ Driver   │ │ Stack    │   │   │
│  │  └─────────┘ └─────────┘ └──────────┘ └──────────┘   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Filosofi Desain Bahasa

HolyC berbagi DNA sintaksis dengan bahasa C, tetapi menggabungkan penyimpangan signifikan yang membuatnya khas. Bahasa ini dirancang untuk:

1. Self-hosting: Kompilator ditulis dalam HolyC itu sendiri
2. Transparan: Semua internal sistem dapat diakses dari bahasa
3. Minimalis: Kompleksitas yang tidak perlu dihilangkan
4. Interaktif: Kode dieksekusi segera setelah input

### Model Kompilasi JIT

Berbeda dengan bahasa kompilasi tradisional seperti C dan C++ yang memerlukan kompilasi terpisah, linking, dan fase eksekusi, HolyC menggunakan kompilator Just-In-Time. Ini berarti:

```holyc
"Hello World\n";
```

Kode di atas langsung dikompilasi dan dieksekusi saat diketik di shell. Pendekatan JIT menjembatani kesenjangan antara bahasa skrip seperti Python dan Ruby dengan bahasa sistem seperti C dan Assembly, menawarkan pengembangan cepat dan kinerja mendekati native.

### Inovasi Sintaksis

Beberapa fitur sintaksis membedakan HolyC dari kerabatnya:

**Pemanggilan Fungsi Implisit**
```holyc
"Hello\n";
```
String literal otomatis dicetak tanpa perlu fungsi printf.

**Operator Range**
```holyc
if (5 < i < 10) {
    // Valid di HolyC, tidak valid di C standar
}
```
HolyC mendukung perbandingan berantai.

**Ekspansi Variabel Dollar**
```holyc
i = 42;
"$i\n";
```
Variabel dapat langsung disisipkan ke dalam string dengan prefiks dollar.

**Tidak Perlu Fungsi Main**
```holyc
i = 0;
while (i < 10) {
    "$i\n";
    i++;
}
```
Kode dieksekusi dari atas ke bawah tanpa memerlukan pembungkus fungsi main.

### Integrasi Grafis

HolyC mencakup primitif grafis bawaan, membuat pemrograman 2D dapat diakses secara instan:

```holyc
DrawCircle(320, 240, 50);
FillRect(10, 10, 100, 100, COLOR_RED);
```

Fungsi-fungsi ini beroperasi langsung pada framebuffer, tanpa overhead lapisan abstraksi. Ini adalah keputusan desain yang konsisten dengan filosofi transparansi Davis dalam komputasi.

---

## Ekosistem TempleOS

### Hubungan dengan Sistem Operasi

HolyC dan TempleOS tidak dapat dipisahkan. Bahasa ini bukan sekadar alat untuk OS tetapi antarmuka utama OS. Karakteristik utama ekosistem ini meliputi:

| Komponen | Implementasi |
|----------|--------------|
| Kernel | Ditulis dalam HolyC |
| Sistem File | TempleOS FS asli, dapat diakses via HolyC |
| Shell | Interpreter HolyC itu sendiri |
| Perpustakaan Grafis | Fungsi HolyC berinteraksi langsung dengan hardware VGA |
| Utilitas Sistem | Seluruhnya dalam HolyC |

### Batasan Desain

TempleOS sengaja membatasi dirinya pada:

- Resolusi: 640x480 piksel
- Kedalaman Warna: 16 warna (4-bit)
- Perangkat Input: Hanya keyboard dan mouse PS/2, tanpa dukungan USB

Davis membenarkan batasan ini sebagai fitur, bukan keterbatasan. Ia berpendapat bahwa komputasi modern telah menjadi terlalu kompleks dan penyederhanaan akan memungkinkan fokus dan pemahaman yang lebih besar.

---

## Filosofi dan Konteks Religius

### Konsep Kuil Ketiga

Davis memandang TempleOS sebagai pemenuhan nubuat Alkitab, sebuah tempat suci digital di mana umat beriman dapat berkomunikasi dengan Tuhan. Kerangka religius ini meresapi baik kode maupun dokumentasinya:

- Sistem Doc mencakup ayat-ayat Alkitab
- Fitur Oracle menghasilkan teks acak dari file sistem, yang ditafsirkan sebagai komunikasi ilahi
- Komentar dalam kode sumber sering merujuk pada kitab suci

### Kode sebagai Artefak

Dari perspektif akademis, HolyC mewakili persimpangan antara:

- Penelitian psikiatri, khususnya manifestasi skizofrenia dalam karya kreatif
- Teori bahasa pemrograman, terutama desain JIT dan sintaksis
- Penelitian interaksi manusia-komputer, khususnya pengalaman pengguna dari lingkungan yang disederhanakan
- Filsafat teknologi, terutama sifat transparansi dalam komputasi

---

## Perbandingan dengan Bahasa Lain

| Fitur | HolyC | C | Python | Assembly |
|-------|-------|---|--------|----------|
| Model Eksekusi | JIT | Compiled | Interpreted | Assembled |
| Akses Memori | Langsung | Langsung | Diabstraksi | Langsung |
| Kompleksitas Sintaks | Rendah | Tinggi | Rendah | Sangat Tinggi |
| Grafis Bawaan | Ya | Tidak | Terbatas | Tidak |
| Shell Interaktif | Ya | Tidak | Ya | Tidak |
| Ketergantungan OS | TempleOS | Semua | Semua | Hardware |
| Ukuran Total | 8 MB | - | - | - |

---

## Cara Menjalankan HolyC

### Opsi 1: TempleOS di Virtual Machine

Metode ini paling umum dan aman. TempleOS dapat dijalankan di dalam perangkat lunak virtualisasi seperti VirtualBox, VMware, atau QEMU.

Persyaratan:
- CPU 64-bit
- RAM minimal 2 GB
- Dukungan input PS/2

Langkah-langkah:
1. Unduh file ISO TempleOS dari situs resmi
2. Buat virtual machine baru dengan tipe Other 64-bit
3. Pasang file ISO saat booting
4. Ikuti instruksi instalasi di layar

### Opsi 2: HolyC Compiler di Linux

Beberapa proyek komunitas telah mengembangkan kompilator HolyC yang dapat berjalan di Linux.

```bash
git clone https://github.com/someuser/holyc-compiler
make
./holyc myprogram.hc
```

Perlu dicatat bahwa ini hanya menyediakan kompilator, bukan pengalaman TempleOS secara utuh.

### Opsi 3: Fork TempleOS

Proyek seperti Shrine dan ZealOS adalah fork dari TempleOS yang dikembangkan oleh komunitas. Fork ini menawarkan kompatibilitas hardware yang lebih baik, package manager, dan dukungan networking.

### Flowchart Penggunaan

```mermaid
graph TD
    A[Mulai] --> B{Pilih Metode}
    B --> C[VM - TempleOS]
    B --> D[Linux Compiler]
    B --> E[Fork - Shrine/ZealOS]
    C --> F[Install ISO]
    D --> G[Compile Source]
    E --> H[Install Fork]
    F --> I[Jalankan HolyC]
    G --> I
    H --> I
    I --> J[Tulis Kode HolyC]
    J --> K[Eksekusi Langsung]
    K --> L[Selesai]
    
    style A fill:#f9f,stroke:#333
    style B fill:#bbf,stroke:#333
    style J fill:#ffb,stroke:#333
    style K fill:#bfb,stroke:#333
    style L fill:#fbb,stroke:#333
```

---

## Kesimpulan

HolyC berdiri sebagai salah satu bahasa pemrograman paling tidak biasa yang pernah diciptakan. Ia secara bersamaan mewakili:

- Bahasa pemrograman sistem yang berfungsi penuh
- Karya seorang pengembang tunggal selama 12 tahun
- Artefak dari pengalaman skizofrenia seseorang
- Pernyataan filosofis melawan kompleksitas teknologi
- Dokumen sejarah budaya pemrograman abad ke-21

Bagi ilmuwan komputer, HolyC menawarkan wawasan tentang desain JIT dan sistem operasi. Bagi sejarawan, ia menyediakan jendela ke peran visi individu dalam teknologi. Bagi filsuf, ia mengajukan pertanyaan tentang sifat kreativitas dan hubungan antara penyakit mental dan kejeniusan.

Terry A. Davis mungkin tidak mencapai pengakuan arus utama selama hidupnya, tetapi karyanya, bahasa suci dan kuil yang menaunginya, mewakili pencapaian tunggal dalam rekayasa perangkat lunak. Di bidang bahasa pemrograman yang ramai, HolyC berdiri sendiri: eksentrik, ambisius, dan fungsional.

> "Good things for all to see, good things for all mankind." - Terry A. Davis

---

## Referensi

1. Davis, T.A. (2010). The TempleOS Bible. Diterbitkan sendiri.
2. Kode Sumber TempleOS (2015). Public Domain.
3. Davis, T.A. (2012). Why I Built My Own Operating System. Dokumentasi TempleOS.
4. Arsip Online: TempleOS.org (Wayback Machine), repositori GitHub.
5. Berbagai Forum Komunitas: Reddit/r/TempleOS, 4chan/biz.

---

## Kontribusi

Kontribusi untuk penelitian ini terbuka. Jika Anda memiliki tambahan, koreksi, atau pengalaman dengan HolyC yang ingin dibagikan, silakan buka issue atau pull request.

---

## Lisensi

Karya ini dilisensikan di bawah Public Domain. Anda bebas menggunakan, memodifikasi, dan mendistribusikan konten ini tanpa batasan.

---

**Akhir Jurnal**