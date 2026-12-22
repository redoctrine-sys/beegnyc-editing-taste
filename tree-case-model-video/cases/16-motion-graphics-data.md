# Case 16 — Motion graphics / data explainer (AI atau kode)

**Ciri/intake:** konten berupa grafik, angka, diagram; animasi dihasilkan
lewat kode/AI; konsistensi banyak scene.

**Skill:**
- *Inti:* 10 [hati-hati] (fondasi desain + aset kustom dulu, AI/kode
  menggerakkan, polish manusia terakhir) → 11 (warna fungsional) → 14 →
  12.
- *Pendukung:* 05 (beat > gerakan), 02, 15 [hati-hati], 21 [hati-hati]
  (profil gaya agar konsisten antar-sesi), 06 [hati-hati] (transisi
  bertujuan).
- *Hindari:* 07/08 (jarang relevan), efek dekoratif, "slop" generik.

**Catatan khusus:**
- *Tempo:* gerak punya akselerasi dan settle; satu perubahan data = satu
  beat; tahan hasil agar terbaca.
- *Audio:* click untuk detail kecil, whoosh hemat; VO primer bila ada.
- *Visual:* token palet/tipografi/grid dikunci; hierarki tetap terbaca saat
  frame dibekukan; uji pada layar terkecil.
- *QC:* freeze-frame, small-screen, mute test; cek angka cocok data sumber.

**Risiko:** grafik menyesatkan (skala, potong sumbu); gerak tanpa hierarki;
iterasi kode berulang tanpa keputusan desain.

**Output:** token desain + storyboard per beat + scene motion + daftar data
yang diverifikasi.

---

---

## Pendalaman case 16

### Varian / sub-case
Data explainer; diagram animasi; infografik; UI motion; peta data; grafik AI/kode.

### Beat map contoh
Pertanyaan data → token desain → keadaan awal → satu perubahan/beat → perbandingan → kesimpulan hold.

### Decision tree mini
Skala menyesatkan? perbaiki sumbu. Gerak tanpa hierarki? bekukan frame. Iterasi kode tanpa keputusan? kunci token.

### Angka uji
Satu perubahan data=1 beat; hasil ditahan terbaca; small-screen lulus [usulan uji].

### Anti-pattern khusus
Slop generik; sumbu dipotong; semua elemen bergerak; angka tak cocok sumber.

### Checklist produksi
- [ ] Token
- [ ] storyboard
- [ ] daftar data diverifikasi
- [ ] freeze-frame
- [ ] mute.

### Latihan / uji
Buat versi statis tiap beat; animasi hanya yang mengubah pemahaman.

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

- **Sumber baru relevan:** LF-19 satu grafik satu pertanyaan (hipotesis); LF-05 satu kalimat satu gerakan; LF-24 toggle manusia.
- **Workflow tambahan:** Scene data dirancang per pertanyaan; label=yang diucapkan; gerakan mengikuti kalimat; selingi manusia/konteks nyata sebelum grafik datar.
- **Angka uji [usulan uji]:** Satu gerakan per kalimat; label N kata/3 + 1 dtk; freeze-frame hierarki terbaca; uji grafik terus 60–90 dtk.
- **Anti-pattern tambahan:** Semua data tampil sekaligus; animasi saat membaca; angka tanpa konteks manusia.
- **Contoh [ilustratif]:** Grafik naik satu pertanyaan → manusia yang terkena dampaknya → kembali grafik akibatnya.
- **Kaitan skill:** Skill 10, 11, 12, 02.

## Pengayaan tree case 2026-12-22 [sintesis; status di registry TC]

Root skill direfer: [skill 25](../../skills/25-kongruensi-gerak-data/SKILL.md), [skill 24](../../skills/24-beban-kognitif-signaling/SKILL.md), [skill 35](../../skills/35-angka-bergerak-counter/SKILL.md). Kongruensi gerak (25): frame tengah grafik valid, rescale dipisah, mark identity, tanpa dimensi bersama jangan morph, satu afek per beat, staging sederhana. Workflow scene=unit render ulang, token dikunci sebelum iterasi.

Sumber TC relevan dan tingkatnya hanya di [`status-sumber.md`](../../skills/beegnyc-editing-taste/references/status-sumber.md); engagement tidak membuktikan sebab-akibat, angka baru [usulan uji] kecuali definisi resmi platform.

## Pendalaman sumber penuh 2026-12-22

Sumber dibaca utuh: Heer & Robertson 2007 PDF [DP-45], Segel & Heer 2010 PDF [DP-46], Tversky dkk. 2002 PDF [DP-47], Amini dkk. CHI 2015 PDF [DP-48], transkrip penuh Rosling BBC [DP-49].

- **Label ganda per scene:** jenis transisi Heer (view/substrate/filtering/ordering/timestep/schema) + fungsi naratif Amini (Establisher/Initial/Peak/Release); scene tanpa fungsi dipotong [DP-45, DP-48].
- **Staging sederhana default:** tahap ±1 dtk [usulan uji konteks eksperimen], stagger anti-occlusion, gridline landmark dipertahankan saat rescale, rescale pisah dari value change [DP-45].
- **Uji statis setara:** animasi sering tak mengalahkan statis setara; bila small multiples/hold menyampaikan sama baik, animasi harus membuktikan nilai tambah tracking/estimasi [DP-47].
- Pre-training sumbu/encoding sebelum play; split rata-rata bila klaim soal ketimpangan [DP-49]. Repetisi fakta kunci dalam bentuk berbeda di Release [DP-46, DP-48].
- Tanpa dimensi bersama jangan morph — pakai static/dissolve [DP-45].

Angka dari sumber di bagian ini [usulan uji] kecuali syarat/definisi resmi platform; status tiap DP hanya di registry.
