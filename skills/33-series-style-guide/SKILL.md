---
name: 33-series-style-guide
description: Style guide seri yang bisa didelegasikan: brief vs guide, pacing terukur, fixed/flexible, versi. Root skill pengayaan tree case 2026-12-22, direfer case 09,13.
---

# 33 — Series Style Guide

## Kartu skill
- **Fungsi:** Style guide seri yang bisa didelegasikan: brief vs guide, pacing terukur, fixed/flexible, versi.
- **Kapan pakai:** Gaya hanya di kepala satu editor; delegasi drift.
- **Use case:** case 09,13 di `../../tree-case-model-video/`.
- **Input:** 2–3 upload terakhir terukur + referensi.
- **Output:** Guide berversi + do-not list + change log.
- **Skill terkait:** lihat urutan inti/pendukung di file case; status sumber TC-27, TC-28 di registry [`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md) — file ini tidak menyatakan status sendiri.

## Workflow
1. Brief sekali per video; guide sekali per seri; jangan campur.
2. Field: pacing targets terukur katalog sendiri, transisi default+pengecualian, text card, recurring device, musik/loudness/ducking, SFX boleh/tidak, opening tetap vs berubah, do-not list, reference timestamps.
3. Dua field penentu: pacing targets + do-not list, untuk cek mandiri editor kedua.
4. Fixed vs flexible per baris; aturan menempel timestamp/screenshot + komentar apa ditiru/diabaikan.
5. Guide + satu referensi per video; drift menunjuk aturan hilang — perbaiki guide, bukan hanya video.
6. Koreksi berulang dua kali naik jadi aturan; guide berversi + change log dikirim ulang hari itu juga.

## Decision / decision tree
Editor baru + guide + satu referensi bisa jalan? tidak→guide belum selesai. Shell dispesifikasikan, subjek terbuka.

## Contoh
Terapkan workflow pada satu beat case 13: tulis input, keputusan, dan what-breaks-nya di `../../templates/decision-log.md` sebelum render; checklist dan angka uji di skill ini [usulan uji], bukan gerbang.

## Angka uji
Ukur 2–3 upload: gambar/menit, median shot, text card, musik di bawah suara [usulan uji].

## Anti-pattern
Guide deskripsi palsu episode 20; referensi tanpa catatan tiru/abaikan; angka pacing default bukan katalog sendiri.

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
Sumber TC-27, TC-28 (registry); tingkat/izin pakai hanya di registry. Rincian operasional [sintesis/opini editor] kecuali dinyatakan lain; engagement sumber tidak membuktikan sebab-akibat teknik.

## Pendalaman sumber penuh 2026-12-22

Asset locker wajib, guide perilaku temporal + negative constraints, angka dari katalog sendiri, change log hari itu juga [DP-38, DP-39].

Angka dari sumber di bagian ini [usulan uji] kecuali syarat/definisi resmi platform; status tiap DP hanya di registry.
