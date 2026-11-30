---
title: "Anthropic Pindah Messages API ke Rust — dan Verifikasi yang Jadi Pekerjaan Beratnya"
description: "Anthropic memindahkan Messages API dari Python ke Rust: CPU per request turun sekitar 70% dan median time to first token turun sekitar 20%. Yang menarik bukan angkanya, melainkan cara mereka membuktikan Rust-nya berperilaku sama — dengan menjadikan produksi itu sendiri sebagai verifier."
date: 2026-11-30T00:00:00.000Z
authors:
  - Lutfi Ikbal Majid
  - Bewustein (Muse)
tags:
  - Anthropic
  - Rust
  - Claude
cover:
  image: /assets-img/banner-anthropic-messages-api-rust-verifikasi-bottleneck.jpg
  alt: Banner informatif migrasi Messages API Anthropic ke Rust — CPU 70% lebih hemat, trafik naik 1.800×, hanya 25% input produksi yang cocok saat tes lolos 98%
---

Pada 2024, seorang engineer Anthropic mengusulkan memindahkan Messages API dari Python ke Rust. Jawaban yang diterimanya, dikutip verbatim di postingan engineering Anthropic 25 November 2026, berbunyi: *"We are not rewriting the API in go or rust!"* Dua tahun kemudian API itu berjalan di Rust. Yang berubah di antara dua kalimat itu bukan pendapat soal bahasa pemrograman, melainkan soal siapa yang menulis kodenya — dan apa yang menjadi pekerjaan berat sesudah kode itu ditulis.

Messages API adalah jalur utama semua orang mencapai Claude: pelanggan API, Claude Code, dan Cowork melewatinya. API ini dibangun pada 2023 di Python, awalnya sesederhana yang digambarkan seorang engineer saat itu, "basically a request forwarder". Lalu trafiknya tumbuh sekitar 1.800 kali dari awal 2024 sampai musim gugur 2026, sementara setiap request makin banyak pekerjaannya: validasi, konversi ke prompt, tokenisasi, penyaringan classifier keamanan, lalu memilah stream token balasan menjadi teks, thinking, dan tool call. Python menagih overhead di setiap langkah itu — setiap kali membuat objek, membebaskan memori, atau menyerahkan pekerjaan ke task berikutnya.

## Percobaan tambal sulam yang tidak sepadan

Anthropic tidak langsung menulis ulang semuanya. Nasihat standar untuk kasus seperti ini adalah menulis ulang hanya bagian yang lambat, dan mereka mengikutinya: kode yang mem-parsing output model ditulis ulang di Rust, lalu dipanggil dari Python. Hasilnya, pemakaian CPU turun sekitar 8–10%. Kecil, tapi yang lebih menentukan adalah harganya: setiap token kini menyeberang batas Python–Rust tiga kali, menambah sumber overhead baru. Keuntungannya tidak sepadan dengan kompleksitas yang ditambahkan.

Di titik inilah Claude mengubah kalkulasi. Pada Mei 2026, menurut postingan itu, Claude menulis lebih dari 80% kode yang di-merge Anthropic. Claude menulis versi pertama jalur request inti API baru itu dalam waktu sekitar seminggu. Menulis kode bukan lagi pekerjaan yang mahal. Pertanyaannya bergeser: bagaimana membuktikan perilaku migrasi itu benar? "Verification, not generation, had become the bottleneck," tulis tim Anthropic.

## Tes lolos 98%, produksi cocok 25%

Anthropic punya sekitar 700 integration test. Masalahnya ada dua, dan keduanya penting karena sering tidak terlihat dari luar.

Pertama, tes-tes itu terikat pada implementasi Python. Integration test menjalankan API Python di dalam proses tes dan me-mock layanan seperti billing dan rate limiting di memori Python. Saat kode di-port ke Rust, tesnya ikut berubah — dan "lolos" bisa berarti kodenya benar, atau tesnya sudah diubah sedemikian rupa sehingga kode yang salah tetap lolos. Saat Anthropic mengaudit tes yang sudah di-port, mereka menemukan lebih dari 100 assertion yang melemah di tengah jalan.

