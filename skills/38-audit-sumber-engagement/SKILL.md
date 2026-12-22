---
name: 38-audit-sumber-engagement
description: P0 root skill — audit sumber YouTube/X/artikel berengagement tinggi sebelum jadi aturan editing: pisahkan objek, klaim, bukti, dan transfer konteks. Direfer case 14,15,18.
---

# 38 — Audit Sumber & Engagement (P0)

## Kartu skill
- **Fungsi:** Menilai apakah sumber populer layak jadi aturan, prinsip hati-hati, atau hanya hipotesis — sebelum masuk skill/case.
- **Kapan pakai:** Menambah root skill/case dari YouTube, X, artikel; engagement tinggi menggoda untuk disalin mentah.
- **Use case:** case 14,15,18; gerbang semua pengayaan tree case.
- **Input:** Link/sumber, angka engagement apa adanya, konteks format sumber.
- **Output:** Baris registry (tingkat+bukti+batas) + keputusan pakai/tolak/uji.
- **Skill terkait:** 20,27 ukur referensi; 26 forensik retensi; 37 taste model. Status hanya di registry [`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md).

## Workflow
1. **Pisahkan tiga hal:** objeknya populer ≠ klaimnya benar ≠ tekniknya transfer ke format kita.
2. **Baca isi, bukan judul/snippet:** transkrip/artikel penuh > chapter/deskripsi > snippet/mirror. Yang tidak terbaca dinyatakan tidak terbaca.
3. **Catat engagement apa adanya** (views/like/bookmark, tanggal) sebagai sinyal perhatian, bukan bukti sebab-akibat.
4. **Cek kepentingan:** vendor, agensi penjual jasa, SEO, riset platform sendiri → turunkan tingkat; definisi resmi platform dicatat sebagai definisi, bukan target.
5. **Uji transfer:** konteks sumber (iklan 30 dtk, MOOC, film dialog) vs case tujuan; angka konteks asal tidak diimpor mentah, jadi [usulan uji] lokal.
6. **Tulis baris registry dulu**, baru skill/case merefer kodenya; file lain tidak menyatakan status sendiri.
7. **Istilah pasar vs istilah internal:** bila frasa kita tidak ditemukan literal di sumber (mis. "tree case model video" di X), nyatakan itu sintesis internal — jangan mengklaimnya istilah/standar sumber.

## Decision / decision tree
Tingkat dan kriteria penilaiannya hanya di registry — terapkan kriteria di sana, jangan menduplikasinya di sini. Tidak terbaca? jangan karang isi. **P0 = prioritas routing**, bukan bobot bukti.

## Contoh
Post X agentic editing berengagement tinggi → objek+istilah taste model tercatat (TC-33), teknik rinci tidak diklaim; yang masuk skill 37 adalah sintesis workflow kita, ditandai begitu.

### Audit tercatat DP-56 (2026-12-22)
| Gerbang | Hasil |
|---|---|
| Objek | Artikel X @startupideaspod, ringkasan metode tamu Victor Guo |
| Cakupan | Artikel penuh via Chrome PC; locator Create/Measure di arsip bukti |
| Engagement | angka saat cek hanya di registry DP-56 — sinyal perhatian saja |
| Kepentingan | Podcast/kreator membahas metode viral; bukan eksperimen terkendali |
| Transfer | Metode taste→skill + video referensi + satu variabel boleh diuji case 18; angka hook/pertumbuhan tidak diimpor |
| Keputusan | Masuk registry DP-56; status hanya di registry; arsip [`arsip-bukti-dp56-dp57.md`](../beegnyc-editing-taste/references/arsip-bukti-dp56-dp57.md) |

## Angka uji
[usulan uji] 1 sumber = 1 baris registry; klaim angka tanpa metode = hipotesis; aturan baru wajib 1 uji di footage sendiri sebelum jadi kebiasaan.

## Anti-pattern
Engagement = bukti; menyalin angka platform kedaluwarsa; mengatribusikan kalimat ke kreator dari ringkasan pihak ketiga; status dinyatakan di banyak file lalu berbeda.

## Checklist
- [ ] Isi terbaca / tidak terbaca dinyatakan
- [ ] Engagement dicatat apa adanya + tanggal
- [ ] Kepentingan sumber dicek
- [ ] Transfer konteks diuji
- [ ] Baris registry ditulis sebelum skill

## Latihan
Audit satu video viral: tulis objek, klaim, bukti, dan satu uji transfer; bandingkan tingkatmu dengan registry.

## QC
Lulus bila pembaca bisa menelusur tiap aturan ke baris registry dan tahu batasnya; gagal bila popularitas menggantikan bukti.

## Sumber dan batas klaim
Metode [sintesis/opini editor] dari praktik registry LF/TC repo ini; contoh audit X TC-33 dan audit tercatat DP-56 di atas. File ini tidak menyatakan status sumber mana pun.

## Pendalaman sumber penuh 2026-12-22

Standar bukti dua sumbu E×T + kepentingan I (lihat registry): definisi/angka platform kedaluwarsa wajib tanggal, platform menilai diri sendiri, snippet tak pernah dasar prinsip.

Angka dari sumber di bagian ini [usulan uji] kecuali syarat/definisi resmi platform; status tiap DP hanya di registry.
