---
title: "Kilat Space: Empat Framework, Satu Perilaku yang Sama"
description: "Saya merilis Kilat Space, empat web framework di Go, Rust, Bun/JS, dan Python yang berperilaku sama di permukaan operasionalnya: format error, metrics, healthcheck, dan middleware yang seragam, tanpa mengorbankan performa native tiap bahasa."
date: 2026-12-15T00:00:00.000Z
authors:
  - Lutfi Ikbal Majid
  - Bewustein (Muse)
lang: id
pair: 2026-12-15-en-kilat-space-four-frameworks-one-behavior
tags:
  - Go
  - Rust
  - Bun
  - Python
  - open source
cover:
  image: /assets-img/banner-kilat-space-empat-framework-satu-perilaku.jpg
  alt: Banner informatif Kilat Space — empat framework Go, Rust, Bun/JS, dan Python dengan perilaku operasional yang sama, benchmark wrk di Apple M3
---

Hari ini saya merilis **Kilat Space** ke publik: empat web framework sekaligus, masing-masing di Go, Rust, Bun/Edge JS, dan Python. Keempatnya sudah live di registry ekosistemnya — pkg.go.dev, crates.io, npm, dan PyPI — lengkap dengan dokumentasi.

Kenapa empat sekaligus? Karena masalah yang mau saya selesaikan memang muncul justru saat bahasanya lebih dari satu. Di arsitektur polyglot microservices, tiap bahasa biasanya datang dengan format error sendiri, kebiasaan middleware sendiri, konvensi healthcheck sendiri, sampai cara testing yang berbeda-beda. Tim akhirnya menghabiskan waktu menyeragamkan hal-hal dasar itu berulang kali, di setiap service, di setiap bahasa.

Kilat Space membalik urutannya. Perilaku operasionalnya diseragamkan dari awal, sementara mesin di bawahnya tetap native di tiap bahasa.

## Yang seragam di keempatnya

Di permukaan, keempat framework ini berperilaku sama. Error memakai RFC 7807 Problem Details (`application/problem+json`), metrics Prometheus tersedia di `/metrics`, healthcheck di `/livez` dan `/readyz`, dan dokumentasi OpenAPI di `/openapi.json` dan `/docs`. Middleware keamanannya juga satu paket yang sama: CORS, Helmet, CSRF, JWT, rate limit, gzip, ETag, cache, graceful shutdown, dan in-memory testing untuk menulis test tanpa menyalakan server sungguhan.

Routingnya mengikuti pola yang sama pula: static map O(1) untuk rute tetap, radix/trie untuk rute berparameter, route grouping, fallback 404/405, dan static/SPA serving.

Buatku bagian ini justru intinya. Parity yang saya kejar bukan parity fitur di brosur, tapi parity perilaku yang terasa saat service-nya sudah jalan di production dan ada yang perlu di-debug jam dua pagi.

## Empat framework-nya

**[KilatGo](https://haslab-dev.github.io/KilatGo/)** mengejar parity dengan Go Fiber v3, tapi dengan nol dependensi pihak ketiga dan engine HTTP/1.1 zero-alloc yang saya tulis sendiri. Install: `go get github.com/Haslab-dev/KilatGo@v0.6.0`.

**[KilatRS](https://haslab-dev.github.io/KilatRs/)** mengejar parity Axum 0.8 di atas hyper 1.13 dan tokio 1.54, dengan typed extractors seperti `Path`, `Query`, `Json`, dan `State`. Install: `cargo add kilatrs`.

**[KilatJS](https://haslab-dev.github.io/KilatJS/)** mengejar parity Hono v4 dan Elysia, dengan Bun AOT, entry `kilatjs/edge` untuk Cloudflare Workers, dan `kilatjs/jsx` tanpa dependensi. Install: `bun add kilatjs` atau `npm i kilatjs`.

**[KilatPy](https://haslab-dev.github.io/KilatPy/)** mengejar parity FastAPI, ditambah lapisan AI-native di atas Granian RSGI (Rust), orjson, dan Pydantic v2. Install: `uv add kilatpy` atau `pip install kilatpy`.

*Pembaruan 17 Desember 2026: sehari setelah launch, keempatnya sudah naik versi jauh — KilatGo v0.6.0, KilatRS 0.6.0, KilatJS 0.7.0, dan KilatPy 0.6.0, semuanya terbit 16 Desember di registry masing-masing. Perintah install di atas mengambil versi terbaru itu.*

## Angka benchmark-nya, dengan metodologinya

Angka di bawah ini hasil pengukuran saya sendiri memakai `wrk` di Apple M3, dirata-rata dari skenario-skenario yang saya jalankan di tiap ekosistem, pada build saat launch 15 Desember 2026 — jadi bukan angka versi 0.6/0.7, yang belum saya ukur ulang. Jadi ini bukan benchmark independen, dan hasilnya tentu bisa berbeda di mesin, beban, dan pola rute yang lain. Saya cantumkan supaya klaim performanya bisa diperiksa, bukan sekadar dipercaya.

KilatGo mencatat rata-rata 135.962 req/s, sekitar 99,1% dari Go Fiber yang 137.194 req/s, dan lebih cepat dari Fiber di skenario `GET /json` dan `GET /id/:id`. KilatJS rata-rata 107.781 req/s di Bun 1.4.4, di depan Elysia (106.804) dan Hono (102.875), dan bundle-nya 16,6 KiB gzip lebih kecil dari Hono pada aplikasi Cloudflare Worker sungguhan. KilatRS rata-rata 106.915 req/s, sedikit di atas Axum 0.8.9 yang 106.021 req/s. KilatPy rata-rata 66.643 req/s, sekitar 2,65 kali FastAPI yang 25.145 req/s.

Yang paling saya perhatikan dari angka-angka itu sebenarnya bukan siapa nomor satu. Selisihnya tipis di Go, Rust, dan JS, dan itu memang targetnya: parity perilaku tidak harus dibayar dengan performa yang tertinggal jauh dari framework mapan di ekosistem masing-masing. Di Python selisihnya besar karena Granian dan orjson memang mengangkat lantai performanya.

## Yang saya tunggu sekarang

Rilis ini masih versi awal di keempatnya, jadi yang paling saya butuhkan adalah pemakaian sungguhan: API design yang terasa janggal, edge case yang belum tertangani, atau metodologi benchmark yang menurutmu kurang adil. Dokumentasi keempatnya terhubung dari tautan di atas, dan issue serta PR terbuka di repo masing-masing.

*Ditulis oleh **Lutfi Ikbal Majid**, dengan bantuan riset dan penyuntingan dari **Bewustein (Muse)**.*
