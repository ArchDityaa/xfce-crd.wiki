# Development

Panduan menambah atau mengubah step workflow tanpa membuat YAML kembali panjang.

## Struktur direktori

```
scripts/
├── xfce/              # 1 skrip per step xfce24.yml
│   ├── lib/logging.sh
│   ├── lib/xfconf-set.py
│   └── set-resolution.sh
├── crd-web-auth.py    # server form otorisasi (helper bersama)
└── safe-upgrade.sh    # helper anti-putus-sesi (helper bersama)

assets/
└── xfce/              # apt pins, .desktop, session, autostart
    ├── apt/
    ├── autostart/
    ├── desktop/
    └── session/
```

Aturan penting:

- Skrip step tidak dipakai bersama antar workflow (repo ini hanya punya satu,
  tetapi aturan tetap dijaga agar mudah menambah varian lain).
- Helper yang memang lintas varian hanya `scripts/safe-upgrade.sh` dan
  `scripts/crd-web-auth.py`.
- `scripts/xfce/lib/` khusus varian XFCE.

## Konvensi skrip step

Nama file: `NN-nama-step.sh`, mengikuti urutan step di YAML.

Header wajib:

```bash
#!/usr/bin/env bash
# <asal/penjelasan singkat> -- step: <Nama Step>
set -euo pipefail

SCRIPT_DIR="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)"
REPO_ROOT="$(cd -- "$SCRIPT_DIR/../.." && pwd)"
```

- `set -euo pipefail` wajib untuk skrip step.
- `REPO_ROOT` dipakai untuk mengakses `assets/`.
- Jangan menambah `cd` global; gunakan path absolut dari `$REPO_ROOT`.
- Helper yang berjalan **di dalam sesi desktop** (mis. `set-resolution.sh`)
  tidak memakai `pipefail`; isinya dipertahankan seperti aslinya.
- Pemanggilan `lib/xfconf-set.py` yang menulis `/etc/xdg/...` **wajib via
  `sudo`** (file milik root).

## Cara menambah step baru

1. Tambahkan step di workflow:

   ```yaml
   - name: Nama Step
     run: bash "$GITHUB_WORKSPACE/scripts/xfce/NN-nama-step.sh"
   ```

   Step yang butuh input tetap memakai `env:` seperti biasa.

2. Buat `scripts/xfce/NN-nama-step.sh` dengan header di atas.
3. Kalau butuh file statis (config, `.desktop`, template sesi), taruh di
   `assets/xfce/...` dan pasang dengan:

   ```bash
   sudo install -D -m 0644 "$REPO_ROOT/assets/xfce/..." /tujuan/file
   ```

   Untuk file milik user runner:

   ```bash
   sudo install -D -m 0644 -o runner -g runner "$REPO_ROOT/assets/..." /home/runner/...
   ```

4. **Jangan** menulis heredoc di YAML atau di skrip. Pindahkan isinya ke aset.

## Template dengan placeholder

Template yang memuat UID runner tidak disimpan sebagai file jadi. Gunakan
placeholder lalu render dengan `sed`:

| Placeholder | Arti |
|---|---|
| `@RUNNER_UID@` | UID user `runner` |

Contoh:

```bash
sed -e "s|@RUNNER_UID@|$RUNNER_UID|g" \
  "$REPO_ROOT/assets/xfce/session/chrome-remote-desktop-session.in" \
  | sudo -u runner tee /home/runner/.chrome-remote-desktop-session > /dev/null
```

## Validasi lokal

```bash
pip install yamllint
yamllint .
find scripts assets -name '*.sh' -print0 | xargs -0 shellcheck -x
python3 -m py_compile scripts/crd-web-auth.py scripts/xfce/lib/xfconf-set.py
python3 -m unittest discover -s tests
actionlint -ignore SC2016 -ignore SC2034 -ignore SC2012
```

`.shellcheckrc` sudah menonaktifkan temuan yang memang disengaja
(`SC2016`, `SC2034`, `SC2012`) dan mengatur `source-path=SCRIPTDIR`.

## Checklist PR

- [ ] YAML tetap ringkas (tidak ada heredoc / blok shell panjang)
- [ ] Skrip baru punya header + `set -euo pipefail`
- [ ] Aset baru berada di `assets/xfce/`
- [ ] `bash -n`, `shellcheck -x`, `yamllint`, `actionlint` lulus
- [ ] `python3 -m unittest discover -s tests` lulus
- [ ] Menjalankan workflow minimal sampai tahap instalasi/konfigurasi
- [ ] Dokumentasi terkait diperbarui (README, `docs/`, atau Wiki)
