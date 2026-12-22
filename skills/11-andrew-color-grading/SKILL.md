---
name: 11-andrew-color-grading
description: Urutan keputusan color grading — color management dulu, tahan highlights, mute warna lingkungan, pop satu-dua warna, grain jauh dari mid-tone.
---

# 11 — Color Grading: Muted Semua, Pop Satu Warna (Andrew)

## Kartu skill

| | |
|---|---|
| Fungsi | Urutan keputusan grade: color management dulu, highlights ditahan, lingkungan di-mute, satu-dua warna di-pop, grain jauh dari mid-tone |
| Kapan pakai | Footage datar; semua warna berebut perhatian; LUT dipakai menambal cahaya/kontras yang belum beres |
| Use case | Iklan produk merah di pasar yang ramai: pasar di-mute, merah produk satu-satunya yang pop |
| Input | Footage yang cahaya/kontrasnya sudah dinilai, warna yang harus memimpin, layar tujuan |
| Output | Grade akhir: lingkungan muted, 1–2 hue memimpin, highlights terkendali, wajah/teks di mid-tone bersih dari grain |
| Skill terkait | 01 cahaya/kontras · 10 motion graphics |
| Status sumber | Baris 11 di [`../beegnyc-editing-taste/references/status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md) — satu-satunya sumber kebenaran status; skill ini tidak menyatakan status sendiri |

## Pengayaan lintas use case [sintesis; status sumber di registry LF]

Sumber pengayaan di bawah hanya dirujuk kodenya; tingkat dan izin
pakainya ada di registry
[`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md)
baris LF. Angka di bagian ini [usulan uji], bukan gerbang.

- **Sumber baru relevan:** LF-15 real vs dreamlike; LF-02 baseline/deviasi diterapkan ke warna.
- **Workflow tambahan:** Grade punya baseline dunia video; deviasi warna (memori, mimpi, masa lalu) dirancang sebagai register dreamlike yang konsisten dan kembali ke baseline. Pop warna adalah deviasi sengaja dari lingkungan muted.
- **Angka uji [usulan uji]:** Satu-dua hue pop per scene; register dreamlike dibedakan 2–3 parameter saja (mis. saturasi turun + highlight lembut) dan konsisten.
- **Anti-pattern tambahan:** Grade berubah antar-bab tanpa beat; semua warna pop; register memori sama persis dengan register nyata sampai penonton bingung waktu.
- **Contoh [ilustratif]:** Dokumenter: masa kini baseline bersih; arsip/memori dreamlike muted; kembali baseline saat akibat masa kini tampil.
- **Kaitan use case:** Case 02 iklan, 04 dokumenter, 06 montage, 17 mood, 13 seri.

## Sumber dan batas klaim

- Entri: Andrew color — kandidat *Cinematic Color Grading Made Simple*
  (**probable**, belum pasti ID ini adalah video tersebut)
- URL: https://www.youtube.com/watch?v=RNwucCAbc-Q&t=186s
- Momen yang ditunjuk link: 3:06 — **probable** berada di antara pembahasan
  contrast/color boost (2:58) dan warna muted dengan satu-dua warna pop
  (3:11) menurut breakdown transkrip kandidat.
- Contoh visual tercatat: halaman color DaVinci Resolve, contrast/color
  boost, grain; contoh hue pop adalah merah.
- Keputusan audio: tidak ada. Catatan samping sumber: sketch LUT
  over-promise (menjanjikan berlebihan).
- Tidak relevan: jualan LUT, white balance kamera, XML Premiere, sketch.

### Batas pemakaian skill ini

- **Boleh [hati-hati]**: urutan keputusan dan hubungan muted-versus-pop
  di bawah.
- **Tidak boleh**: menyalin angka slider sebagai resep; mengklaim judul/ID
  sudah pasti; mengutip kalimat Andrew.
- Penjelasan *kenapa* tiap langkah bekerja dan prosedur QC adalah
  **[opini editor]**.

## Urutan keputusan yang tercatat [hati-hati: breakdown probable]

1. **Color management disesuaikan dengan layar tujuan** sebelum menilai
   warna apa pun.
