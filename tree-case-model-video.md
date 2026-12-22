---
name: tree-case-model-video
description: Add-on memilih model/jenis video dan urutan skill editing 01–22 inti/pendukung/hindari per case.
---

# Tree case model video — add-on: memilih model/jenis video

Add-on **[sintesis/opini editor]** untuk skill utama. Halaman ini membantu
menjawab satu pertanyaan sebelum menyentuh timeline: *video ini termasuk
model apa, dan skill 01–22 mana yang dipakai dalam urutan apa?* Ia tidak
menambah aturan baru dari tutorial; ia hanya memetakan skill yang sudah ada
ke jenis video.

## Batas dan status (baca dulu)

- Status verifikasi 22 sumber hanya ada di
  [`status-sumber.md`](skills/beegnyc-editing-taste/references/status-sumber.md). Halaman ini **tidak menyatakan
  status sendiri**; bila beda, registry menang.
- Tag **[hati-hati]** di bawah mengikuti tag di routing skill utama:
  artinya "cek baris sumbernya di registry sebelum mengutip", bukan label
  status. Skill 09 dan 16 di registry berstatus *bukan dasar aturan* —
  di sini hanya muncul sebagai **hipotesis uji**, tidak pernah sebagai inti
  yang menopang keputusan.
- Pembagian **inti / pendukung / hindari** adalah **[opini editor]**:
  - *Inti* — skill yang dibaca pertama dan menentukan keputusan case itu.
  - *Pendukung* — dibuka bila gejala spesifik muncul.
  - *Hindari* — jangan dipakai di case ini, atau hanya sebagai uji terbatas
    (alasan ditulis).
- **Celah jujur:** tidak ada skill 01–22 yang membahas secara langsung
  multicam, sinkron lip-sync, mixing dialog multi-pembicara, atau koreografi
  pertunjukan. Case 9 dan 10 memakai prinsip umum dan menandainya
  **[opini editor]**; jangan mengutipnya sebagai isi tutorial.
- Angka (durasi, kata, hold) adalah **[usulan uji]**, titik mulai, bukan
  gerbang. Contoh dan nilai default lain: `skills/beegnyc-editing-taste/references/mulai-cepat.md`,
  `skills/beegnyc-editing-taste/references/contoh-tugas-nyata.md`.

## Langkah 0 — intake cepat (jawab sebelum memilih case)

Pakai tujuh pertanyaan intake di `skills/beegnyc-editing-taste/references/mulai-cepat.md`, ditambah lima ini
**[opini editor]**:

1. **Pembawa utama:** VO, dialog/wawancara, musik, atau visual saja?
2. **Penonton:** bisu (feed) atau suara-pertama? Bila tidak disebut: ≤90
   detik = bisu, >90 detik = suara-pertama (default `skills/beegnyc-editing-taste/references/mulai-cepat.md`).
3. **Durasi dan tempat putar:** 9:16 feed, YouTube horizontal, layar besar?
4. **Aset yang benar-benar ada:** footage asli, screen recording, data/peta,
   arsip pihak lain, hanya referensi?
5. **Apakah ada puncak tunggal** (angka, reveal, hasil akhir) yang seluruh
   video menuju ke sana?

Fakta produk/klien yang tidak diberikan = placeholder bertanda, bukan
karangan. Keputusan editing yang tidak disebut = default `skills/beegnyc-editing-taste/references/mulai-cepat.md`,
dicatat sebagai asumsi di `templates/decision-log.md`.

## Decision tree

