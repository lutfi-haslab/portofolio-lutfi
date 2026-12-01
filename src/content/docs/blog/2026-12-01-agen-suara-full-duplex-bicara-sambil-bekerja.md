---
title: "Agen Suara Full-Duplex: Bicara Sambil Bekerja, tapi Ruang Rapat Masih Jadi Ujian"
description: "InternLM merilis Sage-Interaction dengan bobot terbuka dan Alibaba membuka qwen-audio-3.1-live sebagai API — keduanya memisahkan model yang berbicara dari model yang bekerja. Tapi benchmark μ-Bench menunjukkan ujian sesungguhnya ada di ruangan berisi banyak orang, tempat model open-weight masih di bawah 20%."
date: 2026-12-01T00:00:00.000Z
authors:
  - Lutfi Ikbal Majid
  - Bewustein (Muse)
tags:
  - AI
  - Qwen
  - Open Source
cover:
  image: /assets-img/banner-agen-suara-full-duplex-bicara-sambil-bekerja.jpg
  alt: Banner informatif agen suara full-duplex — Sage-Interaction 9B bobot terbuka, skor proprietary 65,44% di μ-Bench, open-weight di bawah 20%
---

Agen suara punya masalah yang gampang dirasakan tapi susah diukur: ia diam saat berpikir. Telepon ke layanan pelanggan, minta sesuatu yang butuh pengecekan, lalu hening. Bukan karena agennya rusak — ia sedang bekerja, cuma tidak bisa bekerja sambil berbicara. Manusia tidak begitu. Manusia mengisi jeda dengan "sebentar ya, saya cek dulu", sementara tangannya sudah mengetik.

Minggu ini dua rilis berbeda datang dengan jawaban yang sama: pisahkan yang berbicara dari yang bekerja.

