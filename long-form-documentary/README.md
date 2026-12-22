# Long-form documentary — add-on pengayaan

Add-on di root repo, sejajar `skills/`, `tree-case-model-video/`, dan
`templates/`. Isinya sintesis riset long-form (YouTube, artikel primer,
X/mirror) untuk video dokumenter/explainer panjang, termasuk yang memakai
peta. Add-on ini **tidak menyatakan status sumber sendiri**: status tiap
sumber pengayaan hanya ada di registry tunggal
[`status-sumber.md`](../skills/beegnyc-editing-taste/references/status-sumber.md)
baris `LF-01`…`LF-24`. Tabel di bawah hanya menunjuk barisnya; bila ada
perbedaan, registry yang menang.

## Fungsi dan use case

- **Fungsi:** memberi workflow utuh untuk video >10 menit multi-bab —
  radio cut → beat map → kurva pace → sound spotting → QC — supaya
  perhatian ditahan oleh pertanyaan dan informasi baru, bukan oleh
  kecepatan cut.
- **Use case:** dokumenter sejarah/biografi/investigasi/alam, explainer
  panjang ber-VO, video peta/kronologi panjang, seri multi-episode.
  Pasangan case-nya: [case 04](../tree-case-model-video/cases/04-dokumenter-long-form.md)
  dan [case 05](../tree-case-model-video/cases/05-map-timeline-long-form.md).
- **Bukan untuk:** launch/demo pendek, short vertical, iklan. Struktur
  launch yang dipindahkan mentah ke long-form adalah anti-pattern utama
  add-on ini (lihat bagian anti-pattern transfer).
- **Output:** radio cut terkunci, beat map per bab, kurva pace terukur,
  spotting sheet bunyi, log QC. Template isian ada di
  [`worksheet.md`](worksheet.md).

## Prinsip inti [sintesis dari sumber LF, status di registry]

1. **Pacing = laju informasi baru, bukan laju cut** [LF-08, hipotesis
   kerja]. Cut cepat tanpa info baru tetap terasa lambat; hold panjang
   dengan frame yang berubah bisa terasa cepat.
2. **Emosi butuh waktu.** Sesudah beat besar, beri hold agar rasa
   mendarat sebelum informasi berikutnya masuk [LF-01].
3. **Baseline dulu, deviasi sengaja.** Ukur ASL (average shot length)
   baseline videomu/referensimu; perlambatan/percepatan hanya bermakna
   sebagai deviasi dari baseline itu. Hold panjang sah bila di dalam
   frame ada yang berubah [LF-02].
4. **Phrasing, bukan metronom.** Timing/pacing/trajectory: kelompokkan
   cut seperti frasa kalimat — ada aksen, ada napas — bukan jarak rata
   [LF-03].
5. **Radio cut memimpin.** Cerita harus terdengar utuh tanpa gambar
   sebelum gambar dipoles; musik dipilih/dibangun sejak hari pertama
   sebagai variasi tema, bukan tempelan akhir [LF-10, LF-11].
6. **Narasi haiku.** Sedikit kata, tiap kata bekerja; gambar adalah
   tempat cerita tinggal, audio yang bercerita [LF-11].
7. **Peaks dan valleys dirancang.** Cliffhanger/pertanyaan bab dikunci
   sejak awal struktur, bukan ditemukan di akhir edit [LF-12].
8. **Prioritas cut berurutan:** emosi > cerita > ritme > eye-trace >
   kontinuitas ruang/waktu. Bobot persen versi aslinya retoris, bukan
   hasil ukur — pakai urutannya, jangan kutip angkanya sebagai data
   [LF-14].
9. **Bunyi berlapis urut:** score → ambience/foley → bunyi kreatif;
   hening adalah lapisan yang dirancang, bukan kekosongan [LF-04,
   LF-15]. Riset bunyi dimulai sejak awal produksi [LF-16], dan
   spotting sheet diuji juga tanpa musik agar musik tidak menambal
   struktur yang lemah [LF-17].
10. **Peta melayani pertanyaan.** Satu peta satu pertanyaan; label yang
    tampil = label yang diucapkan; zoom bertahap lalu kembali wide
    [LF-19, hipotesis vendor]. Peta tidak bisa membawa 10 menit
    sendirian — toggle peta ↔ darat/manusia [LF-24]. Satu kalimat VO =
    satu gerakan kamera, label terpin pada tempatnya [LF-05]. Garis di
    peta dihidupkan oleh manusia di kedua ujungnya [LF-18].