```
Mulai: apa yang video ini LAKUKAN untuk penonton?
│
├─ A. Menjual / memperkenalkan produk, fitur, atau layanan?
│   ├─ Layar aplikasi jadi bintang, ≤90 dtk, feed ........ Case 1 Launch/demo
│   ├─ Produk fisik / suasana / merek, tanpa alur fitur ... Case 2 Iklan produk
│   └─ Mengajari cara memakai (langkah demi langkah) ..... Case 8 Tutorial
│
├─ B. Menjelaskan / menceritakan suatu hal?
│   ├─ VO membawa argumen, 1–10 mnt, footage campuran .... Case 3 Explainer VO
│   ├─ Panjang (>10 mnt), banyak bab, riset berat ........ Case 4 Dokumenter long-form
│   ├─ Isi utamanya ruang + waktu (peta, rute, kronologi)  Case 5 Map/timeline long-form
│   └─ Data/angka/grafik yang harus digerakkan ........... Case 16 Motion graphics data
│
├─ C. Membawa penonton "ke sana" / rasa suatu tempat atau momen?
│   ├─ Banyak lokasi, musik memimpin, tanpa VO ........... Case 6 Montage/travel
│   ├─ Satu orang, suara pribadi, hari-hari ............... Case 7 Vlog
│   ├─ Satu tempat/lanskap, rasa kagum, sinematik ........ Case 17 Sinematik mood
│   └─ Pertunjukan / lagu / acara hidup ................... Case 9 Musik/performance
│
├─ D. Orang berbicara jadi inti?
│   └─ Wawancara / podcast / panel → klip pendek ........... Case 10 Wawancara/podcast clip
│
├─ E. Tujuan ada di metrik platform?
│   ├─ Video pendek vertikal, retensi detik demi detik .... Case 11 Short vertical
│   └─ Berpuncak pada satu angka nyata ..................... Case 12 Milestone/angka
│
└─ F. Tugasnya BUKAN membuat video baru dari nol?
    ├─ Meniru/melanjutkan gaya yang sudah ada .............. Case 13 Style replication
    ├─ Memahami kenapa referensi bekerja ................... Case 14 Audit referensi
    └─ Video sendiri bocor di tengah ....................... Case 15 Audit retensi
```

**Bila dua cabang cocok:** pilih case dengan pembawa informasi utama
(VO > dialog > musik > visual). Case kedua dipakai sebagai "overlay": ambil
hanya baris *tempo/audio* dan *risiko*-nya. Contoh: peta sejarah ber-VO =
Case 5 utama + overlay Case 3.

**Bila tidak ada yang cocok:** mulai dari routing skill utama, tulis beat
map, lalu catat di decision log bahwa jenis video ini belum punya case.

**Tiga gerbang lintas case** (berlaku sebelum urutan skill case mana pun):

1. **Klaim berisiko** (kesehatan/uang/hukum) tanpa bukti → aturan ketat
   `skills/beegnyc-editing-taste/references/mulai-cepat.md` menang; beat klaim diganti, video tidak dibatalkan
   (kecuali seluruh produk hanya klaim itu).
2. **Bahan referensi** → angka/fakta referensi tidak disalin sebagai fakta
   video kita [22 hati-hati].
3. **Sumber lemah** → pakai strukturnya sebagai rencana kerja bertanda
   [hati-hati]; jangan jadikan alasan menolak aturan kuat.

---

## Case 1 — Launch / demo pendek (feed, penonton bisu)

**Ciri/intake:** produk digital atau fitur; ≤90 detik; satu tindakan yang
diminta; layar jadi bukti; ada hasil yang bisa ditunjuk dalam 3 detik.

**Skill (urutan prioritas):**
- *Inti:* 05 beats/muted/hook → 17 Hook Curve [hati-hati] → 02 flow/beat
  accent → 14 hierarki audio → 12 palet SFX.
- *Pendukung:* 04 [hati-hati] untuk sambungan layar↔manusia; 07 [hati-hati]
  bila ada jangkar bentuk; 11 grade layar vs wajah; 19 [hati-hati] bila
  butuh motif tanpa VO.
- *Hindari:* 09 (grammar seri, tidak perlu untuk satu video), 16, 13 (pad
  sinematik menutupi click UI).

**Catatan khusus:**
- *Tempo:* pecah demo jadi sub-beat (keadaan awal → satu aksi → perubahan
  terlihat → makna → jembatan); anggaran 60 detik kanonik di skill 17.
- *Audio:* VO penguat, bukan satu-satunya pembawa; click di aksi UI, satu
  impact di pendaratan proof, hening/ring out di payoff.
- *Visual:* crop/zoom statis terencana, kursor = subjek; warna UI bermakna
  tidak digeser.
- *QC:* mute test, small-screen ±360 px, what-breaks pada riser dan impact.

**Risiko:** proof tanpa bukti; fakta produk dikarang; demo ramai satu shot;
klaim dilarang platform/hukum.

**Output:** beat map + timeline (label/VO/audio per beat) + pilihan proof
dengan bukti + decision log. Contoh jadi: Contoh 1 di `skills/beegnyc-editing-taste/references/contoh-tugas-nyata.md`.

---

## Case 2 — Iklan produk (suasana/merek, bukan alur fitur)

**Ciri/intake:** produk fisik atau gaya hidup; satu rasa yang dijual; 15–60
detik; hero shot ada; klaim terbatas.

**Skill:**
- *Inti:* 11 (mute lingkungan, satu warna produk pop — pendukung, jangan
  menopang sendirian, jadi dibarengi 05 dan 14) → 05 → 12 → 14.
