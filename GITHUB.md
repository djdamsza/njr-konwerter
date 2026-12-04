# Repozytorium GitHub — NJR Konwerter

Konwerter NJR to **osobny produkt** — trzymaj go w **osobnym** repozytorium (np. `djdamsza/njr-konwerter`), bez mieszania z Imprezja Quiz ani innymi aplikacjami.

Repozytorium już istnieje. Klon:

```bash
git clone git@github.com:djdamsza/njr-konwerter.git
cd njr-konwerter
```

Struktura: [`README.md`](README.md), `editor/`, `scripts/`, `VERSION`.

## CI

Workflow: [`.github/workflows/verify.yml`](.github/workflows/verify.yml) — sprawdza obecność dokumentacji i uprawnienia skryptów (bez pełnego buildu PyInstaller).

Build binariów: [`.github/workflows/njr-konwerter-build.yml`](.github/workflows/njr-konwerter-build.yml).

## Release

1. `git tag -a v1.0.0 -m "NJR Konwerter 1.0"` → `git push origin v1.0.0`
2. **Releases → Create release** — dołącz binaria z `releases/` jako **assets** (samych dużych plików nie commituj do gałęzi — patrz `.gitignore`).
