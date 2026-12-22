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
- **Workflow tambahan:** Workflow peta di dalam add-on [`long-form-documentary/`](../../long-form-documentary/README.md): satu peta satu pertanyaan, label tampil=diucapkan, zoom bertahap kembali wide, toggle peta↔darat/manusia, garis dihidupkan manusia di ujungnya.
- **Angka uji [usulan uji]:** Label N kata/3 + 1 dtk; uji batas peta terus 60–90 dtk; satu perubahan peta satu beat.
- **Anti-pattern tambahan:** Peta 10 menit tanpa manusia; label tak diucapkan; zoom saat membaca; format channel besar ditiru tanpa mengukur pace-nya.
- **Contoh [ilustratif]:** Orient wilayah wide → zoom bertahap ke rute → darat: manusia di pelabuhan → kembali wide akibat wilayah.
- **Kaitan skill:** Skill 10, 14, 15, 11, 02 + add-on long-form.
