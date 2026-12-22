---
name: 07-karl-shakur-match-cut
description: Merancang match cut — jangkar bentuk/gerak/komposisi yang sama di posisi layar yang sama, dipotong saat gerakan berjalan.
---

# 07 — Match Cut (Karl Shakur)

## Kartu skill

| | |
|---|---|
| Fungsi | Menyambung dua shot lewat jangkar bentuk/gerak/komposisi yang sama di posisi layar yang sama, dipotong di tengah gerakan |
| Kapan pakai | Dua tempat/waktu/subjek paralel harus terasa satu gerakan mengalir |
| Use case | Roda sepeda yang berputar diluruskan posisinya dengan roda bus; matahari terbenam menjadi lampu jalan menyala |
| Input | Dua shot yang mau disambung dan kandidat jangkar bentuk/gerak/komposisinya |
| Output | Pasangan shot terjangkar (posisi, skala, arah gerak cocok) yang lulus uji geser |
| Skill terkait | 06 tujuan transisi · 02 aliran mata |
| Status sumber | Baris 07 di [`../beegnyc-editing-taste/references/status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md) — satu-satunya sumber kebenaran status; skill ini tidak menyatakan status sendiri |

## Pengayaan lintas use case [sintesis; status sumber di registry LF]

Sumber pengayaan di bawah hanya dirujuk kodenya; tingkat dan izin
pakainya ada di registry
[`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md)
baris LF. Angka di bagian ini [usulan uji], bukan gerbang.

- **Sumber baru relevan:** LF-18 humanize lines; LF-19 label terpin; LF-03 trajectory.
- **Workflow tambahan:** Match cut dinilai trajectory-nya: arah gerak dan rasa kedua shot harus searah, bukan hanya bentuk mirip. Di video peta/data, jangkar bisa berupa label/posisi yang terpin saat skala berubah.
- **Angka uji [usulan uji]:** Jangkar di posisi layar sama ±5% lebar frame; cut di tengah gerakan, bukan di akhir.
- **Anti-pattern tambahan:** Match bentuk yang arah rasanya berlawanan (naik→jatuh tanpa maksud); match cut memamerkan teknik di tengah bukti serius.
- **Contoh [ilustratif]:** Roda sepeda→roda bus searah; atau lingkaran kota di peta→lingkaran lampu jalan kota itu malam hari (peta ke darat).
- **Kaitan use case:** Case 02 iklan, 06 montage, 17 mood, 05 map (peta↔darat).

## Sumber dan batas klaim

- Tutorial: *The PERFECT Match Cut Transition (Tutorial)* — Karl Shakur
- URL: https://www.youtube.com/watch?v=CWb6ldBOhNE&t=184s
- Momen yang ditunjuk link: 3:04 — **isi momen ini tidak terverifikasi**.
- Yang tercatat dari studi turunan: match cut menyambung elemen yang sama
  bentuk/gerak/komposisinya di posisi layar yang sama, dan cut dilakukan
  saat gerakan masih berjalan. Contohnya roda bus yang diluruskan dengan
  roda sepeda. Uji rusaknya: geser roda kedua, dan mata penonton melompat
  mencari ulang — kontinuitas putus.
- Contoh audio "suara tuang kopi mendahului cut" adalah contoh dari klip
  turunan, **bukan terbukti dari video Karl Shakur**. Jangan atribusikan.
- Tidak relevan: konteks music video/Cole Bennett, filming manusia, gaya
  flashy artis.

### Batas pemakaian skill ini

- **Boleh** dipakai **[hati-hati]**: definisi match cut dan uji geser jangkar
  di atas, karena keduanya adalah pengetahuan teknik umum yang juga
  ditunjukkan studi turunan — bukan karena tutorialnya sudah ditonton.
- **Tidak boleh**: mengklaim langkah, contoh, atau kalimat Karl Shakur;
  menyebut apa yang terjadi di 3:04.
- Prosedur, toleransi, dan perbaikan di bawah adalah **[opini editor]**
  untuk membuat tekniknya bisa diuji, bukan isi tutorial.

