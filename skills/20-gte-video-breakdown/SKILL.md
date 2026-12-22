---
name: 20-gte-video-breakdown
description: GTE video breakdown — metode contact sheet: bedah video jadi lembar frame agar struktur terbaca dan penonton menyimpulkan sendiri. Pakai untuk membedah video referensi, mengaudit edit sendiri, dan memutuskan penjelasan mana yang bisa dipotong karena gambar sudah bicara.
---

# 20 — GTE: Contact Sheet Method

## Kartu skill

| | |
|---|---|
| Fungsi | Membedah video jadi lembar frame per beat agar struktur terbaca bisu dan penonton menyimpulkan sendiri (figure-out) |
| Kapan pakai | Membedah referensi sebelum meniru rasanya; mengaudit edit sendiri yang terasa bagus tapi penonton pergi |
| Use case | Mencari kenapa hook video referensi menahan: frame per beat disusun berurutan, dibaca sebagai komik bisu |
| Input | Video referensi atau edit sendiri yang dibedah, frame per beat bertimestamp |
| Output | Contact sheet bertimestamp + kesimpulan sebagai aturan yang bisa diuji + frame mati sebagai kandidat potong |
| Skill terkait | 21 profil gaya · 05 beat |
| Status sumber | Baris 20 di [`../beegnyc-editing-taste/references/status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md) — satu-satunya sumber kebenaran status; skill ini tidak menyatakan status sendiri |

## Pengayaan lintas use case [sintesis; status sumber di registry LF]

Sumber pengayaan di bawah hanya dirujuk kodenya; tingkat dan izin
pakainya ada di registry
[`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md)
baris LF. Angka di bagian ini [usulan uji], bukan gerbang.

- **Sumber baru relevan:** LF-07 ukur frame-by-frame; LF-02 ASL baseline; LF-21 bookmark>>like snippet.
- **Workflow tambahan:** Contact sheet dilengkapi pengukuran: ASL per segmen, hold terpanjang, info-baru-per-menit. Frame yang membuat penonton ingin menyimpan/mengulang ditandai sebagai kandidat beat bukti.
- **Angka uji [usulan uji]:** Contact sheet per beat + tabel ukur; kesimpulan dari ≥2 referensi baru calon aturan.
- **Anti-pattern tambahan:** Menyimpulkan aturan dari satu referensi; membaca contact sheet tanpa mengukur pace; mengarang engagement referensi.
- **Contoh [ilustratif]:** Dua explainer seformat dibedah: keduanya hold sesudah beat besar dan info baru tidak berhenti >45 dtk — calon aturan format itu.
- **Kaitan use case:** Case 14 audit referensi, 15 audit retensi, 13 seri, semua case untuk riset awal.

## Sumber dan batas klaim
- https://quickest-seed-e77.notion.site/GTE-video-breakdown-2a801074825d80aba27dda3393469379
- Cek ulang 2026-12-22 (fetch teks halaman yang sama):
  terkonfirmasi judul "GTE video breakdown", catatan soal relaunch
  AI video labs, dan satu file video bernama "Breaking Down the GTE
  Polymarket Video Production Process.mp4". **Isi video itu tidak
  terbaca lewat fetch teks**, jadi metode contact sheet dan
  figure-out di bawah tidak terverifikasi ulang pada 2026-12-22; keduanya
  bertumpu pada cek Chrome PC yang tercatat di repo.
- Seluruh rincian operasional, angka, dan contoh di bawah
  [sintesis]/[usulan uji]; jangan kutip sebagai kata persis pembuatnya
  dan jangan sebut angka di skill ini sebagai angka sumber.

## Metode contact sheet [sintesis]
1. Ambil frame per beat/perubahan shot, susun satu lembar berurutan.
   Bukan frame acak per detik: frame yang mewakili keputusan.
2. Baca lembarnya sebagai cerita bisu: hook, naik, belok, payoff terbaca
   dari gambar saja? Frame yang tidak mengubah cerita adalah kandidat potong.
3. Tandai pola: pengulangan komposisi, warna aksen, jarak shot, arah gerak.
   Pola yang berulang adalah bahasa video itu; pola yang putus adalah aksen
   atau kesalahan.
4. Bandingkan contact sheet sebelum/sesudah edit. Perbaikan harus terlihat
   di lembar, bukan hanya terasa di timeline.

## Kapan pakai / jangan pakai [sintesis]
- Pakai: membedah referensi sebelum meniru rasanya; audit edit sendiri
  yang terasa "sudah bagus" tapi penonton pergi; menyiapkan profil
  gaya (skill 21) dari bukti frame, bukan kesan.
- Jangan pakai sebagai pengganti menonton: contact sheet membuang
  ritme, bunyi, dan durasi. Lembar yang bagus dengan ritme buruk tetap
  video buruk. Sheet untuk struktur, tontonan untuk rasa.