2. **One-click grade** sebagai titik mulai (bukan hasil akhir).
3. **Highlights −50** (ditahan/diturunkan).
4. **Gamma naik, lift turun** (tengah diangkat, hitam diperdalam).
5. **Color boost −2** (saturasi keseluruhan diturunkan sedikit).
6. **Hue vs Sat: pop satu warna** — satu hue dinaikkan saturasinya secara
   selektif sementara sisanya tetap muted.
7. **Grain dijauhkan dari mid-tone.**

Angka −50 dan −2 adalah nilai yang tercatat untuk footage contohnya.
Footage lain, kamera lain, dan ruang warna lain akan membutuhkan nilai
lain. Yang dipindahkan adalah **arah dan urutannya**, bukan angkanya.

## Kenapa urutan ini bekerja [opini editor]

- **Color management dulu:** menilai warna di ruang yang salah berarti
  semua keputusan sesudahnya mengoreksi kesalahan tampilan, bukan gambar.
  What-breaks: grade yang "pas" di monitor edit berubah di layar penonton.
- **Highlights ditahan:** area paling terang adalah yang pertama merebut
  mata dan yang pertama kehilangan detail. Menahannya memberi ruang bagi
  subjek dan teks untuk memimpin, dan mencegah langit/lampu putih meledak.
- **Gamma naik + lift turun:** kontras dibangun dari dua arah — tengah
  gambar (tempat wajah dan subjek berada) lebih terang dan terbaca, hitam
  tetap pekat sehingga gambar tidak terasa pudar. Ini kontras yang menjaga
  keterbacaan, bukan kontras yang menghancurkan bayangan.
- **Saturasi global turun, satu hue naik:** perhatian diarahkan oleh
  kelangkaan. Bila semua warna jenuh, tidak ada yang pop dan mata tidak
  diarahkan ke mana pun. Mute lingkungan dulu, lalu beri satu (maksimal
  dua) warna hak untuk menonjol — warna itu sebaiknya warna yang memang
  memimpin cerita: produk, pakaian subjek, tanda bahaya, elemen merek.
- **Grain jauh dari mid-tone:** mid-tone adalah tempat wajah, kulit, dan
  teks berada. Grain di sana merusak keterbacaan dan terasa sebagai kotoran
  di subjek; grain di bayangan/highlight memberi tekstur film tanpa
  mengganggu pusat perhatian.

Prinsip payungnya: **grade adalah flavor terakhir.** Cahaya dan kontras
yang benar di gambar asal mengalahkan grade apa pun; grade yang dipakai
untuk menyelamatkan gambar gelap/kontras rusak biasanya hanya memindahkan
masalahnya.

## Workflow — prosedur menerapkan [opini editor]

1. **Tetapkan layar tujuan** dan color management-nya. Semua penilaian
   sesudah ini mengacu ke sana.
2. **Samakan antar-shot dulu (shot matching)** sebelum look: shot-shot dalam
   satu scene harus terasa satu dunia. Look yang bagus di satu shot tetapi
   melompat antar-shot terasa sebagai kesalahan.
3. **Titik mulai netral:** koreksi dasar sampai gambar jujur (tidak terlalu
   gelap/terang, highlights tidak meledak). One-click/LUT boleh sebagai
   titik mulai; jangan berhenti di sana dan jangan percaya janji "satu klik
   jadi sinematik" — catatan sumber sendiri menyebutnya over-promise.
4. **Bentuk kontras:** tahan highlights, angkat tengah seperlunya, pekatkan
   hitam seperlunya. Cek wajah dan teks tetap terbaca di tiap langkah.
5. **Mute global:** turunkan saturasi keseluruhan sampai lingkungan tenang.
   Berhenti sebelum kulit terlihat mati — kulit adalah alarm saturasi
   paling sensitif. **[opini editor]**
6. **Pilih warna pop:** satu hue yang memimpin cerita. Naikkan selektif
   (Hue vs Sat atau padanannya). Periksa warna itu tidak ikut mengangkat
   benda lain yang tidak dimaksud (mis. pop merah ikut memerahkan kulit).
7. **Tekstur terakhir:** grain/tekstur sesudah warna selesai, dijauhkan dari
   mid-tone, dan konsisten antar-shot. Grain yang berubah-ubah antar-shot
   terasa sebagai noise, bukan gaya.