## Tabel sumber pengayaan (status hanya di registry)

URL di tabel ini adalah URL dari riset pengayaan, belum dicek ulang oleh
penyusun add-on; yang tidak terverifikasi sengaja tidak ditulis.

| Kode | Sumber | Yang diambil | Status bukti |
|---|---|---|---|
| LF-01 | Every Frame a Painting, "How an Editor Thinks and Feels" — https://www.youtube.com/embed/3Q3eITC01Fg?showinfo=0 | Emosi butuh hold sesudah beat besar | Lihat registry LF-01 |
| LF-02 | StudioBinder, pacing — https://www.youtube.com/watch?v=a9reuDw4cnU | Baseline ASL, deviasi sengaja, hold sah bila frame berubah | Lihat registry LF-02 |
| LF-03 | This Guy Edits — https://www.youtube.com/watch?v=jvCPTeW3U0M | Timing/pacing/trajectory, phrasing (atribusi Pearlman via ringkasan riset) | Lihat registry LF-03 |
| LF-04 | Film Editing Pro, sound — https://www.youtube.com/watch?v=Wcxw3BPSt3A | Urutan score → ambience/foley → kreatif | Lihat registry LF-04 |
| LF-05 | Johnny Harris, maps — https://www.youtube.com/watch?v=GsojLuJpe_0 | Satu kalimat satu gerakan kamera, label terpin | Lihat registry LF-05 |
| LF-06 | Epic History (kompilasi), Kings and Generals, Historia Civilis, Fall of Civilizations | Format long-form sejarah sebagai bukti format saja; URL spesifik sebagian tidak terverifikasi, tidak dikarang di sini | Lihat registry LF-06 |
| LF-07 | Kevin Tabares, edit dokumenter YouTube — https://umbrellacreators.com/blog/how-to-edit-documentary-youtube-videos | Ukur referensi frame-by-frame, pace sebagai kurva, gambar per baris VO | Lihat registry LF-07 |
| LF-08 | Mario Joos, retention (tanpa URL terverifikasi di riset ini) | Pacing = laju info baru | Lihat registry LF-08 |
| LF-09 | Scenopia, Orient/Prove/Move (tanpa URL terverifikasi di riset ini) | Tiga fungsi segmen: orientasi, bukti, gerak | Lihat registry LF-09 |
| LF-10 | Ken Burns, editor Craig Mellish — https://www.provideocoalition.com/art-cut-ken-burns-doc-editor-craig-mellish-ace/ | Radio cut, musik hari pertama variasi tema, breath, equivalents, reel 20–25 mnt | Lihat registry LF-10 |
| LF-11 | FRONTLINE, Steve Audette — https://www.provideocoalition.com/art-of-the-cut-with-steve-audette-of-frontline/amp/ | Haiku narration, orientasi cepat, audio cerita gambar bed | Lihat registry LF-11 |
| LF-12 | Chimp Crazy, editing — https://nofilmschool.com/chimp-crazy-editing | Cliffhanger dikunci awal, peaks/valleys | Lihat registry LF-12 |
| LF-13 | No Film School, pacing (tanpa URL spesifik terverifikasi di riset ini) | Variasi pace harus beralasan | Lihat registry LF-13 |
| LF-14 | Walter Murch, Rule of Six — https://blogs.ischool.berkeley.edu/i290-viznarr-s12/the-rule-of-six-walter-murch | Urutan prioritas cut; bobot retoris bukan empiris | Lihat registry LF-14 |
| LF-15 | Gibney/Volante, sound (ringkasan riset, tanpa URL spesifik) | Silence dirancang; real vs dreamlike | Lihat registry LF-15 |
| LF-16 | Albrechtsen, sonic research (ringkasan riset) | Riset bunyi sejak awal | Lihat registry LF-16 |
| LF-17 | Barrett-Garnier, spotting sheet (ringkasan riset) | Spotting sheet; uji tanpa musik | Lihat registry LF-17 |
| LF-18 | Nieman Lab, Vox Borders — https://www.niemanlab.org/2018/08/explanatory-video-engagement-how-voxs-borders-series-is-humanizing-the-map-and-building-local-source-networks/ | Humanize lines: garis peta + manusia | Lihat registry LF-18 |
| LF-19 | openCanviz, map (vendor) | Satu peta satu pertanyaan, label = yang diucapkan, zoom bertahap kembali wide | Lihat registry LF-19 |
| LF-20 | SEO retention: stacked loops/rehook | Hipotesis, bukan bukti | Lihat registry LF-20 |
| LF-21 | X: beegnyc, bookmark >> like (snippet/mirror saja) | Sinyal simpan-untuk-nanti, bukan angka engagement | Lihat registry LF-21 |
| LF-22 | Lad, agentic editing — https://en.rattibha.com/thread/2115450836398882941 | Catatan → aturan angka; angka konteks iklan, jangan impor mentah | Lihat registry LF-22 |
| LF-23 | Red5, motif | Sudah sumber 19 di registry; tidak diduplikasi | Lihat registry 19 |
| LF-24 | Sam Ellis, produser seri peta Vox (Storybench; URL tidak ditulis ulang di repo ini) | Tidak bisa 10 mnt peta saja; toggle peta ↔ darat | Lihat registry LF-24 |

