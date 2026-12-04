# XFCE-CRD — XFCE + Chrome Remote Desktop

Menjalankan **desktop XFCE 4.18 ringan** di GitHub-hosted runner, lalu diakses
dari browser lewat **Chrome Remote Desktop** — tanpa install apa pun di
komputer sendiri. Fokus repo ini: **performance-first** (daemon minim,
compositor off, tuning kernel).

Wiki ini adalah **pintu masuk dokumentasi pengembangan**. Detail teknis dan
panduan pengguna tetap berada di repo utama agar ikut version control, review
PR, dan CI.

## Mulai cepat

- [README (ID)](https://github.com/ArchDityaa/xfce-crd/blob/main/README.md)
- [README (EN)](https://github.com/ArchDityaa/xfce-crd/blob/main/README.en.md)
- [Troubleshooting](https://github.com/ArchDityaa/xfce-crd/blob/main/docs/troubleshooting.md)
- [FAQ](https://github.com/ArchDityaa/xfce-crd/blob/main/docs/faq.md)
- [Performa & tuning](https://github.com/ArchDityaa/xfce-crd/blob/main/docs/performance.md)
- [Menambah screenshot](https://github.com/ArchDityaa/xfce-crd/blob/main/docs/adding-screenshots.md)

## Workflow

| Workflow | Runner | Desktop | Device CRD | File |
|---|---|---|---|---|
| XFCE 24.04 | `ubuntu-24.04` | XFCE 4.18 (X11) | `xfce` | [`xfce24.yml`](https://github.com/ArchDityaa/xfce-crd/blob/main/.github/workflows/xfce24.yml) |

Satu workflow, satu alur: fork → enable Actions → Run workflow → form
otorisasi web → authorize → device terdaftar → connect.

## Dokumentasi pengembangan

- **[Development](Development)** — konvensi skrip, aset, dan cara menambah step
- **[Architecture](Architecture)** — peta workflow → skrip → aset dan alur step
- **[Roadmap](Roadmap)** — rencana pengembangan berikutnya
- **[Decisions](Decisions)** — keputusan desain yang sudah diambil

## Prinsip

1. Workflow YAML tetap ringkas: satu step = satu skrip.
2. Isi statis disimpan di `assets/`, bukan heredoc di YAML.
3. Skrip step tidak dipakai bersama antar workflow; helper lintas workflow
   hanya `safe-upgrade.sh` dan `crd-web-auth.py`.
4. Performance-first: daemon minim, compositor off, tema vanilla, tuning
   kernel.
5. Semua perubahan lewat PR dan divalidasi CI (`actionlint`, `yamllint`,
   `shellcheck`, `py_compile`, `unittest`).

## Status

Terverifikasi 4 Desember 2026 (run
[47286242123](https://github.com/ArchDityaa/xfce-crd/actions/runs/47286242123)):
registrasi sukses, device `xfce` dapat diakses, baseline performa tercetak di
Job Summary.
