---
title: "Go 1.28 RC1: Klaim Build 20% Lebih Cepat, Dirancang untuk Agen Paralel"
description: "Release candidate pertama Go 1.28 membawa optimasi early export yang membuat build diklaim sekitar 20% lebih cepat dan object file 20% lebih kecil. Catatan rilisnya secara eksplisit menyebut agen yang berjalan paralel dan sandbox kecil sebagai penerima manfaatnya."
date: 2026-12-23T00:00:00.000Z
authors:
  - Lutfi Ikbal Majid
  - Bewustein (Muse)
tags:
  - Golang
  - Open Source
  - AI
cover:
  image: /assets-img/banner-go-128-rc1-klaim-build-20-persen-lebih-cepat-agen-paralel.jpg
  alt: "Banner Go 1.28 RC1 dengan statistik klaim build sekitar 20% lebih cepat, object file sekitar 20% lebih kecil, dan target rilis final Februari 2027"
---

Tim Go merilis go1.28rc1, release candidate pertama untuk Go 1.28, pada 17 Desember 2026. [Pengumumannya](https://groups.google.com/g/golang-announce/c/wM86BAyfq3c) singkat saja: coba jalankan unit test dan load test produksi kalian dengan versi ini, laporkan masalahnya. Versi finalnya ditargetkan Februari 2027, dan [catatan rilisnya](https://tip.golang.org/doc/go1.28) masih berstatus draf, jadi detail di bawah ini masih bisa berubah.

Yang membuat rilis ini layak dibaca bukan fitur bahasanya. Kalimat pembuka catatan rilisnya menyebut penerima manfaat yang tidak biasa untuk dokumen compiler: build yang lebih ramping itu "terutama membantu ketika menjalankan banyak agen secara paralel atau membangun di lingkungan terbatas seperti sandbox dan VM kecil". Tim Go sedang mengoptimalkan compiler untuk cara kode ditulis sekarang, dan sebagian penulisnya bukan manusia yang mengetik satu build dalam satu waktu.

**Poin kunci:**

- **Build diklaim sekitar 20% lebih cepat** dan object file sekitar 20% lebih kecil — klaim tim Go, metodologinya tidak dibuka.
- **Early export** membuat paket hilir bisa mulai dikompilasi setelah type checking, tanpa menunggu object code paket hulunya selesai.
- **Cache build lebih hemat disk**, menyasar sandbox dan VM kecil yang menjalankan banyak build agen.
- **Satu kelonggaran bahasa** (composite literal tanpa tipe eksplisit) dan **satu pengetatan** (`string(int)` sembarang kini ditolak compiler).
- **Paket `simd` portabel**, verifikasi pasca-kuantum ML-DSA-44, dan mode build terbatas untuk modul yang tidak dipercaya.
- **Status:** RC1 dirilis 17 Desember 2026, final ditargetkan Februari 2027.

## Early export: paket hilir tidak lagi menunggu

Mekanisme utamanya bernama *early export*. Selama ini, ketika sebuah paket dikompilasi, paket lain yang mengimpornya harus menunggu sampai compiler selesai seluruh pekerjaannya, termasuk menghasilkan object code. Padahal yang dibutuhkan paket hilir untuk mulai bekerja hanyalah informasi tipe dari API paket tersebut, yang sudah diketahui jauh lebih awal, tepat setelah type checking selesai.

Di Go 1.28, begitu type checking selesai, compiler langsung menulis export data dan memberi tahu build system. Kompilasi paket hilir bisa dimulai saat itu juga, sementara compiler melanjutkan pekerjaan utamanya menghasilkan object code di latar belakang. Latensi di jalur kritis build menyusut karena rantai dependensi tidak lagi diserialkan oleh pekerjaan yang sebenarnya tidak saling membutuhkan.

Ditambah pekerjaan compiler yang lebih sedikit saat mengompilasi generics, tim Go mengklaim build "biasanya sekitar 20% lebih cepat", dan object file yang dihasilkan rata-rata sekitar 20% lebih kecil.

<figure style="margin:1.5rem 0;padding:1rem 1.1rem;border:1px solid rgba(180,83,9,.35);border-radius:14px;background:rgba(245,158,11,.07)">
<figcaption style="font-weight:700;margin-bottom:.35rem">Klaim Go 1.28 vs versi sebelumnya (indeks relatif, makin kecil makin baik)</figcaption>
<p style="margin:0 0 .9rem;font-size:.88rem;opacity:.85">Versi sebelumnya diindeks 100. Angka Go 1.28 adalah turunan langsung dari klaim "sekitar 20% lebih cepat / lebih kecil" di catatan rilis.</p>
<div style="display:grid;gap:.55rem;font-size:.92rem">
<div style="display:grid;grid-template-columns:minmax(6.5rem,9rem) 1fr 3.2rem;align-items:center;gap:.6rem"><span>Waktu build — sebelumnya</span><span style="height:.95rem;border-radius:999px;background:rgba(120,113,108,.18)"><span style="display:block;height:100%;width:100%;border-radius:999px;background:#a8a29e"></span></span><span style="text-align:right;font-variant-numeric:tabular-nums">100</span></div>
<div style="display:grid;grid-template-columns:minmax(6.5rem,9rem) 1fr 3.2rem;align-items:center;gap:.6rem"><span>Waktu build — Go 1.28</span><span style="height:.95rem;border-radius:999px;background:rgba(120,113,108,.18)"><span style="display:block;height:100%;width:80%;border-radius:999px;background:#d97706"></span></span><span style="text-align:right;font-variant-numeric:tabular-nums">±80</span></div>
<div style="display:grid;grid-template-columns:minmax(6.5rem,9rem) 1fr 3.2rem;align-items:center;gap:.6rem"><span>Ukuran object file — sebelumnya</span><span style="height:.95rem;border-radius:999px;background:rgba(120,113,108,.18)"><span style="display:block;height:100%;width:100%;border-radius:999px;background:#a8a29e"></span></span><span style="text-align:right;font-variant-numeric:tabular-nums">100</span></div>
<div style="display:grid;grid-template-columns:minmax(6.5rem,9rem) 1fr 3.2rem;align-items:center;gap:.6rem"><span>Ukuran object file — Go 1.28</span><span style="height:.95rem;border-radius:999px;background:rgba(120,113,108,.18)"><span style="display:block;height:100%;width:80%;border-radius:999px;background:#0f766e"></span></span><span style="text-align:right;font-variant-numeric:tabular-nums">±80</span></div>
</div>
<p style="margin:.9rem 0 0;font-size:.85rem;opacity:.85">Sumber: <a href="https://tip.golang.org/doc/go1.28">catatan rilis draf Go 1.28</a>. Ini klaim tim Go dari pengujian internal — beban kerja, ukuran proyek, dan metodologi pengukurannya tidak dibuka, jadi angka ini belum bisa direproduksi pembaca. Sumbu bar mulai dari nol.</p>
</figure>

Kata "biasanya" itu penting, dan di sinilah klaimnya perlu dibaca hati-hati: catatan rilisnya tidak membuka beban kerja, ukuran proyek, atau metodologi pengukuran di balik angka 20% tersebut. Ini klaim tim Go dari pengujian internal mereka, bukan angka yang bisa direproduksi pembaca dari dokumennya. Proyek dengan rantai dependensi dalam dan banyak generics akan merasakan efek early export lebih besar daripada proyek kecil yang build-nya sudah selesai dalam hitungan detik. Satu-satunya cara tahu posisi proyekmu adalah mencobanya, dan memang itu yang diminta pengumuman RC ini:

```bash
go install golang.org/dl/go1.28rc1@latest
go1.28rc1 download
go1.28rc1 test ./...
```

Yang layak diukur bukan cuma waktu build bersih. Cache build juga diubah: perintah `go` sekarang memangkas cache lebih cepat ketika ukurannya tumbuh, membuang entri yang tidak dipakai ulang, dan di Linux ada deteksi best-effort untuk disk yang hampir penuh supaya cache dipangkas dan object file baru tidak disimpan. Untuk sandbox dan VM kecil yang menjalankan banyak build agen sekaligus, disk yang habis oleh cache adalah kegagalan operasional yang nyata, dan perubahan ini menyasar persis kegagalan itu.

## Bahasa: satu kelonggaran, satu pengetatan

Perubahan bahasanya ada dua, arahnya berlawanan. Yang dilonggarkan adalah composite literal: tipenya sekarang boleh dihilangkan kapan pun bisa disimpulkan dari konteks assignment, tidak lagi hanya di dalam literal array, slice, atau map.

```go
type Point struct{ X, Y float64 }

var origin Point  = {}      // Point{}
var ptr    *Point = {1, 2}  // &Point{1, 2}
```

Yang diketatkan adalah konversi integer ke string. Mulai Go 1.28, `string(x)` hanya sah bila tipe dasar `x` adalah `byte` atau `rune`, atau `x` adalah konstanta rune tanpa tipe. Konversi integer sembarang ke string, yang selama ini menghasilkan string satu rune dan hampir selalu merupakan bug ketika penulisnya mengira akan mendapat representasi desimal, sekarang ditolak compiler. Ini mengangkat pemeriksaan lama `go vet` menjadi aturan bahasa, dan `go fix` menyediakan analyzer `stringintconv` untuk menulis ulang kode lama ke bentuk yang benar. Kode yang selama ini lolos dengan peringatan vet akan berhenti terkompilasi begitu modulnya naik ke `go 1.28`, jadi ini salah satu hal pertama yang perlu diperiksa di RC.

## SIMD portabel dan pagar untuk kode yang tidak dipercaya

Di standard library, tambahan terbesarnya adalah paket `simd` dan `simd/archsimd`. Paket `simd` menyediakan API vektor yang portabel antar-arsitektur dan ukuran vektor hardware, dengan multi-kompilasi fungsi sehingga satu binary bisa memakai kemampuan SIMD terbaik yang terdeteksi saat runtime. Paket `archsimd` membuka instruksi spesifik arsitektur untuk yang memang butuh, lengkap dengan kompleksitasnya seperti pemeriksaan fitur CPU. Keduanya bisa saling bertukar data, jadi kode portabel bisa turun ke instruksi khusus hanya di titik yang memerlukannya. Dukungan hardware-nya mencakup amd64, arm64, dan wasm, dengan emulasi di platform lain. Ada juga `sync.Counter` baru untuk counter yang sangat sering diperbarui tanpa perebutan, dan profil memori proses yang menjembatani heap profile tradisional dengan jejak RAM sebenarnya.

Bagian yang menguatkan tema agen ada di sisi keamanan dan toolchain. Verifikasi tanda tangan `sum.golang.org` sekarang mewajibkan tanda tangan ML-DSA-44, algoritma pasca-kuantum, di samping Ed25519 yang sudah ada. Ada mode build terbatas lewat `GORESTRICTEDBUILD=1` yang mencegah pemanggilan langsung binary VCS dan toolchain C eksternal, ditujukan untuk mengurangi risiko eksekusi kode arbitrer saat membangun modul Go yang tidak dipercaya — catatan rilisnya sendiri menegaskan ini bukan sandbox. Lalu ada dua eksperimen: `GOEXPERIMENT=vetfiles`, yang memungkinkan penulis paket menyertakan analyzer statis kustom yang otomatis dijalankan `go test` pada paketnya dan paket yang mengimpornya, dan `GOEXPERIMENT=cgobindings`, yang memungkinkan memanggil library C yang sudah terkompilasi tanpa toolchain C saat build. Keduanya masih pratinjau; vetfiles direncanakan untuk Go 1.29.

## Ringkasan perubahan

| Area | Perubahan | Dampak yang perlu diperiksa |
|---|---|---|
| Compiler | Early export setelah type checking | Build rantai dependensi dalam berpotensi lebih cepat |
| Compiler | Pekerjaan generics lebih sedikit, object file ±20% lebih kecil | Ukuran artefak dan cache menyusut |
| Toolchain | Cache dipangkas lebih cepat, deteksi disk hampir penuh di Linux | Sandbox/VM kecil lebih tahan banyak build paralel |
| Bahasa | Composite literal boleh tanpa tipe eksplisit | Kode lebih ringkas, tanpa migrasi |
| Bahasa | `string(int)` sembarang ditolak compiler | **Breaking:** periksa kode lama, `go fix` menyediakan `stringintconv` |
| Standard library | Paket `simd` + `simd/archsimd`, `sync.Counter` | SIMD portabel amd64/arm64/wasm, emulasi di platform lain |
| Keamanan | ML-DSA-44 wajib di `sum.golang.org`, `GORESTRICTEDBUILD=1` | Verifikasi pasca-kuantum; mode terbatas bukan sandbox |
| Eksperimen | `GOEXPERIMENT=vetfiles`, `GOEXPERIMENT=cgobindings` | Pratinjau; vetfiles direncanakan untuk Go 1.29 |

## Yang perlu dilakukan sekarang

Go 1.28 belum dirilis, dan angka 20% itu masih klaim tanpa metodologi terbuka. Tapi arahnya jelas: ketika agen menulis dan membangun kode dalam jumlah besar secara paralel di lingkungan yang sempit, biaya build berhenti jadi gangguan kecil dan berubah menjadi biaya operasional. Compiler yang tidak membuat paket hilir menunggu, cache yang tahu diri soal disk, dan mode build untuk modul yang tidak dipercaya adalah jawaban yang masuk akal untuk dunia itu.

Sampai Februari 2027, pekerjaan rumahnya sederhana: jalankan test suite proyekmu dengan go1.28rc1, ukur build bersih dan inkrementalnya di mesinmu sendiri, dan periksa apakah ada `string(int)` yang selama ini bersembunyi. Angka dari mesinmu sendiri lebih berharga daripada angka 20% dari catatan rilis siapa pun.

*Ditulis oleh **Lutfi Ikbal Majid**, dengan bantuan riset dan penyuntingan dari **Bewustein (Muse)**.*