## Workflow: radio cut → beat map → kurva pace → sound spotting → QC

### 1. Radio cut (audio dulu)

1. Susun VO/wawancara/ambience jadi cerita yang terdengar utuh tanpa
   gambar [LF-10, LF-11]. Tandai breath: jeda napas sesudah beat besar
   tidak dipotong demi durasi [LF-01, LF-10].
2. Musik masuk sejak tahap ini sebagai variasi tema per bab, bukan satu
   track utuh ditempel di akhir [LF-10].
3. Kerja per reel/bab ±20–25 menit adalah praktik yang dilaporkan
   editor dokumenter panjang [LF-10]; untuk video 10–30 menit, satu
   bab = satu reel kerja.
4. Gerbang: dengarkan tanpa layar. Bab yang tidak mengubah pertanyaan
   penonton digabung/dipotong di sini, bukan ditambal gambar.

### 2. Beat map

1. Tiap bab: satu pertanyaan, satu cliffhanger/penutup yang dikunci
   sebelum edit rinci [LF-12], peaks dan valleys digambar sebagai
   kurva kasar dulu.
2. Tiap segmen diberi fungsi Orient / Prove / Move [LF-09, hipotesis]:
   orientasi (di mana/kapan/siapa), bukti (arsip/data/wawancara),
   gerak (keputusan/perubahan). Segmen tanpa fungsi = kandidat potong.
3. Gambar dipilih per baris VO: tiap baris punya gambar yang
   membuktikan atau menghidupkan baris itu, bukan stok pengisi [LF-07].
   Bila tidak ada gambar persis, pakai equivalents — gambar setara rasa/
   fungsi [LF-10] — dan catat sebagai equivalents, bukan bukti.
4. Segmen peta: satu peta satu pertanyaan, label tampil = label
   diucapkan, zoom bertahap lalu kembali wide [LF-19]; selingi darat/
   manusia sebelum peta terasa datar [LF-24, LF-18].

### 3. Kurva pace

1. Ukur ASL baseline per bab dari assembly kasar; gambar kurva pace
   (ASL dan info-baru-per-menit) sepanjang video [LF-02, LF-07].
2. Deviasi harus sengaja dan beralasan: percepatan menuju peak,
   perlambatan/hold sesudah beat besar [LF-01, LF-13]. Variasi tanpa
   alasan = datar yang menyamar.
3. Kelompokkan cut sebagai phrasing: aksen dan napas, bukan metronom
   [LF-03]. Titik cut ragu ditimbang urutan Murch [LF-14].
4. Audit bocor: rentang tanpa informasi baru adalah bocor walau cut-nya
   cepat [LF-08]. Perbaikan pertama selalu tambah info/pertanyaan,
   bukan tambah cut.

### 4. Sound spotting

1. Buat spotting sheet per bab sebelum mix: score, ambience/foley,
   bunyi kreatif, hening yang dirancang [LF-04, LF-15, LF-17].
2. Riset bunyi khas dunia video dimulai sejak pra-produksi, bukan saat
   mix [LF-16].
