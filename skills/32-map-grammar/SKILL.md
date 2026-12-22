---
name: 32-map-grammar
description: Grammar peta operasional: map list, zoom chain, rute secepat kalimat, batas/nama, lisensi. Root skill pengayaan tree case 2026-12-22, direfer case 05.
---

# 32 — Map Grammar

## Kartu skill
- **Fungsi:** Grammar peta operasional: map list, zoom chain, rute secepat kalimat, batas/nama, lisensi.
- **Kapan pakai:** Peta disorientasi; label semua tampil; batas mengatakan lebih dari naskah.
- **Use case:** case 05 di `../../tree-case-model-video/`.
- **Input:** Naskah + base map berlisensi + data bertahun.
- **Output:** Map list 4 jenis + style guide batas/nama/legenda.
- **Skill terkait:** lihat urutan inti/pendukung di file case; status sumber TC-25, TC-26 di registry [`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md) — file ini tidak menyatakan status sendiri.

## Workflow
1. Map list dari naskah: establishing, detail, movement, data; wilayah sama = base+kamera sama tiap kembali.
2. Zoom chain: bentuk dikenali → highlight → zoom 1–2 langkah berlabel → locator inset; pindah wilayah zoom out dulu.
3. Rute digambar secepat kalimatnya; stop dot+label saat diucapkan; rute selesai pudar untuk perbandingan; gaya garis per aktor + legenda >2 aktor.
4. Batas/nama satu konvensi tertulis: putus-putus sengketa, historis warna lain+label tanggal; peta tak mengatakan lebih dari naskah.
5. Data map: legenda+sumber+tahun posisi sama; satu hue makin gelap = lebih banyak, dua hue = atas/bawah tengah; reveal dari peta kosong mengikuti VO.
6. Perbandingan ukuran jangan Mercator: equal-area/overlay skala sama. Lisensi base map masuk license log.

## Decision / decision tree
Close-up ke close-up wilayah lain? zoom out dulu. Label tak diucapkan? sembunyikan.

## Contoh
Terapkan workflow pada satu beat case 05: tulis input, keputusan, dan what-breaks-nya di `../../templates/decision-log.md` sebelum render; checklist dan angka uji di skill ini [usulan uji], bukan gerbang.

## Angka uji
Satu gerakan kamera per kalimat [prinsip LF-05].

## Anti-pattern
Kostum Vox (grain/posterize) sebelum bukti; label semua kota; rute tiba sebelum VO.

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
Sumber TC-25, TC-26 (registry); tingkat/izin pakai hanya di registry. Rincian operasional [sintesis/opini editor] kecuali dinyatakan lain; engagement sumber tidak membuktikan sebab-akibat teknik.

## Pendalaman sumber penuh 2026-12-22

Napkin test + podcast test gerbang intake; label provenans geolocated/tracing/skematik; toggle berfungsinya tertulis [DP-16, DP-17].

Angka dari sumber di bagian ini [usulan uji] kecuali syarat/definisi resmi platform; status tiap DP hanya di registry.