- *Pendukung:* 01 (pecah satu aksi, mis. membuka kemasan, jadi sequence),
  02 (aksi mendarat di beat), 08 [hati-hati] bila ada momen kontak,
  19 [hati-hati] untuk motif/rasa satu kata per beat, 17 [hati-hati] bila
  iklan punya CTA jelas.
- *Hindari:* 22 kecuali ada angka nyata; 10 bila tidak ada grafik.

**Catatan khusus:**
- *Tempo:* sedikit shot, hold hasil; beat accent di momen produk muncul.
- *Audio:* SFX dari bunyi aksi nyata (buka, tuang, klik) [01], musik
  spesifik, bukan stok generik [03 pendukung].
- *Visual:* highlights ditahan, grain jauh dari mid-tone wajah/teks.
- *QC:* small-screen — produk dan satu pop tetap memimpin; hold test.

**Risiko:** semua warna jenuh; klaim manfaat tanpa bukti; shot kesayangan
yang tidak melayani beat; musik tempelan.

**Output:** beat map pendek, shot list per beat, palet warna (muted vs pop),
daftar SFX dari aksi nyata, catatan klaim.

---

## Case 3 — Explainer ber-VO (1–10 menit, suara-pertama)

**Ciri/intake:** argumen atau penjelasan; VO membawa isi; footage campuran
(b-roll, grafik, screen); penonton menyalakan suara.

**Skill:**
- *Inti:* 03 (narasi direkam dulu — pendukung) + 02 (audio memimpin,
  assembly dulu) → 01 (shot sequence per fase, musik per chapter) → 14
  (hierarki VO > musik > SFX) → 15 [hati-hati] (radio edit, bus, lindungi
  VO).
- *Pendukung:* 05 (beat > cut), 12 (whoosh hanya pindah, riser hanya
  menuju reveal), 11, 18 [hati-hati] bila retensi bocor, 10 [hati-hati]
  bila ada grafik.
- *Hindari:* 16 (hipotesis ambience bertabrakan dengan VO padat), 13
  pad tebal di bawah VO, SFX tiap gerak.

**Catatan khusus:**
- *Tempo:* radio edit terkunci dulu (cerita terdengar tanpa gambar);
  anggaran VO ≈ detik × 2,2 kata dikurangi jeda **[usulan uji]**.
- *Audio:* musik menipis di kalimat padat, hening sebelum angka kunci;
  VO diturunkan-musik, bukan VO dinaikkan terus.
- *Visual:* tiap informasi VO punya padanan visual; pergantian chapter =
  satu grammar.
- *QC:* audio-only (struktur terdengar), what-breaks per SFX, mute test
  untuk pembawa informasi.

**Risiko:** gambar mengejar kata; VO kalah; musik generik; b-roll tak
relevan sebagai pengisi.

**Output:** radio edit + beat map per chapter + shot list sequence + peta
hierarki audio. Contoh: Contoh 2.

---

## Case 4 — Dokumenter long-form (>10 menit, multi-bab)

**Ciri/intake:** riset, banyak sumber/arsip, wawancara, bab-bab; tujuan
menahan perhatian puluhan menit.

**Skill:**
- *Inti:* 03 (narasi + referensi rasa bernama) → 02 → 14 → 15 [hati-hati]
  → 18 [hati-hati] (peta titik bocor).
- *Pendukung:* 01 (musik per chapter dari dip), 04 [hati-hati] (titik cut
  wawancara), 06 [hati-hati]/09 hipotesis (satu grammar pindah bab), 13
  [hati-hati] (pad untuk emosi antar-peristiwa), 19 [hati-hati] (motif yang
  dibayar di akhir), 21 [hati-hati] bila banyak editor.
- *Hindari:* 17 sebagai kerangka seluruh film (itu struktur launch pendek,
  boleh dipinjam hanya untuk cold open pendek), 22 kecuali ada angka puncak.

**Catatan khusus:**
- *Tempo:* tiap bab punya satu pertanyaan; pacing berdenyut (padat ↔
  napas), bukan datar; cek bocor tiap ~bab dengan klasifikasi
  kosong/berulang/bingung/datar [18].
- *Audio:* kontras spektrum antar-bab [14]; ambience/pad sebagai lem
  [hati-hati]; musik tidak selalu utuh.
- *Visual:* grade konsisten antar-bab kecuali perubahan = beat.
- *QC:* tonton per bab terpisah + satu pass utuh; audio-only per bab.

