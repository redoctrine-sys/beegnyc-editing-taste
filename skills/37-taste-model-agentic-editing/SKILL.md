---
name: 37-taste-model-agentic-editing
description: P0 root skill — mengubah catatan revisi/taste jadi aturan terukur untuk agent editing, loop evaluasi, dan pagar anti-slop. Direfer case 18 dan semua case saat edit dikerjakan agent.
---

# 37 — Taste Model & Agentic Editing (P0)

## Kartu skill
- **Fungsi:** Menangkap taste editor sebagai model keputusan yang bisa dijalankan agent: contoh baik/buruk, aturan angka, pengecualian, dan uji penerimaan — bukan sekadar prompt "buat yang bagus".
- **Kapan pakai:** Edit dikerjakan/dibantu agent/AI; revisi berulang dengan catatan yang sama; gaya harus konsisten antar-tangan (case 13/18).
- **Use case:** case 18 utama; overlay di atas case genre yang dipilih (tautan masuk dari case 18/19; case lain membuka skill ini lewat routing skill utama).
- **Input:** 3–10 contoh edit disetujui + 3 ditolak, catatan revisi mentah, brief, decision log.
- **Output:** Taste model tertulis (aturan + angka uji + contoh + larangan) + skor QC per draft.
- **Skill terkait:** 18,19 rasa; 20 contact sheet; 21 profil gaya; 27 ukur referensi; 33 style guide; 38 audit sumber. Status sumber TC-33/LF-22/DP-56/DP-57 hanya di registry [`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md).

## Asal skill ini
Lahir dari audit X 2026-12-22; temuan dan batasnya dinyatakan di registry TC-33/LF-22/DP-56/DP-57 — baca baris itu sebelum mengutip apa pun soal X. **P0 = prioritas routing** (dibaca dulu saat agent mengedit), bukan bobot bukti.

## Workflow
1. **Kumpulkan pasangan kontras + set referensi berlabel:** draft ditolak vs diterima untuk beat yang sama; tulis *satu* perbedaan keputusan per pasangan (tempo, jangkar, bunyi, hold). Video referensi diberi label per lapisan musik/SFX/hening/transisi/detail visual sebelum aturan ditulis [DP-56 bagian Create untuk taste→skill+video referensi; label per lapisan DP-57 transkrip 0:00–0:51].
2. **Ubah kata sifat jadi aturan terukur:** "lebih punchy" → mis. aksi mendarat ≤2 frame dari beat accent, hold hasil ≥1 dtk [usulan uji]; angka konteks sumber (mis. gap iklan LF-22) tidak diimpor mentah.
3. **Tulis pengecualian:** kapan aturan dilanggar (puncak emosi, klaim berisiko, bukti harus terbaca) — model tanpa pengecualian menghasilkan slop rapi.
4. **Loop pass satu variabel:** draft → QC bisu/audio-saja/frame beku → catatan per beat (bukan kesan umum) → revisi tepat satu tuas per pass [DP-56 bagian Measure] → catat di decision log. Mengubah dua tuas sekaligus membatalkan atribusi hasil pass itu.
5. **Uji buta:** potongan baru tanpa label dibandingkan contoh disetujui; agent/editor lain harus mengenali dunia yang sama (case 13/21).
6. **Bekukan versi:** taste model diberi versi+tanggal; perubahan aturan dicatat alasannya, bukan ditimpa diam-diam.

## Decision / decision tree
Catatan revisi berulang ≥2×? naikkan jadi aturan model. Aturan bertabrakan dengan bukti/klaim? bukti menang. Agent menghasilkan rata-rata aman? tambah pasangan kontras + larangan, bukan tambah kata sifat.

## Contoh
"Transisinya norak" → aturan: transisi hanya bila tujuan tertulis (06); default cut bersih; satu pengecualian puncak per video [usulan uji]. Draft berikut dinilai dari aturan itu, bukan selera sesaat.

## Angka uji
[usulan uji] ≥3 pasangan kontras sebelum aturan dikunci; 1 tuas per pass; QC 3 mode (bisu/audio/frame) tiap draft; aturan tanpa contoh = belum masuk model.

## Anti-pattern
Prompt rasa tanpa contoh; menyalin angka konteks lain; model = daftar larangan saja; agent menilai draftnya sendiri tanpa uji buta; mengubah taste model di tengah seri tanpa versi.

## Checklist
- [ ] Pasangan kontras terkumpul
- [ ] Tiap aturan punya angka/contoh/pengecualian
- [ ] Loop pass + decision log jalan
- [ ] Uji buta lulus
- [ ] Versi model tercatat

## Latihan
Ambil 5 catatan revisi lama, ubah jadi 5 aturan terukur, uji ke draft berikutnya; catat aturan yang gagal sebagai [opini editor].

## QC
Lulus bila editor/agent baru menghasilkan draft yang dikenali satu dunia tanpa penjelasan lisan; gagal bila taste hanya hidup di kepala satu orang.

## Sumber dan batas klaim
TC-33, LF-22, DP-56 dan DP-57 (tingkat di registry) di registry; tingkat/izin pakai hanya di sana. Arsip bukti DP-56/57: [`arsip-bukti-dp56-dp57.md`](../beegnyc-editing-taste/references/arsip-bukti-dp56-dp57.md). Rincian operasional [sintesis/opini editor]; engagement tidak membuktikan sebab-akibat.

## Pendalaman sumber penuh 2026-12-22

Satu variabel per iterasi: metode didukung DP-56 (sekunder, konteks short/viral — metodenya saja, bukan angka hook-nya); akhir dirancang [sintesis/opini editor] dari case 01/11/12. Set video referensi [DP-56], diberi label per lapisan [DP-57]. Anti-pattern: mengimpor uji hook viral ke beat long-form.

Angka dari sumber di bagian ini [usulan uji] kecuali syarat/definisi resmi platform; status tiap DP hanya di registry.
