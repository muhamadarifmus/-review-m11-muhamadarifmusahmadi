# Review Paper dan GitHub: Transkripsi Otomatis Wawancara Penelitian Kemasyarakatan Menggunakan Whisper

**Nama:** Muhamad Arif Mus Ahmadi  
**NPM:** 1052600034  
**Mata kuliah:** Implementasi AI – Pertemuan 11

---

## 1. Permasalahan

Dalam kegiatan penelitian kemasyarakatan (Litmas), Pembimbing Kemasyarakatan (PK) melakukan wawancara untuk memperoleh informasi yang diperlukan dalam penyusunan laporan. Jika rekaman wawancara harus ditranskripsikan secara manual, prosesnya dapat memakan waktu dan berisiko menghasilkan kesalahan pencatatan.

Saya memilih Whisper untuk mengubah rekaman suara menjadi draf transkrip berbahasa Indonesia. Dalam konteks pengembangan Smart Litmas di Ditjenpas, transkrip tersebut dapat menjadi bahan penyusunan narasi Litmas, tetapi tetap perlu diperiksa oleh PK. Penelitian acuan membahas pengenalan suara secara umum, bukan khusus Litmas.

**Jenis data:** audio (rekaman wawancara).

## 2. Referensi

| | |
|---|---|
| **Judul paper** | Robust Speech Recognition via Large-Scale Weak Supervision |
| **Penulis & tahun** | Alec Radford, Jong Wook Kim, Tao Xu, Greg Brockman, Christine McLeavey, Ilya Sutskever (2023) |
| **Jurnal / konferensi** | International Conference on Machine Learning (ICML), PMLR, Vol. 202, hlm. 28492–28518 |
| **DOI / link paper** | [Artikel resmi PMLR](https://proceedings.mlr.press/v202/radford23a.html) |
| **Repositori GitHub** | [openai/whisper](https://github.com/openai/whisper) |

## 3. Metode

Paper menggunakan Deep Learning dengan arsitektur Transformer encoder-decoder untuk Automatic Speech Recognition (ASR). Whisper dilatih menggunakan sekitar 680.000 jam audio dengan transkrip dalam berbagai bahasa dan tugas. Encoder mengolah representasi audio, sedangkan decoder menghasilkan urutan token hingga terbentuk teks.

Untuk audio wawancara bahasa Indonesia, model multilingual seperti `base` atau `small` dapat digunakan tanpa melatih model dari awal. Model English-only seperti `base.en` pada notebook acuan tidak sesuai untuk pengujian Litmas berbahasa Indonesia.

## 4. Alur Proses

1. **Data:** paper menggunakan audio dan transkrip berskala besar. Notebook acuan menggunakan 2.620 potongan audio LibriSpeech test-clean. Untuk penerapan Litmas, saya mengusulkan rekaman simulasi dengan transkrip referensi yang ditulis manual.
2. **Pra-pemrosesan:** audio dikonversi ke mono dengan sampling rate 16 kHz. Whisper mengolah audio dalam jendela sekitar 30 detik dan mengubahnya menjadi log-Mel spectrogram (80 kanal pada model base). 
3. **Pemodelan:** encoder mempelajari representasi audio dan decoder menghasilkan teks. Pengujian bahasa Indonesia menggunakan model multilingual dengan parameter `language="id"` dan `task="transcribe"`.
4. **Evaluasi:** hasil transkrip dibandingkan dengan transkrip referensi melalui Word Error Rate (WER), yaitu (jumlah substitusi + penghapusan + penyisipan kata) / jumlah kata referensi × 100%. Semakin rendah WER, semakin baik kesesuaian kata. Output bawaan notebook acuan menunjukkan WER 4,26% pada LibriSpeech, bukan hasil pengujian Litmas.

## 5. Kelebihan

- Mendukung transkripsi berbagai bahasa, termasuk bahasa Indonesia, tanpa wajib melakukan pelatihan ulang.
- Model dan kode inferensi tersedia secara terbuka dengan lisensi MIT sehingga dapat diuji dan dikembangkan.
- Dapat membantu mengurangi pekerjaan pengetikan ulang rekaman dan menyediakan timestamp segmen untuk mempermudah pemeriksaan.

## 6. Keterbatasan

- Kualitas transkrip dipengaruhi kebisingan, aksen, percakapan tumpang tindih, serta istilah khusus pemasyarakatan.
- Model dapat menghasilkan kata yang tidak diucapkan atau salah mengenali negasi, nama, angka dan tanggal.
- Whisper standar tidak mengidentifikasi siapa pembicara secara otomatis; pemisahan pembicara memerlukan langkah tambahan. WER pada LibriSpeech tidak mewakili kinerja pada wawancara Litmas.
- Audio wawancara asli mengandung informasi yang harus dilindungi; pengujian publik cukup memakai data simulasi, bukan rekaman WBP atau klien pemasyarakatan.

## 7. Insight

Dalam pekerjaan saya di bidang TI Ditjenpas, manfaat Whisper tidak hanya dilihat dari seberapa cepat audio menjadi teks, tetapi juga dari ketepatan informasi yang dihasilkan. Misalnya, apabila ucapan "tidak pernah melanggar" berubah menjadi "pernah melanggar", satu kata yang hilang dapat mengubah makna laporan.

Menurut saya, Whisper cocok digunakan sebagai alat bantu PK, bukan sebagai pengganti penilaian profesional. Untuk penerapan lebih lanjut, hasil transkripsi perlu diuji dengan WER pada audio simulasi bahasa Indonesia maupun data yang telah memperoleh izin, disertai pemeriksaan kesalahan kritis, keamanan data, dan validasi oleh PK sebelum digunakan dalam Litmas.

## 8. Uji Coba di Google Colab

**Notebook acuan:** [LibriSpeech.ipynb – OpenAI Whisper](https://colab.research.google.com/github/openai/whisper/blob/master/notebooks/LibriSpeech.ipynb).

**Percobaan:** notebook berhasil dibuka. Saya mencoba tombol Connect GPU, tetapi runtime meminta login Google dengan pesan: `Google sign-in required. You must be logged in with a Google Account to continue.` Karena belum terautentikasi, eksekusi ulang belum dapat dilakukan.

![Kendala menghubungkan runtime Google Colab](colab-login-required.jpg)

**Hasil yang tersedia:** output yang sudah tersimpan pada notebook resmi menampilkan WER 4,26% pada 2.620 potongan LibriSpeech test-clean dengan model base.en. Angka tersebut merupakan hasil bawaan notebook, bukan hasil percobaan saya.

![WER bawaan pada notebook resmi Whisper](colab-wer-bawaan.jpg)

**Rencana pengujian adaptasi Litmas:** setelah login, jalankan notebook tambahan `Uji_Whisper_Litmas.ipynb`. Notebook ini menggunakan rekaman sintetis berbahasa Indonesia, model multilingual base, dan menghitung WER terhadap teks referensi yang diketahui. Hasil transkripsi, WER, dan kesalahan kata akan ditampilkan setelah eksekusi. Belum ada hasil pengukuran mandiri yang dapat dilaporkan.

## 9. Sumber

1. Radford, A., Kim, J. W., Xu, T., Brockman, G., McLeavey, C., & Sutskever, I. (2023). Robust speech recognition via large-scale weak supervision. *Proceedings of the 40th International Conference on Machine Learning*, 202, 28492–28518. https://proceedings.mlr.press/v202/radford23a.html
2. OpenAI. (n.d.). *Whisper* [Source code]. GitHub. https://github.com/openai/whisper
3. OpenAI. (n.d.). *LibriSpeech.ipynb* [Jupyter notebook]. Google Colab. https://colab.research.google.com/github/openai/whisper/blob/master/notebooks/LibriSpeech.ipynb