3. Uji satu bab tanpa musik: bila struktur runtuh, perbaiki struktur,
   jangan naikkan musik [LF-17].
4. Bedakan register bunyi real (dokumenter) vs dreamlike (memori/
   rekonstruksi) dan konsisten memakainya [LF-15].

### 5. QC

1. Pass audio-only utuh; pass bisu utuh; pass layar kecil untuk label.
2. Freeze-frame segmen peta/grafik: hierarki terbaca, satu pertanyaan
   terjawab [LF-19].
3. Cek kurva pace final vs rencana; deviasi tak beralasan diperbaiki
   atau dicatat sebagai [opini editor] di decision log.
4. Cek fakta/izin arsip terpisah dari taste — add-on ini tidak menjamin
   ketepatan data.

## Decision tree

```text
Video >10 mnt multi-bab?
├─ Tidak → pakai case pendek (01/02/03/11), jangan pakai add-on ini utuh.
└─ Ya → Radio cut terdengar utuh tanpa gambar?
        ├─ Tidak → perbaiki urutan/pertanyaan bab dulu; gambar belum.
        └─ Ya → Tiap bab satu pertanyaan + penutup terkunci?
                ├─ Tidak → kunci cliffhanger/pertanyaan bab [LF-12].
                └─ Ya → Tengah terasa bocor?
                        ├─ Info baru berhenti → tambah bukti/pertanyaan,
                        │  bukan tambah cut [LF-08].
                        ├─ Pace datar → deviasi ASL sengaja + phrasing
                        │  [LF-02, LF-03].
                        ├─ Emosi tidak mendarat → hold sesudah beat
                        │  besar, potong kata [LF-01, LF-11].
                        └─ Peta datar → toggle darat/manusia, satu
                           pertanyaan per peta [LF-24, LF-19].
```

## Angka uji [semua usulan uji, bukan gerbang]

| Angka | Nilai uji | Asal |
|---|---|---|
| Reel kerja | 20–25 mnt per reel/bab | Praktik dilaporkan [LF-10]; bukan hukum durasi |
| Bab | 5–12 mnt, satu pertanyaan | [usulan uji] selaras case 04 |
| Hold sesudah beat besar | 2–4 dtk sebelum info baru | Angka editor [usulan uji]; prinsip dari [LF-01] |
| ASL baseline | Ukur dari referensi/assembly sendiri; deviasi ±30% dari baseline harus beralasan tertulis | Angka editor [usulan uji]; prinsip dari [LF-02] |
| Info baru | ≥1 fakta/pertanyaan/keputusan baru per 30–60 dtk di bab padat | Angka editor [usulan uji]; prinsip dari [LF-08] |
| Label peta | Ditahan N kata/3 + 1 dtk | [usulan uji] selaras case 05 |
| Peta tanpa toggle | Uji batas 60–90 dtk peta terus-menerus | Angka editor [usulan uji]; prinsip dari [LF-24] |
| Uji tanpa musik | 1 bab penuh | [usulan uji]; prinsip dari [LF-17] |

Angka dari konteks iklan (mis. gap 0,45 dtk pada catatan agentic
editing [LF-22]) **tidak** diimpor ke long-form; yang diambil hanya
metodenya: catatan keputusan diubah jadi aturan angka yang diuji di
konteks sendiri.

## Anti-pattern transfer launch → long-form

- Hook curve launch (drop→reveal→name→pain→demo→proof→CTA→payoff,
  skill 17) dijadikan kerangka seluruh film. Boleh dipinjam untuk cold
  open pendek saja.
- Mengira cut cepat = retensi; rentang cepat tanpa info baru tetap
  bocor [LF-08].
- Stacked loops/rehook mekanis tiap sekian detik tanpa pertanyaan nyata
  [LF-20, hipotesis SEO, bukan bukti].
- Whoosh/impact di tiap gerak kamera peta; bunyi kreatif sebelum
  ambience/foley beres [LF-04].
- Satu track musik utuh menutupi semua bab; tidak ada variasi tema,
  tidak ada hening yang dirancang [LF-10, LF-15].
- Peta tampil 10 menit tanpa manusia/darat [LF-24]; label tampil yang
  tidak pernah diucapkan; zoom saat penonton harus membaca [LF-19].
