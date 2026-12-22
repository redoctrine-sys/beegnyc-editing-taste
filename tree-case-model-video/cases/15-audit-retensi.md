# Case 15 — Audit retensi video sendiri (hook kuat, tengah bocor)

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

---

## Pendalaman case 15

### Varian / sub-case
Hook kuat tengah bocor; explainer bocor; dokumenter bocor; short bocor; vlog bocor; launch bocor.

### Beat map contoh
Kurva/contact sheet → tandai rentang → klasifikasi → satu perbaikan → render uji → bandingkan.

### Decision tree mini
Kosong→potong/isi beat. Berulang→hapus. Bingung→pertanyaan/label. Datar→bunyi/gerak bermakna.

### Angka uji
Satu perbaikan/titik; jangan tambah efek tanpa beat; uji hapus tambahan [usulan uji].

### Anti-pattern khusus
Diagnosis tanpa data; trik retensi pinjaman; mengoptimalkan metrik bukan penonton.

### Checklist produksi
- [ ] Peta bocor
- [ ] klasifikasi
- [ ] perbaikan
- [ ] pagar taste
- [ ] pass ulang.

### Latihan / uji
Perbaiki hanya titik bocor terbesar, render, nilai sebelum menyentuh titik lain.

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

- **Sumber baru relevan:** LF-08 info baru; LF-07 kurva pace; LF-01 emosi tak mendarat; LF-20 rehook hipotesis.
- **Workflow tambahan:** Titik bocor diklasifikasi dengan kurva: info berhenti, pace datar, emosi tak mendarat, atau bingung. Perbaikan sesuai sebab, satu per titik, ukur ulang.
- **Angka uji [usulan uji]:** Rentang info berhenti >45 dtk panjang/>5 dtk pendek ditandai; perbaikan pertama bukan tambah cut/rehook mekanis.
- **Anti-pattern tambahan:** Mempercepat titik bingung; menambah loop tanpa pertanyaan; mengorbankan taste.
- **Contoh [ilustratif]:** Bocor menit 3 ternyata info berhenti — ditambah bukti baru, pace dibiarkan.
- **Kaitan skill:** Skill 18, 02, 20, 14 (kelelahan audio).

## Pengayaan tree case 2026-12-22 [sintesis; status di registry TC]

Root skill direfer: [skill 26](../../skills/26-forensik-kurva-retensi/SKILL.md), [skill 27](../../skills/27-protokol-ukur-referensi/SKILL.md). Forensik kurva (26): label resmi Intro/Top/Spikes/Dips, typical retention sendiri, spike bingung vs dicintai, kelas terpenuhi, staircase chapter, struktural sebelum kosmetik, data belum cukup dilabel.

Sumber TC relevan dan tingkatnya hanya di [`status-sumber.md`](../../skills/beegnyc-editing-taste/references/status-sumber.md); engagement tidak membuktikan sebab-akibat, angka baru [usulan uji] kecuali definisi resmi platform.

## Pendalaman sumber penuh 2026-12-22

Sumber dibaca utuh: YouTube Help Content tab resmi [DP-43], YouTube Help performance resmi [DP-44], Guo dkk. 2014 [DP-09].

- **Urutan diagnosis:** definisi metrik + tanggal → packaging impressions/CTR → traffic source → kohort penonton (new/casual/regular) → typical retention 10 video sendiri → baru titik dip/spike [DP-43, DP-44].
- Intro ≥50% sesudah 30 dtk adalah definisi laporan "above typical", bukan target universal [DP-43].
- Dip diberi label skip-mungkin/exit-mungkin/terpenuhi/tidak diketahui; YouTube menggabungkan skip/exit, jangan klaim pasti [DP-43].
- AVD/APV berbasis engaged views; perubahan definisi co-views Nov 2026 dicatat, bandingkan periode berdefinisi sama [DP-44].
- Engagement time adalah proxy, bukan bukti perhatian aktif; satu metrik tidak cukup [DP-09]. Perbaikan pertama dari kelas terbesar: packaging, struktur, kejelasan, atau pace — bukan otomatis tambah cut.

Angka dari sumber di bagian ini [usulan uji] kecuali syarat/definisi resmi platform; status tiap DP hanya di registry.

Gerbang sumber: sebelum temuan audit dijadikan aturan, jalankan [38 audit sumber & engagement](../../skills/38-audit-sumber-engagement/SKILL.md); tingkat sumber hanya di registry.