- Jangan pakai frame terbaik saja. Sheet yang hanya memuat frame
  cantik adalah portofolio, bukan breakdown.

## Workflow — langkah kerja [sintesis]
1. **Tentukan pertanyaan breakdown dulu**, satu kalimat: "kenapa hook
   ini menahan?", "di mana struktur editku bocor?", "pola apa yang
   membuat gaya ini dikenali?" Sheet tanpa pertanyaan menghasilkan
   kumpulan frame tanpa kesimpulan.
2. **Tonton utuh sekali tanpa berhenti**, catat detik yang terasa
   berubah (naik, belok, jatuh). Ini peta beat kasar sebelum frame
   diambil.
3. **Ambil satu frame per beat/keputusan**: awal shot baru, perubahan
   komposisi/warna/jarak, momen sebelum dan sesudah belokan. Beri
   nomor + timestamp tiap frame; frame tanpa timestamp tidak bisa
   ditunjuk balik ke timeline.
4. **Susun satu lembar berurutan**, ukuran frame sama, tanpa caption
   dulu. Baca sebagai komik bisu: ceritakan keras-keras apa yang
   terjadi hanya dari lembar. Bagian yang tidak bisa diceritakan =
   temuan pertama.
5. **Tandai tiga lapis dengan warna/penanda berbeda:**
   - Pola berulang (komposisi, warna aksen, jarak, arah gerak) =
     bahasa video.
   - Pola putus sekali = aksen yang disengaja atau kesalahan; putuskan
     dari konteks beat-nya, bukan dari cantiknya.
   - Frame mati (tidak mengubah cerita, informasi, atau rasa) =
     kandidat potong.
6. **Tulis kesimpulan sebagai aturan yang bisa diuji**, bukan pujian:
   bukan "editingnya dinamis", tapi "setiap belokan ditandai perubahan
   jarak shot, bukan transisi". Aturan tanpa frame penunjuk ditandai
   dugaan.
7. **Untuk edit sendiri: buat sheet sebelum dan sesudah perbaikan**,
   berdampingan. Perbaikan yang tidak terlihat di lembar mungkin hanya
   terasa di kepala editor.
8. **Simpan sheet + kesimpulan bersama proyek.** Breakdown yang tidak
   disimpan akan diulang dari nol di video berikutnya.

## Angka uji [usulan — bukan dari sumber, bukan gerbang]
- Video pendek (±30–60 detik): titik awal 12–24 frame per lembar.
  Kurang dari itu beat hilang; jauh lebih banyak, lembar tidak terbaca
  sekali pandang. Video panjang: satu lembar per babak, bukan satu
  lembar raksasa.
- Uji baca ±10 detik: orang baru melihat lembar 10 detik, lalu
  menceritakan urutan hook→payoff. Gagal bercerita = struktur belum
  terbaca, atau frame pilihan salah mewakili beat.
- Frame mati: bila menghapus satu frame tidak mengubah cerita lembar,
  frame itu kandidat potong di video — uji di timeline sebelum benar
  dipotong, karena bunyi/ritme bisa saja membenarkannya.
- Inferensi penonton: sisakan 1 langkah simpulan, bukan 3 (lihat
  figure out di bawah).

## Viewer figure out [sintesis]
Jangan jelaskan semua. Susun bukti visual berurutan dan biarkan penonton
menyimpulkan: sebab ditunjukkan, akibat ditunjukkan, hubungan di antaranya
tidak diucapkan. Kesimpulan yang ditemukan penonton menempel lebih kuat
daripada kesimpulan yang disuapkan VO/teks.
- Tunjukkan dua frame yang hubungannya jelas, potong penjelasan di tengah.
- Sisakan satu langkah inferensi, bukan tiga. Terlalu jauh = bingung,
  terlalu dekat = menggurui.
- Uji: penonton baru bisa menceritakan ulang maksudnya tanpa dibantu?

### Langkah menerapkan figure out [sintesis]
1. Tulis kesimpulan yang penonton harus temukan, satu kalimat.
2. Pilih dua bukti visual: sebab (frame A) dan akibat (frame B) yang
   hubungannya terlihat tanpa kata.
3. Hapus VO/teks yang mengucapkan hubungan A→B. Simpan hanya label
   yang gambar tidak bisa ucapkan (nama, angka, waktu).
4. Uji ke penonton baru: ia menyimpulkan kalimat langkah 1 dengan
   kata-katanya sendiri? Menyimpulkan hal lain = bukti kurang dekat;
   tidak menyimpulkan apa-apa = langkah inferensi terlalu jauh, tambah
   satu bukti perantara, bukan tambah penjelasan.

