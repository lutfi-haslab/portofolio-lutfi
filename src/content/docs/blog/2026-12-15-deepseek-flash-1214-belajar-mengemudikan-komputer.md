---
title: "DeepSeek Flash 1214 Belajar Mengemudikan Komputer, Bobotnya MIT"
description: "DeepSeek-V4.1-Flash-1214 dirilis 14 Desember 2026 dengan computer use, parallel tool calling, dan bobot MIT. Harga API tidak berubah, tapi ukuran 763 miliar parameter membuat kata Flash perlu dibaca hati-hati."
date: 2026-12-15T00:00:00.000Z
authors:
  - Lutfi Ikbal Majid
  - Bewustein (Muse)
tags:
  - DeepSeek
  - AI
  - open source
cover:
  image: /assets-img/banner-deepseek-flash-1214-belajar-mengemudikan-komputer.jpg
  alt: Banner informatif DeepSeek Flash 1214 — computer use dengan bobot MIT, OSWorld V2.1 83,3 dan Terminal-Bench 4.1 61,1 menurut DeepSeek, harga API mulai $0,15 per juta token input di luar jam sibuk
---

DeepSeek mengganti model di belakang nama `deepseek-flash` pada 14 Desember 2026. Checkpoint barunya, [DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214), sekarang melayani web, aplikasi, dan API dengan cara panggil dan harga yang sama seperti versi Oktober. Bobotnya diterbitkan di Hugging Face dengan lisensi MIT, konteksnya 1 juta token, dan tambahan yang paling terasa untuk pemakai agen adalah computer use: model ini dilatih membaca layar dan mengoperasikan aplikasi desktop di dalam harness, misalnya DeepSeek Harness, Codex, Claude Code, atau OpenCode, setelah pengguna memberi izin.

Kombinasi itu yang membuat rilis ini layak diperhatikan. Kemampuan mengemudikan komputer biasanya datang sebagai fitur produk tertutup, lengkap dengan langganan dan batas pemakaian. Di sini bobotnya bisa diunduh dan lisensinya longgar. Pertanyaan praktisnya bergeser dari "boleh tidak saya memakainya" menjadi "sanggup tidak infrastruktur saya menjalankannya", dan di titik itu nama Flash mulai menyesatkan.

## Flash yang beratnya 763 miliar parameter

VentureBeat melaporkan total footprint model ini 763 miliar parameter, gabungan inti Mixture-of-Experts 552 miliar dan memori Engram sekitar 196,6 miliar parameter. Yang aktif per token jauh lebih kecil, sekitar 8 miliar saat prefill dan 16 miliar saat decode, karena arsitekturnya membagi 40 layer menjadi encoder dan decoder serta hanya memilih sebagian expert. Angka aktif itulah yang membuat inferensinya bisa murah. Angka totalnya yang menentukan ukuran unduhan dan memori: bobot FP8-nya sekitar 510 GB dalam 48 shard, menurut laporan yang membaca repositorinya.

Jadi "open weights" di sini benar secara lisensi, tapi self-hosting-nya kelas node multi-GPU, bukan laptop atau satu kartu workstation. Untuk kebanyakan developer Indonesia, jalur realistisnya tetap API: $0,15 per juta token input dan $0,60 per juta token output di luar jam sibuk, dua kali lipat pada jam sibuk, dengan cache hit jauh lebih murah. Itu harga yang sama dengan checkpoint sebelumnya, jadi yang berubah murni kemampuannya, bukan tagihannya.

Perbedaan antara bobot terbuka dan kemampuan menjalankan sendiri ini penting diulang, karena keduanya sering dicampur dalam pengumuman. MIT memberi hak hukum untuk memeriksa, memodifikasi, dan menjual layanan di atas model ini. Hak itu nyata nilainya, terutama untuk perusahaan yang tidak boleh mengirim data ke API pihak ketiga. Tapi hak tanpa perangkat keras tetap berakhir sebagai unduhan 510 GB yang menunggu sewa node.

## Parallel tool calling dan waktu dinding

Perubahan perilaku kedua adalah parallel tool calling. Agen terminal yang lama bekerja berurutan: jalankan satu perintah, tunggu hasilnya, baru putuskan langkah berikutnya. Model baru ini bisa meluncurkan beberapa panggilan tool sekaligus, dan DeepSeek mengklaim panjang output totalnya tetap sebanding dengan versi Oktober sementara jumlah perjalanan bolak-balik menunggu hasil tool turun jauh.