## Prinsip

Match cut bekerja karena mata penonton sudah terkunci pada satu **jangkar**
di shot A, lalu menemukan jangkar yang sama persis di shot B sebelum sempat
mencari. Tiga hal harus cocok sekaligus:

1. **Posisi layar** — jangkar berada di titik yang sama (atau sangat dekat)
   di frame A dan frame B.
2. **Bentuk/skala** — siluet dan ukuran jangkar mirip, sehingga otak
   membacanya sebagai objek yang sama atau padanannya.
3. **Gerak** — arah dan kecepatan gerak jangkar berlanjut melewati cut;
   cut dilakukan **di tengah gerakan**, bukan saat gerakan berhenti.

Efektivitasnya ditentukan pilihan dua shot yang disambung, bukan efek
tambahan. Kalau jangkarnya tidak cocok, tidak ada blur/whoosh yang
menyelamatkan — itu sebabnya match cut dirancang saat memilih/mengambil
shot, bukan ditambal di timeline.

What-breaks: geser jangkar shot B sedikit saja dari posisi shot A, mata
melompat, penonton sadar ada cut, dan rasa "satu gerakan mengalir" hilang.
Uji ini murah dan menentukan: **uji geser**.

## Jenis jangkar [opini editor]

- **Bentuk:** roda → roda, lingkaran matahari → lingkaran lampu, jendela →
  jendela. Paling kuat bila siluetnya sederhana dan kontras dengan latar.
- **Gerak:** tangan mengayun ke kiri → pintu berayun ke kiri; kamera pan
  kanan → shot berikut mulai dengan pan kanan kecepatan mirip.
- **Komposisi:** subjek di sepertiga kiri frame A → subjek (orang/tempat
  lain) di sepertiga kiri frame B, ukuran mirip. Cocok untuk paralel:
  dua orang, dua kota, dua zaman melakukan hal yang sama.
- **Warna/cahaya [opini editor]:** bidang warna dominan yang sama mengisi
  area frame yang sama. Lebih lemah dari bentuk/gerak; pakai sebagai
  penguat, bukan satu-satunya jangkar.

Satu match cut cukup satu jangkar utama. Dua jangkar yang sama-sama menuntut
cocok biasanya tidak ada yang cocok sempurna.

## Workflow — prosedur [opini editor]

1. **Pilih pasangan shot dari jangkarnya, bukan dari urutan cerita dulu.**
   Tulis: jangkar apa, di posisi layar mana, bergerak ke mana.
2. **Samakan posisi.** Overlay frame terakhir A di atas frame pertama B
   (opacity 50% / difference mode). Geser/scale shot B sampai jangkar
   bertumpuk. Perhatikan: menggeser shot menggeser seluruh komposisi —
   cek tepi frame tidak membuka area kosong/artefak.
3. **Samakan skala dan arah gerak.** Jangkar B tidak boleh tiba-tiba dua
   kali lebih besar atau bergerak berlawanan, kecuali perubahan itu memang
   maksudnya (mis. zoom konseptual) dan disadari sebagai efek.
4. **Potong di tengah gerakan.** Titik cut saat jangkar sedang bergerak
   cukup cepat sehingga mata mengikuti gerak, bukan membandingkan detail.
   Cut saat jangkar diam membuat perbedaan dua shot mudah terlihat.
5. **Audio menyusul, bukan memimpin klaim.** Audio bridge (suara B masuk
   lebih dulu) boleh membantu **[opini editor]**, tapi match cut yang hanya
   bekerja karena bunyinya berarti jangkar visualnya belum cocok.
6. **Uji geser.** Geser shot B beberapa persen ke samping. Bila penonton
   (atau kamu sendiri, tonton tanpa tahu) tidak merasakan beda, jangkarnya
   mungkin tidak terkunci sejak awal — match-nya ilusi. Bila versi asli
   jelas lebih mengalir, jangkar bekerja.

## Contoh penerapan [contoh buatan, bukan dari video]

