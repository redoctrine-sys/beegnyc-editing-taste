---
name: 09-aaronworldd-transisi-sederhana
description: Kesederhanaan sebagai grammar transisi yang konsisten — dari tutorial 09 aaronWORLDD yang teknik persisnya belum terverifikasi (baru kandidat judul). Skill ini tidak menamai teknik transisi apa pun sebagai ajaran sumbernya.
---

# 09 — Transisi Sederhana sebagai Grammar (aaronWORLDD)

## Kartu skill

| | |
|---|---|
| Fungsi | Satu cara berpindah sederhana yang diulang konsisten mengalahkan variasi efek per shot (teknik persis sumber belum terverifikasi) |
| Kapan pakai | Tiap perpindahan memakai efek berbeda; video terasa kumpulan klip dari editor berbeda |
| Use case | Seri tutorial mingguan: lanjut aksi selalu cut di gerakan, pindah bab selalu hold + musik menipis, sepanjang seri |
| Input | Inventaris semua perpindahan dalam video/seri dan jenis perpindahan yang berulang |
| Output | Tabel grammar: jenis perpindahan → satu alat, dikunci di assembly + satu pengecualian untuk momen puncak |
| Skill terkait | 06 tujuan transisi · 07 match cut |
| Status sumber | Baris 09 di [`../beegnyc-editing-taste/references/status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md) — satu-satunya sumber kebenaran status; skill ini tidak menyatakan status sendiri |

## Pengayaan lintas use case [sintesis; status sumber di registry LF]

Sumber pengayaan di bawah hanya dirujuk kodenya; tingkat dan izin
pakainya ada di registry
[`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md)
baris LF. Angka di bagian ini [usulan uji], bukan gerbang.

- **Sumber baru relevan:** LF-22 catatan→aturan angka (mirror, konteks iklan); LF-09 fungsi segmen.
- **Workflow tambahan:** Grammar transisi ditulis sebagai tabel aturan terukur ala catatan-ke-aturan: jenis perpindahan → alat → durasi → pengecualian. Angka dari konteks lain tidak diimpor; ukur dari video sendiri lalu kunci.
- **Angka uji [usulan uji]:** Tabel grammar ≤5 jenis perpindahan; durasi transisi konsisten ±0,1 dtk per jenis.
- **Anti-pattern tambahan:** Mengimpor angka gap/durasi iklan mentah ke dokumenter/vlog; grammar berubah di tengah seri tanpa catatan.
- **Contoh [ilustratif]:** Seri tutorial: lanjut langkah = cut di gerakan; pindah bab = hold + musik menipis; selesai = fade pendek. Tiga alat, sepanjang seri.
- **Kaitan use case:** Case 07 vlog, 08 tutorial, 13 seri, 04 dokumenter (pindah bab).

## Sumber dan batas klaim

- Entri: aaronWORLDD — kandidat *My Favourite Transition is Stupidly Simple*
  (**belum terbukti** bahwa ID ini adalah video tersebut)
- URL: https://www.youtube.com/watch?v=XWalJh17XPQ&t=248s
- Momen yang ditunjuk link: 4:08 — **isi momen tidak terverifikasi**.
- Yang bisa dipegang hanya sikap dari judul kandidat: transisi favorit
  kreatornya "stupidly simple" — kesederhanaan sebagai pilihan sadar, bukan
  keterbatasan. Itu pun bersyarat: berlaku bila kandidat judulnya benar.
- Konteks channel yang tercatat: bekerja di DaVinci, text bergaya vintage,
  film look dibangun lewat node, bukan LUT. Ini konteks channel, bukan isi
  video ini.
- Contoh visual terverifikasi untuk ID ini: tidak ada. Contoh audio: tidak
  terverifikasi.
- Tidak relevan: gear, Japan anamorphic, Dehancer berbayar.

### Batas pemakaian skill ini

- **Tidak boleh** menamai tekniknya. Jangan menulis "transisi favoritnya
  adalah cut/whip/fade/…" — teknik persisnya tidak diketahui, dan menebak
  dari kata "simple" adalah karangan.
