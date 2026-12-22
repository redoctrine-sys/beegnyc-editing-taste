---
name: 35-angka-bergerak-counter
description: Mekanika counter/milestone yang bisa di-QC piksel: tabular, ease-out, seam loop, no-source-no-clip. Root skill pengayaan tree case 2026-12-22, direfer case 01,02,11,12,16.
---

# 35 — Angka Bergerak & Counter Reveal

## Kartu skill
- **Fungsi:** Mekanika counter/milestone yang bisa di-QC piksel: tabular, ease-out, seam loop, no-source-no-clip.
- **Kapan pakai:** Angka jitter; overshoot terbaca digit lain; milestone tanpa bukti.
- **Use case:** case 01,02,11,12,16 di `../../tree-case-model-video/`.
- **Input:** Angka persis + screenshot/link sumber + label kata-per-kata + brand/ukuran.
- **Output:** Counter/partikel reveal + hold + seam terukur.
- **Skill terkait:** lihat urutan inti/pendukung di file case; status sumber TC-31, TC-32 di registry [`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md) — file ini tidak menyatakan status sendiri.

## Workflow
1. No source, no clip: angka persis, sumber, label, brand/ukuran; tak dibulatkan naik, tanpa +, target≠hasil.
2. Tabular numerals wajib; reserve lebar akhir; separator/desimal tetap; cek rollover untuk jitter koma.
3. Ease-out; durasi dari kebutuhan baca; overshoot perayaan boleh, angka uang serius dan digit dilarang.
4. Partikel-reveal: satu titik satu orang berkumpul jadi angka, seed random, kepadatan cukup di feed size, frame akhir=frame 0 diukur 0 piksel beda.
5. Beri penonton peran/reaksi manusia di sentuhan angka; counter bersih saja aksen.
6. Reduced-motion = frame hold.

## Decision / decision tree
Angka uang serius? tanpa bounce. Loop? seam diukur, bukan eyeball.

## Contoh
Terapkan workflow pada satu beat case 12: tulis input, keputusan, dan what-breaks-nya di `../../templates/decision-log.md` sebelum render; checklist dan angka uji di skill ini [usulan uji], bukan gerbang.

## Angka uji
Counter 2–5 dtk + hold 1–2 dtk [usulan uji].

## Anti-pattern
Counter mulai dari nol tanpa jarak; partikel abu-abu di feed; angka dikarang dibulatkan.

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
Sumber TC-31, TC-32 (registry); tingkat/izin pakai hanya di registry. Rincian operasional [sintesis/opini editor] kecuali dinyatakan lain; engagement sumber tidak membuktikan sebab-akibat teknik.

## Pendalaman sumber penuh 2026-12-22

Lapisan fase psikologi: small-area awal/akhir, lembah motivasi tengah + sub-puncak, endowed progress jujur, peak-end, reset pasca-puncak [DP-35, DP-36].

Angka dari sumber di bagian ini [usulan uji] kecuali syarat/definisi resmi platform; status tiap DP hanya di registry.
