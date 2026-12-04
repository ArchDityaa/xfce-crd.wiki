# Architecture

## Prinsip

Workflow YAML hanya berisi orkestrasi: trigger, cache, `env`, `if`, dan satu
pemanggilan skrip per step. Seluruh logika berada di `scripts/`, sedangkan isi
statis berada di `assets/`.

```
.github/workflows/xfce24.yml
        │  run: bash "$GITHUB_WORKSPACE/scripts/xfce/NN-step.sh"
        ▼
scripts/xfce/NN-step.sh
        │  install -D ... "$REPO_ROOT/assets/xfce/..."
        ▼
assets/xfce/
```

## Peta workflow

### XFCE 24.04 — X11 (performance-first)

- Workflow: [`xfce24.yml`](https://github.com/ArchDityaa/xfce-crd/blob/main/.github/workflows/xfce24.yml)
- Skrip: [`scripts/xfce/`](https://github.com/ArchDityaa/xfce-crd/tree/main/scripts/xfce)
- Aset: [`assets/xfce/`](https://github.com/ArchDityaa/xfce-crd/tree/main/assets/xfce)
- Session: `xfce4-session` X11 (exec langsung), device CRD `xfce`
- User: `runner` (sudo NOPASSWD), akses `/dev/kvm` lewat udev rule

## Alur 18 step

1. **Prepare System** — timezone WIB, matikan apt-daily/unattended, probe
   paralel mirror tercepat (rollback bila gagal), upgrade beranggaran waktu,
   hapus snap/needrestart.
2. **System Performance Tuning** — sysctl + `irqbalance`.
3. **Install XFCE Desktop** — paket minimal; purge power-manager/screensaver/
   gvfs/nm-applet.
4. **Setup Remote User** — user `runner`, sudo NOPASSWD, udev KVM.
5. **Install Google Chrome**.
6. **Install VS Code**.
7. **Install OpenCode CLI**.
8. **Install OpenCode Desktop**.
9. **Install Chrome Remote Desktop** — fallback `libxtst6` questing bila CRD
   menuntut `>= 2:1.2.5`.
10. **Sync apt cache** — siapkan cache `.deb` untuk disimpan.
11. **Configure CRD XFCE Session** — template sesi + `xset` + retry `xrandr`.
12. **Configure XFCE Performance** — compositor off, vsync off, sounds off.
13. **Install Safe Upgrade Helper** — `safe-upgrade` + shortcut Desktop.
14. **Configure Dark Theme** — `Adwaita-dark` (tanpa unduhan).
15. **Configure CRD PIN** — PIN dari secret/env.
16. **Authorize & Register (Web UI)** — form lokal + tunnel (Cloudflare →
    localhost.run → serveo), registrasi device.
17. **Verify Installation** — cek sesi/komponen + baseline performa.
18. **Keep Alive** — watchdog `xfce4-session` + `xfwm4` sampai batas 6 jam.

## Helper

| File | Fungsi |
|---|---|
| `scripts/safe-upgrade.sh` | Pengganti `apt upgrade` agar sesi CRD tidak putus |
| `scripts/crd-web-auth.py` | Server form otorisasi (token, status, validasi perintah) |
| `scripts/xfce/lib/logging.sh` | Helper log step (`step`, `run_quiet`, `ok`, `warn`) |
| `scripts/xfce/lib/xfconf-set.py` | Tulis/baca channel xfconf system-wide (idempoten) |

## Aset per kategori

| Kategori | Contoh |
|---|---|
| `apt/` | `99-speed.conf`, pin `99-no-snap.pref` |
| `session/` | template `.chrome-remote-desktop-session` |
| `desktop/` | shortcut `.desktop` (Safe Upgrade, dll.) |
| `autostart/` | `set-resolution.desktop` |

## CI

[`lint.yml`](https://github.com/ArchDityaa/xfce-crd/blob/main/.github/workflows/lint.yml)
menjalankan:

1. `actionlint` — struktur workflow + shellcheck untuk blok `run:`.
2. `yamllint` — semua YAML.
3. `bash -n` — sintaks seluruh `scripts/` dan `assets/`.
4. `shellcheck -x` — seluruh skrip, mengikuti file yang di-source.
5. `py_compile` + `unittest` — helper Python dan form otorisasi.