**Risiko:** bocor di tengah; arsip hak cipta/izin; fakta tidak terverifikasi;
kelelahan audio (semua penuh).

**Output:** peta bab + beat map per bab + radio edit terkunci + log bocor
+ decision log per bab besar.

---

## Case 5 — Map / timeline long-form (peta, rute, kronologi)

**Ciri/intake:** isi utama berupa perubahan ruang dan waktu (wilayah,
rute, perjalanan, kronologi); VO suara-pertama; banyak label tempat/tanggal;
panjang menengah-panjang. Tidak terikat topik atau channel tertentu.

**Skill:**
- *Inti:* 10 [hati-hati] (token desain dikunci: palet, tipografi, grid;
  AI/kode menggerakkan, manusia polish) → 14 (hierarki dan kontras
  spektrum) → 15 [hati-hati] (radio edit, bus) → 11 (peta muted, satu pop
  per entitas) → 02.
- *Pendukung:* 06 [hati-hati] + 09 hipotesis (satu grammar: pindah
  wilayah/zaman memakai satu tanda baca), 12 (whoosh = gerak kamera/panah,
  riser menuju peristiwa puncak), 18 [hati-hati] (bocor saat label berulang),
  21 [hati-hati] bila seri bertukar tangan, 20 [hati-hati] untuk
  membandingkan peta referensi.
- *Hindari:* 07 (match cut jarang punya jangkar di peta), 08, efek
  zoom/blur saat penonton harus membaca label [skill utama].

**Catatan khusus:**
- *Tempo:* kamera peta bergerak dengan akselerasi + settle; label ditahan
  N/3+1 detik; satu perubahan peta = satu beat.
- *Audio:* VO tetap primer; whoosh minimal, ambience tipis; hening sebelum
  titik balik; musik menipis di kalimat padat nama/tanggal.
- *Visual:* satu sistem warna dikunci (mis. warna = entitas, bukan dekorasi)
  dan **tidak ditukar antar-segmen**; legenda konsisten; hierarki tetap
  terbaca saat frame dibekukan.
- *QC:* freeze-frame hierarki, small-screen untuk label, uji "tonton bisu"
  untuk urutan sebab-akibat, **cek fakta terpisah** (nama, tanggal, batas
  wilayah) — editing taste tidak menjamin ketepatan data.

**Risiko:** klaim geografis/tanggal salah; warna berubah makna antar-segmen;
label menumpuk; animasi dekoratif tanpa beat; gaya "slop" generik dari
generate kode/AI.

**Output:** token desain tertulis + storyboard peta per beat + radio edit +
daftar fakta untuk dicek + profil gaya bila seri berlanjut (Case 13).

---

## Case 6 — Montage / travel (musik memimpin, tanpa VO)

**Ciri/intake:** beberapa lokasi; footage banyak, aksi pendek; tidak ada VO;
durasi 30–90 detik atau satu lagu.

**Skill:**
- *Inti:* 01 (sequence, lagu dari dip waveform) → 02 (aksi di beat, bukan
  cut di tiap beat) → 12 (palet) → 11 (satu pop per lokasi).
- *Pendukung:* 06 [hati-hati]/09 hipotesis (grammar pindah lokasi), 07
  [hati-hati] (jangkar bentuk bila ada), 08 [hati-hati] (hanya di momen
  kontak), 14 (kontras spektrum), 13 [hati-hati] (pad/riser se-key), 16
  hipotesis (uji ambience kontinu A/B).
- *Hindari:* 17 (struktur launch), 22, VO-sentris 03/15 (tidak ada VO).

**Catatan khusus:**
- *Tempo:* default segmen ≈ durasi ÷ 12 detik; pembuka/penutup lebih
  panjang; tidak ada klip <0,5 detik kecuali aksen (tabel kanonik 45 detik
  di `skills/beegnyc-editing-taste/references/mulai-cepat.md`).
- *Audio:* tanpa VO → musik primer, ambience sekunder, SFX aksen;
  ambience lokasi masuk lebih dulu sebagai audio bridge.
- *Visual:* satu pop per lokasi; grammar pindah kota dikunci satu.
- *QC:* audio-only — pergantian lokasi terdengar; SFX-only; hitung impact.

**Risiko:** cut mekanis di tiap beat; transisi berbeda tiap lokasi; musik
dipotong paksa; speed ramp dipaksa tanpa kontak.

**Output:** tabel segmen per lokasi (rentang detik, pop, grammar), pilihan
lagu + dip, daftar SFX per segmen. Contoh: Contoh 3.

