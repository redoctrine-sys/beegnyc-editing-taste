# Case 8 — Tutorial / screen recording

**Ciri/intake:** mengajar langkah demi langkah; layar utama; penonton ingin
bisa mengikuti; VO atau teks instruksi.

**Skill:**
- *Inti:* resep screen recording di skill utama (crop statis, kursor
  subjek) → 05 (sub-beat: keadaan awal → satu aksi → perubahan → makna) →
  14 (VO primer) → 12 (click kecil).
- *Pendukung:* 02, 15 [hati-hati] (VO terlindungi), 18 [hati-hati] bila
  penonton pergi di langkah panjang, 21 [hati-hati] untuk seri.
- *Hindari:* 07, 08, 13, 22; impact dan riser (tutorial bukan reveal).

**Catatan khusus:**
- *Tempo:* satu aksi per sub-beat; kursor cepat di perjalanan, pelan saat
  mendekati target; perubahan ditahan sampai terdaftar.
- *Audio:* VO jelas, musik sangat tipis atau tanpa; click hemat, jangan
  menusuk.
- *Visual:* zoom statis terencana sebelum cut; penanda sebelum aksi, bukan
  sesudah bingung; warna UI apa adanya.
- *QC:* small-screen — UI terbaca di ±360 px; ikuti langkah dari video
  sendiri (uji "bisa diikuti bisu?" bila ada label langkah).

**Risiko:** zoom cepat saat membaca; langkah loncat; data sensitif di layar
(token, email, kunci); versi UI kedaluwarsa.

**Output:** daftar langkah (satu aksi per sub-beat) + rencana crop + label
langkah + catatan data sensitif yang disamarkan.

---

---

## Pendalaman case 8

### Varian / sub-case
Tutorial aplikasi; coding walkthrough; tutorial fisik; onboarding; troubleshooting; kursus seri.

### Beat map contoh
Hasil akhir → prasyarat → langkah 1..n (awal→aksi→perubahan→makna) → kesalahan umum → recap/checklist.

### Decision tree mini
Penonton harus membaca? kamera diam. Langkah gagal? tunjukkan cabang troubleshooting. Data sensitif? samarkan sebelum edit.

### Angka uji
Satu aksi/sub-beat; label langkah ditahan kata/3+1; UI terbaca 360px [usulan uji].

### Anti-pattern khusus
Zoom mengejar kursor; langkah loncat; click menusuk; versi UI tak disebut.

### Checklist produksi
- [ ] Daftar langkah
- [ ] rencana crop
- [ ] samarkan data
- [ ] uji ikuti dari video sendiri.

### Latihan / uji
Minta orang baru mengikuti tutorial bisu; catat detik pertama ia berhenti.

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

- **Sumber baru relevan:** LF-09 Orient/Prove/Move; LF-08 info baru; LF-11 kata seperlunya.
- **Workflow tambahan:** Tiap langkah: Orient (hasil langkah ini), Prove (tunjukkan, bukan ceritakan), Move (langkah berikut). Layar berhenti bergerak saat penonton harus membaca/meniru.
- **Angka uji [usulan uji]:** Satu aksi per langkah; hold hasil langkah N kata/3 + 1 dtk; rentang tanpa info/aksi baru dipotong.
- **Anti-pattern tambahan:** Kursor berputar sambil VO panjang; zoom saat membaca menu; musik menutupi bunyi klik penting.
- **Contoh [ilustratif]:** Orient 'sekarang ekspor' → Prove klik berurutan dengan hold hasil → Move 'cek file-nya' → bukti file terbuka.
- **Kaitan skill:** Skill 09, 12, 15, 05 (keterbacaan bisu).

## Pengayaan tree case 2026-12-22 [sintesis; status di registry TC]

Root skill direfer: [skill 24](../../skills/24-beban-kognitif-signaling/SKILL.md). Desain rewatch/skim bukan tonton lurus: chapter kata pencarian penonton, hasil langkah ditahan untuk ditiru, dip bisa berarti menemukan langkah. Action envelope orientasi→pendekatan→klik→respons→konfirmasi; context sebelum zoom; gerak kontinu > slide statis; VO menjelaskan pikiran > membaca menu; signaling hemat (24).

Sumber TC relevan dan tingkatnya hanya di [`status-sumber.md`](../../skills/beegnyc-editing-taste/references/status-sumber.md); engagement tidak membuktikan sebab-akibat, angka baru [usulan uji] kecuali definisi resmi platform.

## Pendalaman sumber penuh 2026-12-22

Sumber dibaca utuh: van der Meij & van der Meij 2013 PDF [DP-24], van der Meij dkk. 2017 open access [DP-25], YouTube Help Video Chapters resmi [DP-26].

- **Tutorial vs reference:** tutorial = belajar mandiri sesudahnya, wajib practice; reference = job aid saat bekerja, boleh konseptual [DP-24].
- **Preview dibatasi:** goal + konsep saja; preview komprehensif menurunkan coverage karena penonton merasa sudah tahu [DP-25]. Uji drop preview→langkah 1.
- **Pause refleksi 2–5 dtk** di batas sub-tugas [usulan uji, DP-24], label hasil, practice prompt interleaved, practice file/state awal [DP-25].
- **Review contoh permukaan berbeda, struktur sama** — jangan ulang rekaman sama [DP-25].
- Chapter resmi: 00:00, minimal 3 timestamp, minimal 10 dtk/chapter; judul = kata tugas penonton [DP-26].

Angka dari sumber di bagian ini [usulan uji] kecuali syarat/definisi resmi platform; status tiap DP hanya di registry.

Root skill terkait: [39 preview-demonstrasi-praktik-tutorial](../../skills/39-preview-demonstrasi-praktik-tutorial/SKILL.md).
