---
name: 14-skymography-sound-design-anything
description: Sound design Skymography — attention box visual+audio, hierarki dialog-musik-SFX, kontras spektrum lows/mids/highs, layering vs bunyi tunggal, bunyi non-literal, muffle transient, dan timing mengikuti ritme terdengar.
---

# 14 — How To Sound Design ANYTHING (Skymography)

## Kartu skill

| | |
|---|---|
| Fungsi | Attention box visual+audio, hierarki dialog > musik > SFX, kontras spektrum lows/mids/highs antar-bagian, timing mengikuti ritme terdengar |
| Kapan pakai | VO tertutup SFX; semua bagian sama keras; visual dan audio sama-sama penuh terus |
| Use case | Dokumenter ber-VO dengan montage ramai: saat visual cepat audio menipis, bass ditahan sampai momen kontak |
| Input | Peta momen primer (dialog/VO) vs aksen, bagian-bagian video dan profil energinya |
| Output | Peta hierarki per momen + profil spektrum per bagian (pembuka tipis → momen besar penuh → aftermath berdering hilang) |
| Skill terkait | 12 palet · 13 pad/key · 15 workflow |
| Status sumber | Baris 14 di [`../beegnyc-editing-taste/references/status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md) — satu-satunya sumber kebenaran status; skill ini tidak menyatakan status sendiri |

## Pengayaan lintas use case [sintesis; status sumber di registry LF]

Sumber pengayaan di bawah hanya dirujuk kodenya; tingkat dan izin
pakainya ada di registry
[`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md)
baris LF. Angka di bagian ini [usulan uji], bukan gerbang.

- **Sumber baru relevan:** LF-04 lapisan bunyi; LF-16 riset bunyi sejak awal; LF-17 spotting sheet.
- **Workflow tambahan:** Attention box dilengkapi spotting sheet per bab dan riset bunyi khas dunia video sejak pra-produksi. Hierarki per momen ditulis sebelum mix, bukan ditemukan saat mix.
- **Angka uji [usulan uji]:** Per momen satu pemimpin (dialog/musik/SFX); profil spektrum per bab berbeda terukur, bukan sama keras.
- **Anti-pattern tambahan:** Semua lapisan penuh terus; bunyi khas dicari di hari mix; VO kalah oleh SFX kreatif.
- **Contoh [ilustratif]:** Montage ramai: visual cepat audio menipis; bass ditahan sampai kontak; sesudahnya aftermath berdering hilang.
- **Kaitan use case:** Case 03, 04, 05, 06, 15 audit retensi (kelelahan audio).

## Sumber dan batas klaim

- Sumber: https://www.youtube.com/watch?v=c0YINYT4Ozw&t=777s
- Momen yang ditunjuk link: **12:57** — click shutter di-EQ muffled dan
  digeser satu frame mengikuti ritme yang terdengar, walau tidak persis di
  cut visual.
