# 📂 Unterstützte Dateitypen

## Standard-Kategorien

Diese Kategorien sind in der `config.txt` vordefiniert und gelten für alle Sortierungen ohne Profil.

| Kategorie | Dateiendungen |
|---|---|
| **Bilder** | `jpg` `jpeg` `png` `gif` `bmp` `svg` `webp` `ico` `tiff` `tif` `heic` `raw` `cr2` `nef` |
| **Videos** | `mp4` `mkv` `avi` `mov` `wmv` `flv` `webm` `m4v` `mpeg` `mpg` |
| **Audio** | `mp3` `wav` `flac` `aac` `ogg` `wma` `m4a` `opus` |
| **Dokumente** | `pdf` `doc` `docx` `odt` `txt` `rtf` `md` |
| **Tabellen** | `xls` `xlsx` `csv` `ods` |
| **Praesentation** | `ppt` `pptx` `odp` |
| **Archive** | `zip` `tar` `gz` `bz2` `rar` `7z` `xz` |
| **Code** | `sh` `py` `js` `ts` `html` `css` `php` `java` `c` `cpp` `h` `rb` `go` `rs` `sql` |
| **Ausfuehrbar** | `exe` `dmg` `deb` `rpm` `appimage` |
| **Schriften** | `ttf` `otf` `woff` `woff2` |

---

## Profil: fotos

| Kategorie | Dateiendungen |
|---|---|
| **Bilder** | `jpg` `jpeg` `png` `gif` `svg` `webp` `heic` `raw` `cr2` `nef` `dng` `arw` `orf` |
| **Videos** | `mp4` `mov` `m4v` |
| **Metadaten** | `xmp` `thm` |
| **Bearbeitet** | `psd` `ai` `xcf` |

---

## Profil: buero

| Kategorie | Dateiendungen |
|---|---|
| **Rechnungen** | `pdf` |
| **Vertraege** | `pdf` `doc` `docx` `odt` |
| **Tabellen** | `xls` `xlsx` `csv` `ods` |
| **Praesentationen** | `ppt` `pptx` `odp` |
| **Briefe** | `doc` `docx` `odt` `txt` `rtf` |
| **Notizen** | `txt` `md` |
| **Archive** | `zip` `rar` `7z` |

---

## Profil: entwickler

| Kategorie | Dateiendungen |
|---|---|
| **Python** | `py` `pyw` |
| **JavaScript** | `js` `ts` `jsx` `tsx` |
| **Web** | `html` `css` `scss` `sass` |
| **Java** | `java` `class` `jar` |
| **C_Cpp** | `c` `cpp` `h` `hpp` |
| **Shell** | `sh` `bash` `zsh` |
| **Konfiguration** | `json` `yaml` `yml` `toml` `ini` `cfg` `env` |
| **Datenbanken** | `sql` `db` `sqlite` |
| **Dokumentation** | `md` `txt` `rst` |
| **Archive** | `zip` `tar` `gz` |

---

## Nicht erkannte Dateitypen → Sonstiges

Dateien mit Endungen, die in keiner Kategorie vorkommen, werden in den Ordner `Sonstiges/` verschoben.

Eigene Endungen können jederzeit in der [Konfiguration](Konfiguration) ergänzt werden.

---

## Groß-/Kleinschreibung

Dateiendungen werden immer in **Kleinbuchstaben** verglichen. `foto.JPG`, `foto.Jpg` und `foto.jpg` werden alle gleich behandelt.

---

## Versteckte Dateien

Dateien, deren Name mit `.` beginnt (z.B. `.DS_Store`, `.gitignore`), werden **immer ignoriert** – unabhängig von der Ignorier-Liste.