---

## Case 7 — Vlog (suara pribadi, hari-hari)

**Ciri/intake:** satu orang; kamera menghadap/mengikuti; VO ringan atau
bicara ke kamera; footage tak seragam; santai tapi ingin tidak membosankan.

**Skill:**
- *Inti:* 05 (beat > cut) → 06 [hati-hati] (transisi bertujuan, uji hapus)
  → 02 → 03 pendukung (suara pribadi, referensi rasa).
- *Pendukung:* 01 (sequence aksi sehari-hari), 04 [hati-hati] (titik cut
  bicara), 09 hipotesis (grammar sederhana), 14 (dialog di atas musik),
  18 [hati-hati] (bocor), 19 [hati-hati] (motif ringan).
- *Hindari:* 17 (struktur launch), 22, 10, 13 pad berat, efek zoom-blur
  di setiap perpindahan [contoh sebelum–sesudah di skill 06].

**Catatan khusus:**
- *Tempo:* potong jeda, "eh", pengulangan; pertahankan napas yang
  membawa kepribadian **[opini editor]**.
- *Audio:* ambience masuk lebih dulu di pindah tempat; musik jarang utuh.
- *Visual:* grade konsisten antar-hari; tidak ada transisi plugin.
- *QC:* audio-only (suara bersih), what-breaks pada tiap efek.

**Risiko:** transisi dekoratif; musik menutupi bicara; potongan terlalu
rapat menghilangkan kepribadian; konten pihak ketiga (orang/ lokasi) tanpa
izin.

**Output:** beat per hari/segmen + tabel grammar + daftar jeda dibuang +
decision log singkat.

---

## Case 8 — Tutorial / screen recording

**Ciri/intake:** mengajar langkah demi langkah; layar utama; penonton ingin
bisa mengikuti; VO atau teks instruksi.

**Skill:**
- *Inti:* resep screen recording di skill utama (crop statis, kursor
  subjek) → 05 (sub-beat: keadaan awal → satu aksi → perubahan → makna) →
  14 (VO primer) → 12 (click kecil).
- *Pendukung:* 02, 15 [hati-hati] (VO terlindungi), 18 [hati-hati] bila
  penonton pergi di langkah panjang, 21 [hati-hati] untuk seri.
- *Hindari:* 07, 08, 13, 22; impact dan riser (tutorial bukan reveal).

**Catatan khusus:**
- *Tempo:* satu aksi per sub-beat; kursor cepat di perjalanan, pelan saat
  mendekati target; perubahan ditahan sampai terdaftar.
- *Audio:* VO jelas, musik sangat tipis atau tanpa; click hemat, jangan
  menusuk.
- *Visual:* zoom statis terencana sebelum cut; penanda sebelum aksi, bukan
  sesudah bingung; warna UI apa adanya.
- *QC:* small-screen — UI terbaca di ±360 px; ikuti langkah dari video
  sendiri (uji "bisa diikuti bisu?" bila ada label langkah).

**Risiko:** zoom cepat saat membaca; langkah loncat; data sensitif di layar
(token, email, kunci); versi UI kedaluwarsa.

**Output:** daftar langkah (satu aksi per sub-beat) + rencana crop + label
langkah + catatan data sensitif yang disamarkan.

---

## Case 9 — Musik / performance (lagu, pertunjukan, acara)

**Ciri/intake:** musik atau pertunjukan adalah isi; kadang multicam;
penonton ingin merasakan energi.

**Skill (sebagian besar lewat prinsip umum — lihat celah di atas):**
- *Inti:* 02 (beat accent: aksi mendarat di beat, jangan cut mekanis di
  setiap beat) → 01 (sequence per bagian lagu, dip = batas fase) → 14
  (kontras spektrum antar-bagian).
- *Pendukung:* 11, 13 [hati-hati] bila musik tonal perlu pad/riser se-key,
  07 [hati-hati] jangkar bentuk antar-kamera, 08 [hati-hati] hanya di
  gestur kontak, 19 [hati-hati] motif visual.
- *Hindari:* 12 (SFX di atas musik asli bertabrakan), 17, 22.

**Catatan khusus [opini editor]:**
- *Tempo:* cut di frasa musik, bukan di setiap ketukan; shot panjang
  untuk bagian emosional.
- *Audio:* audio master dikunci dari rekaman terbaik **sebelum** gambar
  mengikutinya; tidak ada SFX kecuali konsep video musik memintanya.
