# 🗂️ Profile

Profile sind vordefinierte Konfigurationen für bestimmte Anwendungsfälle. Sie ersetzen die Standard-`config.txt` vollständig.

## Vorgefertigte Profile

### 📷 fotos

Optimiert für Foto-Sammlungen und Kamera-Importe.

```ini
Bilder=jpg jpeg png gif svg webp heic raw cr2 nef dng arw orf
Videos=mp4 mov m4v
Metadaten=xmp thm
Bearbeitet=psd ai xcf
```

```bash
bash datei_sortieren.sh ~/Fotos --profil fotos
```

---

### 📄 buero

Optimiert für Büro-Dokumente und Verwaltung.

```ini
Rechnungen=pdf
Vertraege=pdf doc docx odt
Tabellen=xls xlsx csv ods
Praesentationen=ppt pptx odp
Briefe=doc docx odt txt rtf
Notizen=txt md
Archive=zip rar 7z
```

```bash
bash datei_sortieren.sh ~/Dokumente --profil buero
```

---

### 💻 entwickler

Optimiert für Programmierprojekte und Quellcode.

```ini
Python=py pyw
JavaScript=js ts jsx tsx
Web=html css scss sass
Java=java class jar
C_Cpp=c cpp h hpp
Shell=sh bash zsh
Konfiguration=json yaml yml toml ini cfg env
Datenbanken=sql db sqlite
Dokumentation=md txt rst
Archive=zip tar gz
```

```bash
bash datei_sortieren.sh ~/Projekte --profil entwickler
```

---

## Alle verfügbaren Profile anzeigen

```bash
bash datei_sortieren.sh --profile-list
```

Ausgabe:
```
Verfuegbare Profile:
  buero       (7 Kategorien)
  entwickler  (10 Kategorien)
  fotos       (4 Kategorien)
```

---

## Eigenes Profil erstellen

1. Neue Datei im `profile/`-Verzeichnis anlegen:

```bash
nano profile/musik.txt
```

2. Kategorien definieren (gleiche Syntax wie `config.txt`):

```ini
# ============================================
#  Profil: Musik
#  Optimiert fuer Musiksammlungen
# ============================================
Musik=mp3 flac wav aac ogg wma m4a opus
Covers=jpg jpeg png
Playlists=m3u m3u8 pls
Projekte=als flp ptx rpp
```

3. Profil verwenden:

```bash
bash datei_sortieren.sh ~/Musik --profil musik
```

---

## Profile in der GUI

Im **Sortieren**-Tab wird immer das Standard-Profil (config.txt) verwendet. Um ein Profil über die GUI zu nutzen, muss es direkt beim Script-Aufruf angegeben werden – oder als Standard-`config.txt` gesetzt werden:

```bash
cp profile/fotos.txt config.txt
```

---

## Tipps

- Profile überschreiben die `config.txt` vollständig.
- Die `ignore.txt` bleibt bei Profilen weiterhin aktiv.
- Profile können mit allen anderen Flags kombiniert werden, z.B. `--dry-run`, `--bericht`, `--watch`.
