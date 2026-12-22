---
name: 25-kongruensi-gerak-data
description: Gerak grafik harus mengklaim perubahan yang benar-benar ada di data. Root skill pengayaan tree case 2026-12-22, direfer case 05,12,16.
---

# 25 — Kongruensi Gerak Data

## Kartu skill
- **Fungsi:** Gerak grafik harus mengklaim perubahan yang benar-benar ada di data.
- **Kapan pakai:** Animasi data terasa hidup tapi menyesatkan; morph antar-grafik asing.
- **Use case:** case 05,12,16 di `../../tree-case-model-video/`.
- **Input:** Dataset + pertanyaan yang dijawab grafik.
- **Output:** Transisi data yang frame tengahnya tetap grafik valid.
- **Skill terkait:** lihat urutan inti/pendukung di file case; status sumber TC-09, TC-10 di registry [`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md) — file ini tidak menyatakan status sendiri.

## Workflow
1. Tanya tiap gerak: perubahan apa yang diklaim? data berubah begitu?
2. Keadaan antara harus tetap grafik valid; interpolasi nilai yang tak pernah ada diberi label bergerak atau dissolve.
3. Rescaling sumbu dipisah dari perubahan nilai; label nilai ikut bergerak.
4. Mark tidak dipakai ulang untuk data lain tanpa tanda pergantian identitas.
5. Tanpa dimensi bersama jangan morph; pakai cut/dissolve.
6. Satu afek per beat data (joy/surprise/excitement), konsisten; staging langsung/dua tahap sebagai default.

## Decision / decision tree
Skala bersama mungkin? pakai. Harus rescale? pisahkan tahapnya. Struktur bersama ada? morph sah.

## Contoh
Terapkan workflow pada satu beat case 16: tulis input, keputusan, dan what-breaks-nya di `../../templates/decision-log.md` sebelum render; checklist dan angka uji di skill ini [usulan uji], bukan gerbang.

## Angka uji
Frame tengah dibekukan: terbaca sebagai data benar? [usulan uji].

## Anti-pattern
Bar kategori tumbuh menyiratkan pertumbuhan; staging lima tahap menaikkan error; semua beat exciting.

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
Sumber TC-09, TC-10 (registry); tingkat/izin pakai hanya di registry. Rincian operasional [sintesis/opini editor] kecuali dinyatakan lain; engagement sumber tidak membuktikan sebab-akibat teknik.

## Pendalaman sumber penuh 2026-12-22

Taksonomi transisi Heer, staging ±1 dtk/tahap [usulan uji], stagger anti-occlusion, gridline landmark saat rescale [DP-45]; fungsi naratif E/I/P/R Amini [DP-48]; uji statis setara Tversky [DP-47].

Angka dari sumber di bagian ini [usulan uji] kecuali syarat/definisi resmi platform; status tiap DP hanya di registry.