- *Visual:* grade satu dunia per lagu; grain jauh dari wajah.
- *QC:* audio-only untuk kebersihan, cek sinkron bibir/instrumen, tonton
  tanpa suara untuk energi kamera.

**Risiko:** lisensi musik/pertunjukan; sinkron audio-gambar; cut mekanis
di tiap beat; tidak ada skill sumber yang langsung menopang sinkron
multicam.

**Output:** peta bagian lagu → shot sequence, aturan cut per bagian,
catatan lisensi/izin.

---

## Case 10 — Wawancara / podcast clip

**Ciri/intake:** orang berbicara; klip pendek diambil dari rekaman panjang;
sering dipakai sebagai konten feed.

**Skill (juga celah — prinsip umum):**
- *Inti:* 04 [hati-hati] (titik cut: Movement/Rhythm/Story/Emotion; cut
  reaksi saat alis naik vs sesudah kalimat selesai) → 05 (hook = satu
  pernyataan/pertanyaan menarik, terbaca bisu lewat teks) → 14 (dialog
  primer) → 03 pendukung (suara pembicara dijaga).
- *Pendukung:* 02, 15 [hati-hati] (bus, VO/dialog terlindungi), 18
  [hati-hati] (klip bocor di tengah), 11 (wajah bersih), 19 [hati-hati]
  (rasa wawancara sebagai prinsip, bukan teknik).
- *Hindari:* 17 (struktur launch), 22, 12 (SFX berat mengubah nada),
  10, transisi dekoratif.

**Catatan khusus:**
- *Tempo:* potong jeda dan filler secukupnya; pertahankan napas yang
  membawa pikiran **[opini editor]**.
- *Audio:* dialog primer; musik sangat tipis atau tanpa; bersihkan
  gangguan, jangan merusak karakter suara.
- *Visual:* wajah mid-tone bersih; caption/label sesuai distribusi; tidak
  mengubah arti ucapan lewat potongan.
- *QC:* **tonton ulang klip dengan konteks asli** — apakah arti berubah?
  Audio-only; mute test untuk hook teks.

**Risiko:** memotong kutipan di luar konteks; salah atribusi; izin
narasumber; klaim fakta dari narasumber tanpa pemeriksaan.

**Output:** beat per klip (pernyataan → penyempurna → penutup), daftar
potongan + alasan Movement/Rhythm/Story/Emotion, catatan izin dan konteks.

---

## Case 11 — Short vertical (retensi detik demi detik)

**Ciri/intake:** 9:16; ≤60 detik; penonton scroll; metrik utama retensi dan
hold.

**Skill:**
- *Inti:* 05 (muted-readable, beat) → 18 [hati-hati] (alasan lanjut tiap
  detik, klasifikasi bocor) → 02 → 12 (palet hemat).
- *Pendukung:* 17 [hati-hati] bila ada produk/CTA, 14, 11 (satu pop),
  20 [hati-hati] untuk membedah referensi, 19 [hati-hati].
- *Hindari:* 13 pad tebal, 15 chain panjang, 22 tanpa angka nyata, 16,
  menambah cut/zoom/SFX demi retensi tanpa beat baru [anti-pattern].

**Catatan khusus:**
- *Tempo:* hook di 0–3 detik terbaca bisu; tiap beat membawa perubahan
  tahu/rasa; tidak ada rentang berulang tanpa info baru.
- *Audio:* VO/dialog primer; SFX hemat; hening sebagai aksen.
- *Visual:* teks di zona aman tengah, satu ide per label; ditahan N/3+1
  detik.
- *QC:* small-screen wajib; mute test; hold test akhir.

**Risiko:** retensi pinjaman merusak rasa video; teks terlalu cepat;
format platform berubah (tidak ada satu aturan tetap).

**Output:** beat map ≤60 detik, label per beat, satu perbaikan per titik
bocor bila itu revisi.

---

## Case 12 — Milestone / angka puncak

**Ciri/intake:** video berpuncak pada satu angka nyata dan terbukti
(pengguna, pendapatan, jarak, rekor); penonton peduli pada maknanya.

**Skill:**
- *Inti:* 22 [hati-hati] (jarak → pendekatan → sentuhan + hold) → 05 (beat
  menuju angka) → 02 (aksen di angka) → 14 (kontras spektrum, hening
  sebelum sentuhan).
- *Pendukung:* 12 (riser menuju sentuhan, satu impact), 17 [hati-hati]
  bila launch, 18 [hati-hati], 11 (angka sebagai satu pop).
