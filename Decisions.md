# Decisions

Catatan keputusan desain (ringkas). Format: konteks → keputusan → konsekuensi.

## ADR-001 — Ekstraksi 1:1 per step

**Konteks:** workflow besar berisi ratusan baris shell sulit direview dan
di-lint. Ingin YAML ringkas tanpa mengubah perilaku.

**Keputusan:** setiap blok `run:` substantif dipindahkan ke
`scripts/xfce/NN-step.sh`. Skrip step tidak dipakai bersama antar varian,
meskipun isinya mirip.

**Konsekuensi:**

- (+) tiap varian bisa diubah tanpa memengaruhi yang lain; diff mudah
  ditelusuri.
- (+) paritas dengan versi lama bisa diverifikasi baris per baris.
- (−) ada duplikasi yang harus dijaga manual.

## ADR-002 — Isi statis masuk `assets/`

**Konteks:** heredoc di YAML sulit direview, tidak bisa di-lint, dan membuat
workflow sangat panjang.

**Keputusan:** pin apt, `.desktop`, template sesi, dan autostart disimpan
sebagai file di `assets/xfce/`, lalu dipasang dengan `install -D`.

**Konsekuensi:**

- (+) YAML ringkas; aset bisa dibuka/diedit seperti file biasa.
- (+) aset ikut `bash -n`/`shellcheck` bila berupa skrip.
- (−) perubahan aset harus menjaga path tujuan dan permission yang benar.

## ADR-003 — Template memakai placeholder

**Konteks:** sesi CRD membutuhkan UID user `runner`, yang baru diketahui saat
runtime.

**Keputusan:** file disimpan dengan placeholder `@RUNNER_UID@`, lalu dirender
dengan `sed` saat dipasang.

**Konsekuensi:**

- (+) aset tetap statis dan aman direview.
- (−) rendering harus diuji saat mengubah template.

## ADR-004 — `.shellcheckrc` untuk temuan yang disengaja

**Konteks:** `SC2016` (literal `$`), `SC2034` (variabel warna/path tidak selalu
dipakai), dan `SC2012` (`ls` untuk menampilkan info) muncul terus dan sama
dengan ignore di `actionlint`.

**Keputusan:** disematkan di `.shellcheckrc`, ditambah
`external-sources=true` dan `source-path=SCRIPTDIR` agar `lib/logging.sh`
diikuti.

**Konsekuensi:**

- (+) CI dan lint lokal konsisten.
- (−) temuan tersebut tidak lagi terlihat; jangan menambah pengecualian baru
  tanpa alasan jelas.

## ADR-005 — Wiki sebagai pintu masuk

**Konteks:** Wiki GitHub terpisah dari repo: tidak ikut PR, CI, atau clone.
Dokumentasi teknis tetap butuh review.

**Keputusan:** Wiki dipakai sebagai halaman navigasi dan ringkasan; detail
teknis tetap di `docs/` dan README. Setiap halaman Wiki menautkan ke sumber di
repo.

**Konsekuensi:**

- (+) pengunjung punya titik masuk yang ramah.
- (−) isi Wiki bisa tertinggal; jaga tetap ringkas dan tautkan, jangan
  menduplikasi detail.

## ADR-006 — Performance-first: compositor off & daemon minim

**Konteks:** sesi CRD memakai software rendering (llvmpipe, tanpa GPU).
Compositor, screensaver, power-manager, gvfs, dan tray applet menambah biaya
CPU/RAM tanpa manfaat di VM sekali pakai.

**Keputusan:** compositor xfwm4 off (`use_compositing=false`,
`vblank_mode=0`), `xfce4-screensaver`/`light-locker`/`xfce4-power-manager`/
`gvfs*`/`nm-applet` tidak dipasang (dipurge), blanking diatur `xset`.

**Konsekuensi:**

- (+) CPU idle ~0%, RAM baseline lebih rendah, input lebih responsif.
- (−) tidak ada bayangan/transisi, trash/network Thunar nonaktif, tanpa lock
  screen. Semua bisa diaktifkan kembali (lihat `docs/performance.md`).

## ADR-007 — Tema vanilla dark, tanpa unduhan

**Konteks:** tema kustom (Catppuccin + ikon Papirus) menambah waktu build dan
RAM, serta tidak diperlukan untuk target performa.

**Keputusan:** pakai `Adwaita-dark` (fallback `Greybird-dark`/`Xfce-dark`),
ikon/kursor default, ditulis ke xfconf system-wide via `xfconf-set.py`.

**Konsekuensi:**

- (+) build lebih cepat, tanpa dependensi tema pihak ketiga.
- (−) tampilan lebih polos; pengguna dapat mengganti tema saat sesi berjalan.

## ADR-008 — Tunnel berlapis + window dari tunnel siap

**Konteks:** Cloudflare quick tunnel bisa membalas HTTP 429 pada IP runner
bersama (run 47284254184), menggagalkan otorisasi.

**Keputusan:** coba `cloudflared` (quic/http2) dengan backoff, lalu fallback
`localhost.run` (`*.app.lhr.life`) dan `serveo.net`
(`*.serveousercontent.com`) via SSH. Jendela otorisasi dihitung **dari saat
tunnel siap**, bukan dari awal script.

**Konsekuensi:**

- (+) otorisasi tetap bisa dilakukan saat quick tunnel dibatasi.
- (−) ada tiga jalur yang harus dijaga pola URL-nya (diuji terhadap output
  nyata).

## ADR-009 — `libxtst6` dari questing untuk CRD 159

**Konteks:** CRD 159 menuntut `libxtst6 >= 2:1.2.5`, sedangkan Ubuntu 24.04
(noble) hanya menyediakan `2:1.2.3`; instalasi gagal (run 47277335036).

**Keputusan:** step install CRD mendeteksi kegagalan, mengambil `libxtst6`
2:1.2.5 dari **questing** (26.04) dengan path yang dicari dinamis dari indeks
`Packages`, lalu retry; fallback terakhir `--no-install-recommends`.

**Konsekuensi:**

- (+) instalasi CRD 159 berhasil di noble tanpa pin versi rapuh.
- (−) bergantung pada mirror questing; bila berubah, path dicari ulang secara
  dinamis.

## ADR-010 — Mirror probe paralel + upgrade beranggaran

**Konteks:** mirror default (azure) bisa sangat lambat — `apt-get upgrade`
12 menit (run 47279690119).

**Keputusan:** probe paralel 6 mirror resmi (file `dists/noble/Release`),
pilih tercepat, tulis ulang sumber (deb822 + legacy), validasi `apt-get
update` dengan rollback; upgrade dua fase dengan batas unduh
`UPGRADE_DL_BUDGET` (default 300 s) dan fase pasang `--no-download`.

**Konsekuensi:**

- (+) `Prepare System` turun dari ~12 menit ke ~1,5 menit.
- (−) bila semua mirror lambat, full upgrade dilewati (aman; install
  berikutnya tetap menarik versi terbaru yang dibutuhkan).
