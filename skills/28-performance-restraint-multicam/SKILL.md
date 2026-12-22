---
name: 28-performance-restraint-multicam
description: Dua grammar performance: restraint satu ruang vs multicam mengikuti frasa. Root skill pengayaan tree case 2026-12-22, direfer case 09.
---

# 28 — Performance Restraint & Multicam

## Kartu skill
- **Fungsi:** Dua grammar performance: restraint satu ruang vs multicam mengikuti frasa.
- **Kapan pakai:** Case musik belum punya rumah multicam/sinkron; cut memotong lirik/solo.
- **Use case:** case 09 di `../../tree-case-model-video/`.
- **Input:** Audio master + semua angle + lisensi.
- **Output:** Angle grammar per bagian lagu + sinkron terverifikasi awal-tengah-akhir.
- **Skill terkait:** lihat urutan inti/pendukung di file case; status sumber TC-19, TC-20 di registry [`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md) — file ini tidak menyatakan status sendiri.

## Workflow
1. Pilih grammar: restraint (ruang tetap, kamera tak bersaing) atau multicam (angle mengikuti struktur lagu).
2. Kunci audio master; sinkron waveform; cek drift awal/tengah/akhir; angle bergeser diperbaiki/dibuang.
3. Cut pada akhir frasa, downbeat struktural, awal bar, pergantian pemimpin musik — bukan tiap beat.
4. Wide rumah visual; close-up bila wajah menambah emosi; medium wajib bila tangan/instrumen virtuositas.
5. Board mix kejelasan + room mic skala; dinamika asli; hening sebelum chorus bagian energi.
6. Satu elemen visual tak berubah antar-performance = identitas seri.

## Decision / decision tree
Solo berjalan? tahan solois. Angle tersedia bukan alasan cut. Hapus separuh cut terasa lebih percaya diri? versi awal over-edited.

## Contoh
Terapkan workflow pada satu beat case 09: tulis input, keputusan, dan what-breaks-nya di `../../templates/decision-log.md` sebelum render; checklist dan angka uji di skill ini [usulan uji], bukan gerbang.

## Angka uji
Cut memotong frasa: nol tanpa alasan tertulis [usulan uji].

## Anti-pattern
Cutaway mencuri solo; SFX di atas performance; sinkron ditutup cutaway acak.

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
Sumber TC-19, TC-20 (registry); tingkat/izin pakai hanya di registry. Rincian operasional [sintesis/opini editor] kecuali dinyatakan lain; engagement sumber tidak membuktikan sebab-akibat teknik.

## Pendalaman sumber penuh 2026-12-22

Tabel tugas kamera, protokol drift + momen wajib sinkron + rescue cutaway, punch-in budget per resolusi, grammar balada vs energi, showcase 16 bar [DP-27, DP-29].

Angka dari sumber di bagian ini [usulan uji] kecuali syarat/definisi resmi platform; status tiap DP hanya di registry.