- *Hindari:* angka karangan atau dibulatkan naik, label "2b" dari sumber
  sebagai klaim (registry: itu label sumber, bukan fakta produk kita).

**Catatan khusus:**
- *Tempo:* counter mulai sebelum target, melambat di pendekatan, angka
  akhir di-hold bersih ≥1 detik **[usulan uji]**.
- *Audio:* riser menuju sentuhan, hening sesaat, satu impact; ring out.
- *Visual:* angka terbaca di layar ponsel; konteks satu kalimat
  (siapa/berapa lama).
- *QC:* hold test; angka cocok dokumen bertanggal; mute test (angka dan
  makna terbaca bisu).

**Risiko:** klaim melebihi bukti; angka tidak tipikal tanpa konteks;
hukum/platform (mis. klaim uang); sumber 22 tidak terbaca isinya.

**Output:** urutan frame milestone + angka terbukti dengan makna satu
kalimat + dokumen bukti yang dirujuk.

---

## Case 13 — Style replication / seri bergaya

**Ciri/intake:** seri atau kanal yang gayanya harus konsisten walau
produksi bergantian tangan atau didelegasikan ke agent.

**Skill:**
- *Inti:* 21 [hati-hati] (profil ≤1 halaman: cut, kamera, warna, bunyi,
  teks, larangan) → 09 hipotesis (grammar sederhana dikunci) → 06
  [hati-hati] (uji hapus) → 02.
- *Pendukung:* 20 [hati-hati] (audit referensi), 11, 12/14 (bunyi
  konsisten), 19 [hati-hati].
- *Hindari:* menyalin angka/slider dari referensi mentah; 22 sebagai
  template fakta.

**Catatan khusus:**
- *Tempo:* ritme khas ditulis sebagai angka uji (rentang durasi shot, hold
  label), bukan sebagai klaim niat editor lain.
- *Audio:* palet bunyi dikunci (bus, level target).
- *Visual:* token warna/tipografi; "larangan" tertulis yang bisa dilanggar
  secara sadar.
- *QC:* uji buta — potongan baru dikenali satu dunia dengan yang lama?
  Catat pelanggaran dan alasannya.

**Risiko:** profil jadi cetakan kaku; meniru bentuk tanpa fungsi; hak cipta
elemen referensi; isi video sumber 21 tidak terbaca (template sintesis).

**Output:** profil gaya 1 halaman + tabel grammar + 2–3 klip penentu
lulus/gagal uji buta.

---

## Case 14 — Audit referensi (sebelum meniru)

**Ciri/intake:** ada video referensi; ingin tahu kenapa ia bekerja sebelum
dipakai sebagai acuan.

**Skill:**
- *Inti:* 20 [hati-hati] (contact sheet per beat, dibaca sebagai komik
  bisu) → 05 (beat/perubahan tahu) → 21 [hati-hati] bila gaya dilanjutkan.
- *Pendukung:* 02, 14 (bunyi apa yang membuat klik), 18 [hati-hati]
  (titik bocor referensi), 22 [hati-hati] bila ada puncak angka.
- *Hindari:* menyimpulkan niat editor referensi; menyalin angka referensi
  sebagai fakta produk kita.

**Catatan khusus:**
- *Tempo:* frame mati (tanpa figure-out baru) = kandidat potong di edit
  sendiri.
- *Audio:* tulis bunyi yang membuat penonton menyimpulkan sesuatu; jangan
  asumsi layer yang tidak terdengar.