- Status sumber (satu-satunya sumber kebenaran): [`../beegnyc-editing-taste/references/status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md)
- Sponsor Artlist/masterclass dan contoh bunyi spesifik video ini tidak
  diambil sebagai aturan. Yang diambil adalah kerangka keputusannya.
- Butir bertanda **[sintesis]** adalah pengembangan operasional dari prinsip
  sumber, bukan kutipan isi tutorial.

## Inti keputusan: attention box

Perhatian penonton adalah kotak berkapasitas terbatas yang diisi bersama
oleh **visual + audio**. Keduanya ebb and flow — naik dan surut bergantian:

- Visual ramai/cepat → audio menipis, sederhana, memberi ruang.
- Visual diam/lambat → audio boleh mengisi: ambience bergerak, detail bunyi
  muncul, musik mengambil alih emosi.
- Visual dan audio sama-sama penuh terus-menerus = penonton kewalahan dan
  berhenti mendaftarkan keduanya.

Konsekuensi praktisnya: **menambah bunyi selalu berarti mengambil ruang dari
sesuatu**. Pertanyaan sebelum menambah layer bukan "bunyi apa lagi yang
bagus?" melainkan "ruang perhatian apa yang sedang kosong, dan bunyi apa
yang mengisinya tanpa menabrak yang sudah ada?"

## Hierarki: siapa primer, siapa aksen

Urutan default dari sumber:

1. **Dialog/VO — primer.** Kata-kata membawa informasi; semua yang lain
   mengalah.
2. **Musik — sekunder.** Membawa emosi dan pacing, tidak berebut kata.
3. **SFX — aksen.** Menandai gerak dan momen, tidak menjadi isi utama.

Cara membaca yang sama lewat spektrum: **lows / mids / highs** adalah tiga
jalur; pada satu momen, satu jalur memimpin dan jalur lain mendukung.
Dialog hidup di mids — SFX yang juga menumpuk di mids pada saat yang sama
akan menenggelamkan kata walau levelnya terlihat aman di meter. **[sintesis]**

Pengecualian hierarki boleh, tapi harus disengaja dan singkat: SFX mengambil
alih selama satu momen besar, lalu mengembalikan panggung ke dialog. SFX
yang dominan terus-menerus menghilangkan poin video — peringatan eksplisit
sumber.

## Kontras spektrum antar-bagian

Bagian-bagian video dibedakan bukan hanya oleh gambar, tapi oleh **profil
spektrum bunyinya**:

- Bagian tegang/menunggu: tipis, mids/highs, bass ditahan. Ketegangan terasa
  karena low end yang dijanjikan belum datang.
- Momen besar/kontak/reveal: low end masuk penuh. Impact terasa besar
  **karena** bagian sebelumnya menahan bass.
- Aftermath/penutup: kembali tipis, sisa bunyi berdering lalu hilang
  (ambience ring out).

Semua keras terus berarti tidak ada yang keras. Kontras adalah yang membuat
momen besar terasa besar, bukan level absolutnya. **[sintesis]** Rancang
profil spektrum per bagian sebelum memilih bunyi satu per satu:

```text
Bagian      Lows        Mids          Highs       Pemimpin
Pembuka     ditahan     ambience      detail      visual
Build-up    naik pelan  musik         riser       audio
Momen besar PENUH       impact        transient   SFX (singkat)
Aftermath   hilang      sisa dering   tipis       hening/VO
```

## Layering: menciptakan bunyi yang belum ada

Layering menggabungkan beberapa bunyi menjadi satu bunyi baru yang tidak
ada di dunia nyata — massa, tekstur, dan emosi yang tidak bisa diberikan
satu rekaman.

Aturan sumber yang menahan layering agar tidak jadi lumpur:

1. **Bunyi tunggal kadang cukup.** Layering adalah alat, bukan kewajiban.
   Satu bunyi yang tepat mengalahkan lima bunyi yang saling menutupi.
2. **Penonton mendengar stream, bukan tumpukan layer.** Mereka tidak
   mengagumi jumlah track; mereka merasakan satu aliran. Bila hasil akhir
   tidak terdengar lebih jelas/lebih berasa daripada versi tunggalnya,
   layer tambahan tidak bekerja.
3. **SFX jangan terlalu keras.** Kesalahan paling umum adalah SFX yang
   mengalahkan dialog dan musik. Aksen yang berteriak bukan aksen.
4. **High-end yang berlebihan mengganggu musik.** Detail tajam di highs
   (click menusuk, whoosh berdesis) cepat melelahkan dan bertabrakan dengan
   musik; kendalikan sebelum menaikkan level apa pun.

### Resep layering yang aman **[sintesis]**

Untuk satu bunyi majemuk, beri tiap layer satu tugas dan satu wilayah:

- **Badan (lows)** — massa dan bobot.
- **Karakter (mids)** — identitas bunyi: bahan, mekanisme, tekstur.
- **Detail (highs)** — transient dan kilau, dipakai hemat.
- **Ruang (reverb/ambience)** — ukuran tempat bunyi itu hidup.

Dua layer dengan tugas dan wilayah yang sama hampir selalu salah satu harus
pergi.

## Bunyi non-literal: emosi di atas realisme

Bunyi tidak wajib meniru sumber visualnya. **Non-literal sound** dipilih
karena rasanya, bukan karena kemiripannya: massa sebuah formasi/kerumunan/
mesin bisa diwakili rumble rendah yang tidak pernah ada di lokasi aslinya;
kecepatan bisa diwakili desis yang bukan bunyi benda itu.

Uji pemilihannya bukan "apakah bunyi ini akurat?" melainkan:

1. Apakah emosi/massa/kecepatan yang dirasakan penonton jadi benar?
2. Apakah bunyi ini tidak menarik perhatian ke dirinya sendiri sebagai
   "bunyi tempelan"?
3. Apakah tone-nya cocok — bunyi gaya trailer pada video yang intim dan
   tenang adalah tone yang salah walau bunyinya sendiri bagus (peringatan
   sumber soal bunyi trailerish).

Realisme yang salah rasa kalah dari non-literal yang tepat rasa.

## Muffle transient: melembutkan bunyi tajam

Momen link tutorial ini adalah pelajaran kecil yang dalam: click shutter
yang tajam di-EQ menjadi **muffled** — transient-nya dilembutkan — agar
terdaftar sebagai ketukan tanpa menusuk telinga.

Prinsip umumnya:

- Transient sangat tajam (click, snap, shutter, ketukan mekanis) mudah
  terasa seperti kesalahan/glitch, terutama di headphone dan di atas dialog.
- Melembutkan serangan bunyi (EQ menurunkan highs, atau attack yang lebih
  landai) mengubahnya dari "bunyi yang menuntut perhatian" menjadi "bunyi
  yang mendaftarkan peristiwa". **[sintesis]**
- Whoosh yang berdesis kasar juga kandidat muffle: geraknya tetap terbaca,
  desisnya berhenti mengganggu musik.

Aturan praktis: bunyi aksen kecil hampir selalu lebih baik sedikit lebih
lembut dan sedikit lebih pelan dari insting pertama editor. **[sintesis]**

## Timing mengikuti ritme terdengar, bukan frame kaku

Pelajaran kedua dari momen 12:57: click digeser **satu frame** dari posisi
cut visual agar ritme yang **terdengar** menjadi lurus. Mata tidak protes;
telinga yang menentukan.

Konsekuensinya:

1. **Sinkronisasi dinilai dengan telinga.** Bunyi yang secara teknis tepat di
   frame peristiwa bisa terasa terlambat/terlalu cepat karena serangan
   bunyinya sendiri lambat/tajam. Geser sampai terdengar benar.
2. **Ritme rangkaian bunyi lebih penting daripada ketepatan tiap bunyi.**
   Click berurutan, langkah, ketukan proses: yang dirasakan penonton adalah
   keteraturan jaraknya. Satu bunyi yang meleset satu frame dari pola
   membuat ritme pincang — dan penonton merasakannya walau tidak bisa
   menunjuk sebabnya.
3. **Bunyi boleh mendahului gambar.** Suara peristiwa berikutnya masuk
   sedikit sebelum cut (audio bridge) menarik penonton menyeberang; ini
   keputusan ritme, bukan kesalahan sinkron. **[sintesis]**

QC-nya: dengarkan tanpa melihat timeline. Bila ada bunyi yang terasa
"tersandung", geser dulu sebelum mengganti bunyinya.

## Variasi pitch dan daur ulang bunyi

Sumber memberi tiga teknik menghidupkan palet kecil:

- **Pitch variasi ±1 semitone** pada bunyi berulang (click, langkah, ketukan)
  agar pengulangan tidak terasa copy-paste mekanis. Kecil saja — variasi
  besar mengubah identitas bunyi.
- **Reversed impact menjadi riser.** Membalik bunyi hantaman menghasilkan
  build-up yang secara harmonis/tekstur masih keluarga dengan impact-nya,
  sehingga riser→impact terasa satu organisme.
- **Click dengan pitch naik berurutan menjadi riser.** Rangkaian ketukan
  kecil yang pitch-nya menanjak membangun antisipasi tanpa bunyi baru.

Ketiganya melayani prinsip yang sama: **palet kecil, diolah**, bukan palet
besar yang dipakai mentah.

## Ambience dan ring out

Contoh-contoh sumber (wind layer, door creak, ambience yang dibiarkan
berdering sesudah peristiwa) menunjuk satu kebiasaan: **ruang bunyi tidak
putus di cut**. Ambience yang berlanjut menyambungkan shot; ambience yang
berdering sesudah momen besar memberi aftermath waktu untuk terdaftar
sebelum video bergerak lagi.

Aturan pakai **[sintesis]**:

- Ambience dasar satu scene dijaga kontinu melewati cut di dalam scene itu.
- Sesudah impact/reveal besar, biarkan ekor bunyi (reverb, dering, ambience)
  selesai secara alami sebelum bunyi berikutnya menuntut perhatian.
- Perubahan ambience adalah penanda perubahan tempat/waktu yang lebih halus
  dan lebih murah daripada efek transisi visual.

## Workflow — ringkas

1. **Petakan attention box per bagian** — visual memimpin atau audio
   memimpin?
2. **Tetapkan hierarki** — dialog primer, musik sekunder, SFX aksen;
   tandai pengecualian yang disengaja.
3. **Rancang profil spektrum per bagian** — di mana bass ditahan, di mana
   low end dibayar penuh.
4. **Pilih bunyi per fungsi** (palet skill 12), layer hanya bila satu bunyi
   tidak cukup, beri tiap layer tugas+wilayah.
5. **Uji non-literal** — rasa benar? tidak menempel? tone cocok?
6. **Lembutkan transient** aksen kecil; kendalikan highs.
7. **Geser timing dengan telinga** — ritme terdengar mengalahkan frame kaku.
8. **Variasi pitch ±1 semitone** untuk pengulangan; daur ulang impact/click
   jadi riser bila cocok.

## QC wajib

1. **Audio-only test** — dengarkan tanpa gambar. Hierarki harus terdengar:
   kata jelas, musik mendukung, aksen menandai. Bila SFX yang paling
   diingat, hierarki terbalik.
2. **Attention test** — di bagian visual paling ramai, apakah audio sudah
   menipis? Di bagian visual paling diam, apakah audio mengisi dengan
   sengaja atau kosong karena lupa?
3. **Spektrum test** — momen terbesar harus terasa lebih besar dari
   sekitarnya karena kontras, bukan karena semua bagian keras.
4. **Headphone transient test** — click/snap/shutter tidak menusuk.
5. **Ritme test** — rangkaian bunyi berulang tidak ada yang tersandung satu
   frame.
6. **What-breaks test** — mute tiap layer besar bergantian. Layer yang
   ketiadaannya tidak mengubah rasa adalah layer yang dihapus.

## Anti-pattern

- SFX dominan sampai dialog/musik jadi latar bunyi efek.
- Semua bagian penuh lows+mids+highs sekaligus; tidak ada kontras.
- Layering demi jumlah track; hasil akhir lebih keruh dari bunyi tunggal.
- Bunyi literal yang akurat tapi salah emosi, atau bunyi trailerish di
  video bertone intim.
- Click tajam menusuk di atas dialog.
- Memaksa bunyi tepat di frame cut walau ritme terdengar pincang.
- Bunyi berulang identik persis sampai terasa copy-paste.

## Hubungan dengan skill sound lain

- Skill **12 (Tim Runia)** memberi palet fungsinya: whoosh/riser/impact/
  click. Skill ini mengatur campuran dan hierarki palet tersebut.
- Skill **13 (Balladarez)** **[hati-hati]** menambah harmoni: pad/riser
  tonal se-key musik.
- Skill **15 (Gaku Lange)** **[hati-hati]** menambah workflow produksi:
  radio edit, bus mixer, panning, speed/pitch.
- Skill **16 (Sauvage)** adalah pendekatan kreator dari materi publik lain,
  bukan isi videonya — jangan jadikan dasar aturan.

## Pendalaman operasional [sintesis]

Pengembangan operasional dari prinsip di atas, bukan isi tutorial. Angka
bertanda **[sumber]** sudah ada di badan skill; angka lain titik awal uji
[sintesis] untuk didengarkan, bukan gerbang.

### Langkah kerja per bagian video

1. **Nilai kepadatan visual bagian itu** (ramai/diam, cepat/lambat) dan
   putuskan siapa memimpin attention box: visual atau audio. Tulis
   keputusannya; bagian berikutnya boleh berganti pemimpin.
2. **Tetapkan hierarki**: dialog/VO primer, musik sekunder, SFX aksen.
   Tandai pengecualian yang disengaja (SFX mengambil alih sesaat) beserta
   titik kembalinya ke dialog.
3. **Rancang profil spektrum** (tabel lows/mids/highs di badan skill):
   di mana bass ditahan, di mana low end dibayar penuh, di mana ring out.
4. **Pilih bunyi per fungsi** dari palet skill 12. Mulai dari bunyi
   tunggal; layer hanya bila satu bunyi terbukti kurang (langkah 5).
5. **Layer dengan tugas+wilayah**: badan (lows), karakter (mids), detail
   (highs), ruang (reverb/ambience). Dua layer setugas-sewilayah: satu
   harus pergi sebelum lanjut.
6. **Uji non-literal** untuk bunyi yang tidak meniru sumber visualnya:
   rasa benar? tidak menempel? tone cocok? Satu "tidak" = ganti.
7. **Lembutkan transient** aksen kecil (muffle) dan kendalikan highs
   sebelum menaikkan level apa pun.
8. **Geser timing dengan telinga**: dengarkan tanpa melihat timeline;
   bunyi yang tersandung digeser (sering ±1 frame **[sumber: momen
   12:57]**) sebelum diganti bunyinya.
9. **Variasi pengulangan**: pitch ±1 semitone **[sumber]** untuk bunyi
   berulang; pertimbangkan daur ulang (reversed impact → riser, click
   menanjak → riser) sebelum menambah bunyi baru.
10. **QC enam tes** di bagian QC wajib; layer yang lolos what-breaks test
    (di-mute tidak mengubah rasa) dihapus permanen.

### Angka uji (titik awal [sintesis] kecuali ditandai)

| Parameter | Titik awal uji | Catatan |
|---|---|---|
| Layer per bunyi majemuk | 2–4 (badan/karakter/detail/ruang) | >4 hampir selalu ada dua layer setugas; buktikan sebaliknya dengan mute test |
| SFX aksen di bawah VO | ±12–20 dB di bawah puncak VO | Aksen yang berteriak bukan aksen; kata ditebak = gagal |
| Muffle click/shutter | Turunkan highs di atas ±6–10 kHz sampai tidak menusuk | Titik awal EQ, bukan resep; nilai di headphone |
| Geser timing ritme | ±1 frame **[sumber]**, ulangi dengar tiap geseran | Ritme terdengar mengalahkan frame kaku |
| Variasi pitch pengulangan | ±1 semitone **[sumber]** | Lebih besar mengubah identitas bunyi |
| Pengecualian hierarki (SFX memimpin) | Detik, bukan menit; satu momen besar | Sesudahnya panggung kembali ke dialog |
| Ring out sesudah momen besar | Biarkan ekor selesai alami, ±0,5–2 dtk | Memotong ekor = aftermath tidak terdaftar |

### Contoh sebelum–sesudah

Contoh 1 — attention box. Bagian montage cepat (cut tiap ±0,5 dtk) dengan
VO padat. Sebelum: musik penuh + whoosh tiap cut + click tiap label;
penonton kewalahan, kata hilang. Sesudah: musik ditipiskan, whoosh hanya
di perpindahan tempat, click dihapus (label sudah terbaca visual), VO
primer. Bagian berikutnya visual diam satu shot panjang: audio mengisi —
ambience bergerak, satu detail bunyi muncul, musik mengambil emosi.
Kepadatan berpindah tangan, kotak tidak pernah meluap.

Contoh 2 — muffle + timing (sejalan momen 12:57 sumber). Rangkaian lima
label muncul, click shutter tajam tepat di frame cut. Sebelum: click
menusuk di headphone, satu click terasa terlambat walau tepat frame.
Sesudah: highs click diturunkan sampai muffled, click yang tersandung
digeser 1 frame lebih awal; rangkaian terdengar lurus dan lembut, mata
tidak protes.

Contoh 3 — kontras spektrum. Sebelum: bass penuh sejak pembuka, impact
reveal tidak terasa lebih besar dari sekitarnya. Sesudah: build-up tipis
(mids/highs, bass ditahan), low end masuk penuh hanya di reveal, aftermath
kembali tipis dengan ring out. Impact yang sama kini terasa besar karena
kontras, bukan karena level dinaikkan.

### Decision tree menambah layer/bunyi

```text
Ruang perhatian apa yang kosong di momen ini?
├─ Tidak ada (visual+audio sudah penuh) ──► jangan tambah; tipiskan yang ada
└─ Ada ──► Bunyi tunggal yang tepat sudah mengisinya?
    ├─ Ya ──► pakai tunggal; layer tambahan harus membuktikan diri
    └─ Tidak ──► Kurangnya apa?
        ├─ Massa/bobot ──► layer badan (lows)
        ├─ Identitas/tekstur ──► layer karakter (mids) — cek tabrakan dialog
        ├─ Kilau/transient ──► layer detail (highs) — hemat, muffle bila menusuk
        └─ Ukuran ruang ──► reverb/ambience, bukan bunyi baru
    Lalu: mute layer baru itu. Rasa berubah?
        ├─ Ya ──► simpan
        └─ Tidak ──► hapus; ia hanya memakan spektrum
```

### Checklist pra-render

- [ ] Tiap bagian jelas pemimpin attention box-nya; tidak ada bagian
      visual+audio penuh terus-menerus tanpa keputusan.
- [ ] Hierarki terdengar: kata primer, musik sekunder, SFX aksen;
      pengecualian singkat dan disengaja.
- [ ] Profil spektrum dirancang: bass ditahan sebelum dibayar penuh.
- [ ] Tiap layer punya tugas+wilayah; tidak ada dua layer setugas.
- [ ] Bunyi non-literal lolos tiga uji (rasa, tidak menempel, tone).
- [ ] Transient aksen kecil tidak menusuk di headphone.
- [ ] Ritme rangkaian bunyi lurus di telinga, walau bergeser ±1 frame.
- [ ] Pengulangan bervariasi ±1 semitone, tidak copy-paste identik.
- [ ] Ambience kontinu melewati cut; ring out aftermath tidak terpotong.
- [ ] Audio-only test + what-breaks test lolos.

### Anti-pattern tambahan (gejala → sebab → perbaikan)

| Gejala | Sebab | Perbaikan |
|---|---|---|
| Penonton lelah di bagian ramai | Attention box meluap dua sisi | Tipiskan audio saat visual ramai; sebaliknya saat visual diam |
| Kata hilang walau meter aman | SFX/musik menumpuk di mids bersama dialog | Pindahkan aksen ke lows/highs atau turunkan; nilai dengan telinga |
| Impact besar terasa biasa | Bass penuh terus, tidak ada kontras | Tahan low end di build-up; bayar penuh hanya di momen besar |
| Bunyi majemuk keruh | Layer setugas-sewilayah bertumpuk | Strip-down: mute bergantian, hapus yang tidak mengubah rasa |
| Click terasa glitch | Transient terlalu tajam | Muffle (turunkan highs), turunkan level |
| Ritme pincang tak bisa ditunjuk | Satu bunyi meleset dari pola terdengar | Geser ±1 frame dengan telinga, bukan paksa tepat cut |
| Bunyi akurat tapi salah rasa | Literalisme mengalahkan emosi | Ganti non-literal yang tepat rasa dan tone |

### Latihan

1. **Attention box dua versi.** Ambil 30 detik visual ramai dan 30 detik
   visual diam dari materi yang sama. Versi A: audio penuh di keduanya.
   Versi B: audio tipis di ramai, mengisi di diam. Dengarkan berurutan;
   catat versi mana yang membuat kata dan momen terdaftar.
2. **Strip-down layer.** Ambil bunyi majemuk paling ramai di timeline.
   Mute layer satu per satu dari yang terakhir ditambah. Berhenti saat
   rasa berubah. Layer yang ter-mute tanpa perubahan dihapus permanen;
   catat berapa layer yang sebenarnya bekerja.
3. **Ritme click.** Buat rangkaian 6 click berjarak sama di atas label
   yang muncul tidak persis beraturan. Geser click sampai ritme terdengar
   lurus, lalu bandingkan posisi frame-nya dengan cut visual. Lolos bila
   telinga puas walau frame tidak persis.
