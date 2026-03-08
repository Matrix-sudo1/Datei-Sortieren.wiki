# 📄 HTML-Bericht

Nach einer Sortierung kann ein übersichtlicher HTML-Bericht erstellt werden, der alle Aktivitäten zusammenfasst.

## Bericht erstellen

```bash
# Bericht mit automatischem Dateinamen
bash datei_sortieren.sh ~/Downloads --bericht

# Bericht unter eigenem Pfad speichern
bash datei_sortieren.sh ~/Downloads --bericht ~/Berichte/sortierung.html
```

Nach der Sortierung:
```
Bericht: /home/user/Downloads/sortier_bericht_20260308_2015.html
```

---

## Inhalt des Berichts

Der Bericht enthält:

| Bereich | Inhalt |
|---|---|
| **Karten** | Anzahl sortierter, Sonstiges, Fehler, Gesamtdateien |
| **Kategorien** | Balkendiagramm mit Anzahl pro Kategorie |
| **Meta** | Startzeit, Endzeit, Script-Version |

---

## Automatischer Dateiname

Ohne eigenen Pfad wird der Bericht im sortierten Ordner gespeichert:

```
sortier_bericht_JJJJMMTT_HHMM.html
```

Beispiel: `sortier_bericht_20260308_2015.html`

---

## Bericht im Browser öffnen

```bash
# Linux
xdg-open ~/Downloads/sortier_bericht_*.html

# macOS
open ~/Downloads/sortier_bericht_*.html

# Windows (Git Bash)
start ~/Downloads/sortier_bericht_*.html
```

---

## Mit anderen Optionen kombinieren

```bash
# Bericht + Benachrichtigung
bash datei_sortieren.sh ~/Downloads --bericht --notify

# Bericht + Profil
bash datei_sortieren.sh ~/Fotos --profil fotos --bericht ~/Berichte/fotos.html

# Bericht bei mehreren Ordnern (wird für den ersten Ordner erstellt)
bash datei_sortieren.sh --ordner ~/Downloads ~/Dokumente --bericht
```

---

## Im Cronjob

```bash
# Täglicher Bericht um 20 Uhr
bash datei_sortieren.sh ~/Downloads --cronjob 20:00 --bericht ~/Berichte/heute.html
```

---

## Hinweise

- Im `--dry-run`-Modus wird **kein** Bericht erstellt (keine echten Aktionen).
- Der Bericht wird mit Dark-Mode-Design als eigenständige HTML-Datei gespeichert – keine Internet-Verbindung nötig.
- Bei mehreren Ordnern (`--ordner`) wird ein einziger gemeinsamer Bericht erstellt.
