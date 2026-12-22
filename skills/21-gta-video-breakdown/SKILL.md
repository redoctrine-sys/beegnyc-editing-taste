---
name: 21-gta-video-breakdown
description: GTA video breakdown — prompt replikasi gaya: profil konteks gaya agar cut dan look konsisten ditiru agent/editor.
---

# 21 — GTA: Style Replicating Prompt

## Sumber dan status
- https://quickest-seed-e77.notion.site/GTA-video-breakdown-23801074825d80b6b155f1571f27f653
- Status: `cek_live_chrome_pc` 2026-12-22 via Chrome PC.
- Isi terverifikasi: breakdown cut GTA dan style replicating context
  profile/prompt. Rincian template [sintesis].

## Prinsip [sintesis]
Gaya tidak ditiru dari kesan, tapi dari profil konteks tertulis: aturan
cut, look, bunyi, dan larangan yang cukup spesifik sehingga editor/agent
lain menghasilkan video yang terasa satu dunia tanpa menonton contohnya
berulang kali.

## Isi profil konteks gaya [sintesis]
Tulis sebagai prompt yang bisa ditempel ke agent/editor:
1. **Dunia**: satu kalimat rasa/genre dan referensi visualnya.
2. **Cut**: kapan cut, seberapa cepat, transisi yang dipakai/dilarang,
   hubungan gerakan antar-shot.
3. **Kamera/frame**: jarak shot dominan, sudut, gerakan kamera, komposisi.
4. **Warna/cahaya**: palet, kontras, aksen warna, yang dimute.
5. **Bunyi**: musik, SFX grammar, hening, level VO.
6. **Teks/grafis**: font rasa, posisi, kapan muncul, kapan dilarang.
7. **Larangan**: tiga sampai lima hal yang langsung merusak gaya.
8. **Contoh beat**: satu urutan beat contoh dari hook sampai payoff.

## Workflow [sintesis]
1. Bedah contoh jadi contact sheet (skill 20), catat pola yang berulang.
2. Ubah pola jadi aturan profil di atas; aturan tanpa contoh frame ditandai
   dugaan.
3. Uji profil: buat potongan baru hanya dari profil, tanpa membuka contoh.
4. Bandingkan hasil uji dengan contoh; selisih terbesar = aturan profil
   yang kurang spesifik, perbaiki profilnya, bukan hasil ujinya saja.

## Anti-pattern [sintesis]
- Profil berisi kata sifat tanpa aturan ("sinematik, engaging, viral").
- Menyalin permukaan (font/warna) tanpa aturan cut dan bunyi.
- Profil terlalu panjang sampai tidak ada yang membacanya sebelum edit.
- Mengklaim gaya tertiru tanpa uji potongan baru.

## QC [sintesis]
Editor/agent baru bisa bekerja hanya dari profil? Hasil uji dikenali sebagai
dunia yang sama di layar kecil dan bisu?