## Decision tree [sintesis]
```
Lembar terbaca sebagai cerita bisu?
├─ Tidak → Frame mewakili beat, atau frame cantik acak?
│   ├─ Acak → ambil ulang per beat/keputusan, beri timestamp.
│   └─ Per beat → struktur videonya memang tidak terbaca dari gambar.
│       Temuan itu sendiri: perbaiki urutan/beat, bukan lembarnya.
└─ Ya → Ada frame mati?
        ├─ Ya → hapus dari lembar: cerita berubah?
        │   ├─ Tidak berubah → kandidat potong di timeline.
        │   └─ Berubah → frame itu penopang diam-diam; pertahankan,
        │       catat fungsinya.
        └─ Tidak → Pola berulang terbaca?
                ├─ Tidak → gaya belum punya bahasa; atau pola ada di
                │   bunyi/ritme, bukan gambar. Cek tontonan utuh.
                └─ Ya → pola putus di satu frame?
                        ├─ Di beat belokan → aksen, pertahankan.
                        └─ Di beat biasa → kesalahan, perbaiki.
```

## Contoh sebelum–sesudah [buatan untuk latihan]
Video buatan: iklan pendek kedai kopi, 40 detik.

**Sebelum (sheet frame acak per 5 detik):** 8 frame, semuanya cangkir
dari sudut mirip. Kesimpulan yang tertulis: "visualnya estetik".
Tidak ada keputusan yang bisa diambil dari lembar itu.

**Sesudah (sheet per beat, 14 frame):** biji mentah → sangrai berasap →
tangan menuang air (jarak dekat) → uap memenuhi frame (satu-satunya
frame tanpa cangkir) → cangkir di meja kayu → pelanggan pertama
tersenyum → papan menu. Terbaca: belokan video adalah frame uap;
warna aksen cokelat muncul di frame 2, 5, 7; dua frame cangkir di
tengah tidak mengubah apa-apa.

Keputusan dari lembar sesudah: potong dua frame cangkir mati, pertahan-
kan frame uap sebagai aksen, hapus VO "aroma kopi kami memang beda"
karena sebab (sangrai+uap) dan akibat (senyum pelanggan) sudah
ditunjukkan — penonton menyimpulkan sendiri.

## Anti-pattern [sintesis]
- Contact sheet frame acak yang tidak mewakili beat.
- Menjelaskan dengan teks apa yang sudah ditunjukkan gambar.
- Menyembunyikan sebab lalu menuntut penonton menebak.
- Breakdown hanya memuji, tanpa frame yang gagal.
- Sheet hanya frame cantik; frame gagal dibuang agar kesimpulan enak.
- Kesimpulan berupa kata sifat tanpa frame penunjuk ("dinamis",
  "sinematik", "engaging").
- Mengambil kesimpulan ritme/bunyi dari lembar gambar.
- Breakdown referensi lalu menyalin permukaannya; yang diambil adalah
  pola keputusannya, bukan frame-nya.

## Checklist [sintesis]
- [ ] Pertanyaan breakdown tertulis satu kalimat.
- [ ] Frame diambil per beat/keputusan, bernomor + timestamp.
- [ ] Lembar dibaca bisu dan diceritakan keras-keras.
- [ ] Pola berulang, pola putus, dan frame mati ditandai terpisah.
- [ ] Kesimpulan berbentuk aturan yang bisa diuji + frame penunjuk.
- [ ] Frame gagal ikut di lembar, tidak disembunyikan.
- [ ] Untuk edit sendiri: sheet sebelum/sesudah dibandingkan.
- [ ] Penjelasan yang gambar sudah ucapkan dipotong (figure out).

## Latihan [usulan]
1. **Bedah referensi (40 menit).** Satu video pendek yang kamu kagumi:
   sheet per beat, tandai tiga lapis, tulis 3 aturan yang bisa diuji.
   Dilarang menulis kata sifat tanpa frame penunjuk.
2. **Audit diri (30 menit).** Sheet dari edit terakhirmu sebelum
   menonton ulang videonya. Ceritakan lembarnya; baru tonton dan catat
   selisih cerita lembar vs rasa video.
3. **Potong penjelasan (20 menit).** Ambil satu bagian ber-VO/teks.
   Tulis kesimpulannya, pilih frame sebab dan akibat, hapus kalimat
   penghubungnya. Uji ke satu penonton baru.

## QC [sintesis]
1. **Baca-10-detik test** [usulan uji] — lembar terbaca hook→payoff
   oleh orang baru dalam ±10 detik?
2. **Hapus-frame test** — satu frame dihapus: cerita patah atau tidak
   berpengaruh? Tidak berpengaruh = kandidat potong.
3. **Figure-out test** — penonton menyimpulkan sendiri tanpa VO,
   dengan kata-katanya sendiri?
4. **Penunjuk test** — tiap kesimpulan menunjuk frame bernomor?
