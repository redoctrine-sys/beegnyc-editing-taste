---
name: 27-protokol-ukur-referensi
description: Mengukur referensi agar dua auditor menghasilkan angka sama. Root skill pengayaan tree case 2026-12-22, direfer case 13,14,15; direfer case 18.
---

# 27 — Protokol Ukur Referensi

## Kartu skill
- **Fungsi:** Mengukur referensi agar dua auditor menghasilkan angka sama.
- **Kapan pakai:** Audit referensi jadi kesan; ASL tunggal menyesatkan.
- **Use case:** case 13,14,15 di `../../tree-case-model-video/`.
- **Input:** 2–3 referensi seformat + 1 format lain.
- **Output:** Distribusi shot + profil sekuensial + aturan calon teruji diskriminan.
- **Skill terkait:** lihat urutan inti/pendukung di file case; status sumber TC-11, TC-12 di registry [`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md) — file ini tidak menyatakan status sendiri.

## Workflow
1. Tulis aturan hitung sebelum mengukur: apa dihitung shot, title card dihitung?, kecepatan putar.
2. Laporkan distribusi: ASL + median + shot terpanjang + % shot <1 dtk per segmen.
3. Profil sekuensial: panjang shot berurutan per chapter; cari di mana pace berubah.
4. Uji diskriminan: pola sama di ≥2 referensi seformat dan tidak di 1 format lain, baru calon aturan.
5. Catat engagement apa adanya + tanggal cek; views memakai X ≠ X menyebabkan views.
6. Audit video bernama dengan pertanyaan sempit, bukan gaya kanal.

## Decision / decision tree
Satu referensi saja? label opini. Angka beda antar-auditor? perbaiki aturan hitung dulu.

## Contoh
Terapkan workflow pada satu beat case 14: tulis input, keputusan, dan what-breaks-nya di `../../templates/decision-log.md` sebelum render; checklist dan angka uji di skill ini [usulan uji], bukan gerbang.

## Angka uji
≥2 seformat + 1 pembeda [usulan uji].

## Anti-pattern
Meniru kostum format; memilih angka engagement dari sumber yang beda tanggal diam-diam.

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
Sumber TC-11, TC-12 (registry); tingkat/izin pakai hanya di registry. Rincian operasional [sintesis/opini editor] kecuali dinyatakan lain; engagement sumber tidak membuktikan sebab-akibat teknik.

## Pendalaman sumber penuh 2026-12-22

Protokol Salt: definisi shot/inklusi/fps/medium tertulis, tabel ASL-median-STD-Cv-median/ASL, shuffle test trendline [DP-40, DP-41]. Deteksi cut otomatis diverifikasi manusia [DP-42].

Set referensi berlabel per lapisan sebelum mengukur: musik/SFX/hening/transisi/detail visual [DP-57 transkrip 0:00–0:51]; referensi yang mengajar taste ditulis jadi skill, bukan sekadar ditonton [DP-56 bagian Create].

Angka dari sumber di bagian ini [usulan uji] kecuali syarat/definisi resmi platform; status tiap DP hanya di registry.