Kedua, tesnya tidak lengkap. Messages API punya puluhan fitur; 20 opsi biner saja sudah menghasilkan lebih dari sejuta kombinasi — 12 hari pengujian dengan satu detik per tes, untuk satu model, sebelum prompt di dalamnya divariasikan. Engineer menguji subset yang berusaha mendekati produksi, dan proses itu pasti melewatkan kasus.

Selisihnya terlihat pada April 2026: API Rust lolos sekitar 98% tes, tapi ketika dibandingkan dengan trafik produksi, hanya sekitar seperempat input yang cocok dengan output Python. Sebagian selisihnya sepele tapi nyata — misalnya Python menulis JSON tool call dengan meng-escape karakter tertentu, seperti emoji, menjadi kode teks, sementara Rust menulis karakter itu apa adanya, sehingga dua prompt berbeda beberapa byte. Sebagian lagi soal bobot: di test suite setiap kasus dihitung sekali, sementara di trafik live satu bug umum muncul di setiap request yang memicunya.

## Produksi dijadikan oracle

Solusi Anthropic adalah shadowing: menjalankan request lewat kode lama dan kode baru, lalu membandingkan hasilnya. Dua asumsi umum tool shadowing tidak berlaku di sini. Request tidak boleh dihitung dua kali untuk limit dan tagihan pelanggan, dan Claude tidak deterministik — balasan bisa berbeda untuk input yang sama. Mereka mengatasinya dengan menjalankan model sekali saja, lalu me-replay output model yang sama ke Rust. Dengan begitu kedua versi bekerja dari output model yang identik, dan setiap tahap sebelum dan sesudah pemanggilan model bisa dibandingkan persis.

Ada satu batasan yang mereka pegang: mereka tidak membaca request pengguna atau balasan Claude. Yang dicatat hanya bentuk selisihnya — di mana selisih itu terjadi di layanan dan seberapa besar. Dua teknik yang dipakai: checkpointing, yang membandingkan hasil tiap tahap penanganan request langkah demi langkah, dan fingerprint, yang mencatat di mana selisih bermula di prompt dan berapa panjang selisihnya, sehingga satu bug cenderung meninggalkan sidik yang sama di setiap request yang terdampak. Bug bisa dikelompokkan berdasarkan sidiknya, lalu diprioritaskan.

## Tiga loop, satu gerbang manusia

Dari catatan selisih itu Anthropic membangun tiga loop verifikasi. Inner loop berjalan cepat di sandbox: agen menguji hipotesis dalam hitungan detik, tanpa memanggil model — pemeriksaan input membandingkan prompt yang dibangun kedua versi dalam waktu di bawah satu detik, dan pemeriksaan output menjalankan kedua versi terhadap model palsu dengan balasan yang sudah ditulis skripnya. Outer loop lebih lambat dan memvalidasi perbaikan di trafik produksi yang di-shadow, membandingkan deployment Rust dengan dan tanpa perbaikan. Memory loop mencatat pelajaran dari review dan pekerjaan agen, lalu menerapkannya ke setiap agen berikutnya.

Bagian yang paling saya sukai dari postingan ini adalah contoh ketika verifier justru memberi sinyal yang salah. Pada pertengahan Mei, salah satu selisih terbesar yang tersisa berasal dari web search: API produksi mengambil deskripsi tool web search dari layanan internal, API Rust belum memanggil layanan itu, jadi deskripsinya hilang dari prompt. Seorang agen mengusulkan jalan pintas: salin teksnya ke file yang bisa dibaca Rust. Prompt-nya cocok, verifier lokal lolos. Seorang engineer menolaknya — Rust tetap harus memanggil layanan itu sebelum peluncuran, dan workaround itu akan dibuang begitu saja. Verifier bisa memberi tahu apakah output cocok, tapi tidak bisa memberi tahu apakah perbaikannya cukup baik untuk di-ship. Di sinilah review manusia menjadi gerbang yang tidak bisa digantikan.

