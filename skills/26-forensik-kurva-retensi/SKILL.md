---
name: 26-forensik-kurva-retensi
description: Membaca kurva retensi dengan definisi resmi platform dan kelas bocor yang jujur. Root skill pengayaan tree case 2026-12-22, direfer case 10,11,14,15.
---

# 26 — Forensik Kurva Retensi

## Kartu skill
- **Fungsi:** Membaca kurva retensi dengan definisi resmi platform dan kelas bocor yang jujur.
- **Kapan pakai:** Hook kuat tengah bocor; spike/dip ditafsir asal.
- **Use case:** case 10,11,14,15 di `../../tree-case-model-video/`.
- **Input:** Kurva retensi + typical retention 10 video sejenis milik sendiri.
- **Output:** Diagnosis per titik: kosong/berulang/bingung/datar/terpenuhi + satu perbaikan.
- **Skill terkait:** lihat urutan inti/pendukung di file case; status sumber TC-13, TC-14 di registry [`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md) — file ini tidak menyatakan status sendiri.

## Workflow
1. Pakai label resmi: Intro ±30 dtk, Top moments, Spikes, Dips; pembanding typical retention sendiri.
2. Spike dua tafsir: dicintai atau bingung-diulang; bedakan dari konteks + dip sesudahnya.
3. Kelas kelima bocor: selesai/terpenuhi — janji dibayar, penonton pergi puas; perbaikannya pindah payoff atau terima.
4. Staircase di batas chapter: perbaiki transisi/janji segmen berikut.
5. Perbaikan struktural dulu (pindah segmen kuat lebih awal) sebelum kosmetik cut/zoom/SFX.
6. Data <100 views atau <1–2 hari: label [data belum cukup].

## Decision / decision tree
Dip di tutorial? bisa berarti penonton menemukan langkahnya. Cliff ≤3 dtk short? tulis ulang pembuka.

## Contoh
Terapkan workflow pada satu beat case 15: tulis input, keputusan, dan what-breaks-nya di `../../templates/decision-log.md` sebelum render; checklist dan angka uji di skill ini [usulan uji], bukan gerbang.

## Angka uji
Intro ≥50% sesudah 30 dtk = definisi laporan platform, bukan target universal.

## Anti-pattern
Benchmark screenshot kreator lain; rehook mekanis tiap N detik; diagnosis sebelum data cukup.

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
Sumber TC-13, TC-14 (registry); tingkat/izin pakai hanya di registry. Rincian operasional [sintesis/opini editor] kecuali dinyatakan lain; engagement sumber tidak membuktikan sebab-akibat teknik.

## Pendalaman sumber penuh 2026-12-22

Definisi resmi: intro ≥50% sesudah 30 dtk = definisi laporan, bukan target [DP-43]. Diagnosis berurutan packaging CTR → traffic → kohort → typical retention → dip/spike [DP-44]. Spike bisa berarti tak jelas [DP-33]. AVD/APV engaged views; perubahan definisi dicatat bertanggal.

Angka dari sumber di bagian ini [usulan uji] kecuali syarat/definisi resmi platform; status tiap DP hanya di registry.
