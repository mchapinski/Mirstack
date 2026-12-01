# Mirstack

**PL** | [EN below](#english)

Mirstack to darmowy program (freeware, użytek niekomercyjny) do obróbki nagrań planet: stackowanie z wyrównaniem lokalnym, **derotacja** (składanie stacków z różnych chwil do jednego czasu), obróbka (dekonwolucja, wavelety, kolor), animacje obrotu planety oraz praca „na żywo" w trakcie nagrywania w SharpCap (Windows).

![Mirstack](logo.png)

## Pobieranie

Najnowsza wersja: **[Releases → latest](../../releases/latest)**

| System | Plik |
|---|---|
| Windows 10/11 64-bit | `Mirstack_setup_<wersja>.zip` – rozpakuj i uruchom `Install-Mirstack.cmd` |
| Linux Mint / Ubuntu / Debian i pochodne | `Mirstack_linux_<wersja>.tar.gz` – `tar xzf …`, `cd Mirstack_linux`, `bash install.sh` |

Instalatory nie wymagają uprawnień administratora (na Linuksie bez `sudo`): tworzą prywatne środowisko Pythona i pobierają biblioteki (ok. 200–300 MB, potrzebny internet).

## Co potrafi

- Wejście: pliki **SER** (kolorowe, Bayer RAW8/16, także RGB/BGR), **AVI** (np. z PIPP, FireCapture), archiwa ZIP; długie nagrania można ciąć na kawałki.
- Stackowanie serii plików, superstack z derotacją planety, wyostrzanie i kolor z gotowymi presetami (Jowisz, Saturn, Mars i inne), animacje.
- Sesje (jedna noc = jeden katalog), Automat sesji, eksport pod WinJUPOS, raport HTML.
- Interfejs PL/EN, ciemne motywy (w tym czerwony „Noc" przy teleskopie).

Wersja dla Linuksa ma rdzeń programu; bez integracji z SharpCap (korektor dryfu, odczyt położenia).

## Dokumentacja i dyskusja

- Instrukcja: `INSTRUKCJA_PL.md` / `MANUAL_EN.md` (w paczce instalacyjnej).
- Wątek i pytania: [Astropolis – TODO: wstaw link do wątku].

## Licencja

Freeware, **wszelkie prawa zastrzeżone**. Wolno używać bezpłatnie do celów prywatnych, niekomercyjnych oraz przekazywać dalej kompletny, niezmieniony pakiet. Pełny tekst: `LICENSE.txt` (PL/EN). Program jest dostarczany „tak jak jest", bez gwarancji – rób kopie plików SER.

© 2026 Mirosław Chąpiński

---

## English

Mirstack is a free (freeware, non-commercial use) program for processing planetary recordings: stacking with local alignment, **derotation** (combining stacks from different moments to one time), processing (deconvolution, wavelets, colour), planet-rotation animations and a live mode while recording in SharpCap (Windows).

### Download

Latest version: **[Releases → latest](../../releases/latest)**

| System | File |
|---|---|
| Windows 10/11 64-bit | `Mirstack_setup_<version>.zip` – unpack and run `Install-Mirstack.cmd` |
| Linux Mint / Ubuntu / Debian and derivatives | `Mirstack_linux_<version>.tar.gz` – `tar xzf …`, `cd Mirstack_linux`, `bash install.sh` |

The installers need no administrator rights (no `sudo` on Linux): they create a private Python environment and download the libraries (about 200–300 MB, internet required).

### Features

- Input: **SER** files (colour, Bayer RAW8/16, also RGB/BGR), **AVI** (e.g. from PIPP, FireCapture), ZIP archives; long recordings can be split into chunks.
- Batch stacking, superstack with planet derotation, sharpening and colour with ready presets (Jupiter, Saturn, Mars and others), animations.
- Sessions (one night = one folder), session Automat, WinJUPOS export, HTML report.
- PL/EN interface, dark themes (including the red "Night" theme for use at the telescope).

The Linux version contains the core program; no SharpCap integration (drift corrector, position reader).

### Documentation and discussion

- Manual: `MANUAL_EN.md` / `INSTRUKCJA_PL.md` (inside the installation package).
- Thread and questions: [Astropolis – TODO: link to the thread].

### Licence

Freeware, **all rights reserved**. Free for personal, non-commercial use; you may pass on the complete, unmodified package. Full text: `LICENSE.txt` (EN/PL). The program is provided "as is", without warranty – keep backups of your SER files.

© 2026 Mirosław Chąpiński
