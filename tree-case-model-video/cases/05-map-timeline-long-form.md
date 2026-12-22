# Case 5 — Map / timeline long-form (peta, rute, kronologi)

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

---

## Pendalaman case 5

### Varian / sub-case
Peta sejarah; rute perjalanan; kronologi perang; perubahan wilayah; timeline teknologi; peta data geografis.

### Beat map contoh
Orientasi wilayah → keadaan awal → pemicu → gerak/rute → titik balik → akibat wilayah → keadaan akhir hold.

### Decision tree mini
Label belum terbaca? tahan kamera. Warna entitas berubah makna? kunci token. Data belum pasti? tandai skematik/hedge, jangan animasikan sebagai fakta.

### Angka uji
Satu perubahan=1 beat; label N kata/3 + 1 dtk; whoosh hanya gerak besar; freeze hierarki terbaca [usulan uji].

### Anti-pattern khusus
Zoom saat membaca; legenda berubah; panah dekoratif; batas wilayah karangan; semua label sama penting.

### Checklist produksi
- [ ] Token desain
- [ ] storyboard per beat
- [ ] daftar fakta dicek
- [ ] freeze-frame
- [ ] small-screen label
- [ ] mute sebab-akibat.

### Latihan / uji
Ambil satu segmen peta, bekukan 5 frame, uji orang baru bisa menyebut siapa/where/what changed.

### Overlay kombinasi
Case ini adalah case utama bila pembawa informasinya paling dominan. Bila
case lain juga cocok, ambil dari case kedua hanya catatan tempo/audio dan
risikonya; jangan menggabungkan dua struktur beat sekaligus. Catat pilihan
utama, overlay, dan alasan what-breaks di
[`templates/decision-log.md`](../../templates/decision-log.md).

## Pengayaan case [sintesis; status sumber di registry LF]

Sumber hanya dirujuk kodenya; tingkat/izin pakai di registry
[`status-sumber.md`](../../skills/beegnyc-editing-taste/references/status-sumber.md)
baris LF. Angka [usulan uji], bukan gerbang.

- **Sumber baru relevan:** LF-05 satu kalimat satu gerakan; LF-19 satu peta satu pertanyaan (hipotesis); LF-24 toggle darat; LF-18 humanize lines; LF-06 format teramati saja.
- **Workflow tambahan:** Workflow peta ada di bagian "Long-form map di dalam case ini" di bawah; workflow dokumenter umum overlay dari [case 04](04-dokumenter-long-form.md).
- **Angka uji [usulan uji]:** Label N kata/3 + 1 dtk; uji batas peta terus 60–90 dtk; satu perubahan peta satu beat.
- **Anti-pattern tambahan:** Peta 10 menit tanpa manusia; label tak diucapkan; zoom saat membaca; format channel besar ditiru tanpa mengukur pace-nya.
- **Contoh [ilustratif]:** Orient wilayah wide → zoom bertahap ke rute → darat: manusia di pelabuhan → kembali wide akibat wilayah.
- **Kaitan skill:** Skill 10, 14, 15, 11, 02 + workflow long-form case ini/04.

---

## Long-form map di dalam case ini

Bagian ini rumah workflow long-form untuk **model peta/kronologi**.
Workflow dokumenter umum (radio cut, beat map, kurva pace, spotting)
ada di [case 04](04-dokumenter-long-form.md) dan dipakai sebagai overlay
bila video peta juga multi-bab; aturan khusus peta di sini menang untuk
segmen peta. Isian: [`../worksheet-long-form.md`](../worksheet-long-form.md).
Status LF hanya registry.

### Prinsip peta [sintesis sumber LF]

- **Satu peta satu pertanyaan; label tampil = label diucapkan; zoom
  bertahap lalu kembali wide** [LF-19, hipotesis vendor].
- **Peta tidak membawa 10 menit sendirian:** toggle peta ↔ darat/manusia
  [LF-24].
- **Satu kalimat VO = satu gerakan kamera; label terpin** [LF-05].
- **Garis dihidupkan manusia di kedua ujungnya** [LF-18].
- Format channel sejarah besar hanya bukti format, bukan aturan/angka
  [LF-06]; ukur pace referensi sendiri [LF-07, case 14].

### Workflow segmen peta

1. Tulis pertanyaan segmen sebelum menggambar peta; satu perubahan
   wilayah/rute = satu beat.
2. Orient wide → zoom bertahap ke rute/wilayah → tahan label terbaca →
   toggle darat/manusia di ujung garis → kembali wide untuk akibat.
3. Label hanya yang diucapkan VO; label ditahan N kata/3 + 1 dtk
   [usulan uji]; jangan zoom saat penonton membaca.
