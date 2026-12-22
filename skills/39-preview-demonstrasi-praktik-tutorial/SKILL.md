---
name: 39-preview-demonstrasi-praktik-tutorial
description: Workflow tutorial software/screen recording — preview terbatas, demonstrasi sinkron, pause refleksi, praktik interleaved, review contoh berbeda, chapter rewatch. Direfer case 08.
---

# 39 — Preview–Demonstrasi–Praktik Tutorial

## Kartu skill
- Fungsi: membuat penonton bisa mengerjakan sendiri sesudah menonton, bukan hanya merasa paham.
- Kapan pakai: tutorial software, screen recording prosedural, onboarding tugas.
- Use case: case 08 tutorial; dipinjam case 03 explainer prosedural.
- Input: tugas + sub-tugas, state awal, practice file, daftar langkah.
- Output: video berchapter + practice prompt + review contoh berbeda.
- Status sumber: registry `status-sumber.md` baris DP-24, DP-25, DP-26 — satu-satunya tempat status dinyatakan.

## Workflow
1. Bedakan tutorial (mandiri sesudahnya) vs reference (job aid saat bekerja) [DP-24].
2. Preview terbatas: goal + konsep, jangan tunjukkan seluruh solusi; preview komprehensif menurunkan coverage [DP-25].
3. Demonstrasi sinkron aksi-narasi, interface setia, suara manusia [DP-24].
4. Pause refleksi 2–5 dtk di batas sub-tugas [usulan uji, DP-24], label hasil.
5. Practice interleaved dengan starting condition + end goal + practice file identik struktural; video tetap bisa diakses saat praktik [DP-25].
6. Review contoh permukaan berbeda, struktur sama — jangan ulang rekaman sama [DP-25].
7. Chapter resmi 00:00, ≥3, ≥10 dtk/chapter, judul kata tugas penonton [DP-26].

## Decision
- Coverage drop preview→langkah 1 besar → preview dipangkas ke konsep saja.
- Penonton gagal praktik di langkah yang sama → tambah pause/label di batas itu, bukan tambah penjelasan konseptual di tengah aksi.

## Contoh
Sebelum: preview menampilkan hasil akhir + semua menu yang akan diklik; penonton merasa sudah tahu dan berhenti. Sesudah: preview hanya masalah + konsep kunci; langkah pertama tetap memberi informasi baru.

## Angka uji
Pause 2–5 dtk, chapter ≥10 dtk (syarat resmi) — pause [usulan uji], chapter syarat platform [DP-26].

## Anti-pattern
Preview = ringkasan solusi; review = putar ulang rekaman sama; practice diblokir akses videonya; chapter judul internal tim.

## Checklist
- [ ] Tutorial/reference dinyatakan
- [ ] Preview tanpa solusi utuh
- [ ] Pause + label tiap sub-tugas
- [ ] Practice file/state awal tersedia
- [ ] Review contoh berbeda
- [ ] Chapter resmi terpenuhi

## QC
Penonton uji menyelesaikan tugas tanpa bertanya di langkah yang sudah didemonstrasikan; gagal di satu langkah = perbaiki batas sub-tugas itu, bukan seluruh video.

## Sumber dan batas klaim
DP-24, DP-25 riset pendidikan software (tingkat di registry); DP-26 dokumentasi resmi platform. Status hanya di registry.
