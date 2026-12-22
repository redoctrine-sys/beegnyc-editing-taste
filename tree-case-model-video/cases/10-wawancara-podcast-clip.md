# Case 10 — Wawancara / podcast clip

**Ciri/intake:** orang berbicara; klip pendek diambil dari rekaman panjang;
sering dipakai sebagai konten feed.

**Skill:**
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

---

## Pendalaman case 10

### Varian / sub-case
Podcast clip; wawancara tokoh; panel; testimonial; vox pop; klip debat.

### Beat map contoh
Pernyataan hook → konteks minimal → penyempurna/bukti → reaksi → penutup yang menggemakan hook.

### Decision tree mini
Kutipan berubah arti bila dipotong? kembalikan konteks. Hook hanya sensasi? pilih pernyataan substantif.

### Angka uji
Klip 30–90 dtk; caption hook terbaca bisu; dialog primer; filler dipotong secukupnya [usulan uji].

### Anti-pattern khusus
Out of context; SFX mengubah nada; musik menutup dialog; atribusi salah.

### Checklist produksi
- [ ] Beat klip
- [ ] alasan cut 4 faktor
- [ ] izin
- [ ] cek konteks asli
- [ ] mute hook.

### Latihan / uji
Buat dua klip dari wawancara sama: satu sensasi, satu substantif; nilai risiko konteksnya.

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

- **Sumber baru relevan:** LF-14 urutan Murch; LF-11 haiku (potong kata); LF-01 hold reaksi.
- **Workflow tambahan:** Klip wawancara dipadatkan haiku: buang kata tanpa membuang makna; cut reaksi ditimbang emosi di atas kontinuitas. Hold sesudah kalimat besar sebelum potongan berikutnya.
- **Angka uji [usulan uji]:** Satu gagasan per klip; hold reaksi 0,5–1,5 dtk; subtitle tidak menutupi wajah/reaksi.
- **Anti-pattern tambahan:** Memotong semua jeda sampai napas hilang; cut di tengah emosi demi durasi; konteks dipotong sampai makna berubah.
- **Contoh [ilustratif]:** Pertanyaan singkat → jawaban inti → hold reaksi pewawancara → kalimat penutup yang menggemakan awal.
- **Kaitan skill:** Skill 04, 02, 18, 20 untuk audit klip.

## Pengayaan tree case 2026-12-22 [sintesis; status di registry TC]

Root skill direfer: [skill 31](../../skills/31-dialogue-clip-integrity/SKILL.md), [skill 26](../../skills/26-forensik-kurva-retensi/SKILL.md). Dialogue integrity (31): tiga produk klip, taksonomi momen, konteks minimum+adil sendiri, reframing ikut pembicara, caption alat baca, reaksi sesudah inti pikiran, izin dibedakan. Skor AI kandidat saja.

Sumber TC relevan dan tingkatnya hanya di [`status-sumber.md`](../../skills/beegnyc-editing-taste/references/status-sumber.md); engagement tidak membuktikan sebab-akibat, angka baru [usulan uji] kecuali definisi resmi platform.

## Pendalaman sumber penuh 2026-12-22

Sumber dibaca utuh: Media Strategy Lab playbook [DP-30], NexusCut [DP-31], Smooth Clip [DP-32]. Vendor/agensi: angka = [usulan uji], bukan bukti kausal.

- **Yield jujur + anti-padding:** episode lemah mungkin hanya 3–4 klip; padding merusak rata-rata kanal [DP-30].
- **Cold-open decision tree:** hook mandiri → mulai di hook; hook bergantung → mundur satu kalimat atau masuk lewat pertanyaan host yang dipangkas [DP-31]. Ini menyelesaikan konflik antar-sumber, bukan memilih satu.
- **Audio-first order:** trim handle, ratakan level, buang overlap, baru cut gambar [DP-31]. Log timestamp saat rekam; batch per tahap; nama file = klaimnya [DP-32].
- Empat tes momen: nol konteks, arc lengkap, klaim spesifik, selamat sebagai transkrip telanjang [DP-30].
- Metrik: view-through + downstream episode vs alasan seleksi; sesudah 10 episode data sendiri mengalahkan best practice generik [DP-30].

Angka dari sumber di bagian ini [usulan uji] kecuali syarat/definisi resmi platform; status tiap DP hanya di registry.
