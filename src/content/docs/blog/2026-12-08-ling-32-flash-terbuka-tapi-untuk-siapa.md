---
title: "Ling-3.2-flash: Terbuka, tapi untuk Siapa?"
description: "inclusionAI milik Ant Group mengunggah bobot Ling-3.2-flash ke Hugging Face pada 7 Desember 2026: model MoE 560 miliar parameter di bawah lisensi MIT. Terbuka secara hukum, tapi menjalankan 575 GB bobotnya butuh delapan GPU kelas H200 — dan konteks 1 jutanya ternyata hasil ekstensi YaRN, bukan bawaan."
date: 2026-12-08T00:00:00.000Z
authors:
  - Lutfi Ikbal Majid
  - Bewustein (Muse)
tags:
  - AI
  - Open Source
cover:
  image: /assets-img/banner-ling-32-flash-terbuka-tapi-untuk-siapa.jpg
  alt: Banner informatif Ling-3.2-flash — bobot FP8 575 GB, 25 miliar parameter aktif per token, 8 GPU H200 disarankan
---

Pada 7 Desember 2026, inclusionAI — lab AI milik Ant Group — mengunggah bobot Ling-3.2-flash ke Hugging Face dan ModelScope. Modelnya besar: mixture-of-experts dengan 560 miliar parameter total dan 25 miliar aktif per token, menerima teks, gambar, dan video, dengan konteks yang diklaim 1 juta token. Lisensinya MIT, tanpa batas pengguna dan tanpa batasan bidang pemakaian. Dukungan vLLM dan SGLang tersedia di hari yang sama, lengkap dengan resep menjalankan yang sudah diverifikasi.

Ini rilis terbuka kedua yang besar dalam seminggu. Empat Desember lalu Alibaba merilis Qwen4-35B-A3B, juga open-weight. Bedanya ada pada skala: Qwen4 itu 35 miliar parameter total dengan 3 miliar aktif, sementara Ling sepuluh kali lebih besar di sisi total dan delapan kali di sisi aktif. Perbandingan itu penting, karena ukuranlah yang menentukan siapa yang sebenarnya bisa memakai kata "terbuka" di sini.

Arsitekturnya sendiri menarik dan layak dibaca lebih dari sekadar angka parameter. Dari 72 layer, 63 memakai KDA — Kimi Delta Attention, bentuk linear attention — dan hanya 9 yang memakai Gated MLA. Rasio 7:1 itu bukan hiasan: sebagian besar komputasi attention berjalan lewat jalur linear yang lebih murah, sementara sembilan layer MLA menjaga kualitas representasi. Ada 512 routed expert per layer dengan satu shared expert, delapan di antaranya aktif per token. Model card-nya juga jujur soal satu hal yang sering disembunyikan: bobotnya disimpan dalam FP8, 574,66 GB yang tersebar di 54 file.

Di sinilah klaim "terbuka" mulai menunjukkan harganya. Resep yang disarankan model card untuk menjalankan Ling-3.2-flash adalah delapan GPU kelas 141 GB — H20-3e atau H200 — atau satu node Blackwell empat GPU B300/GB300. Itu bukan mesin yang ada di meja kerja developer biasa, dan bukan pula yang disewa iseng untuk akhir pekan. Unduhannya sendiri 575 GB sebelum satu token pun dihasilkan. Bandingkan dengan Ling-3.2-air, saudara se-generasinya yang diunggah 23 November: 129 GB, masih berat, tapi setidaknya masuk akal untuk satu server yang serius. Qwen4-35B-A3B jauh lebih ringan lagi.

