---
name: 21-gta-video-breakdown
description: GTA video breakdown — prompt replikasi gaya: profil konteks gaya agar cut dan look konsisten ditiru agent/editor. Pakai saat gaya satu video/seri harus direproduksi editor atau agent lain tanpa menonton contohnya berulang kali.
---

# 21 — GTA: Style Replicating Prompt

## Kartu skill

| | |
|---|---|
| Fungsi | Profil konteks gaya tertulis (cut, kamera, warna, bunyi, teks, larangan) agar gaya bisa direproduksi editor/agent lain |
| Kapan pakai | Seri bergaya tetap; delegasi ke editor/agent lain; gaya hanya hidup di kepala satu orang |
| Use case | Seri mingguan yang produksinya bergantian tangan: profil satu halaman ditempel sebagai prompt sebelum edit |
| Input | Contoh gaya yang mau direproduksi dan keputusan cut/kamera/warna/bunyi/teksnya |
| Output | Profil gaya ≤1 halaman berisi keputusan yang bisa dilanggar + hasil uji buta (potongan baru dikenali satu dunia) |
| Skill terkait | 20 contact sheet · 09 grammar |
| Status sumber | Baris 21 di [`../beegnyc-editing-taste/references/status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md) — satu-satunya sumber kebenaran status; skill ini tidak menyatakan status sendiri |

## Pengayaan lintas use case [sintesis; status sumber di registry LF]

Sumber pengayaan di bawah hanya dirujuk kodenya; tingkat dan izin
pakainya ada di registry
[`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md)
baris LF. Angka di bagian ini [usulan uji], bukan gerbang.

- **Sumber baru relevan:** LF-22 catatan→aturan angka; LF-09 fungsi segmen; LF-19 token label (hipotesis).
- **Workflow tambahan:** Profil gaya ditulis sebagai aturan terukur: ASL baseline, grammar transisi per fungsi segmen, aturan label, palet bunyi, larangan. Angka diukur dari contoh gaya itu sendiri, bukan diimpor konteks lain.
- **Angka uji [usulan uji]:** Profil ≤1 halaman; tiap aturan bisa dilanggar/dicek; uji buta potongan baru dikenali satu dunia.
- **Anti-pattern tambahan:** Profil berisi kata sifat tanpa angka/larangan; angka iklan/short diimpor ke format lain; profil tidak diperbarui saat gaya berubah sadar.
- **Contoh [ilustratif]:** Seri mingguan: baseline ASL, satu grammar pindah bab, label N kata/3 + 1 dtk, whoosh hanya gerak besar — tertulis, bukan di kepala.
- **Kaitan use case:** Case 13 seri, 04/05 long-form berseri, 07 vlog, 08 tutorial.

## Sumber dan batas klaim
- https://quickest-seed-e77.notion.site/GTA-video-breakdown-23801074825d80b6b155f1571f27f653
- Cek ulang 2026-12-22 (fetch teks halaman yang sama):
  terkonfirmasi satu file video bernama "Creating engaging GTA cuts
  (1).mp4" dan satu heading "Style replicating context profile".
  **Isi video dan isi profil di bawah heading itu tidak terbaca lewat
  fetch teks**, jadi rincian template di bawah tidak terverifikasi
  ulang pada 2026-12-22; ia bertumpu pada cek Chrome PC yang tercatat.
- Seluruh template, angka, dan contoh di bawah [sintesis]/[usulan uji];
  jangan kutip sebagai isi profil sumber dan jangan sebut angka di
  skill ini sebagai angka sumber. "GTA" di sini nama label sumber;
  jangan turunkan aturan dari gamenya tanpa bukti isi.

## Prinsip [sintesis]
Gaya tidak ditiru dari kesan, tapi dari profil konteks tertulis: aturan
cut, look, bunyi, dan larangan yang cukup spesifik sehingga editor/agent
lain menghasilkan video yang terasa satu dunia tanpa menonton contohnya
berulang kali.

Uji keberhasilannya bukan profilnya terlihat meyakinkan, tapi potongan
baru yang dibuat hanya dari profil dikenali sebagai dunia yang sama.

## Kapan pakai / jangan pakai [sintesis]
- Pakai: seri dengan gaya tetap; delegasi ke editor/agent lain;
  produksi banyak video satu dunia; gaya yang selama ini hanya hidup
  di kepala satu orang.
- Jangan pakai untuk video sekali jadi yang editornya sama: profil
  adalah biaya dokumentasi, bayar hanya bila dipakai berulang.
- Jangan pakai untuk menyalin gaya kreator lain secara harfiah.
  Profil dipakai untuk mereproduksi dunia sendiri atau memahami pola
  keputusan referensi — permukaan khas orang lain bukan milikmu.