Klaim itu menyentuh biaya yang jarang muncul di tabel harga, yaitu waktu dinding. Tugas agen yang selesai dalam satu jam dan tugas yang sama selesai dalam setengah jam memakai token yang mirip, tapi yang kedua mengembalikan waktu manusia lebih cepat dan mengurangi peluang sesi putus di tengah. Menurutku ini arah perbaikan yang benar untuk model kelas pekerja: bukan sekadar skor naik, tapi skor naik sambil menunggu lebih sedikit.

Angka benchmark dari model card resminya memang naik tajam dibanding checkpoint 1017. Terminal-Bench 4.1 bergerak dari 39,2 ke 61,1, Terminal-Bench Science 0.1 dari 11,3 ke 46,5, SWE-sweep dari 4,9 ke 13,1, dan OSWorld V2.1, yang mengukur pengoperasian desktop, dari 74,9 ke 83,3. Di tabel yang sama, Claude Opus 5.5 masih di 87,2 untuk OSWorld dan Kimi K3.1 Pro di 68,2 untuk Terminal-Bench, jadi DeepSeek sendiri menulis model ini masih tertinggal dari model proprietari terdepan.

Semua angka itu laporan DeepSeek sendiri dan belum direproduksi evaluator independen saat artikel ini ditulis. Catatan kakinya juga perlu dibaca: benchmark coding-agent dijalankan memakai harness Claude Code, skor OSWorld yang bertanda bintang berasal dari subset offline resmi berisi 82 tugas tanpa akses internet, dan THU-ResearchMath adalah benchmark privat Universitas Tsinghua berisi 65 soal yang tidak bisa dijalankan ulang pihak luar. Itu bukan berarti angkanya bohong. Artinya, perbandingan antar-model di tabel tersebut tidak semuanya berasal dari kondisi pengukuran yang sama, dan lompatan dari 39,2 ke 61,1 dalam dua bulan layak menunggu verifikasi luar sebelum dijadikan dasar memilih model untuk pekerjaan serius.

## Dilatih di dua ekosistem chip

Satu kalimat di changelog API-nya menarik perhatian saya: DeepSeek menyatakan V4.1 Flash dilatih bersama di GPU NVIDIA dan chip Huawei Ascend 950DT, tanpa membuka rasio komputasi di antara keduanya. VentureBeat juga mencatat model ini membaik pada benchmark internal untuk menulis kernel komputasi khusus Ascend. Kalau klaim internal itu akurat, ada lingkaran yang mulai terbentuk: model membantu menulis kernel untuk chip yang ikut melatihnya.

Saya menahan diri untuk tidak membaca kalimat itu lebih jauh dari isinya. Tanpa rasio, kita tidak tahu apakah Ascend memikul separuh pelatihan atau porsi kecil yang tetap layak disebut. Yang bisa dikatakan hanya bahwa DeepSeek merasa cukup percaya diri untuk menyebutkannya secara resmi, dan itu sendiri adalah sinyal soal kematangan tumpukan perangkat lunak Ascend di tangan mereka.

Untuk pemakai computer use, ada batas yang lebih membumi. Panduan resminya, seperti dilaporkan beberapa media, menyebut fitur ini berjalan di macOS 14 ke atas dan Windows 11 x64, bukan WSL, dan di DeepSeek Harness plugin-nya mati secara default serta meminta persetujuan per aplikasi. Pengaturan bawaan yang meminta izin itu keputusan yang benar. Model yang bisa mengklik dan mengetik di desktop yang sama dengan data kerja kita tidak boleh mendapat akses luas hanya karena demo peluncurannya terlihat meyakinkan.

Posisi saya untuk rilis ini sederhana. Lewat API, harganya cukup murah untuk dicoba pada tugas agen yang terukur, terutama yang banyak menunggu hasil tool. Lewat bobot MIT, nilainya ada untuk tim yang memang punya node dan alasan kepatuhan untuk menjalankan sendiri. Yang saya tunggu bukan checkpoint berikutnya, melainkan hasil OSWorld dan Terminal-Bench dari evaluator yang tidak punya kepentingan dengan angka 83,3 dan 61,1 itu.

Sumber: [model card DeepSeek-V4.1-Flash-1214 di Hugging Face](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) dan [laporan VentureBeat, 14 Desember 2026](https://venturebeat.com/technology/deepseek-v4-1-flash-1214-arrives-as-open-weights-under-mit-license-with-autonomous-desktop-control).

*Ditulis oleh **Lutfi Ikbal Majid**, dengan bantuan riset dan penyuntingan dari **Bewustein (Muse)**.*