8. **Konsistensi look:** urutan dan rasa yang sama untuk seluruh video.
   Perubahan grade antar-bagian hanya bila perubahan rasa itu adalah beat
   cerita (mis. masa lalu vs masa kini) dan disengaja terlihat.

## Contoh penerapan [contoh buatan, bukan dari video]

- **Vlog kota:** bangunan dan jalan di-mute ke abu-abu hangat; jaket merah
  subjek satu-satunya warna pop. Mata mengikuti subjek di keramaian tanpa
  perlu zoom.
- **Produk:** latar dan meja netral muted; warna produk di-pop. Bila semua
  properti ikut jenuh, produk kehilangan keistimewaannya.
- **Dokumenter arsip + kini:** arsip lebih muted dan grain lebih terasa di
  bayangan; kini lebih bersih dengan satu warna pop yang sama sebagai
  benang penghubung.

## QC [opini editor]

1. **Squint test:** kecilkan mata/blur-kan pratinjau; elemen paling menonjol
   harus elemen yang memang memimpin cerita. Bila yang menonjol adalah
   langit atau papan iklan, pop-nya salah alamat.
2. **Kulit test:** wajah tidak oranye, tidak abu-abu mati, tidak ikut warna
   pop.
3. **Teks test:** teks/label di atas gambar tetap terbaca; highlights di
   belakang teks tidak meledak.
4. **Antar-shot test:** putar scene utuh; tidak ada lompatan terang/warna
   yang tidak disengaja.
5. **Layar lain test:** cek di ponsel dan di layar yang lebih gelap/terang
   dari monitor edit. Grade yang hanya bekerja di satu monitor belum selesai.
6. **Grain test:** pause di wajah; mid-tone bersih, tekstur terasa di
   bayangan/highlight.

## Anti-pattern

- Menyalin angka slider tutorial ke footage lain sebagai resep.
- Semua warna jenuh lalu berharap subjek menonjol sendiri.
- Pop warna yang tidak berhubungan dengan cerita hanya karena terlihat
  "sinematik".
- Grain merata termasuk di wajah dan teks.
- LUT satu klik sebagai hasil akhir; grade berbeda-beda tiap shot tanpa
  alasan beat.
- Menilai warna sebelum color management layar tujuan beres.

## Operasional: ukur, bandingkan, catat [opini editor]

Semua angka dan prosedur ukur di bagian ini **[opini editor]** untuk
menerapkan urutan keputusan di atas — bukan angka Andrew dan bukan
penguat status sumbernya yang tetap probable (lihat status di atas).
Angka slider sumber (−50, −2) tetap tidak boleh disalin; angka uji di
bawah adalah cara *memeriksa hasil*, bukan resep menggeser slider.

### Langkah kerja terukur

1. **Catat kondisi awal sebelum menyentuh apa pun:** layar tujuan, color
   management yang dipakai, kamera/ruang warna footage bila diketahui.
   Grade tanpa catatan kondisi awal tidak bisa diulang di shot lain.
2. **Shot matching dengan angka, bukan ingatan:** samakan dulu antar-shot
   satu scene memakai scope (waveform untuk terang, vectorscope untuk
   saturasi/hue) dan frame acuan yang dibekukan di samping. Mata
   beradaptasi dalam hitungan detik; scope dan frame acuan tidak.
3. **Ubah satu tahap, bandingkan A/B.** Tiap tahap urutan (highlights,
   gamma/lift, mute global, pop, grain) dinilai dengan toggle
   sebelum/sesudah pada frame yang sama, termasuk frame wajah dan frame
   teks bila ada. Tahap yang tidak bisa dijelaskan bedanya dalam satu
   kalimat kemungkinan tidak dibutuhkan shot itu.
4. **Pop diuji kebocorannya, bukan hanya keindahannya:** sesudah menaikkan
   hue pop, periksa benda lain sewarna hue itu (kulit untuk merah/oranye,
   langit untuk biru, dedaunan untuk hijau). Bocor = persempit rentang hue
   atau turunkan kenaikannya, bukan menerima "sekalian".
5. **Grain dinilai di pause wajah dan di putaran:** pause untuk memastikan
   mid-tone bersih, putar untuk memastikan grain tidak berdenyut/berubah
   antar-shot. Grain yang bagus di still bisa terasa noise saat bergerak.
