---
name: 29-shoot-to-edit-continuity
description: Merencanakan kontinuitas gerak/bentuk/warna/bunyi sebelum transisi dipilih. Root skill pengayaan tree case 2026-12-22, direfer case 06,07,17.
---

# 29 — Shoot-to-Edit Continuity

## Kartu skill
- **Fungsi:** Merencanakan kontinuitas gerak/bentuk/warna/bunyi sebelum transisi dipilih.
- **Kapan pakai:** Montage katalog destinasi; plugin menambal shot tak nyambung.
- **Use case:** case 06,07,17 di `../../tree-case-model-video/`.
- **Input:** Daftar shot per lokasi atau footage bertanda arah gerak.
- **Output:** Peta kontinuitas pasangan shot + daftar shot masuk/keluar.
- **Skill terkait:** lihat urutan inti/pendukung di file case; status sumber TC-15, TC-16 di registry [`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md) — file ini tidak menyatakan status sendiri.

## Workflow
1. Catat tiap shot: arah gerak, bentuk dominan, warna dominan, bunyi jembatan.
2. Prioritas sambung: match action → match movement → graphic match → frame blocking → ambience bridge → plugin terakhir.
3. Shoot-to-edit per lokasi: establishing, aksi manusia awal-akhir jelas, gerak masuk, gerak keluar, frame-blocker, bunyi khas, arah lawan.
4. Tiap segmen lokasi minimal satu aksi manusia spesifik; landmark tanpa aksi hanya establishing/napas.
5. Musik dipilih sebelum struktur dikunci; lokasi tanpa fungsi frasa dipotong.
6. Uji plugin: hapus semua transisi plugin; montage runtuh = masalah kontinuitas.

## Decision / decision tree
Footage sudah ada? tandai arah gerak sebelum timeline. Grammar pindah = keluarga kontinuitas, bukan satu efek diulang.

## Contoh
Terapkan workflow pada satu beat case 06: tulis input, keputusan, dan what-breaks-nya di `../../templates/decision-log.md` sebelum render; checklist dan angka uji di skill ini [usulan uji], bukan gerbang.

## Angka uji
Uji arah bisu: mata tahu bergerak ke mana sesudah tiap cut [usulan uji].

## Anti-pattern
Drone+fasad tanpa orang; whoosh menggantikan bunyi lokasi; transisi beda tiap perpindahan.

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
Sumber TC-15, TC-16 (registry); tingkat/izin pakai hanya di registry. Rincian operasional [sintesis/opini editor] kecuali dinyatakan lain; engagement sumber tidak membuktikan sebab-akibat teknik.

## Pendalaman sumber penuh 2026-12-22

Engine/progress montage, prompt match-action berulang di shoot, mini-arc dibuka-dibayar, slam-cut hening dirancang [DP-18, DP-21].

Angka dari sumber di bagian ini [usulan uji] kecuali syarat/definisi resmi platform; status tiap DP hanya di registry.
