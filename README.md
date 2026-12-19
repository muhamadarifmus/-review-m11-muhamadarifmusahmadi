# Review Paper dan GitHub: Transkripsi Otomatis Wawancara Litmas Menggunakan whisper.cpp

**Nama:** Muhamad Arif Mus Ahmadi  
**NPM:** 1052600034  
**Mata kuliah:** Implementasi AI - Pertemuan 11

---

## 1. Permasalahan

Dalam penelitian kemasyarakatan (Litmas), Pembimbing Kemasyarakatan (PK) melakukan wawancara sebagai bahan penyusunan laporan. Transkripsi manual membutuhkan waktu dan berisiko menimbulkan kesalahan pencatatan.

Saya memilih whisper.cpp untuk mengubah rekaman menjadi draf transkrip berbahasa Indonesia. Dalam pengembangan Smart Litmas di Ditjenpas, transkrip dapat membantu PK menyusun narasi laporan. Namun, hasilnya tetap harus diperiksa sebelum digunakan. Paper acuan membahas pengenalan suara secara umum, bukan khusus Litmas.

**Jenis data:** audio (rekaman wawancara).

## 2. Referensi

| | |
|---|---|
| **Judul paper** | Robust Speech Recognition via Large-Scale Weak Supervision |
| **Penulis & tahun** | Alec Radford, Jong Wook Kim, Tao Xu, Greg Brockman, Christine McLeavey, Ilya Sutskever (2023) |
| **Konferensi** | ICML, PMLR, Vol. 202, hlm. 28492-28518 |
| **Link paper** | [Artikel resmi PMLR](https://proceedings.mlr.press/v202/radford23a.html) |
| **Repositori GitHub** | [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) |

## 3. Metode

Whisper menggunakan Deep Learning dengan arsitektur Transformer encoder-decoder untuk Automatic Speech Recognition (ASR). Model dilatih menggunakan sekitar 680.000 jam audio dengan transkrip dalam berbagai bahasa dan tugas. Encoder memproses representasi audio, sedangkan decoder menghasilkan teks (Radford et al., 2023).

whisper.cpp adalah implementasi C/C++ dari model Whisper, bukan algoritma baru atau repositori asli penulis paper. Implementasi ini dapat menjalankan inferensi pada CPU tanpa menggunakan PyTorch. Saya menggunakan model base multilingual dalam format GGML tanpa pelatihan ulang, dengan bahasa Indonesia.

## 4. Alur Proses

1. **Data:** satu audio sintetis berbahasa Indonesia dari gTTS (sekitar 12 detik), sama dengan pengujian sebelumnya. Teks referensi sudah diketahui.
2. **Pra-pemrosesan:** FFmpeg mengonversi MP3 menjadi WAV PCM 16-bit, mono, 16 kHz. Whisper kemudian membentuk log-Mel spectrogram sebagai masukan encoder.
3. **Pemodelan:** kompilasi whisper.cpp menggunakan CMake, unduh model ggml-base.bin, lalu jalankan whisper-cli dengan parameter bahasa id dan 2 thread CPU.
4. **Evaluasi:** bandingkan transkrip dengan teks referensi setelah normalisasi kapitalisasi dan tanda baca. WER = (substitusi + penghapusan + penyisipan) / jumlah kata referensi × 100%. Semakin rendah WER, semakin sesuai kata-katanya.

## 5. Kelebihan

- Mendukung bahasa Indonesia tanpa wajib melatih ulang model.
- Implementasi C/C++ berlisensi MIT dapat berjalan pada CPU dan mendukung kuantisasi model.
- Berpotensi diterapkan secara lokal pada infrastruktur organisasi, sehingga tidak harus mengirim rekaman asli ke layanan publik.

## 6. Keterbatasan

- Kualitas transkrip dipengaruhi kebisingan, aksen, percakapan tumpang tindih dan istilah khusus pemasyarakatan.
- Kesalahan negasi, nama, angka dan tanggal tetap mungkin terjadi; pemisahan pembicara perlu langkah tambahan.
- Performa aktual dipengaruhi model, konfigurasi decoding, dan perangkat. Satu sampel sintetis belum mewakili kondisi wawancara sebenarnya.

## 7. Insight

Dari sudut pandang pekerjaan saya di bidang TI Ditjenpas, transkripsi lokal menarik untuk dikaji karena Litmas memuat informasi yang perlu dilindungi. Namun, kecepatan bukan satu-satunya ukuran. Misalnya, jika ucapan "tidak pernah melanggar" menjadi "pernah melanggar", satu kata dapat mengubah makna laporan.

Menurut saya, whisper.cpp dapat menjadi alat bantu PK dalam Smart Litmas. Sebelum diterapkan pada data sebenarnya, perlu pengujian dengan audio yang beragam, pemeriksaan kesalahan kritis, pengendalian akses dan validasi manual oleh PK. Pengujian publik ini hanya memakai audio simulasi, bukan rekaman klien.

## 8. Uji Coba di Google Colab

**Notebook pengujian:** [Uji_Whisper_Litmas.ipynb](https://colab.research.google.com/github/muhamadarifmus/-review-m11-muhamadarifmusahmadi/blob/main/Uji_Whisper_Litmas.ipynb). Notebook ini merupakan adaptasi perintah build dan penggunaan CLI dari repositori whisper.cpp.

**Pelaksanaan:** 19 Desember 2026, runtime CPU Google Colab, 2 thread. Kode whisper.cpp (commit c331e9c) berhasil dikompilasi, model base diunduh, audio dikonversi, dan transkripsi dievaluasi pada audio simulasi yang sama dengan percobaan sebelumnya. Bukti hasil berasal dari eksperimen aktual pada sesi Colab; notebook repositori disusun ulang agar langkahnya dapat dijalankan dari awal.

**Transkrip referensi:** Pembimbing kemasyarakatan melakukan wawancara. Klien menyampaikan bahwa ia tidak pernah melanggar aturan selama mengikuti pembimbingan. Keluarga bersedia memberikan dukungan.

**Hasil transkripsi:** Pembimbing ke masyarakatan melakukan wawancara, klien menyampaikan bahwa iya tidak pernah melanggar aturan selama mengikuti pembimbingan. Keluarga bersedia memberikan dukungan.

**Evaluasi:** WER = (2 substitusi + 0 penghapusan + 1 penyisipan) / 19 kata × 100% = **15,79%**. Waktu CLI 7,74 detik (termasuk pemuatan model, tidak termasuk kompilasi dan unduhan). Kata negasi "tidak" tetap ada.

**Perbandingan:** metode Python Whisper sebelumnya menghasilkan WER 15,79% dengan prediksi yang sama dan waktu inferensi 6,19 detik (tanpa pemuatan model). Waktu tidak sebanding langsung karena cakupan pengukuran berbeda; percobaan ini bukan benchmark kecepatan.

**Analisis:** WER tidak berubah setelah beralih ke whisper.cpp. Kesalahan terjadi pada "kemasyarakatan" yang dipisahkan menjadi "ke masyarakatan" dan "ia" menjadi "iya". Karena model dasarnya sama, implementasi C/C++ tidak otomatis meningkatkan ketepatan. Penggunaan CPU dan opsi eksekusi lokal menjadi alasan yang lebih relevan untuk mempertimbangkan whisper.cpp. Hasil satu audio sintetis belum mewakili wawancara Litmas sebenarnya.

![Bukti hasil transkripsi dan evaluasi WER aktual di Google Colab](colab-cpp-hasil.jpg)

![Bukti proses kompilasi dan penggunaan repositori whisper.cpp](colab-cpp-kompilasi.jpg)

## 9. Sumber

1. Radford, A., Kim, J. W., Xu, T., Brockman, G., Mcleavey, C., & Sutskever, I. (2023). Robust speech recognition via large-scale weak supervision. *Proceedings of the 40th International Conference on Machine Learning*, 202, 28492-28518. https://proceedings.mlr.press/v202/radford23a.html
2. ggml-org. (n.d.). *whisper.cpp* [Kode sumber]. GitHub. https://github.com/ggml-org/whisper.cpp
3. ggml-org. (n.d.). *Whisper CLI* [Dokumentasi]. GitHub. https://github.com/ggml-org/whisper.cpp/tree/master/examples/cli

**Repositori tugas:** [Review M11 Muhamad Arif](https://github.com/muhamadarifmus/-review-m11-muhamadarifmusahmadi)