- **Paralel dua tempat:** roda sepeda berputar memenuhi frame kiri →
  roda gerobak/pabrik berputar arah sama di posisi sama. Cerita berpindah
  tempat tanpa penonton kehilangan pegangan visual.
- **Waktu berlalu:** tangan anak menutup buku → tangan dewasa membuka buku
  yang sama, posisi tangan dan buku bertumpuk, gerakan berlanjut.
- **Skala berubah:** lingkaran cangkir dari atas → lingkaran kolam/bundaran
  dari udara, diameter layar mirip. Perpindahan skala terasa disengaja.
- **Komposisi paralel:** pekerja A mengangkat kotak di sepertiga kanan →
  pekerja B di kota lain mengangkat kotak di titik yang sama.

## Diagnosis kegagalan [opini editor]

| Gejala | Penyebab lazim | Perbaikan |
|---|---|---|
| Mata melompat saat cut | Posisi jangkar B bergeser | Overlay dan luruskan posisi; jangan tambah efek |
| Terasa seperti jump cut | Jangkar diam di titik cut | Geser titik cut ke tengah gerakan |
| Terasa "pop" ukuran | Skala jangkar beda jauh | Scale salah satu shot, atau pilih pasangan lain |
| Arah terasa mundur | Gerak B berlawanan arah A | Balik (flip) shot bila tidak merusak teks/kontinuitas, atau ganti pasangan |
| Match terbaca tapi membingungkan | Jangkar cocok, makna dua shot tidak berhubungan | Match cut butuh hubungan makna; kemiripan visual saja jadi gimmick |
| Bekerja di monitor, gagal di ponsel | Jangkar kecil/kontras rendah | Perbesar jangkar dalam frame atau naikkan kontras; uji small-screen |

## QC

1. **Overlay test:** frame A terakhir vs frame B pertama, jangkar bertumpuk.
2. **Uji geser:** seperti prosedur langkah 6.
3. **Blink test [opini editor]:** tonton pada kecepatan normal tanpa pause;
   bila kamu masih bisa menunjuk frame cut-nya dengan mudah, match belum
   mengalir.
4. **Mute test:** match harus bekerja bisu; audio hanya penguat.
5. **Makna test:** sebutkan hubungan makna dua shot dalam satu kalimat.
   Tidak bisa = gimmick, pertimbangkan cut bersih biasa.

## Anti-pattern

- Memaksakan match cut dari shot yang jangkarnya tidak pernah cocok, lalu
  menutupinya dengan blur/zoom.
- Match cut di setiap perpindahan — teknik yang sama terus-menerus berhenti
  terasa istimewa dan mulai terasa pamer. **[opini editor]**
- Mengorbankan keterbacaan (teks terbalik karena flip, subjek terpotong)
  demi jangkar.
- Mengutip contoh kopi/roda sebagai "contoh Karl Shakur" — roda dari studi
  turunan, kopi dari klip turunan.

## Operasional: ukur, jangan kira-kira [opini editor]

Semua angka di bagian ini **[opini editor]** sebagai titik mulai uji di
footage sendiri — bukan dari tutorial Karl Shakur (status sumber di atas
tidak berubah) dan bukan gerbang universal. Yang diwariskan dari tekniknya
adalah *apa yang diukur*; angkanya dikalibrasi per proyek dan dicatat.

### Langkah kerja terukur

1. **Tulis kartu jangkar** sebelum menyentuh timeline: jangkar apa, jenisnya
   (bentuk/gerak/komposisi), hubungan makna dua shot satu kalimat, dan
   posisi target jangkar dalam persen frame (mis. x 35%, y 55%).
2. **Ukur frame A terakhir dan frame B pertama.** Catat titik tengah
   jangkar (x%, y%), diameter/lebar jangkar (% lebar frame), dan arah gerak
   (derajat kasar: kanan = 0°, bawah = 90°). Overlay 50% untuk melihat,
   angka untuk memutuskan.