- **Boleh [hati-hati]**: memakai sikap kesederhanaan dari judul kandidat
  sebagai pengingat prinsip, dengan label bahwa judulnya kandidat.
- Prosedur grammar di bawah adalah **[opini editor]** untuk membuat
  "sederhana" bisa diterapkan dan diuji tanpa mengarang teknik sumber.

## Prinsip: sederhana yang diulang mengalahkan ramai yang berganti

Inferensi yang wajar dari sikap di atas **[inferensi, bukan isi video]**:
variasi efek per shot tanpa grammar yang konsisten membuat satu video
terasa seperti kumpulan klip dari editor berbeda. Sebaliknya, satu cara
berpindah yang sederhana dan diulang membuat penonton belajar bahasanya —
setelah dua-tiga kali, perpindahan berhenti menarik perhatian dan cerita
yang maju.

What-breaks versi sebaliknya: ganti grammar transisi di tengah video tanpa
alasan cerita, dan penonton merasakan "kok beda" walau tidak bisa
menjelaskannya. Perhatian bocor ke teknik, bukan isi.

Kesederhanaan di sini bukan berarti semua cut sama. Artinya **anggaran
variasi** kecil dan disengaja:

- 1 cara default untuk perpindahan biasa (mis. cut bersih);
- 1 cara untuk perpindahan khusus yang berulang (mis. pindah bab);
- pengecualian hanya untuk momen yang memang istimewa, dan pengecualian
  yang terasa istimewa justru karena default-nya sederhana.

Angka 1+1 itu **[opini editor]** sebagai titik mulai audit, bukan aturan
dari sumber.

## Workflow — prosedur membangun grammar sederhana [opini editor]

1. **Daftarkan jenis perpindahan dalam videomu.** Tonton assembly kasar;
   kelompokkan cut menurut tujuannya: lanjut aksi, pindah tempat/waktu,
   sebab-akibat, bab baru, reveal. Biasanya hanya 3–5 jenis.
2. **Tetapkan satu alat per jenis.** Tulis tabel kecil: jenis → alat.
   Contoh: lanjut aksi → cut di tengah gerakan; pindah tempat → cut bersih
   + ambience masuk duluan; bab baru → hold + musik menipis. Alat yang sama
   untuk jenis yang sama, sepanjang video.
3. **Pilih alat paling sederhana yang bekerja.** Urutan coba: cut bersih →
   cut di gerakan → audio bridge → fade singkat → efek terlihat. Berhenti
   di anak tangga pertama yang lulus uji hapus (ganti lebih sederhana;
   bila tidak ada yang rusak, yang sederhana menang).
4. **Kunci sebelum polish.** Grammar ditetapkan di assembly, bukan ditemukan
   shot demi shot saat finishing. Menambah efek baru di akhir biasanya
   tanda beat-nya yang lemah, bukan transisinya.
5. **Audit konsistensi.** Cari perpindahan sejenis yang alatnya berbeda.
   Untuk tiap perbedaan, tulis alasannya. Alasan "biar variasi" tidak
   lulus; alasan "di sini waktu melompat sepuluh tahun" lulus.
6. **Sisakan satu pengecualian.** Momen puncak boleh memakai perpindahan
   yang tidak dipakai di tempat lain. Bila semua momen istimewa, tidak ada
   yang istimewa.

## Teks dan gaya visual [hati-hati: konteks channel]

Konteks channel mencatat text vintage dan film look via node. Yang boleh
diambil secara hati-hati bukan gayanya, melainkan disiplinnya **[opini
editor]**:

- Gaya teks (font, ukuran, posisi, cara masuk) adalah bagian dari grammar:
  satu sistem teks yang diulang, dan keterbacaannya diuji di layar kecil
  serta saat video ditonton bisu.
- Look dibangun sebagai sistem (node/urutan keputusan yang sama untuk semua
  shot), bukan preset berbeda per shot — konsistensi look dan konsistensi
  transisi adalah disiplin yang sama.
- Jangan menyalin gaya vintage-nya ke video yang ceritanya tidak memintanya.
  Yang ditiru adalah konsistensinya, bukan kostumnya.

