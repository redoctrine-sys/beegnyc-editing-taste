---
name: 24-beban-kognitif-signaling
description: Checklist potong berbasis riset instruksional: coherence, signaling, segmenting, pre-training, contiguity. Root skill pengayaan tree case 2026-12-22, direfer case 03,08,16.
---

# 24 — Beban Kognitif & Signaling

## Kartu skill
- **Fungsi:** Checklist potong berbasis riset instruksional: coherence, signaling, segmenting, pre-training, contiguity.
- **Kapan pakai:** Tutorial/explainer padat tapi penonton hilang; layar ramai penanda.
- **Use case:** case 03,08,16 di `../../tree-case-model-video/`.
- **Input:** Naskah/shot list per segmen.
- **Output:** Daftar potong coherence + peta signaling hemat.
- **Skill terkait:** lihat urutan inti/pendukung di file case; status sumber TC-05, TC-06 di registry [`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md) — file ini tidak menyatakan status sendiri.

## Workflow
1. Coherence: hapus dulu b-roll menarik-tak-relevan, musik dekoratif, teks yang mengulang VO kata-per-kata.
2. Signaling: penanda hanya pada target berikutnya; penanda di mana-mana = tak ada penanda.
3. Segmenting: satu langkah/ide = satu segmen yang bisa diulang penonton.
4. Pre-training: nama+rupa komponen sebelum mekanisme.
5. Temporal contiguity: perubahan visual menembak pada kata yang dirujuk.
6. Spatial contiguity: label dekat objeknya, bukan legenda jauh yang harus dicari.

## Decision / decision tree
Penonton harus meniru? segmenting+signaling menang. Penonton harus merasa? coherence tetap, signaling dikurangi.

## Contoh
Terapkan workflow pada satu beat case 03: tulis input, keputusan, dan what-breaks-nya di `../../templates/decision-log.md` sebelum render; checklist dan angka uji di skill ini [usulan uji], bukan gerbang.

## Angka uji
10 kalimat acak: visual berubah ≤1 kata sesudah kata kunci [usulan uji].

## Anti-pattern
Screenshot diam berurutan; zoom tanpa konteks; caption mengulang VO penuh di explainer visual.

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
Sumber TC-05, TC-06 (registry); tingkat/izin pakai hanya di registry. Rincian operasional [sintesis/opini editor] kecuali dinyatakan lain; engagement sumber tidak membuktikan sebab-akibat teknik.

## Pendalaman sumber penuh 2026-12-22

Effect size Mayer dicatat dengan konteks lab: contiguity 1,19, coherence 0,97, signaling 0,52, personalization 1,11, voice 0,78 [DP-08]. Preview tutorial komprehensif menurunkan coverage [DP-25]. Messaging data: repetition/summary/annotation [DP-46].

Angka dari sumber di bagian ini [usulan uji] kecuali syarat/definisi resmi platform; status tiap DP hanya di registry.