4. Whoosh hanya gerak besar; hening sebelum titik balik; musik menipis
   di kalimat padat nama/tanggal (overlay case 04 untuk spotting).
5. QC freeze-frame hierarki, layar kecil, bisu sebab-akibat, fakta
   nama/tanggal/batas dicek terpisah.

### Decision tree peta

```text
Peta datar? → toggle darat/manusia [LF-24].
Label tak terbaca? → tahan kamera, kurangi label.
Dua pertanyaan dalam satu peta? → pecah dua segmen [LF-19].
Garis tanpa manusia? → tambah ujung manusia [LF-18].
Data belum pasti? → tandai skematik/hedge, jangan animasikan fakta.
```

### Angka uji peta [usulan uji]

Label N/3+1 dtk; batas peta terus-menerus diuji 60–90 dtk sebelum
toggle [prinsip LF-24]; satu perubahan = satu beat; satu kalimat =
satu gerakan [LF-05].

### Anti-pattern peta

Peta 10 menit tanpa manusia [LF-24]; label tak pernah diucapkan; zoom
saat membaca [LF-19]; whoosh tiap gerak kamera; meniru format channel
besar tanpa mengukur [LF-06]; batas wilayah karangan dianimasikan pasti.

### Contoh [ilustratif]

Orient wilayah wide → zoom bertahap ke rute pelabuhan → darat: manusia
di dermaga → kembali wide: akibat wilayah berubah, hold.

### Sumber pengayaan model peta

URL dari riset, belum dicek ulang; status hanya registry.

| Kode | Sumber | Yang diambil |
|---|---|---|
| LF-05 | Johnny Harris — https://www.youtube.com/watch?v=GsojLuJpe_0 | Kalimat=gerakan, label terpin |
| LF-06 | Epic History/Kings and Generals/Historia Civilis/Fall of Civilizations | Bukti format saja |
| LF-07 | Kevin Tabares — https://umbrellacreators.com/blog/how-to-edit-documentary-youtube-videos | Ukur pace referensi |
| LF-18 | Nieman/Vox Borders — https://www.niemanlab.org/2018/08/explanatory-video-engagement-how-voxs-borders-series-is-humanizing-the-map-and-building-local-source-networks/ | Humanize lines |
| LF-19 | openCanviz (vendor) | Satu peta satu pertanyaan, hipotesis |
| LF-24 | Sam Ellis/Vox (Storybench) | Toggle peta↔darat |

## Pengayaan tree case 2026-12-22 [sintesis; status di registry TC]

Root skill direfer: [skill 32](../../skills/32-map-grammar/SKILL.md), [skill 36](../../skills/36-evidence-first-documentary/SKILL.md), [skill 25](../../skills/25-kongruensi-gerak-data/SKILL.md). Map grammar (32): map list 4 jenis, kamera wilayah sama, zoom chain+locator inset, rute secepat kalimat, batas/nama tertulis, data legenda+sumber+tahun, equal-area, lisensi base map. Pasangan peta historis+modern wajib; dokumen 4 gerakan. Kostum Vox terakhir, bukan pertama.

Sumber TC relevan dan tingkatnya hanya di [`status-sumber.md`](../../skills/beegnyc-editing-taste/references/status-sumber.md); engagement tidak membuktikan sebab-akibat, angka baru [usulan uji] kecuali definisi resmi platform.

## Pendalaman sumber penuh 2026-12-22

Sumber dibaca utuh: Nieman Lab Vox Borders [DP-15], Storybench Sam Ellis Atlas [DP-16], Storybench Belt and Road [DP-17].

- **Gerbang intake peta:** napkin test (perlu digambar di serbet = kandidat peta [DP-16]) + podcast test (kalau didengar saja masih paham, belum memanfaatkan video [DP-17]).
- **Folder bukti sebelum naskah dikunci:** dataset termappable dicari dulu; tandai tiap peta geolocated / tracing buku / skematik — tracing bukan data geolocated, label akurasi di decision log [DP-16, DP-17].
- **Jaringan sumber lokal pra-produksi:** callout terstruktur sebelum berangkat/render untuk wilayah hidup; posisi outsider dinyatakan eksplisit [DP-15].
- **Toggle peta↔darat berfungsinya tertulis** per toggle (konsep bird's-eye vs akibat di tanah), bukan sekadar batas durasi [DP-16].
- Klaim retensi 72–75% adalah klaim produser, bukan angka gerbang [DP-17]. Nuansa ahli mengubah angle; peta tanpa nuansa = top-line saja [DP-17].

Angka dari sumber di bagian ini [usulan uji] kecuali syarat/definisi resmi platform; status tiap DP hanya di registry.