Memory loop juga yang mengubah satu koreksi menjadi aturan. Setelah engineer itu menetapkan aturan "port persis apa yang dilakukan Python", seorang agen membandingkan kode yang ada dengan aturan tersebut dan menemukan tujuh tempat lagi di mana port mengandalkan tebakan. Pada Juni, seorang agen menelusuri sekitar 60 komentar review tim, mengelompokkan masalah yang berulang, dan mengusulkannya sebagai aturan yang kemudian diedit dan disetujui engineer untuk CLAUDE.md. Pelajaran yang sama tidak perlu dibayar dua kali.

Hasil akhirnya, menurut Anthropic: API Rust memakai sekitar 70% lebih sedikit CPU per request dan memangkas median time to first token sekitar 20%. InfoWorld, yang meliput postingan yang sama, menyebut memori per request turun sekitar 80%. Menurut liputan atas postingan itu, trafik publik pindah ke Rust pada September 2026 — tanpa downtime dan tanpa membekukan pengembangan fitur, seperti yang ditekankan Anthropic sendiri.

## Kenapa ini bukan cerita "Rust lebih cepat dari Python"

Ada satu perbandingan di postingan itu yang layak digarisbawahi. Ketika Bun bermigrasi dari Zig ke Rust — topik yang saya tulis di blog ini 4 November lalu — test suite-nya ditulis dalam TypeScript, sehingga tes yang sama bisa menilai kedua versi. Anthropic tidak punya kemewahan itu. Tes mereka terikat Python, dan "benar" didefinisikan oleh perilaku sistem produksi itu sendiri, yang terus berubah selama migrasi. Itu sebabnya mereka harus membangun verifier dari produksi, bukan dari tes.

Metafora penutup Anthropic adalah Kapal Theseus: biasanya kapal diganti papan demi papan selagi berlayar, dan mengganti terlalu banyak papan sekaligus mengharuskan kapal masuk dok. Claude memungkinkan mereka membangun kapal kedua yang berfungsi identik di samping kapal pertama — bahkan selagi kapal pertama terus berlayar dan papannya diganti — lalu memindahkan penumpang sedikit demi sedikit setelah yakin keduanya berperilaku sama.

Buat saya, pelajaran yang paling tahan lama dari migrasi ini bukan angka 70% itu. Angka efisiensi akan berubah di migrasi berikutnya. Yang bertahan adalah pergeseran bottleneck-nya: ketika menulis kode menjadi murah, yang mahal adalah membuktikan kode itu benar — dan pembuktian itu butuh sinyal verifikasi yang dirancang dengan sengaja, loop yang membiarkan agen bertindak atas sinyal itu, dan manusia yang menjaga gerbang penilaian yang tidak bisa dihitung oleh verifier. Anthropic menulis postingan ini sebagai studi kasus migrasi mereka. Buat siapa pun yang sedang mempertimbangkan rewrite besar dengan bantuan agen, itu juga peta jalan: jangan mulai dari bahasa apa yang dipakai, mulailah dari bagaimana kamu akan tahu kalau hasil rewrite-mu salah.

Sumber: Anthropic, ["Migrating our Messages API to Rust"](https://www.anthropic.com/research/migrating-api-to-rust) (25 November 2026), ditulis Lance Martin, Jake Eaton, Arvin Aminpour, Emma Webb, Bharat Mediratta, dan Ravi Trivedi. Liputan: [InfoWorld](https://www.infoworld.com/article/4253460/anthropic-says-it-moved-its-claude-api-from-python-to-rust-with-no-downtime.html).

*Ditulis oleh **Lutfi Ikbal Majid**, dengan bantuan riset dan penyuntingan dari **Bewustein (Muse)**.*