3. **Perbaiki urut dari yang paling murah:** geser posisi B → scale B →
   geser titik cut ke tengah gerakan → flip (hanya bila teks/kontinuitas
   aman) → ganti pasangan shot. Berhenti di langkah pertama yang lulus
   angka uji; jangan mengerjakan semuanya.
4. **Cek ongkos geser/scale:** tepi frame membuka area kosong? Subjek lain
   terpotong? Scale di atas titik mulai di bawah mulai melunakkan gambar —
   bila harus lewat, ganti pasangan shot lebih jujur daripada memaksa.
5. **Kunci, lalu uji geser dan blink** (prosedur langkah 6 dan QC di atas).
   Catat angka final kartu jangkar supaya match cut berikutnya di video
   yang sama konsisten posisinya.

### Angka uji [opini editor — titik mulai]

| Yang diukur | Titik mulai | Tanda bahaya |
|---|---|---|
| Selisih titik tengah jangkar A vs B | ≤2% lebar frame | >5%: mata hampir selalu melompat |
| Rasio lebar jangkar B ÷ A | 0,85–1,18 | di luar 0,7–1,4 terasa "pop" ukuran |
| Selisih arah gerak A vs B | ≤15° | >45° terasa arah berbalik/mundur |
| Rasio kecepatan jangkar B ÷ A (perpindahan/frame) | 0,7–1,4 | beda >2× terasa rem/hentakan |
| Lebar jangkar dalam frame | ≥8% lebar frame | <5% mudah hilang di layar ponsel |
| Scale koreksi shot B | ≤115% | >125%: gambar melunak, cari pasangan lain |
| Pegangan sebelum/sesudah cut | jangkar terbaca ≥0,4 dtk tiap sisi | cut terlalu mepet awal/akhir gerakan |
| Uji geser pembanding | geser B 3%, lalu 6% | versi asli tidak lebih mengalir dari geseran 3% = jangkar belum terkunci |

Cara ukur kecepatan tanpa software khusus: langkah 3 frame sebelum cut dan
3 frame sesudahnya, catat perpindahan titik tengah jangkar per frame dalam
% lebar frame. Itu kecepatan yang dilihat mata.

### Contoh sebelum–sesudah [contoh buatan, bukan dari video]

**Contoh 1 — Roda ke roda (paralel dua tempat).**

- *Sebelum:* roda sepeda di x 30%, y 60%, lebar 22% frame, berputar searah
  jarum jam; roda gerobak di x 48%, y 45%, lebar 12%, arah putar sama.
  Selisih posisi 18% dan rasio lebar 0,55 — mata melompat dan ukuran
  "pop", cut terbaca kasar walau bendanya sama-sama roda.
- *Sesudah:* shot gerobak digeser dan di-scale 130% — melewati titik
  mulai scale, gambar mulai lunak. Keputusan: bukan memaksa, melainkan
  memilih shot gerobak lain yang rodanya sudah besar. Hasil ukur: roda B
  x 31%, y 59%, lebar 20% (rasio 0,91), cut di tengah putaran. Mata tetap
  di roda; yang berubah hanya tempatnya.
- Pelajaran operasionalnya: angka yang gagal adalah sinyal ganti shot,
  bukan sinyal tambah blur.

**Contoh 2 — Tangan menutup buku → tangan dewasa membuka buku.**

- *Sebelum:* cut dilakukan saat tangan berhenti di atas sampul. Posisi
  cocok (selisih 1%), tetapi jangkar diam — penonton sempat membandingkan
  dua tangan dan menyadari cut sebagai jump cut.
- *Sesudah:* titik cut digeser 6 frame lebih awal, ke tengah ayunan
  menutup; shot B mulai di tengah ayunan membuka dengan arah dan
  kecepatan mirip (rasio kecepatan 1,1). Posisi tidak berubah sama
  sekali. Hasil: satu gerakan tangan, waktu yang melompat.
- Pelajaran: match yang gagal tidak selalu soal posisi; cek kecepatan dan
  titik cut sebelum menggeser apa pun.