## Isi profil konteks gaya [sintesis]
Tulis sebagai prompt yang bisa ditempel ke agent/editor:
1. **Dunia**: satu kalimat rasa/genre dan referensi visualnya.
2. **Cut**: kapan cut, seberapa cepat, transisi yang dipakai/dilarang,
   hubungan gerakan antar-shot.
3. **Kamera/frame**: jarak shot dominan, sudut, gerakan kamera, komposisi.
4. **Warna/cahaya**: palet, kontras, aksen warna, yang dimute.
5. **Bunyi**: musik, SFX grammar, hening, level VO.
6. **Teks/grafis**: font rasa, posisi, kapan muncul, kapan dilarang.
7. **Larangan**: tiga sampai lima hal yang langsung merusak gaya.
8. **Contoh beat**: satu urutan beat contoh dari hook sampai payoff.

Aturan menulis tiap baris [sintesis]: berbentuk keputusan yang bisa
dilanggar ("cut pada gerakan, bukan sesudah gerakan selesai"), bukan
kata sifat ("dinamis", "sinematik"). Baris yang tidak bisa dilanggar
tidak mengarahkan siapa pun. Tiap aturan menunjuk frame contoh
(contact sheet skill 20); aturan tanpa penunjuk ditandai [dugaan].

## Workflow — langkah kerja [sintesis]
1. **Pilih contoh yang mewakili**, bukan yang terbaik: 2–3 video/potongan
   yang gayanya memang mau dipertahankan, termasuk bagian biasa saja.
   Profil dari satu video terbaik menghasilkan gaya yang tidak bisa
   diulang di hari biasa.
2. **Bedah jadi contact sheet** (skill 20) + catat bunyi/ritme dari
   tontonan utuh. Tandai pola yang berulang di semua contoh; pola yang
   hanya muncul sekali adalah aksen atau kebetulan, bukan aturan.
3. **Ubah pola jadi aturan profil** 8 bagian di atas. Tulis larangan
   dari kegagalan nyata: hal yang pernah dicoba dan merusak rasa.
4. **Potong profil sampai muat dibaca sebelum edit** [usulan uji:
   1 halaman, ±600 kata maksimum]. Lebih panjang dari itu, editor
   berhenti membacanya dan kembali ke kesan.
5. **Uji profil buta:** buat potongan baru 15–30 detik [usulan uji]
   hanya dari profil, tanpa membuka contoh. Yang menguji sebaiknya
   bukan penulis profilnya.
6. **Bandingkan hasil uji dengan contoh berdampingan**, bisu dan
   bersuara. Tulis selisih terbesarnya: itu aturan profil yang kurang
   spesifik. Perbaiki profilnya, bukan hanya hasil ujinya — hasil uji
   yang diperbaiki manual tidak mengajarkan profil apa-apa.
7. **Ulangi uji sekali** dengan potongan berbeda. Profil lolos bila
   hasil kedua dikenali satu dunia tanpa campur tangan penulisnya.
8. **Versikan profil** (tanggal + perubahan). Gaya yang berevolusi
   tanpa catatan versi membuat video lama terlihat salah, padahal
   profilnya yang berubah.

## Angka uji [usulan — bukan dari sumber, bukan gerbang]
- Profil ≤1 halaman / ±600 kata; larangan 3–5 butir; contoh beat 1
  urutan utuh, bukan kumpulan potongan.
- Potongan uji 15–30 detik, dibuat tanpa membuka contoh.
- Kenali-buta test: 3 penonton yang kenal seri ini melihat hasil uji
  di antara 2 video gaya lain; target awal ≥2 dari 3 menunjuk hasil
  uji sebagai "punya seri ini". Gagal = profil kurang spesifik,
  bukan penonton kurang peka.
- Tiap aturan punya ≥1 frame penunjuk dari contact sheet; aturan
  [dugaan] tidak boleh lebih dari sepertiga profil.

## Decision tree [sintesis]
```
Hasil uji buta dikenali satu dunia?
├─ Ya → kunci versi profil ini. Uji lagi hanya bila gaya berubah.
└─ Tidak → Selisih terbesarnya di mana?
    ├─ Cut/ritme → aturan cut kurang spesifik: tulis kapan cut
    │   (pada gerakan? pada beat bunyi?) dan tempo relatif antar-bagian.
    ├─ Look → palet/komposisi hanya kata sifat. Ganti dengan keputusan:
    │   warna aksen apa, yang dimute apa, jarak shot dominan apa.
    ├─ Bunyi → grammar SFX/hening belum tertulis. Bunyi sering separuh
    │   gaya; profil gambar saja menghasilkan dunia bisu yang asing.
    ├─ Teks/grafis → posisi/waktu muncul belum diatur, atau font rasa
    │   meniru permukaan tanpa aturan pakainya.
    └─ Semua mirip tapi rasa beda → larangan belum menangkap perusaknya.
        Tanya: hal apa di hasil uji yang tidak akan pernah ada di contoh?
        Itu larangan berikutnya.
```

