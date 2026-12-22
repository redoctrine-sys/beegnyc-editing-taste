# Case 14 — Audit referensi (sebelum meniru)

**Ciri/intake:** ada video referensi; ingin tahu kenapa ia bekerja sebelum
dipakai sebagai acuan.

**Skill:**
- *Inti:* 20 [hati-hati] (contact sheet per beat, dibaca sebagai komik
  bisu) → 05 (beat/perubahan tahu) → 21 [hati-hati] bila gaya dilanjutkan.
- *Pendukung:* 02, 14 (bunyi apa yang membuat klik), 18 [hati-hati]
  (titik bocor referensi), 22 [hati-hati] bila ada puncak angka.
- *Hindari:* menyimpulkan niat editor referensi; menyalin angka referensi
  sebagai fakta produk kita.

**Catatan khusus:**
- *Tempo:* frame mati (tanpa figure-out baru) = kandidat potong di edit
  sendiri.
- *Audio:* tulis bunyi yang membuat penonton menyimpulkan sesuatu; jangan
  asumsi layer yang tidak terdengar.
- *Visual:* kesimpulan sebagai aturan yang bisa diuji ("hold angka ≥1
  detik"), bukan klaim tentang kreatornya.
- *QC:* tiap aturan diuji pada footage sendiri sebelum jadi kebiasaan
  [hipotesis].

**Risiko:** isi referensi tidak terbaca dan ditebak; salah baca teknik;
hak cipta.

**Output:** contact sheet bertimestamp + daftar aturan uji + kandidat frame
mati. Contoh: Contoh 4.

---

---

## Pendalaman case 14

### Varian / sub-case
Audit launch referensi; audit dokumenter; audit short viral; audit gaya; audit sound; audit pacing.

### Beat map contoh
Contact sheet → shot log → figure-out per beat → bunyi klik → aturan uji → terapkan ke footage sendiri.

### Decision tree mini
Isi tak terbaca? tandai, jangan tebak. Aturan belum diuji? hipotesis. Angka referensi? bukan fakta kita.

### Angka uji
Frame per beat; frame mati ditandai; tiap aturan punya uji sendiri [usulan uji].

### Anti-pattern khusus
Menyimpulkan niat kreator; menyalin teknik tanpa fungsi; hak cipta.

### Checklist produksi
- [ ] Contact sheet timestamp
- [ ] aturan uji
- [ ] kandidat frame mati
- [ ] hasil uji footage sendiri.

### Latihan / uji
Audit video sendiri dengan metode sama sebelum mengaudit referensi orang.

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

- **Sumber baru relevan:** LF-07 ukur frame-by-frame; LF-02 ASL; LF-20/21 hipotesis/snippet tidak jadi bukti.
- **Workflow tambahan:** Audit referensi dilengkapi tabel ukur dan contact sheet; kesimpulan butuh ≥2 referensi seformat. Klaim SEO/snippet ditandai hipotesis, bukan temuan audit.
- **Angka uji [usulan uji]:** ASL per segmen, hold terpanjang, info/menit tercatat; aturan calon vs opini editor dipisah.
- **Anti-pattern tambahan:** Meniru permukaan satu video; mengarang engagement; menyimpulkan sebab dari korelasi format.
- **Contoh [ilustratif]:** Dua explainer diukur: pola hold dan info baru yang sama jadi calon aturan; sisanya opini.
- **Kaitan skill:** Skill 20, 02, 18, 21.

---

## Latihan ukur referensi long-form

1. Pilih referensi long-form; ukur frame-by-frame [LF-07]: tiap cut,
   ASL per bab, hold terpanjang + yang berubah di frame.
2. Gambar kurva pace referensi (ASL + info-baru/menit) dan assembly
   sendiri di sumbu sama; beda terbesar = hipotesis perbaikan pertama.
3. Sepuluh baris VO: gambar mengulang kata atau menambah bukti/rasa?
4. Ulangi format berbeda (dokumenter wawancara vs video peta). Aturan
   muncul di keduanya baru calon aturan; sisanya [opini editor].
Isian: [`../worksheet-long-form.md`](../worksheet-long-form.md) bagian 4.

## Pengayaan tree case 2026-12-22 [sintesis; status di registry TC]

Root skill direfer: [skill 27](../../skills/27-protokol-ukur-referensi/SKILL.md), [skill 26](../../skills/26-forensik-kurva-retensi/SKILL.md). Protokol ukur (27): aturan hitung tertulis, distribusi bukan ASL saja, profil sekuensial, uji diskriminan ≥2 seformat+1 pembeda, engagement dicatat bertanggal tanpa klaim sebab, audit video bernama pertanyaan sempit.

Sumber TC relevan dan tingkatnya hanya di [`status-sumber.md`](../../skills/beegnyc-editing-taste/references/status-sumber.md); engagement tidak membuktikan sebab-akibat, angka baru [usulan uji] kecuali definisi resmi platform.

## Pendalaman sumber penuh 2026-12-22

Sumber dibaca utuh: Salt Statistical Film Analysis [DP-40], Salt Metrics in Cinemetrics [DP-41], Cutting/DeLong/Nothelfer 2010 PDF [DP-42].

- **Form audit wajib:** definisi shot, inklusi title/credit, fps/speed, medium/crop, metode deteksi + verifikasi manual, error diketahui [DP-40, DP-42]. Deteksi otomatis saja tak cukup (±95% hit/5% false alarm dikutip paper).
- **Tabel minimum:** N shot, durasi terhitung, ASL, median, STD, Cv, median/ASL, % <1 dtk, shot terpanjang, histogram, profil per sequence [DP-41].
- **Shuffle test trendline:** urutan acak berdistribusi sama bisa berwiggle meyakinkan; bila wiggle acak mirip, klaim struktur gugur [DP-41].
- Outlier long take adalah ciri keputusan, jangan dibuang agar distribusi rapi; Cv >1,9 menandai campuran long take + cutting biasa [DP-41].
- Normalisasi variabel kategoris per-500-shot/persen dengan ambang tertulis [DP-40]. Batas: Hollywood invisible style, jangan generalisasi ke explainer [DP-42].

Angka dari sumber di bagian ini [usulan uji] kecuali syarat/definisi resmi platform; status tiap DP hanya di registry.

Gerbang sumber: sebelum temuan audit dijadikan aturan, jalankan [38 audit sumber & engagement](../../skills/38-audit-sumber-engagement/SKILL.md); tingkat sumber hanya di registry.