InternLM merilis [Sage-Interaction](https://huggingface.co/internlm/Sage-Interaction), model 9 miliar parameter berbasis MiniCPM-o 4.5 yang menerima audio dan video streaming dan menjawab dengan suara secara real time. Model ini bisa diinterupsi, lanjut bicara setelah gumaman singkat atau suara latar, dan — ini intinya — mendelegasikan tugas yang panjang ke backend sambil terus mengobrol. Begitu hasil backend kembali, model depan membawanya masuk ke percakapan yang sedang berjalan. Bobotnya bisa diunduh tanpa gate di Hugging Face, dan README GitHub-nya mencantumkan lisensi Apache-2.0.

Angka yang dilaporkan InternLM sendiri: 80,73 di FD-Bench v1.5, latensi giliran bicara 1,29 detik di FD-Bench v1, serta 80,47 dan 85,96 F1 di dua benchmark delegasi tugas. Itu angka vendor, bukan hasil independen, dan patut dibaca sebagai klaim. Yang lebih menarik buatku adalah arsitekturnya: demo-nya butuh GPU NVIDIA berkemampuan BF16 plus API backend terpisah untuk tugas yang didelegasikan. Jadi "terbuka" di sini berarti bobotnya terbuka — bukan berarti sekali jalan langsung bisa dipakai.

Alibaba menempuh jalur sebaliknya dengan [qwen-audio-3.1-live](https://www.alibabacloud.com/help/en/model-studio/qwen-audio-3-1-live) di Model Studio: pola yang sama sebagai layanan. Ada dua mode: Client, di mana aplikasi yang menjalankan tugasnya; dan Responses, di mana Model Studio memanggil backend model yang dipilih developer. Function calling jalan di keduanya.

Harganya ditagih per detik sesi — dan ini detail yang menentukan cara memakainya: diam pun ditagih. Di Singapura tarifnya $0,000710 per detik, sekitar $0,043 per menit; asisten yang dibiarkan terbuka satu jam tanpa ada yang bicara menelan sekitar $2,56, sebelum token backend dihitung terpisah. Di Beijing lebih murah, $0,000471 per detik. Halaman dokumentasinya tidak mencantumkan bahasa yang didukung, angka latensi, atau hasil benchmark. Jadi yang dijual di sini murni pola arsitekturnya, bukan bukti kinerjanya.

Di sinilah [μ-Bench](https://arxiv.org/abs/2611.34920) masuk, dan ia mengubah pertanyaan yang layak ditanyakan. Benchmark dari Shanghai Jiao Tong University dan Shanghai AI Laboratory ini, diajukan ke arXiv 25 November 2026, menaruh agen suara di ruangan berisi beberapa orang sekaligus. Setiap orang punya tujuan, pengetahuan, dan izin yang berbeda-beda, dan bereaksi terhadap ucapan agen serta hasil tool call-nya. Satu kasus baru dihitung berhasil kalau semua tujuan, batas privasi, dan keadaan akhir terpenuhi bersamaan. Totalnya 800 kasus di 20 domain, 13 sistem diuji.

Hasilnya: sistem proprietary terbaik mencapai 62,24% tanpa tools dan 65,44% dengan tools. Setiap model open-weight — termasuk MiniCPM-o 4.5 dan Moshi — bertahan di bawah 20%. Para penulis menelusuri sebagian besar jurang itu ke dua kegagalan: salah mengatribusikan permintaan ke orang yang tepat, dan kehilangan jejak beberapa utas percakapan sekaligus. Menambah jumlah orang menurunkan skor di semua sistem yang mampu, bukan cuma yang lemah.

Buatku ini bagian paling jujur dari seluruh minggu ini. Latensi dan interupsi sudah bisa dikejar bobot terbuka, tapi "siapa yang barusan bicara dan apa maunya" ternyata masalah yang berbeda, dan jauh lebih sulit.

Ada juga potongan-potongan kecil yang menahan seluruh tumpukan ini tetap berdiri. Silero merilis VAD v6.3, pendeteksi aktivitas suara yang dipakai banyak stack agen suara: ia menemukan 91% jeda 160–256 ms di dalam ucapan, naik dari 82%, dan jeda median deteksi akhir ucapan turun dari 64 ms ke hampir nol — dengan file dan API yang sama seperti v6.2, lisensi MIT. Di sisi riset, SayWhen dari Ryquo mencoba berbicara sebelum pengguna selesai bicara, tapi hanya dengan kalimat pembuka yang tetap benar apa pun kelanjutan ucapannya; menurut [laporan mingguan Fullduplex](https://www.fullduplex.ai/signals/2026-W49), dalam simulasi 30 tugas, 21 tugas berhasil bicara lebih awal tanpa konflik, rata-rata 1,51 detik sebelum audio pengguna selesai.

Kalau dirangkum: pola frontend-backend sudah jadi jawaban standar untuk agen suara yang tidak boleh diam, dan minggu ini ia tersedia dalam dua rasa — bobot terbuka yang bisa di-self-host, dan API yang ditagih per detik. Tapi standar berikutnya sudah terlihat, dan ia bukan soal kecepatan bicara. Ia soal ingatan: siapa bicara, atas izin siapa, dan utas mana yang sedang berjalan.

Yang saya tunggu sekarang: apakah model terbuka menutup jurang atribusi itu, atau pola frontend-backend ini malah membuat jurangnya makin lebar — frontend yang makin fasih di atas backend yang makin tertutup.

Sumber yang saya baca: [model card Sage-Interaction di Hugging Face](https://huggingface.co/internlm/Sage-Interaction), [dokumentasi qwen-audio-3.1-live di Alibaba Cloud](https://www.alibabacloud.com/help/en/model-studio/qwen-audio-3-1-live), [paper μ-Bench di arXiv](https://arxiv.org/abs/2611.34920), dan [laporan mingguan Fullduplex 2026-W49](https://www.fullduplex.ai/signals/2026-W49).

*Ditulis oleh **Lutfi Ikbal Majid**, dengan bantuan riset dan penyuntingan dari **Bewustein (Muse)**.*