### Decision tree [opini editor]

```text
Dua shot mau disambung match cut?
├─ Hubungan makna tidak bisa ditulis satu kalimat
│  → cut bersih biasa. Kemiripan visual saja = gimmick.
├─ Tidak ada jangkar bersama (bentuk/gerak/komposisi)
│  → jangan paksa; pertimbangkan cut di gerakan atau audio bridge.
└─ Ada jangkar → ukur posisi, skala, arah, kecepatan.
   ├─ Selisih posisi >5% dan geser merusak komposisi → ganti pasangan.
   ├─ Rasio skala di luar 0,7–1,4 dan scale koreksi >125% → ganti pasangan.
   ├─ Arah berlawanan → flip aman? ya: flip. tidak: ganti pasangan.
   ├─ Angka cocok tapi terasa jump cut → geser titik cut ke tengah gerakan.
   └─ Angka cocok dan mengalir bisu → kunci; uji geser 3% sebagai bukti.
```

### Checklist [opini editor]

- [ ] Kartu jangkar tertulis: jangkar, jenis, makna satu kalimat, posisi %.
- [ ] Selisih posisi ≤2% lebar frame (titik mulai), rasio lebar 0,85–1,18.
- [ ] Arah gerak selisih ≤15°, rasio kecepatan 0,7–1,4.
- [ ] Cut di tengah gerakan, bukan saat jangkar diam.
- [ ] Scale koreksi ≤115% atau pasangan shot diganti; tepi frame bersih.
- [ ] Flip (bila dipakai) tidak membalik teks/tanda/kontinuitas.
- [ ] Uji geser 3% terasa lebih buruk dari versi asli.
- [ ] Lulus bisu dan layar kecil; jangkar ≥8% lebar frame.
- [ ] Angka final tercatat untuk match cut berikutnya.

### Anti-pattern operasional tambahan [opini editor]

- Mengukur dengan perasaan ("kayaknya sudah pas") padahal overlay dan
  persen posisi tersedia — mata editor yang sudah tahu cut-nya tidak
  netral.
- Dua jangkar sekaligus dipaksa cocok, lalu keduanya meleset sedikit.
- Jangkar diletakkan di tepi frame/safe area sempit sehingga geser
  koreksi memotong subjek.
- Match warna saja tanpa bentuk/gerak/komposisi — paling lemah, mudah
  runtuh di layar dengan kalibrasi beda.
- Memperbaiki match yang gagal dengan whoosh/zoom, lalu menyebutnya
  match cut.

### Latihan [opini editor]

1. **Lingkaran ke lingkaran.** Syuting/ambil tiga benda lingkaran (cangkir
   dari atas, roda, lampu). Sambung dua di antaranya dengan kartu jangkar
   dan angka uji lengkap. Lulus bila selisih posisi ≤2% dan uji geser 3%
   jelas lebih buruk.
2. **Komposisi paralel.** Dua orang/tempat melakukan aksi sama (mengangkat
   kotak, membuka pintu). Jangkarnya posisi subjek, bukan bendanya.
   Lulus bila penonton yang ditanya "apa yang berubah?" menjawab tempat/
   orangnya, bukan "kameranya melompat".
3. **Rusak dengan sengaja.** Ambil match cut yang lulus, buat tiga versi
   rusak: geser 6%, cut saat diam, arah dibalik. Putar acak bisu. Lulus
   bila kamu bisa menunjuk versi asli dan menyebutkan dimensi yang rusak
   di tiap versi lain — itu kalibrasi mata untuk diagnosis tabel di atas.

## Yang wajib dicek live sebelum skill ini diperkuat

- Isi momen 3:04 dan contoh yang benar-benar ditunjukkan Karl Shakur.
- Apakah ia menekankan posisi, gerak, atau hal lain (mis. suara) sebagai
  kunci; sesuaikan bobot prinsip di atas dengan buktinya.

Sampai cek itu dilakukan, skill ini adalah teknik umum berlabel hati-hati,
bukan ringkasan tutorial.
