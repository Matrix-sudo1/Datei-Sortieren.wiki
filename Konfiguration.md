# ⚙️ Konfiguration

## config.txt – Eigene Kategorien

Die Datei `config.txt` legt fest, welche Dateiendungen in welche Ordner sortiert werden.

### Syntax

```
KategorieName=endung1 endung2 endung3
```

- Eine Kategorie pro Zeile
- Endungen ohne Punkt, durch Leerzeichen getrennt
- Groß-/Kleinschreibung bei Endungen wird ignoriert
- Zeilen mit `#` sind Kommentare

### Standard-config.txt

```ini
# ============================================
#  Datei-Sortierer – Konfiguration
# ============================================
Bilder=jpg jpeg png gif bmp svg webp ico tiff tif heic raw cr2 nef
Videos=mp4 mkv avi mov wmv flv webm m4v mpeg mpg
Audio=mp3 wav flac aac ogg wma m4a opus
Dokumente=pdf doc docx odt txt rtf md
Tabellen=xls xlsx csv ods
Praesentation=ppt pptx odp
Archive=zip tar gz bz2 rar 7z xz
Code=sh py js ts html css php java c cpp h rb go rs sql
Ausfuehrbar=exe dmg deb rpm appimage
Schriften=ttf otf woff woff2
```

### Eigene Kategorie hinzufügen

```ini
# 3D-Dateien
3D=obj stl fbx blend dae gltf

# E-Books
EBooks=epub mobi azw azw3 djvu

# Zertifikate
Zertifikate=pem crt cer key p12 pfx
```

### Eigene config.txt verwenden

```bash
bash datei_sortieren.sh ~/Downloads --config ~/meine-config.txt
```

---

## ignore.txt – Dateien ignorieren

Dateien, die in der `ignore.txt` aufgelistet sind, werden beim Sortieren übersprungen.

### Syntax

```
# Kommentar
dateiname.ext          # Exakter Dateiname
*.tmp                  # Glob-Muster (alle .tmp Dateien)
.DS_Store              # Versteckte Dateien
```

### Standard-ignore.txt

```
# Systemdateien
.DS_Store
Thumbs.db
desktop.ini
.sortier_log.txt

# Temporäre Dateien
*.tmp
*.temp
*.crdownload
*.part

# Locks
*.lock
```

### Eigene ignore.txt verwenden

```bash
bash datei_sortieren.sh ~/Downloads --ignore ~/meine-ignore.txt
```

---

## Konfiguration testen

Mit `--dry-run` lässt sich prüfen, ob die Konfiguration wie gewünscht funktioniert:

```bash
bash datei_sortieren.sh ~/Downloads --config ~/meine-config.txt --dry-run
```

---

## Priorität

Wenn eine Dateiendung in mehreren Kategorien vorkommt, gewinnt die **erste** Übereinstimmung in der config.txt. Daher wichtigere Kategorien weiter oben platzieren.

---

## Standardpfade

| Datei | Standardpfad |
|---|---|
| Konfiguration | `./config.txt` (neben dem Script) |
| Ignorier-Liste | `./ignore.txt` (neben dem Script) |
| Profile | `./profile/*.txt` |

Alle Pfade können per Flag überschrieben werden (`--config`, `--ignore`, `--profil`).
