---
name: 23-miskonsepsi-pertanyaan-dulu
description: Membuka explainer dari keyakinan salah penonton, bukan definisi. Root skill pengayaan tree case 2026-12-22, direfer case 01,03,04,13.
---

# 23 — Miskonsepsi & Pertanyaan-Dulu

## Kartu skill
- **Fungsi:** Membuka explainer dari keyakinan salah penonton, bukan definisi.
- **Kapan pakai:** Explainer terasa seperti kuliah; penonton merasa sudah tahu.
- **Use case:** case 01,03,04,13 di `../../tree-case-model-video/`.
- **Input:** Keyakinan awal penonton yang bisa diucapkan satu kalimat.
- **Output:** Beat keyakinan→kontradiksi→pertanyaan→penjelasan + source sheet.
- **Skill terkait:** lihat urutan inti/pendukung di file case; status sumber TC-03, TC-04 di registry [`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md) — file ini tidak menyatakan status sendiri.

## Workflow
1. Tulis jawaban salah yang penonton yakini, dalam kata mereka.
2. Tunjukkan kontradiksi yang terlihat, bukan dinyatakan.
3. Ubah kontradiksi jadi pertanyaan yang hanya dijawab penjelasan berikutnya.
4. Kenalkan komponen sebelum interaksinya (pre-training, skill 24).
5. Selang A-plot teknis dengan B-plot manusia/eksperimen bila >1 chapter.
6. Source sheet per baris VO: klaim angka punya sumber + hitungan ulang; cek visual sesudah storyboard dan render pertama.

## Decision / decision tree
Penonton sudah tahu topik? ya→mulai dari kasus batas. Tidak→miskonsepsi. Kontradiksi tak bisa divisualkan? ganti pertanyaan, jangan paksa animasi.

## Contoh
Terapkan workflow pada satu beat case 03: tulis input, keputusan, dan what-breaks-nya di `../../templates/decision-log.md` sebelum render; checklist dan angka uji di skill ini [usulan uji], bukan gerbang.

## Angka uji
Satu miskonsepsi per chapter; visual berubah ≤1 kata sesudah kata kunci VO [usulan uji].

## Anti-pattern
Definisi di detik pertama; menjelaskan istilah baru di tengah kalimat padat; B-plot yang tak kembali ke A-plot.

## Checklist
- [ ] Input lengkap atau placeholder bertanda
- [ ] Keputusan + what-breaks tercatat
- [ ] Uji khas skill ini dijalankan (angka uji di atas)
- [ ] Status sumber dicek di registry sebelum mengutip

## Latihan
Ambil satu beat jadi, terapkan skill ini, bandingkan sebelum/sesudah dengan uji khasnya; catat yang gagal sebagai [opini editor].

## QC
Lulus bila output bisa ditunjuk di timeline dan uji khasnya tercatat; gagal bila hanya terasa lebih bagus tanpa bukti uji.

## Sumber dan batas klaim
Sumber TC-03, TC-04 (registry); tingkat/izin pakai hanya di registry. Rincian operasional [sintesis/opini editor] kecuali dinyatakan lain; engagement sumber tidak membuktikan sebab-akibat teknik.

## Pendalaman sumber penuh 2026-12-22

Tambah uji ilusi paham: confidence vs skor prediksi; rasa jelas bukan bukti belajar [DP-10]. Refutation satu suara vs dialogue miskonsepsi dibedakan.

Angka dari sumber di bagian ini [usulan uji] kecuali syarat/definisi resmi platform; status tiap DP hanya di registry.