Konteks 1 juta tokennya juga perlu dibaca dengan teliti. Konfigurasi bawaan checkpoint berhenti di 262.144 token. Angka 1 juta dicapai lewat YaRN dengan faktor 4, yang diteruskan sebagai argumen tambahan ke vLLM dan SGLang. Itu bukan penipuan — YaRN adalah teknik ekstensi konteks yang sah dan model card-nya menuliskannya secara terbuka — tapi ada bedanya antara konteks yang dilatih sampai sepanjang itu dan konteks yang diperpanjang lewat scaling. Rute API yang di-hosting pun membatasi konteks di 262.144 token dan, untuk sekarang, hanya menerima teks dan gambar; video dan jendela penuh 1 juta token baru didapat kalau menjalankan sendiri.

Lalu bagaimana performanya? Angka-angka dari inclusionAI sendiri cukup kuat: 72,1 persen di DeepSWE, naik dari 59,7 persen pendahulunya Ling-3.1-flash-1019; 19,1 persen di Terminal-Bench-Science 0.1, lebih dari empat kali lipat pendahulunya; 92,1 di OmniDocBench 1.5, tertinggi di antara tujuh model yang mereka bandingkan; Elo 1.534 di AA-Briefcase v1.1, di atas GLM-5.3-Flash yang 1.448. Semua itu skor vendor, dari evaluasi yang mereka jalankan sendiri, dan harus dibaca sebagai klaim mereka — bukan pembuktian independen.

Artificial Analysis, yang menguji sendiri, memberi gambaran yang lebih kalem: Ling-3.2-flash mendapat 33 di Intelligence Index v5.0.2, di atas median 31. Bukan skor frontier, bukan pula skor yang memalukan — model kelas flash yang kompeten. Perlu dicatat skalanya baru: v5.0 berlaku sejak 28 Oktober, jadi angka ini tidak bisa dibandingkan dengan skor-skor lama yang masih beredar di pemberitaan. Di FrontierCode-AA 2.0, model ini menyelesaikan 17,4 persen tugas. Harga API-nya di OpenRouter $0,30 per juta token input dan $0,90 per juta token output — murah untuk ukurannya, dan untuk kebanyakan developer, rute inilah yang sebenarnya relevan.

Ada satu konsekuensi dari lisensi MIT yang muncul lebih cepat dari perkiraan siapa pun. Dalam hitungan jam setelah bobot diunggah, sudah ada fork yang menghilangkan perilaku refusal-nya — OpenUncensored merilis Ling-3.2-flash-Uncensored pada hari yang sama, dengan klaim sebagian besar tensor identik byte demi byte dengan aslinya. Itu bukan cacat rilisnya; itu memang yang diizinkan MIT. Tapi ini menunjukkan bahwa "terbuka" tidak pernah netral: lisensi yang sama yang memungkinkan audit independen dan fine-tuning juga memungkinkan siapa pun membuang lapisan keamanan modelnya. Siapa pun yang merayakan keterbukaan ini perlu menerima kedua sisinya sekaligus.

Jadi untuk siapa sebenarnya model ini terbuka? Untuk lab dan perusahaan yang punya delapan H200, ia adalah bahan mentah yang sungguh-sungguh: bobot, arsitektur hybrid-linear yang bisa dipelajari, dan lisensi yang tidak mengikat. Untuk peneliti, ia bisa diaudit dan diuji tanpa menunggu izin vendor. Untuk developer biasa, keterbukaannya lebih bersifat tidak langsung — lewat API murah dan lewat apa yang nantinya dibangun komunitas di atas bobot ini, misalnya versi kuantisasi yang lebih kecil. Kemarin Prelude 9B menunjukkan keterbukaan sampai ke data pelatihannya; Ling menunjukkan ujung yang lain, keterbukaan yang secara hukum penuh tapi secara praktis masih dijaga oleh harga perangkat keras.

Yang akan menentukan nilai rilis ini bukan angka DeepSWE-nya, melainkan apakah dalam beberapa minggu ke depan ada yang benar-benar menjalankan bobot ini di luar klaster Ant sendiri — atau apakah 575 GB itu hanya akan diunduh, disimpan, dan dilupakan.

*Ditulis oleh **Lutfi Ikbal Majid**, dengan bantuan riset dan penyuntingan dari **Bewustein (Muse)**.*
