---
name: 08-hobo-ae-flow-speed-ramp
description: Flow editing After Effects dari HOBO Ae — speed ramp dengan curve Time Remap agar gerakan menyambung antar-shot tanpa patah.
---

# 08 — HOBO Ae: Flow Speed Ramp, Curve Time Remap

## Sumber dan status
- https://www.youtube.com/watch?v=rLU8DswsFwc&t=172s · momen 2:52
- Status: `cek_live_chrome_pc` 2026-12-22 via Chrome PC. Isi terverifikasi: flow
  editing memakai speed ramp yang dibentuk curve pada Time Remap.
- Aturan di bawah sebatas teknik itu; detail angka curve adalah
  [sintesis] cara menerapkan, bukan kutipan persis tutorial.

## Prinsip [sintesis]
Flow bukan transisi efek. Flow adalah kecepatan gerakan yang tidak putus:
shot keluar melambat/mempercepat, shot masuk melanjutkan arah dan energi
yang sama, sehingga cut terasa satu gerakan. Speed ramp adalah alatnya,
curve Time Remap adalah cara mengendalikan ramp itu presisi per frame.

## Workflow [sintesis]
1. Pilih dua shot dengan arah gerak sama atau berlawanan yang disengaja.
   Tandai frame kontak: titik gerakan paling jelas (ayunan, putaran, dorong).
2. Aktifkan Time Remap pada klip keluar dan masuk. Buat keyframe di awal
   ramp, titik kontak, dan akhir ramp.
3. Bentuk curve, jangan linear: landai jauh dari kontak, curam mendekati
   kontak bila ingin hentakan, atau curam lalu landai bila ingin mendarat
   lembut. Curve menentukan rasa; ramp linear terasa mekanis.
4. Samakan kecepatan di kedua sisi cut. Kecepatan akhir shot keluar =
   kecepatan awal shot masuk. Bila beda jauh, mata membaca patah walau
   arahnya sama.
5. Ramp pendek dan bertujuan. Ramp panjang di semua shot membuat video
   mabuk dan menghilangkan aksen. Simpan ramp terbesar untuk beat terbesar.
6. Cek frame-by-frame di titik cut: tidak ada frame beku, lompat posisi,
   atau blur arah berbalik tanpa alasan.
7. Audio mengikuti: whoosh/riser hanya bila ramp memang aksen; ramp kecil
   cukup bunyi gerakan aslinya.

## Anti-pattern [sintesis]
- Speed ramp di setiap cut tanpa beat.
- Curve linear atau keyframe terlalu banyak sampai kecepatan bergetar.
- Ramp menutupi shot yang arah geraknya bertabrakan.
- Slow motion panjang tanpa informasi baru.
- Mengutip angka curve tertentu sebagai aturan tutorial ini.

## QC [sintesis]
Putar bisu: gerakan terasa menyambung? Putar normal: aksen bunyi jatuh di
titik kontak, bukan sebelum/sesudahnya? Tonton di layar kecil: arah gerak
tetap terbaca?