6. **Catat resep per scene** (urutan tahap + arah dan besaran relatif,
   bukan hanya angka slider): inilah yang membuat look konsisten dan
   revisi bisa diulang. Angka slider tanpa konteks footage tidak berarti.

### Angka uji [opini editor — titik mulai pemeriksaan]

| Yang diperiksa | Titik mulai | Tanda bahaya |
|---|---|---|
| Highlights | detail area terang masih terbaca; tidak ada bidang putih rata besar yang tidak disengaja | langit/lampu/wajah meledak jadi putih polos |
| Hitam (lift) | pekat tapi detail bayangan penting masih ada | bayangan jadi lumpur hitam atau abu-abu pudar |
| Mute global | turunkan bertahap langkah kecil (mis. 2–5 poin slider perangkatmu per langkah), berhenti sebelum kulit mati | kulit abu-abu/oranye = sudah kelewatan |
| Pop satu hue | 1 hue utama, maksimal 2; naik bertahap dan cek bocor tiap langkah | warna pop ikut mengangkat kulit/benda tak dimaksud |
| Perbandingan saturasi | lingkungan jelas lebih tenang dari warna pop saat squint/blur | semua sama jenuh = tidak ada yang pop |
| Grain di mid-tone | wajah/teks bersih saat pause | tekstur terasa sebagai kotoran di subjek |
| Antar-shot satu scene | tidak ada lompatan terang/warna tak disengaja saat diputar utuh | look bagus per shot, melompat antar-shot |
| Layar lain | cek minimal 2 layar lain (ponsel + satu layar lebih gelap/terang) | hanya bekerja di monitor edit |
| Teks di atas gambar | terbaca di layar ponsel, highlights belakang teks tidak meledak | teks kalah oleh area terang di belakangnya |

Besaran langkah slider sengaja dinyatakan relatif terhadap perangkatmu:
skala slider berbeda antar-software dan antar-footage, jadi yang
dipindahkan adalah *bertahap kecil sambil memeriksa kulit dan bocor*,
bukan angka poinnya. Ini perpanjangan langsung dari larangan menyalin
−50/−2 di atas.

### Contoh sebelum–sesudah [contoh buatan, bukan dari video]

**Contoh 1 — Vlog kota, jaket merah subjek.**

- *Sebelum:* saturasi global tinggi; papan iklan, taksi, dan jaket merah
  subjek sama-sama berteriak. Squint test: yang paling menonjol papan
  iklan di latar, bukan subjek. Kulit subjek ikut kemerahan.
- *Sesudah mengikuti urutan:* color management layar tujuan ditetapkan;
  highlights papan iklan ditahan; tengah diangkat, hitam dipekatkan;
  saturasi global diturunkan bertahap sampai jalan/bangunan tenang tetapi
  kulit masih hidup; hue merah di-pop selektif dengan rentang dipersempit
  sesudah cek bocor menunjukkan kulit ikut naik pada percobaan pertama.
  Squint test sekarang: jaket merah satu-satunya yang menonjol.
- Yang bekerja adalah kelangkaan: merah pop karena yang lain muted,
  bukan karena merahnya dibuat ekstrem.

**Contoh 2 — Produk di meja, latar ramai.**

- *Sebelum:* LUT satu klik dipasang sebagai hasil akhir; warna produk
  bergeser dari warna aslinya, properti latar ikut jenuh, grain merata
  termasuk di label produk sehingga teks kecil bertekstur kotor.
- *Sesudah:* LUT hanya titik mulai; koreksi dasar sampai warna produk
  jujur; lingkungan di-mute; warna produk di-pop; grain dipindah dari
  mid-tone sehingga label bersih dan tekstur terasa di bayangan meja.
  Cek ponsel: label terbaca, produk tetap yang paling menonjol.
- Pelajaran: "sinematik" yang mengorbankan warna asli produk dan
  keterbacaan label adalah grade yang melawan cerita.

### Decision tree [opini editor]

