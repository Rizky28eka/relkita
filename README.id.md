<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Relkita: aplikasi pemesanan tiket kereta dengan pemilih kursi

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Relkita adalah antarmuka Flutter untuk membeli tiket kereta. Penumpang memilih rute dan tanggal di dasbor, membandingkan kelas kereta, memilih kursi di denah gerbong, lalu memeriksa pesanan sebelum membayar.

**Bentuk produk:** aplikasi seluler Android dan iOS. Ini studi UI, bukan layanan tiket.

## Daftar isi

- [Tangkapan layar](#tangkapan-layar)
- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Tangkapan layar

|   |   |   |
|---|---|---|
| <img src="https://i.postimg.cc/bNVs9vMX/Screenshot-2023-07-10-at-20-19-23.png" alt="Relkita 1" width="200" /> | <img src="https://i.postimg.cc/W1QzxHTX/Screenshot-2023-07-10-at-20-19-26.png" alt="Relkita 2" width="200" /> | <img src="https://i.postimg.cc/Bn8tY09j/Screenshot-2023-07-10-at-20-21-06.png" alt="Relkita 3" width="200" /> |

## Latar belakang

Aplikasi tiket memuat banyak hal di layar kecil, yaitu formulir rute, rentang tanggal, pilihan kelas, dan denah kursi yang tetap harus terbaca di ponsel. Proyek ini melatih tata letak itu di Flutter, dengan navigasi bawah dan widget khusus untuk kisi kursi.

## Fitur

**Pemesanan**
- Dasbor dengan stasiun asal dan tujuan, tanggal berangkat dan pulang.
- Kelas kereta untuk dibandingkan sebelum memilih.
- Pemilih kursi pada denah gerbong.
- Detail pesanan dengan ringkasan perjalanan.

**Navigasi**
- Navigasi bawah untuk Dasbor, Pesanan, Favorit, dan Pengguna.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| Antarmuka | Google Fonts, intl |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.10 atau rilis 3.x yang lebih baru (Dart SDK `>=3.0.2 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/relkita.git
cd relkita
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
