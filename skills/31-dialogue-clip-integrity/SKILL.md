---
name: 31-dialogue-clip-integrity
description: Memilih momen dialog, reframing pembicara, caption, tanpa mengubah arti. Root skill pengayaan tree case 2026-12-22, direfer case 10.
---

# 31 — Dialogue Clip Integrity & Reframing

## Kartu skill
- **Fungsi:** Memilih momen dialog, reframing pembicara, caption, tanpa mengubah arti.
- **Kapan pakai:** Klip podcast salah konteks; crop tengah kosong; caption berteriak.
- **Use case:** case 10 di `../../tree-case-model-video/`.
- **Input:** Transkrip + konteks episode + izin/atribusi.
- **Output:** Kandidat momen terklasifikasi + klip adil tanpa episode asli.
- **Skill terkait:** lihat urutan inti/pendukung di file case; status sumber TC-21, TC-22 di registry [`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md) — file ini tidak menyatakan status sendiri.

## Workflow
1. Pisahkan produk: klip topik 5–15 mnt, feed 1–3 mnt, short 30–60 dtk [usulan uji]; short = highlight dalam chapter.
2. Taksonomi momen: klaim tumpul, cerita berbelok, reaksi tulus, ketidaksetujuan, fakta aneh mandiri, payoff tawa.
3. Tiap kandidat: klaim satu kalimat, konteks minimum, risiko salah tafsir, adil bila dibagikan sendiri?
4. Mulai pada klaim; kualifikasi bagian dari hook atau segera sesudahnya; sebab-akibat tak diubah.
5. Reframing ikut pembicara aktif; split-screen bila reaksi isi; caption tak menutup mulut/mata; nama dicek manual.
6. Cut reaksi sesudah inti pikiran mendarat, ekor kalimat overlap wajah pendengar.
7. Skor AI hanya daftar kandidat; izin dibedakan: sendiri/berlisensi/komentar/tanpa izin internal.

## Decision / decision tree
Reaksi isi? split. Argumen isi? speaker-follow. B-roll mengklaim bukti tak dibicarakan? hapus.

## Contoh
Terapkan workflow pada satu beat case 10: tulis input, keputusan, dan what-breaks-nya di `../../templates/decision-log.md` sebelum render; checklist dan angka uji di skill ini [usulan uji], bukan gerbang.

## Angka uji
Caption 2–3 kata per kelompok untuk dua pembicara ramai [usulan uji].

## Anti-pattern
Ping-pong A-B tiap kata; emoji/B-roll otomatis tanpa uji hapus; engagement dianggap izin.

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
Sumber TC-21, TC-22 (registry); tingkat/izin pakai hanya di registry. Rincian operasional [sintesis/opini editor] kecuali dinyatakan lain; engagement sumber tidak membuktikan sebab-akibat teknik.

## Pendalaman sumber penuh 2026-12-22

Yield anti-padding, cold-open decision tree, audio-first, log saat rekam, batch per tahap, metrik view-through vs alasan seleksi [DP-30, DP-31, DP-32].

Angka dari sumber di bagian ini [usulan uji] kecuali syarat/definisi resmi platform; status tiap DP hanya di registry.