```text
Mulai grade satu scene:
├─ Color management layar tujuan belum beres → bereskan dulu.
│  Menilai warna sebelum ini = mengoreksi kesalahan tampilan.
├─ Antar-shot belum satu dunia → shot matching dulu, look belakangan.
├─ Highlights meledak / hitam pudar → bentuk kontras (tahan highlights,
│  angkat tengah, pekatkan hitam), cek wajah & teks tiap langkah.
├─ Semua warna berebut → mute global bertahap; kulit jadi alarm berhenti.
│  └─ Kulit mati sebelum lingkungan tenang → masalahnya cahaya/footage,
│     bukan saturasi; jangan paksa dengan grade.
├─ Subjek belum menonjol → pop 1 hue yang memimpin cerita.
│  └─ Pop bocor ke kulit/benda lain → persempit rentang hue / turunkan.
└─ Warna selesai → grain terakhir, jauh dari mid-tone, konsisten
   antar-shot → cek 2 layar lain sebelum disebut selesai.
```

### Checklist [opini editor]

- [ ] Layar tujuan + color management tercatat sebelum menilai warna.
- [ ] Shot matching antar-shot beres sebelum look.
- [ ] Highlights ditahan, tengah terbaca, hitam pekat tanpa lumpur.
- [ ] Mute global bertahap; kulit tidak mati, tidak oranye.
- [ ] Pop 1 hue (maks 2) yang memimpin cerita; cek bocor lulus.
- [ ] Squint test: yang menonjol = yang memimpin cerita.
- [ ] Grain jauh dari mid-tone; wajah/teks bersih saat pause, tidak
      berdenyut saat diputar.
- [ ] Antar-shot diputar utuh tanpa lompatan tak disengaja.
- [ ] Dicek di ponsel + satu layar lain; teks tetap terbaca.
- [ ] Resep per scene tercatat sebagai urutan + arah relatif, bukan
      hanya angka slider.

### Anti-pattern operasional tambahan [opini editor]

- Menilai grade hanya dari satu frame hero; scene dinilai dari putaran
  utuh dan frame terburuknya (wajah, teks, highlights).
- Menaikkan pop terus karena di monitor edit "kurang terasa", tanpa cek
  layar lain — layar penonton biasanya lebih jenuh/terang.
- Memakai scope sebagai pengganti mata (angka rapi, gambar mati) atau
  mata sebagai pengganti scope (adaptasi menipu) — keduanya dipakai
  bergantian.
- Mengubah urutan tahap diam-diam (grain dulu, pop sebelum mute) lalu
  bingung kenapa hasilnya tidak bisa diulang antar-shot.
- Menyebut angka hasil kalibrasi proyek sendiri sebagai "angka Andrew"
  saat membagikannya — status sumbernya probable dan angkanya tidak
  diwariskan.

### Latihan [opini editor]

1. **Satu scene, tiga versi.** Ambil satu scene pendek. Versi A: semua
   jenuh. Versi B: mute global saja. Versi C: mute + pop satu hue.
   Squint test ketiganya dan tulis elemen paling menonjol tiap versi.
   Lulus bila di versi C yang menonjol adalah elemen cerita, dan kamu
   bisa menjelaskan kenapa B terasa datar dibanding C.
2. **Pop yang bocor.** Sengaja pop merah sampai kulit ikut kemerahan,
   lalu perbaiki hanya dengan mempersempit rentang hue (bukan menurunkan
   semuanya). Lulus bila jaket/benda merah tetap pop dan kulit kembali
   wajar — itu keterampilan seleksi hue yang sebenarnya.
3. **Grain dua tempat.** Buat versi grain merata dan versi grain jauh
   dari mid-tone pada frame wajah yang sama. Pause dan putar keduanya.
   Lulus bila kamu bisa menunjuk perbedaan di wajah/teks dan memilih
   versi kedua dengan alasan keterbacaan, bukan selera.

## Yang wajib dicek live sebelum skill ini diperkuat

- Apakah ID `RNwucCAbc-Q` benar *Cinematic Color Grading Made Simple* dan
  siapa kreatornya.
- Isi sekitar 3:06 langsung dari video; apakah urutan dan angka di atas
  persis seperti breakdown-nya.
- Konteks footage contohnya (kamera/ruang warna), supaya arah keputusan
  bisa dinilai tanpa menebak kondisi awalnya.

Sampai cek itu dilakukan, perlakukan skill ini sebagai pendukung
berlabel probable: urutan keputusannya boleh dipakai hati-hati, angkanya
tidak boleh diwariskan.
