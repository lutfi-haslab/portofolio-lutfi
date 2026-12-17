---
title: "Anthropic Akhirnya Punya SDK Rust Resmi, Masih Beta"
description: "Anthropic merilis SDK Rust resmi untuk Claude API dalam beta publik pada 16 Desember 2026, mengambil alih nama crate anthropic dari SDK komunitas. Typed tool use-nya menarik, status beta-nya perlu dihormati."
date: 2026-12-16T00:00:00.000Z
authors:
  - Lutfi Ikbal Majid
  - Bewustein (Muse)
tags:
  - Rust
  - Anthropic
  - AI
  - open source
cover:
  image: /assets-img/banner-anthropic-sdk-rust-resmi-masih-beta.jpg
  alt: Banner informatif SDK Rust resmi Anthropic — versi 0.1.0 beta publik, syarat Rust 1.94.1 ke atas, enam integrasi platform cloud
---

Pada 16 Desember 2026, Anthropic merilis [SDK Rust resmi untuk Claude API](https://github.com/anthropics/anthropic-sdk-rust) dalam beta publik, versi 0.1.0, lisensi Apache 2.0. Instalasi cukup `cargo add anthropic`, ditemani runtime Tokio. Kedengarannya seperti kabar kecil, sekadar satu bahasa lagi masuk daftar SDK. Tapi buat yang menulis Rust, ini menutup lubang yang sudah lama terasa: sebelumnya pilihan resminya tidak ada, jadi orang memelihara wrapper HTTP sendiri atau memakai crate komunitas.

Nama crate-nya sendiri bercerita. `anthropic` di crates.io sebelumnya milik SDK komunitas buatan Abdelhamid Bakhta, versi 0.0.9 ke bawah, yang sekarang diarsipkan setelah namanya diserahkan ke Anthropic. README resminya berterima kasih secara eksplisit, dan itu detail yang saya hargai: serah terima nama paket adalah momen rawan di ekosistem mana pun, dan di sini dilakukan terbuka, lengkap dengan jalan mundur `anthropic = "0.0.9"` bagi yang masih memakai yang lama. API-nya berbeda total, jadi pindah berarti menulis ulang panggilan, bukan mengganti import.

## Yang membuatnya terasa Rust, bukan sekadar port

SDK yang digenerate dari spesifikasi OpenAPI biasanya terasa seperti itu: tipenya ada, tapi ergonominya bahasa lain. Bagian yang paling menjanjikan dari [dokumentasi resminya](https://platform.claude.com/docs/en/api/sdks/rust) adalah tool use dan structured outputs yang bertumpu pada tipe Rust sendiri. Skema JSON untuk input tool diturunkan dari tipe lewat `schemars`, termasuk dari doc comment-nya, dan `parse_input()` mengembalikan input tool call sebagai tipe itu. Structured outputs bekerja dengan cara yang sama: `parse()` meminta Claude membalas JSON yang cocok dengan tipe Rust kamu, lalu mendeserialisasikannya.

Itu pola yang benar untuk Rust. Skema yang ditulis tangan sebagai JSON terpisah dari tipe yang memakainya akan drift, cepat atau lambat. Menurunkan skema dari tipe membuat compiler ikut menjaga konsistensinya, dan perubahan field jadi error kompilasi, bukan kejutan runtime.

Sisanya kelengkapan yang memang diharapkan dari SDK resmi: async penuh, streaming dengan accumulator yang sekalian membangun pesan final, retry bawaan sampai dua kali untuk error koneksi, timeout, 408, 409, 429, dan 5xx dengan menghormati header `retry-after` dan `x-should-retry`, pagination, upload file, middleware, logging lewat `tracing`, span OpenTelemetry lewat Cargo feature, dan mock client untuk pengujian lewat feature `test-util`. Integrasi platformnya juga langsung lengkap sejak awal: Amazon Bedrock, Claude Platform on AWS, Claude Models on Google Cloud dua varian pengelolaan, dan Microsoft Foundry, masing-masing di balik Cargo feature sendiri. Enam baris di tabel platformnya menunjukkan SDK ini tidak dirilis sebagai eksperimen sampingan.

Ada satu detail forward compatibility yang patut dicatat. Fitur API yang belum punya tipe di SDK tetap bisa dipakai lewat `extra_field()` untuk mengirim parameter dan `field()` untuk membaca respons, dan endpoint yang belum ada metodenya bisa dipanggil lewat `get()`/`post()` generik. Untuk SDK beta yang mengejar API yang bergerak cepat, katup pelepas seperti itu membedakan "belum didukung" dari "tidak bisa".

## Beta artinya beta

Peringatannya ditulis jelas di README dan dokumentasi: sebelum 1.0, rilis minor boleh membawa breaking changes. Itu bukan formalitas. Artinya versi harus di-pin, changelog dibaca sebelum naik versi, dan kode yang mengandalkan SDK ini sebaiknya dibungkus lapisan tipis sendiri supaya perubahan API tidak menyebar ke seluruh codebase.

Syarat lingkungannya juga tidak ringan. Rust minimum 1.94.1, runtime Tokio untuk HTTP client bawaan, dan compiler C untuk library TLS bawaan. Bagi proyek Rust yang sudah hidup di Tokio, itu wajar. Bagi yang mengejar binary statis musl tanpa dependensi C, syarat compiler C ini perlu diuji di pipeline build sejak awal, bukan ditemukan saat rilis. Dokumentasi menyebut feature `native-tls` sebagai alternatif TLS sistem, tapi itu mengganti satu ketergantungan platform dengan yang lain, bukan menghilangkannya.

Anthropic juga tidak menerbitkan benchmark latensi atau throughput untuk SDK ini. Jadi tidak ada dasar mengklaimnya lebih cepat dari wrapper buatan sendiri; yang dijual di sini adalah tipe, kelengkapan, dan pemeliharaan resmi, bukan angka performa.

## Kenapa ini penting di luar Anthropic

SDK resmi adalah sinyal soal bahasa mana yang dianggap serius oleh penyedia API. Python dan TypeScript selalu dapat duluan, Go menyusul, dan Rust selama ini sering berhenti di crate komunitas, betapapun bagusnya. Ketika Anthropic merawat sendiri crate Rust-nya, dengan typed tool use dan OpenTelemetry sejak versi pertama, pesannya adalah aplikasi Rust yang memanggil model bukan lagi kasus pinggiran.

Buatku ukurannya sederhana: SDK resmi yang bagus mengurangi kode perekat yang harus dipelihara sendiri, dan kode perekat adalah tempat bug retry, parsing streaming, dan skema tool bersembunyi. Versi 0.1.0 ini sudah membawa semua bagian itu. Yang belum bisa dinilai hari ini adalah kecepatan Anthropic menutup celah fitur dan seberapa menyakitkan breaking changes menuju 1.0. Itu yang akan menentukan apakah beta ini layak masuk produksi sekarang, atau cukup di-pin dan ditonton dulu.

*Ditulis oleh **Lutfi Ikbal Majid**, dengan bantuan riset dan penyuntingan dari **Bewustein (Muse)**.*
