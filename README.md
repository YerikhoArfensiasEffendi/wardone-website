<p align="center">
  <img src="./public/assets/cover.jpg" alt="WARDONE 3D WebGL Platform Banner" width="100%" />
</p>

<h1 align="center">WARDONE Interactive 3D Web Platform</h1>

<p align="center">
  <strong>Three.js Graphics &middot; Draco Compression &middot; Adaptive Motion</strong><br />
  Platform web komunitas interaktif tiga dimensi berbasis WebGL2, kompresi geometri Google Draco, sensor giroskop perangkat fisik, tata suara spasial, dan kompositor sentuh adaptif berkecepatan tinggi.
</p>

<p align="center">
  <a href="https://wardone.so791.com"><strong>Buka Website Live</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#arsitektur-sistem">Arsitektur</a>
  &nbsp;&middot;&nbsp;
  <a href="#saluran-grafis-3d-dan-draco">Grafis 3D</a>
  &nbsp;&middot;&nbsp;
  <a href="#panduan-menjalankan-secara-lokal">Instalasi</a>
  &nbsp;&middot;&nbsp;
  <a href="./LICENSE">Lisensi MIT</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/WebGL2-Three.js-070B19?style=flat-square&logo=threedotjs&logoColor=7AD1F5" alt="Three.js" />
  <img src="https://img.shields.io/badge/Compression-Google%20Draco%2083%25-070B19?style=flat-square&logoColor=7AD1F5" alt="Draco" />
  <img src="https://img.shields.io/badge/Runtime-Node.js%20Native-0D1E36?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/License-MIT-7AD1F5?style=flat-square" alt="Lisensi MIT" />
</p>

---

## Visi dan Konsep Utama

Platform web **WARDONE** dirancang sebagai ruang digital interaktif komunitas yang memadukan kualitas grafis 3D setara studio dengan kecepatan akses tinggi di desktop maupun ponsel pintar. Seluruh mesin utama dibangun dengan arsitektur web native tanpa beban framework berlebih sehingga waktu muat tetap singkat dan gerak antarmuka tetap mulus.

### Kemampuan Utama

1. **Rendering Maskot 3D WebGL2:** Menampilkan karakter maskot WARDONE secara langsung di peramban dengan material berbasis fisik, pencahayaan hemisfer, serta peta pantulan lingkungan (*HDR environment map*).
2. **Kompresi Geometri Google Draco:** Ukuran berkas model mentah di atas 31 MB ditekan menjadi 5,0 MB (efisiensi unduhan lebih dari 83 persen) dengan dekompresi WebAssembly asinkron di latar belakang.
3. **Sensor Giroskop & Paralaks Berlapis:** Membaca gerakan kursor desktop serta sensor giroskop ponsel melalui penyaringan sinyal halus untuk menciptakan kedalaman spasial alami.
4. **Kompositor Sentuh Adaptif & Pembatas Beban GPU:** Membatasi rasio piksel perangkat secara cerdas (maksimal 1.5 pada desktop dan 1.0 pada seluler) untuk menjaga stabilitas frame rate dan mencegah panas berlebih.
5. **Tata Suara Spasial & Penyaji Node.js Mandiri:** Dilengkapi dukungan pemutaran audio Web Audio API serta server HTTP Node.js mandiri (`server.js`) dengan dukungan *HTTP 206 Partial Content*.

---

## Arsitektur Sistem

```mermaid
flowchart TD
    subgraph Client["Perangkat Pengguna"]
        Browser["Jendela Peramban"]
        Sensors["Sensor Gerak & Giroskop"]
        Input["Kursor & Sentuhan Layar"]
    end

    subgraph Engine["Mesin Inti Web WARDONE"]
        Router["Deteksi Kemampuan Perangkat"]
        Compositor["Kompositor Sentuh & Garis Waktu Gulir"]
        Filter["Penyaring Sinyal Sensor"]
    end

    subgraph Graphics["Saluran Grafis 3D"]
        Draco["Dekoder WebAssembly Draco"]
        Scene["Graf Objek 3D & Pencahayaan"]
        Renderer["Penyaji WebGL2 Three.js"]
    end

    subgraph Assets["Penyaji Aset Node.js"]
        Server["server.js Native HTTP"]
        Models["Model Geometri & Tekstur"]
        Audio["Berkas Audio Spasial"]
    end

    Browser --> Router
    Sensors --> Filter
    Input --> Filter
    Router --> Compositor
    Filter --> Scene
    Compositor --> Scene
    Server --> Models
    Server --> Audio
    Models --> Draco
    Draco --> Scene
    Scene --> Renderer
    Renderer --> Browser
    Audio --> Engine
```

---

## Saluran Grafis 3D dan Draco

| Tahap Pemrosesan | Spesifikasi Teknis | Dampak Performa |
| :--- | :--- | :--- |
| Kuantisasi Geometri Draco | Kompresi koordinat vertex dari 31+ MB ke 5,0 MB | Pengurangan beban unduhan lebih dari 83 persen |
| Dekompresi WebAssembly | Eksekusi asinkron sebelum frame pertama ditampilkan | Menghindari jeda antarmuka utama (*main thread*) |
| Pencahayaan Berbasis Fisik | Hemisfer alami serta peta lingkungan reflektif | Tampilan material realistis dengan beban shader terukur |
| Pembatas Rasio Piksel | Maksimal `1.5` desktop dan `1.0` seluler | Menjaga kelancaran gerak dan kestabilan suhu GPU |

---

## Struktur Direktori

```text
wardone-website/
├── public/
│   ├── assets/                      # Cover banner, model 3D Draco, tekstur, audio
│   ├── vendor/                      # Pustaka Three.js & dekoder lokal
│   ├── index.html                   # Dokumen utama web interaktif
│   ├── main.js                      # Orkestrator adegan & siklus interaksi
│   ├── mascot.js                    # Pengendali karakter 3D WebGL2
│   ├── parallax.js                  # Mesin kedalaman paralaks & sensor giroskop
│   ├── audio.js                     # Pengelola tata suara spasial Web Audio API
│   └── style.css                    # Sistem desain & tata letak responsif
├── src/                             # Komponen antarmuka modular Svelte
├── server.js                        # Server HTTP Node.js mandiri
├── package.json                     # Konfigurasi modul & skrip eksekusi
├── LICENSE                          # Lisensi MIT
└── README.md                        # Dokumentasi teknis platform
```

---

## Panduan Menjalankan Secara Lokal

1. Kloning repositori ke perangkat lokal:

```bash
git clone https://github.com/YerikhoArfensiasEffendi/wardone-website.git
cd wardone-website
```

2. Jalankan server lokal Node.js (memerlukan Node.js versi 18 atau lebih baru):

```bash
npm start
```

3. Buka alamat lokal yang ditampilkan di terminal untuk meninjau pengalaman 3D WebGL secara penuh.

---

## Pengembang dan Lisensi

Dirancang dan dikembangkan oleh **[Yerikho Arfensias Effendi](https://github.com/YerikhoArfensiasEffendi)** untuk komunitas **WARDONE**.

Proyek ini dirilis di bawah ketentuan **MIT License**. Keterangan lengkap tersedia pada berkas [LICENSE](./LICENSE).

Hak cipta &copy; 2026 **Yerikho Arfensias Effendi**.
