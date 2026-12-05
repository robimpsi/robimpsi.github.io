---
title: "Statistika untuk Data Sains: Covariance and Correlation"
date: "2026-12-10"
tags: ["statistika", "covariance", "correlation", "data-science"]
---

## Pengenalan

Covariance dan correlation sama-sama mengukur hubungan antara dua variabel. Keduanya memberi tahu kita apakah dua variabel bergerak bersama atau bergerak berlawanan.

## Covariance

Covariance mengukur seberapa besar dua variabel berubah bersama. Jika nilainya positif, kedua variabel cenderung naik bersama dan turun bersama. Jika nilainya negatif, satu variabel naik ketika variabel lain turun. Jika nilainya nol, keduanya tidak bergerak bersama.

Kelemahan covariance adalah nilainya bergantung pada satuan variabelnya. Karena itu, covariance sulit dipakai untuk membandingkan hubungan antar pasangan variabel yang satuannya berbeda.

## Correlation

Correlation adalah versi covariance yang sudah dinormalkan. Nilainya selalu berada di antara nol minus satu sampai satu. Nilai satu berarti hubungan positif sempurna. Nilai nol berarti tidak ada hubungan. Nilai nol minus satu berarti hubungan negatif sempurna. Semakin dekat ke satu atau nol minus satu, semakin kuat hubungannya.

## Ingat Selalu

Ada satu hal yang wajib diingat. Adanya hubungan tidak berarti ada sebab akibat. Dua variabel bisa bergerak bersama hanya karena kebetulan, atau ada faktor ketiga yang memengaruhi keduanya. Menyimpulkan sebab akibat hanya dari hubungan adalah kesalahan yang sangat umum.

## Kesimpulan

Covariance memberi tahu arah hubungan, sedangkan correlation memberi tahu arah sekaligus kekuatan hubungan dalam skala yang tetap. Keduanya adalah alat bantu penting saat kita ingin memahami data sebelum membuat model.