- *Visual:* kesimpulan sebagai aturan yang bisa diuji ("hold angka ≥1
  detik"), bukan klaim tentang kreatornya.
- *QC:* tiap aturan diuji pada footage sendiri sebelum jadi kebiasaan
  [hipotesis].

**Risiko:** isi referensi tidak terbaca dan ditebak; salah baca teknik;
hak cipta.

**Output:** contact sheet bertimestamp + daftar aturan uji + kandidat frame
mati. Contoh: Contoh 4.

---

## Case 15 — Audit retensi video sendiri (hook kuat, tengah bocor)

**Ciri/intake:** ada rough/final cut; hook bekerja tetapi penonton pergi di
tengah; kemungkinan punya kurva retensi.

**Skill:**
- *Inti:* 18 [hati-hati] (klasifikasi bocor: kosong/berulang/bingung/datar
  + satu perbaikan per titik: potong/gerak/pertanyaan/bunyi) → 05 → 20
  [hati-hati] (contact sheet video sendiri).
- *Pendukung:* 02 (flow), 14 (kontras audio), 04 [hati-hati] (titik cut),
  19 [hati-hati] (pagar taste), 12.
- *Hindari:* menambah cut/zoom/SFX tanpa beat baru; menyalin trik
  retensi dari referensi tanpa uji pagar taste.

**Catatan khusus:**
- *Tempo:* tiap rentang bocor diberi diagnosis dulu, baru tindakan.
- *Audio:* cek apakah VO/musik berulang; bunyi baru bisa menjadi beat.
- *Visual:* ganti gerak dengan perubahan informasi, bukan sekadar animasi.
- *QC:* putar ulang versi baru; uji hapus tiap tambahan.

**Risiko:** diagnosis tanpa data; perbaikan yang merusak rasa video;
mengoptimalkan metrik, bukan penonton.

**Output:** peta titik bocor terklasifikasi + satu perbaikan per titik +
catatan pagar taste.

---

## Case 16 — Motion graphics / data explainer (AI atau kode)

**Ciri/intake:** konten berupa grafik, angka, diagram; animasi dihasilkan
lewat kode/AI; konsistensi banyak scene.

**Skill:**
- *Inti:* 10 [hati-hati] (fondasi desain + aset kustom dulu, AI/kode
  menggerakkan, polish manusia terakhir) → 11 (warna fungsional) → 14 →
  12.
- *Pendukung:* 05 (beat > gerakan), 02, 15 [hati-hati], 21 [hati-hati]
  (profil gaya agar konsisten antar-sesi), 06 [hati-hati] (transisi
  bertujuan).
- *Hindari:* 07/08 (jarang relevan), efek dekoratif, "slop" generik.

**Catatan khusus:**
- *Tempo:* gerak punya akselerasi dan settle; satu perubahan data = satu
  beat; tahan hasil agar terbaca.
- *Audio:* click untuk detail kecil, whoosh hemat; VO primer bila ada.
- *Visual:* token palet/tipografi/grid dikunci; hierarki tetap terbaca saat
  frame dibekukan; uji pada layar terkecil.
- *QC:* freeze-frame, small-screen, mute test; cek angka cocok data sumber.

**Risiko:** grafik menyesatkan (skala, potong sumbu); gerak tanpa hierarki;
iterasi kode berulang tanpa keputusan desain.

**Output:** token desain + storyboard per beat + scene motion + daftar data
yang diverifikasi.

---

## Case 17 — Sinematik mood (lanskap, rasa kagum, tanpa VO)

**Ciri/intake:** satu tempat/tema; footage indah; emosi yang dibangun lewat
gambar dan bunyi, bukan penjelasan.

**Skill:**
- *Inti:* 13 [hati-hati] (pad sebagai fondasi emosi, riser se-key) → 01
  (sequence, musik dari dip) → 14 (kontras spektrum) → 11 (muted vs pop).
- *Pendukung:* 02 (aksen di beat), 07 [hati-hati] jangkar bentuk, 08
  [hati-hati] di momen kontak, 12 (palet), 16 hipotesis (ambience kontinu
  A/B), 19 [hati-hati] (motif).
- *Hindari:* 17 (struktur launch), 22, 05 hanya sebagai pengingat bahwa
  shot panjang sah bila beat berubah, bukan jadi alasan memotong cepat.

**Catatan khusus:**
- *Tempo:* shot panjang sah bila beat berubah; hold di reveal puncak.
- *Audio:* pad menahan emosi di antara peristiwa; riser mendarat di momen
  besar; hening sebagai aksen.
- *Visual:* highlights ditahan, grain jauh dari mid-tone; grade satu dunia.
- *QC:* audio-only — arus emosi terdengar tanpa gambar; mute test —
  apakah ada beat atau hanya pemandangan?

**Risiko:** pemandangan indah tanpa beat (bosan); pad fals terhadap musik;
lisensi musik.

**Output:** lapisan emosi per fase + riser/impact peta + palet warna +
catatan lisensi.

---

## Cara memakai halaman ini

1. Jawab intake (langkah 0). 2. Jalankan decision tree → satu case utama
(+ overlay bila perlu). 3. Buka skill dalam urutan case, mulai Kartu →
Workflow → QC. 4. Tulis beat map, urutan shot, keputusan audio, QC (pola
jawaban agent di `skills/beegnyc-editing-taste/references/contoh-tugas-nyata.md`). 5. Catat keputusan dan sumber
lemah di `templates/decision-log.md`. 6. Bila case baru berulang di
beberapa video, usulkan baris case baru di halaman ini — jangan mengubah
status sumber di sini.