- Mengimpor angka iklan/short mentah (gap, ASL, hook detik) ke
  dokumenter tanpa uji konteks [LF-22].
- Narasi menjelaskan semua yang sudah terlihat gambar; kebalikan haiku
  narration [LF-11].

## Contoh timeline long-form [contoh buatan]

Dokumenter 24 menit: "Kota pelabuhan yang berubah karena kanal baru".

| Waktu | Bab/beat | Pace | Bunyi |
|---|---|---|---|
| 0:00–0:40 | Cold open: dermaga kosong hari ini, satu pertanyaan | Hold panjang, frame berubah (kapal jauh lewat) | Ambience pelabuhan, tanpa musik |
| 0:40–3:30 | Orient: kota sebelum kanal (peta satu pertanyaan: kenapa kapal berhenti datang?) | ASL baseline, zoom bertahap lalu wide | Tema musik masuk tipis |
| 3:30–8:00 | Prove: arsip + wawancara nelayan tua | Phrasing: padat arsip, napas wawancara | Foley dermaga, musik variasi tema |
| 8:00–8:20 | Beat besar: keputusan membangun kanal; hold | Hold 3 dtk | Hening dirancang, lalu satu bunyi kreatif |
| 8:20–14:00 | Move: pembangunan, toggle peta ↔ darat | Percepatan menuju peak | Score naik, ambience konstruksi |
| 14:00–19:00 | Komplikasi: kanal sepi, kota lain menang | Perlambatan sengaja | Musik menipis, register dreamlike untuk memori |
| 19:00–23:00 | Akibat: kota berubah fungsi, motif dermaga kembali | Baseline kembali | Variasi tema penutup |
| 23:00–24:00 | Penutup napas: pertanyaan awal dijawab gambar | Hold akhir | Ambience saja, musik keluar |

## Checklist

- [ ] Radio cut lulus dengar tanpa layar
- [ ] Tiap bab satu pertanyaan + penutup terkunci sejak struktur
- [ ] Beat map berlabel Orient/Prove/Move; segmen tanpa fungsi dipotong
- [ ] Gambar per baris VO; equivalents dicatat sebagai equivalents
- [ ] Kurva pace digambar; deviasi ASL beralasan tertulis
- [ ] Hold sesudah tiap beat besar; breath tidak dipotong demi durasi
- [ ] Spotting sheet per bab; satu bab lulus uji tanpa musik
- [ ] Hening dirancang, bukan sisa
- [ ] Peta: satu pertanyaan, label = yang diucapkan, toggle darat/manusia
- [ ] QC audio-only, bisu, layar kecil, freeze-frame
- [ ] Fakta/izin arsip dicek terpisah; decision log bab besar terisi

## Latihan ukur referensi

1. Pilih satu video long-form referensi yang kamu kagumi. Jangan
   menebak ritmenya — ukur frame-by-frame [LF-07]: catat tiap cut,
   hitung ASL per bab, tandai hold terpanjang dan apa yang berubah di
   frame selama hold itu.
2. Gambar kurva pace referensi itu (ASL + info-baru-per-menit), lalu
   gambar kurva assembly kasarmu di sumbu yang sama. Perbedaan terbesar
   adalah hipotesis perbaikan pertamamu.
3. Untuk 10 baris VO referensi, tulis gambar yang menjawab tiap baris.
   Bila gambar hanya mengulang kata, catat sebagai pengulangan; bila
   menambah bukti/rasa, catat caranya.
4. Ulangi untuk referensi kedua dari format berbeda (mis. satu
   dokumenter wawancara, satu video peta). Aturan yang muncul di
   keduanya baru layak jadi aturanmu; sisanya [opini editor].
   Isian pengukuran ada di [`worksheet.md`](worksheet.md).

## Batas bukti

Riset pengayaan ini campuran beberapa jenis sumber; tingkat tiap sumber
dan izin pakainya hanya di registry baris LF — add-on ini tidak
menyatakan tingkat sumber. Angka views yang disebut riset tidak dikutip
ulang sebagai bukti kualitas; URL yang tidak terverifikasi tidak
dikarang, dan URL yang tertulis adalah URL dari riset, belum dicek ulang
oleh penyusun add-on.
