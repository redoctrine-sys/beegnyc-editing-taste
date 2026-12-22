---
name: tree-case-model-video
description: Add-on memilih model/jenis video dan urutan skill editing 01–22 inti/pendukung/hindari + root skill 23–39 direfer per case.
---

# Tree case model video — folder add-on

Add-on **[sintesis/opini editor]** untuk skill utama. Halaman ini membantu
menjawab satu pertanyaan sebelum menyentuh timeline: *video ini termasuk
model apa, dan skill 01–22 mana yang dipakai dalam urutan apa?* Ia tidak
menambah aturan baru dari tutorial; ia hanya memetakan skill yang sudah ada
ke jenis video.

## Batas dan status (baca dulu)

- Status verifikasi 22 tutorial + LF/TC/DP hanya ada di
  [`status-sumber.md`](../skills/beegnyc-editing-taste/references/status-sumber.md). Halaman ini **tidak menyatakan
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
- **Celah ditutup sebagian 2026-12-22:** root skill 23–39 ditambah dari riset YouTube/X/artikel dan direfer tiap case (multicam case 09→skill 28, dialog case 10→skill 31, peta case 05→32, seri case 13→33, dst). Status sumber TC di registry; rincian [sintesis/opini editor] kecuali definisi resmi platform.
- Tiap case punya bagian **Pengayaan case** (sumber LF, workflow, angka
  uji, anti-pattern, contoh, kaitan skill). Long-form documentary
  **masuk folder ini dan dibagi per model video**, bukan folder root
  terpisah: dokumenter di case 04, peta/kronologi di case 05, explainer
  panjang overlay case 03, seri overlay case 13, ukur referensi case 14,
  isian bersama [`worksheet-long-form.md`](worksheet-long-form.md).
- Angka (durasi, kata, hold) adalah **[usulan uji]**, titik mulai, bukan
  gerbang. Contoh dan nilai default lain: `../skills/beegnyc-editing-taste/references/mulai-cepat.md`,
  `../skills/beegnyc-editing-taste/references/contoh-tugas-nyata.md`.

## Langkah 0 — intake cepat (jawab sebelum memilih case)

Pakai tujuh pertanyaan intake di `../skills/beegnyc-editing-taste/references/mulai-cepat.md`, ditambah lima ini
**[opini editor]**:

1. **Pembawa utama:** VO, dialog/wawancara, musik, atau visual saja?
2. **Penonton:** bisu (feed) atau suara-pertama? Bila tidak disebut: ≤90
   detik = bisu, >90 detik = suara-pertama (default `../skills/beegnyc-editing-taste/references/mulai-cepat.md`).
3. **Durasi dan tempat putar:** 9:16 feed, YouTube horizontal, layar besar?
4. **Aset yang benar-benar ada:** footage asli, screen recording, data/peta,
   arsip pihak lain, hanya referensi?
5. **Apakah ada puncak tunggal** (angka, reveal, hasil akhir) yang seluruh
   video menuju ke sana?

Fakta produk/klien yang tidak diberikan = placeholder bertanda, bukan
karangan. Keputusan editing yang tidak disebut = default `../skills/beegnyc-editing-taste/references/mulai-cepat.md`,
dicatat sebagai asumsi di `../templates/decision-log.md`.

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
├─ F. Tugasnya BUKAN membuat video baru dari nol?
│   ├─ Meniru/melanjutkan gaya yang sudah ada .............. Case 13 Style replication
│   ├─ Memahami kenapa referensi bekerja ................... Case 14 Audit referensi
│   └─ Video sendiri bocor di tengah ....................... Case 15 Audit retensi
│
└─ G. Cara produksinya yang jadi masalah?
    ├─ Agent/AI mengedit, rasa tak konsisten ............... Case 18 Agentic/taste model (overlay genre)
    └─ Siaran panjang dipotong jadi klip ................... Case 19 Live stream repurpose
