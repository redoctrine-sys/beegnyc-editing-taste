# Case 19 — Live stream / webinar repurpose (siaran panjang jadi klip)

**Ciri/intake:** bahan 1–4 jam live/webinar/konferensi/game stream; output klip pendek + ringkasan; momen bagus tersebar dan konteksnya mudah hilang.

**Skill:**
- *Inti:* 31 dialogue clip integrity → 26 forensik retensi → 05 beats/muted → 02 flow.
- *Pendukung:* 10 caption/motion token, 14 hierarki audio, 18 titik bocor [hati-hati], 37 taste model bila klip diproduksi agent.
- *Hindari:* memotong kalimat di tengah klaim; hook dari momen yang konteksnya dibuang; angka engagement klip orang lain sebagai target.

**Catatan khusus:**
- *Tempo:* klip dibuka di perubahan tahu/rasa, bukan awal topik; konteks minimum satu kalimat.
- *Audio:* dialog bersih dulu, musik/SFX sesudah; room tone dijaga antar-potongan.
- *Visual:* caption terbaca bisu, wajah/reaksi sebagai jangkar, overlay hanya penanda konteks.
- *QC:* uji bisu (klaim terbaca), uji konteks (penonton baru tidak salah paham), uji integritas (makna tidak berubah dari siaran).

**Risiko:** clickbait mengkhianati isi; hak klip pihak lain; momen viral tanpa konteks menyesatkan.

**Output:** daftar momen bertimestamp + klip per momen + caption + catatan konteks/hak.

---

## Pendalaman case 19

### Varian / sub-case
Podcast live (pasangan case 10), webinar tutorial (08), konferensi/panel, game stream, live shopping, siaran berita.

### Beat map contoh
Pindai transcript/chat spike → tandai perubahan tahu/rasa → konteks minimum → hook → bukti/reaksi → payoff → CTA/penunjuk siaran penuh.

### Decision tree mini
Momen kuat tapi konteks panjang? ringkasan 1 kalimat di caption. Klaim berisiko? terapkan tiga gerbang lintas case di tree README. Hak tidak jelas? jangan terbitkan.

### Angka uji
[usulan uji] klip 30–90 dtk; konteks ≤1 kalimat; caption tiap klaim kunci; 3 QC di atas lulus semua.

### Anti-pattern khusus
Potong di tengah kalimat; reaksi orang lain ditempel seolah menjawab; judul menjanjikan yang tidak ada di klip.

### Checklist produksi
- [ ] Timestamp momen + alasan
- [ ] Konteks minimum
- [ ] Caption bisu terbaca
- [ ] Hak/izin jelas
- [ ] Integritas makna dicek ke siaran

### Latihan / uji
Ambil 10 menit siaran, buat 3 kandidat klip, uji ke penonton baru: paham tanpa penjelasan?

### Overlay kombinasi
Genre asal menentukan overlay (10/08/11); case ini mengatur pemindaian dan integritas klip. Catat di [`templates/decision-log.md`](../../templates/decision-log.md).

## Pengayaan tree case 2026-12-22 [sintesis; status di registry TC]

Root skill direfer: [31](../../skills/31-dialogue-clip-integrity/SKILL.md), [26](../../skills/26-forensik-kurva-retensi/SKILL.md), [37](../../skills/37-taste-model-agentic-editing/SKILL.md). Sumber TC-21/TC-22 relevan; tingkat hanya di [`status-sumber.md`](../../skills/beegnyc-editing-taste/references/status-sumber.md); skala kanal pihak ketiga bukan izin klip dan bukan target.

## Pendalaman sumber penuh 2026-12-22

Sumber dibaca utuh: lives-stream.com [DP-52], digitals.live [DP-53], slimer.live [DP-54], refinery.live [DP-55]. Vendor workflow: prinsip dan angka klip/menit = [hipotesis/usulan uji], bukan aturan.

- **Tiga fase:** sebelum live (brief repurpose, segmentasi berchapter, clean master terpisah, metode marker, overlay crop-safe), saat live (marker berlabel, ulangi konteks keras-keras, biarkan pikiran selesai), sesudah live (clip map → lima gerbang + skor → master bersih → variasi platform → QC mandiri → arsip) [DP-52, DP-55].
- **Taksonomi output:** archive/highlight/clip/short/tulisan; konteks >1 kalimat naik kelas jadi chapter long-form [DP-53].
- Lima gerbang kandidat **[hipotesis uji — sumber vendor, tingkat di registry]**: konteks cepat, payoff delivered, satu ide, aksi terlihat sesudah crop, izin/keamanan [DP-54]. Highlight reel disusun naratif, bukan urutan siaran [DP-54].
- Cek hak musik untuk upload edit terpisah dari izin live, dan info privat layar/chat [DP-52].
- Rentang klip antar-sumber konflik: aturan anti-padding case 10 menang atas kuota.

Angka dari sumber di bagian ini [usulan uji] kecuali syarat/definisi resmi platform; status tiap DP hanya di registry.
