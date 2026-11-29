# Paket expose progress

## File untuk dibawa
- `Progress_Expose_Untuk_Dosen.pptx` — 13 slide yang ditujukan langsung untuk presentasi ke dosen.
- `Panduan_Bicara_dan_Persiapan_Demo.docx` — naskah penjelasan per slide, glosarium awam, tanya-jawab, fakta angka, dan checklist demo.
- `../Modified_GASky_Progress.ipynb` — notebook; konfigurasi kini mencari `Dataset/{NILM,LSIL,HSIL,SCC}` secara lokal lalu fallback ke Drive.
- `../Dataset/` — empat folder data citra. `Dataset/NILM/Results.csv` merupakan data fitur tabular terpisah, bukan masukan notebook citra.
- `../_journal_draft/Ihsan Muhammad Akbar_M0503261058.docx` — draft artikel JISKa untuk ditinjau, belum siap submit.

## Ringkasan hasil test
| Metode | Akurasi | Balanced accuracy | Macro-F1 |
|---|---:|---:|---:|
| Modified GASky + SVM | 0,9724 | 0,9218 | 0,9431 |
| EfficientNet GAP + SVM | 0,9793 | 0,9398 | 0,9565 |

GAP unggul pada ketiga metrik. Modified GASky belum menunjukkan peningkatan prediksi, pengurangan dimensi, maupun kecepatan yang meyakinkan. Pembagian adalah image-level; patient ID tidak tersedia.

## Sebelum demo Colab
Pastikan data ada di `MyDrive/dataset_cervical/{NILM,LSIL,HSIL,SCC}` atau unggah folder Dataset ke working directory Colab. Notebook memilih folder lokal bila struktur itu ditemukan. Jalankan ulang semua sel hanya jika runtime dan waktu komputasi mencukupi; output tersimpan sebelumnya tidak sama dengan menjalankan ulang langsung di laptop.

## Status artikel
Catatan QA draft menyebut 15 referensi, sementara persyaratan JISKa yang tercatat di folder adalah minimal 20 dan 90% dari lima tahun terakhir. File template asli tidak tersedia dalam workspace untuk pemeriksaan ulang. Tunjukkan sebagai draft kerja untuk review progres, bukan naskah siap submit; cek kembali pedoman jurnal resmi dan template sebelum pengiriman.