```

**Cabang G selalu overlay:** pilih case genre dulu, Case 18/19 ditumpuk di atasnya, tidak pernah menggantikan genre.

**Bila dua cabang genre cocok:** pilih case dengan pembawa informasi utama
(VO > dialog > musik > visual). Case kedua dipakai sebagai "overlay": ambil
hanya baris *tempo/audio* dan *risiko*-nya. Contoh: peta sejarah ber-VO =
Case 5 utama + overlay Case 3.

**Bila tidak ada yang cocok:** mulai dari routing skill utama, tulis beat
map, lalu catat di decision log bahwa jenis video ini belum punya case.

**Tiga gerbang lintas case** (berlaku sebelum urutan skill case mana pun):

1. **Klaim berisiko** (kesehatan/uang/hukum) tanpa bukti → aturan ketat
   `../skills/beegnyc-editing-taste/references/mulai-cepat.md` menang; beat klaim diganti, video tidak dibatalkan
   (kecuali seluruh produk hanya klaim itu).
2. **Bahan referensi** → angka/fakta referensi tidak disalin sebagai fakta
   video kita [22 hati-hati].
3. **Sumber lemah** → pakai strukturnya sebagai rencana kerja bertanda
   [hati-hati]; jangan jadikan alasan menolak aturan kuat.

---

## Daftar case (masing-masing diperdalam)

1. [Case 1 — Launch / demo pendek (feed, penonton bisu)](cases/01-launch-demo-pendek.md)
2. [Case 2 — Iklan produk (suasana/merek, bukan alur fitur)](cases/02-iklan-produk.md)
3. [Case 3 — Explainer ber-VO (1–10 menit, suara-pertama)](cases/03-explainer-vo.md)
4. [Case 4 — Dokumenter long-form (>10 menit, multi-bab)](cases/04-dokumenter-long-form.md)
5. [Case 5 — Map / timeline long-form (peta, rute, kronologi)](cases/05-map-timeline-long-form.md)
6. [Case 6 — Montage / travel (musik memimpin, tanpa VO)](cases/06-montage-travel.md)
7. [Case 7 — Vlog (suara pribadi, hari-hari)](cases/07-vlog.md)
8. [Case 8 — Tutorial / screen recording](cases/08-tutorial-screen-recording.md)
9. [Case 9 — Musik / performance (lagu, pertunjukan, acara)](cases/09-musik-performance.md)
10. [Case 10 — Wawancara / podcast clip](cases/10-wawancara-podcast-clip.md)
11. [Case 11 — Short vertical (retensi detik demi detik)](cases/11-short-vertical.md)
12. [Case 12 — Milestone / angka puncak](cases/12-milestone-angka-puncak.md)
13. [Case 13 — Style replication / seri bergaya](cases/13-style-replication-seri.md)
14. [Case 14 — Audit referensi (sebelum meniru)](cases/14-audit-referensi.md)
15. [Case 15 — Audit retensi video sendiri (hook kuat, tengah bocor)](cases/15-audit-retensi.md)
16. [Case 16 — Motion graphics / data explainer (AI atau kode)](cases/16-motion-graphics-data.md)
17. [Case 17 — Sinematik mood (lanskap, rasa kagum, tanpa VO)](cases/17-sinematik-mood.md)
18. [Case 18 — Agentic editing / taste model (overlay workflow)](cases/18-agentic-editing-taste-model.md)
19. [Case 19 — Live stream / webinar repurpose](cases/19-live-stream-repurpose.md)

## Cara memakai folder ini

1. Jawab intake di atas. 2. Jalankan decision tree → satu case utama
(+ overlay bila perlu). 3. Buka file case itu: ciri, skill
inti/pendukung/hindari, catatan tempo/audio/visual/QC, risiko, output,
varian, beat map, decision tree mini, angka uji, anti-pattern, checklist,
dan latihan. 4. Buka skill dalam urutan case. Video long-form isi
[`worksheet-long-form.md`](worksheet-long-form.md). 5. Catat keputusan di
[`templates/decision-log.md`](../templates/decision-log.md).

## Long-form dibagi per model video

| Model | Rumahnya | Isi |
|---|---|---|
| Dokumenter multi-bab | [Case 04](cases/04-dokumenter-long-form.md) | Radio cut, beat map, kurva pace, spotting, QC, contoh 24 mnt |
| Map/timeline | [Case 05](cases/05-map-timeline-long-form.md) | Satu peta satu pertanyaan, toggle darat, label, zoom |
| Explainer panjang | [Case 03](cases/03-explainer-vo.md) overlay 04 | Workflow 04 diperkecil, haiku, gambar/baris VO |
| Seri multi-episode | [Case 13](cases/13-style-replication-seri.md) overlay 04/05 | Profil gaya, motif, aturan angka seri sendiri |
| Audit/ukur referensi | [Case 14](cases/14-audit-referensi.md) | Frame-by-frame, ASL, kurva pace referensi |
| Isian per video | [`worksheet-long-form.md`](worksheet-long-form.md) | Beat map, kurva, spotting, ukur, QC |