## Contoh sebelum–sesudah [buatan untuk latihan]
Profil buatan untuk seri tur bengkel (dunia sama dengan contoh skill 18).

**Sebelum (kata sifat, tidak bisa dilanggar):**
> Gaya sinematik, hangat, engaging. Cut dinamis mengikuti musik.
> Warna filmic. SFX secukupnya. Teks minimalis yang estetik.

**Sesudah (keputusan yang bisa dilanggar):**
> Dunia: bengkel restorasi, hangat dan pelan; bunyi bengkel adalah
> musiknya. Cut: pada gerakan tangan, bukan sesudahnya; shot ditahan
> sampai gerakan selesai bila bunyinya bercerita. Kamera: dekat dan
> sejajar meja kerja, jarang lebar, tidak pernah drone. Warna: cokelat
> kayu + logam; merah hanya dari benda asli, tidak ditambah grading.
> Bunyi: tanpa musik stok; hening 1–2 detik sebelum mesin pertama
> hidup. Teks: label part saja, kecil, kiri bawah, hilang sebelum
> shot berganti. Larangan: whoosh, zoom punch-in, musik viral,
> transisi putar. Contoh beat: tangan membuka penutup → hening →
> starter → mesin hidup → label nama motor.

Editor baru bisa melanggar versi sesudah — dan karena itu bisa
mengikutinya. Versi sebelum hanya bisa disetujui, tidak bisa dipakai.

## Anti-pattern [sintesis]
- Profil berisi kata sifat tanpa aturan ("sinematik, engaging, viral").
- Menyalin permukaan (font/warna) tanpa aturan cut dan bunyi.
- Profil terlalu panjang sampai tidak ada yang membacanya sebelum edit.
- Mengklaim gaya tertiru tanpa uji potongan baru.
- Profil ditulis dari kesan tanpa contact sheet/frame penunjuk.
- Larangan kosong: profil yang tidak melarang apa-apa tidak menjaga
  gaya dari trik pinjaman (lihat skill 18).
- Memperbaiki hasil uji manual lalu menyatakan profil berhasil.
- Profil tidak pernah diversikan; perubahan gaya terlihat seperti
  kesalahan editor.

## Checklist [sintesis]
- [ ] Contoh dipilih mewakili (2–3), bukan hanya yang terbaik.
- [ ] Pola diambil dari contact sheet + tontonan utuh, bukan kesan.
- [ ] 8 bagian profil terisi keputusan yang bisa dilanggar.
- [ ] Tiap aturan menunjuk frame; [dugaan] ditandai dan minoritas.
- [ ] Larangan 3–5 butir dari kegagalan nyata.
- [ ] Profil ≤1 halaman dan terbaca sebelum edit.
- [ ] Uji buta 15–30 detik tanpa membuka contoh sudah dilakukan.
- [ ] Selisih uji dipakai memperbaiki profil, bukan hanya hasilnya.
- [ ] Versi profil bertanggal; perubahan tercatat.

## Latihan [usulan]
1. **Profil dari seri sendiri (60 menit).** 2 video lamamu, contact
   sheet masing-masing, tulis profil 8 bagian ≤600 kata. Tandai aturan
   [dugaan] dengan jujur.
2. **Uji buta silang (30 menit).** Tukar profil dengan editor/agent
   lain; masing-masing membuat potongan 20 detik dari profil lawan
   tanpa melihat contohnya. Bandingkan dan tulis 3 aturan yang kurang
   spesifik.
3. **Berburu larangan (15 menit).** Tonton satu video gayamu yang
   gagal terasa "kamu". Tulis hal yang ada di sana tapi tidak akan
   pernah ada di video yang berhasil. Itu kandidat larangan.

## QC [sintesis]
1. **Buta test** — editor/agent baru bisa bekerja hanya dari profil?
2. **Kenali test** [usulan uji] — hasil uji dikenali satu dunia di
   layar kecil dan bisu, oleh penonton yang kenal serinya?
3. **Langgar test** — tiap baris profil bisa dilanggar secara konkret?
   Tidak bisa = kata sifat, tulis ulang.
4. **Penunjuk test** — tiap aturan menunjuk frame contoh?
