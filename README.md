# PuzzleCam — Tangkap dengan Gestur

Aplikasi bilik foto yang dikendalikan dengan gestur tangan dan berjalan sepenuhnya di browser. Tanpa instalasi, backend, atau dependensi yang perlu dipasang.

---

## **DESKRIPSI**

PuzzleCam mengambil foto dengan tangan sebagai "bingkai", mengubahnya menjadi puzzle 3x3 dengan efek foto hitam putih, dan memungkinkan puzzle disusun menggunakan gestur pinch. Setelah selesai, hasilnya dikumpulkan dalam tira foto yang dapat disimpan atau dicetak sebagai satu kolase memanjang.

---

## **PERSYARATAN SISTEM**

- **Browser:** Chrome atau Edge (disarankan), Firefox
- **Perangkat keras:** Webcam
- **Koneksi internet:** Diperlukan untuk memuat model MediaPipe (~10MB, hanya pertama kali)
- **Server lokal:** Diperlukan untuk menjalankan aplikasi (tidak dapat dibuka langsung sebagai file)

---

## **INSTALASI DAN KONFIGURASI**

### 1. Kloning repositori

```bash
git clone https://github.com/mishu006/Puzzle.git
cd Puzzle
```

### 2. Jalankan server lokal

Aplikasi menggunakan modul ES dan akses kamera, sehingga harus berjalan melalui HTTP.

Pasang ekstensi [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) di VS Code lalu klik **Go Live**.

### 3. Buka di browser

```
http://localhost:5500
```

Izinkan akses kamera saat diminta oleh browser.

---

## **STRUKTUR PROYEK**

```
Puzzle/
├── index.html        # Titik masuk aplikasi
├── app.js            # Logika lengkap (pelacakan, puzzle, galeri)
├── css/
│   └── styles.css    # Gaya dan tata letak
└── .gitignore
```

---

## **GESTUR KONTROL**

| Gestur | Aksi |
|---|---|
| Kedua tangan melakukan pinch | Bekukan area dan mulai hitung mundur |
| Satu tangan melakukan pinch pada keping | Seret keping puzzle |
| Kepalan tangan (tahan) | Simpan puzzle yang selesai / Atur ulang papan |

---

## **LOGIKA APLIKASI**

1. Tunjukkan kedua tangan ke kamera dan lakukan pinch untuk menentukan bingkai pengambilan
2. Tahan pinch selama hitung mundur — foto akan diambil otomatis
3. Foto dibagi menjadi puzzle 3x3 dengan filter bilik foto hitam putih
4. Susun ulang keping dengan gestur pinch
5. Setelah selesai, kepalkan tangan untuk menyimpannya ke tira dengan animasi pecahan
6. Ambil foto sebanyak yang diinginkan, lalu klik **Selesai** untuk menyimpan (PNG) atau mencetak kolase memanjang dari semua foto

---

## **TEKNOLOGI**

- **[MediaPipe Tasks Vision](https://developers.google.com/mediapipe)** `v0.10.14` — deteksi landmark tangan
- **Canvas 2D API** — rendering, keping puzzle, efek bilik foto
- **JavaScript (ES Modules)** — tanpa framework
- **CSS Custom Properties** — tema dan tata letak

Semua dependensi eksternal dimuat melalui CDN. Tidak diperlukan instalasi tambahan.

---

## **PANDUAN PEMECAHAN MASALAH**

### **Kamera tidak menyala**

Pastikan tidak ada aplikasi lain (Teams, Zoom, Discord, dan lainnya) yang menggunakan kamera di latar belakang.

### **Aplikasi tidak memuat model**

Periksa koneksi internet Anda. Model MediaPipe (~10MB) diunduh dari `storage.googleapis.com` dan runtime dari `cdn.jsdelivr.net`. Jika salah satu domain tersebut diblokir jaringan Anda, aplikasi tidak dapat dimulai.

### **Aplikasi menampilkan layar hitam**

Pastikan Anda membuka aplikasi dari server lokal (HTTP), bukan langsung sebagai file dari penjelajah file.

### **Gestur pinch tidak terdeteksi**

Pastikan pencahayaan cukup dan kedua tangan terlihat oleh kamera. Dekatkan telunjuk dan ibu jari hingga titik kuning di layar aktif.

---

## **KOMPATIBILITAS BROWSER**

| Browser | Dukungan |
|---|---|
| Chrome / Edge | Disarankan |
| Firefox | Kompatibel |
| Safari | Terbatas (mungkin memerlukan izin tambahan) |
| Seluler | Terbatas (disarankan menggunakan desktop) |

---

## **LISENSI**

MIT — bebas digunakan, dimodifikasi, dan dibagikan.