## Contoh penerapan [contoh buatan, bukan dari video]

- **Video perjalanan:** default cut bersih di gerakan; tiap kota baru dibuka
  dengan pola yang sama (shot lebar + nama kota, teks gaya sama). Penonton
  membaca pola itu sebagai "kita pindah kota" tanpa perlu efek.
- **Tutorial:** default cut bersih klik→hasil; bab baru ditandai hold
  singkat + judul bab gaya sama. Tidak ada whip/zoom di antaranya.
- **Vlog harian:** default jump cut bersih; satu-satunya fade dipakai saat
  hari berganti. Fade itu bermakna karena langka.

## Kapan sederhana gagal [opini editor]

- **Lompatan besar yang harus dirasakan** (bertahun-tahun, mimpi, kesadaran
  berubah): cut bersih bisa terasa terlalu datar; fade/efek yang disengaja
  justru menyampaikan lompatannya. Sederhana bukan dogma.
- **Dua shot yang tidak bisa disambung bersih** (arah gerak bertabrakan,
  posisi subjek melompat): perbaiki pilihan/titik cut dulu; bila tetap
  tidak bisa, alat penyembunyi cut memang diperlukan.
- **Genre yang grammar-nya memang ramai** (montage musik, iklan energi
  tinggi): konsistensi tetap berlaku, tetapi "sederhana" diukur relatif
  terhadap grammar genre itu — yang dilarang adalah acak, bukan ramai.

## QC

1. **Tabel grammar test:** bisakah kamu menulis tabel jenis→alat videomu
   dalam lima baris atau kurang? Tidak bisa = grammar belum ada.
2. **Audit pengecualian:** tiap perpindahan di luar tabel punya alasan
   cerita tertulis.
3. **Uji hapus** untuk tiap efek: ganti cut bersih, bandingkan.
4. **Mute + small-screen test:** pola perpindahan dan teks tetap terbaca
   bisu di lebar ponsel.

## Anti-pattern

- Menebak dan menamai teknik "stupidly simple" itu.
- Efek baru tiap shot demi variasi.
- Menyalin gaya teks/look channel tanpa kebutuhan cerita.
- Mengutip aaronWORLDD sebagai otoritas kesederhanaan padahal judul videonya
  saja belum terbukti untuk ID ini.

## Operasional: audit grammar dengan hitungan [opini editor]

Semua angka di bagian ini **[opini editor]** sebagai titik mulai audit —
bukan dari aaronWORLDD, yang teknik persisnya tetap belum terverifikasi
(status sumber di atas tidak berubah). Angka di sini alat untuk melihat
kebiasaan sendiri, bukan gerbang: genre yang grammar-nya ramai akan
menghasilkan angka berbeda dan itu sah selama disengaja dan konsisten.

### Langkah kerja: inventaris dulu, putuskan kemudian

1. **Sampel 20–30 perpindahan berurutan** dari assembly kasar (atau satu
   video lama sendiri). Jangan memilih yang bagus saja — urutan apa adanya.
2. **Catat per perpindahan:** jenisnya (lanjut aksi / pindah tempat-waktu /
   sebab-akibat / bab baru / reveal), alat yang dipakai, dan durasi alat
   itu dalam frame (fade 6 frame, audio bridge masuk 8 frame lebih dulu,
   dan seterusnya).
3. **Hitung tiga angka:** (a) jumlah jenis perpindahan, (b) persen
   perpindahan yang memakai alat default jenisnya, (c) jumlah alat
   berbeda yang hanya muncul sekali. Tiga angka ini potret grammar-mu
   saat ini, sebelum diubah apa pun.
4. **Tulis tabel jenis → alat** maksimal lima baris (QC di atas). Alat
   yang muncul sekali dan bukan pengecualian puncak adalah kandidat hapus
   pertama.
