# Roadmap

Dokumen hidup. Urutan bukan janji tanggal; prioritas bisa berubah berdasarkan
hasil run dan masukan.

## Selesai

- **Validasi end-to-end XFCE 24.04** — run
  [47286242123](https://github.com/ArchDityaa/xfce-crd/actions/runs/47286242123):
  instalasi → sesi → registrasi → verify → keep-alive berhasil; device `xfce`
  dapat diakses.
- **Optimasi build** — probe mirror paralel, upgrade beranggaran, cache `.deb`.
- **Dokumentasi parity dengan gnome-crd** — README ID/EN, FAQ, troubleshooting,
  performance, adding-screenshots, aset gambar, Wiki.

## Berikutnya

- **Baseline performa terpublikasi** — cantumkan angka RAM/CPU dari Job Summary
  run stabil di `docs/performance.md` (selain tabel target).
- **Screenshot asli** — isi `docs/images/` lalu aktifkan blok screenshot di
  README (lihat `docs/adding-screenshots.md`).
- **Pemeriksaan tautan markdown di CI** — deteksi tautan/anchor mati otomatis.
- **Panduan pengembangan di repo** — pindahkan inti halaman
  [Development](Development) ke `docs/development.md` agar ikut review PR.

## Ide / belum diprioritaskan

- Evaluasi deduplikasi helper dengan varian `*-crd` lain.
- Dukungan opsi tema (vanilla ↔ Catppuccin) sebagai input workflow.
- Penjadwalan run berkala untuk mendeteksi perubahan upstream (CRD, paket
  Ubuntu) lebih awal.
- Health-check lanjutan (mis. restart `xfwm4` terpisah dari sesi).

## Kriteria selesai untuk perubahan workflow

1. `actionlint`, `yamllint`, `bash -n`, `shellcheck` lulus.
2. `python3 -m unittest discover -s tests` lulus.
3. Tidak ada heredoc atau blok shell panjang di YAML.
4. Skrip step punya header + `set -euo pipefail`.
5. Minimal satu run nyata melewati tahap instalasi/konfigurasi.
6. Dokumentasi terkait diperbarui (README, `docs/`, atau Wiki).
