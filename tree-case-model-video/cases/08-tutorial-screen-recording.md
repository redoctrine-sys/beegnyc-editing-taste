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