5. **Uji hapus per alat non-default:** ganti cut bersih, putar bisu dan
   bersuara. Catat apa yang rusak secara spesifik ("lompatan sepuluh tahun
   tidak terasa"), bukan "terasa kurang seru". Yang tidak rusak apa-apa,
   alat sederhananya menang permanen.
6. **Kunci tabel di assembly**, tempel di catatan proyek. Alat baru di
   tengah finishing harus masuk tabel (menggantikan, bukan menambah) atau
   ditolak — kecuali pengecualian puncak yang memang disisihkan.
7. **Audit ulang sesudah polish** dengan sampel yang sama; bandingkan
   tiga angka langkah 3. Grammar yang membaik terlihat di angka, bukan
   hanya di perasaan.

### Angka uji [opini editor — titik mulai audit]

| Yang dihitung | Titik mulai | Tanda bahaya |
|---|---|---|
| Jenis perpindahan dalam satu video | 3–5 | >6: jenisnya belum dikelompokkan, atau videonya memang beberapa video |
| Baris tabel jenis → alat | ≤5 | tidak bisa ditulis = grammar belum ada |
| Perpindahan memakai alat default jenisnya | ≥70–80% | <50%: penonton tidak pernah belajar bahasanya |
| Alat yang hanya muncul sekali | 0–1 (pengecualian puncak) | ≥3: variasi acak menyamar sebagai kreativitas |
| Efek terlihat (whip/zoom/blur transisi) | ≤10–15% perpindahan | efek jadi default berarti beat-nya yang lemah |
| Durasi fade singkat | 4–8 frame titik mulai | >15 frame mulai terbaca sebagai bab baru, pakai hanya bila memang |
| Audio bridge (suara B masuk duluan) | 3–10 frame titik mulai | terlalu panjang membocorkan adegan berikut sebelum waktunya |
| Pengecualian istimewa | 1 per video/bab besar | semua istimewa = tidak ada yang istimewa |

Durasi frame di atas untuk timeline 24–30 fps; yang dipegang rasanya
(singkat terasa menyambung, panjang terasa berpindah bab), bukan frame
persisnya. Catat durasi yang kamu kunci dan pakai konsisten — fade 6
frame di satu tempat dan 14 frame di tempat sejenis adalah dua alat
berbeda yang menyamar satu nama.

### Contoh sebelum–sesudah [contoh buatan, bukan dari video]

**Contoh 1 — Video perjalanan 3 kota, 24 perpindahan.**

- *Sebelum (hasil inventaris):* 9 alat berbeda; cut bersih 8×, whip 5×,
  zoom 4×, fade 3× (6, 12, dan 20 frame — tiga rasa berbeda), spin 2×,
  glitch 1×, slide 1×. Alat default hanya 33%, alat sekali pakai 2.
  Penonton merasakan "kok beda-beda" tanpa bisa menunjuk sebabnya.
- *Sesudah (tabel dikunci):* lanjut aksi → cut di gerakan; pindah kota →
  shot lebar + nama kota gaya teks sama; bab/hari baru → fade 8 frame +
  musik menipis; satu pengecualian: whip tunggal saat kereta berangkat
  di puncak video. Hasil hitung ulang: default 92%, efek terlihat 4%,
  alat sekali pakai 1 dan memang puncak. Kota terbaca berpindah dari
  polanya, bukan dari efeknya.
- Yang berubah bukan jumlah transisi, melainkan jumlah *bahasa*.

**Contoh 2 — Tutorial layar, 18 perpindahan.**

- *Sebelum:* tiap langkah masuk dengan zoom punch berbeda-beda (150%,
  200%, geser kiri, geser kanan) karena takut membosankan. Penonton
  kehilangan posisi kursor tiap kali dan harus mencari ulang.
- *Sesudah:* default cut bersih klik → hasil dengan posisi layar tetap;
  bab baru → hold singkat + judul bab gaya sama; zoom hanya satu kali,
  saat detail kecil memang harus dibaca, dan kembali ke posisi semula.
  Uji hapus membuktikan 5 dari 6 zoom tidak merusak apa pun saat diganti
  cut bersih.
- Pelajaran: sederhana di sini bukan miskin gaya; ia menjaga pegangan
  mata penonton (bandingkan jangkar di skill 07).

### Decision tree memilih alat [opini editor]

```text
Perpindahan ini jenisnya apa?
├─ Tidak masuk jenis di tabel → ini jenis baru atau pengecualian?
│  ├─ Akan berulang → tambah baris tabel, korbankan baris lain bila >5.
│  └─ Sekali, momen puncak → pakai jatah pengecualian. Sekali, bukan puncak
│     → pakai alat default jenis terdekat.
└─ Masuk jenis di tabel → pakai alat tabelnya.
   └─ Alat tabel terasa gagal di sini?
      ├─ Beat/shot-nya lemah → perbaiki beat/titik cut, bukan ganti alat.
      ├─ Lompatan makna besar (tahun/mimpi/kesadaran) → alat lebih terlihat
      │  sah, catat alasannya di audit pengecualian.
      └─ Dua shot tidak bisa disambung bersih → perbaiki pilihan shot dulu;
         alat penyembunyi cut adalah pilihan terakhir, bukan pertama.
```

Anak tangga kesederhanaan (prosedur langkah 3 di atas) dipakai di dalam
pohon ini: cut bersih → cut di gerakan → audio bridge → fade singkat →
efek terlihat; berhenti di anak tangga pertama yang lulus uji hapus.

### Checklist [opini editor]

- [ ] Inventaris 20–30 perpindahan tercatat: jenis, alat, durasi frame.
- [ ] Tabel jenis → alat ≤5 baris, tertulis dan ditempel di proyek.
- [ ] Default ≥70–80% perpindahan (titik mulai) atau penyimpangan genre
      disengaja dan tertulis.
- [ ] Alat sekali pakai ≤1 dan itu pengecualian puncak.
- [ ] Durasi alat sejenis konsisten (fade yang sama, bridge yang sama).
- [ ] Uji hapus dijalankan untuk tiap efek terlihat; hasil rusak/tidak
      tertulis spesifik.
- [ ] Gaya teks satu sistem: font, ukuran, posisi, cara masuk sama;
      terbaca bisu di lebar ponsel.
- [ ] Audit ulang sesudah polish; tiga angka inventaris dibandingkan.

### Anti-pattern operasional tambahan [opini editor]

- Menamai alat sama padahal durasinya beda-beda ("fade" 6 dan 20 frame)
  lalu mengklaim grammar konsisten.
- Menambah alat baru di finishing untuk menambal beat lemah, tanpa masuk
  tabel.
- Menghitung variasi sebagai kualitas: melaporkan "12 jenis transisi"
  sebagai pencapaian.
- Menyalin grammar genre lain mentah-mentah (montage musik ke tutorial)
  lalu menyebutnya sederhana/ramai tanpa konteks.
- Mengutip aaronWORLDD untuk membenarkan pilihan alat tertentu — tekniknya
  belum terverifikasi, jadi tidak ada alat yang boleh berlindung di
  namanya.

### Latihan [opini editor]

1. **Audit video sendiri.** Inventaris 30 perpindahan dari video lama,
   hitung tiga angka langkah 3. Lulus bila tabel jenis → alat bisa
   ditulis ≤5 baris dari data itu — atau kamu bisa menunjuk persis alat
   sekali pakai yang akan dihapus.
2. **Satu grammar, 60 detik.** Potong ulang 60 detik materi apa pun hanya
   dengan cut bersih + satu alat khusus berulang. Lulus bila penonton
   bisa menyebutkan pola perpindahannya sesudah menonton sekali.
3. **Uji hapus buta.** Ambil 5 efek terlihat dari edit-mu, buat versi cut
   bersihnya, acak urutannya, tonton bisu. Lulus (untuk grammar-mu) bila
   minimal separuhnya tidak terasa kehilangan apa pun — efek itu memang
   tidak bekerja dan boleh pensiun.

## Yang wajib dicek live sebelum skill ini diperkuat

- Judul persis ID `XWalJh17XPQ` di halaman videonya; apakah benar
  *My Favourite Transition is Stupidly Simple*.
- Teknik yang benar-benar ditunjukkan, terutama di sekitar 4:08, dan
  alasan kreator memilihnya.
- Bila tekniknya ternyata spesifik, skill ini ditulis ulang menyebut
  teknik itu dengan status baru; sampai saat itu, jangan diisi tebakan.
