# 📋 Changelog

## v7.1 / GUI v5.0 – Aktuell

### Bugfixes Script
- `profil_laden()`: `local NAME` und `local PFAD` getrennt deklariert (Bash-Fallstrick: kombinierte `local`-Deklaration expanded `$NAME` vor Zuweisung → Profile wurden nie gefunden)
- `--kopieren` und `--unterordner` implementiert (Flags existierten in der GUI, aber nicht im Script)
- `grep -oP` (Perl-Regex) in `--cronjob-list` ersetzt durch portables `awk` (macOS-Kompatibilität)
- `BERICHT_IGNORIERT` wird jetzt korrekt inkrementiert (war deklariert, aber nie erhöht)
- `LOG_SEP`-Variable entfernt (toter Code)
- `TS=0` führte zu `JAHR=1970` bei `--nach-datum` – Fallback auf aktuelles Jahr ergänzt
- `sende_notification`: Anführungszeichen in Dateinamen brechen `osascript` nicht mehr

### Bugfixes GUI
- Titelleiste zeigte fälschlich `V2.0` statt `v5.0`
- `_log_zeilen` von Klassen- zu Instanz-Variable verschoben (shared state bei mehreren Instanzen)
- `--kopieren` und `--unterordner` werden jetzt als Flags ans Script übergeben
- Statistiken-Tab wird bei Theme-Wechsel korrekt neu gerendert
- App-Titel-Labels (`📁`, `Datei-Sortierer`, `v5.0`) werden bei Theme-Wechsel korrekt gefärbt
- Verlauf-Buttons (`↩ Rückgängig`, `📋 Log`, `✕ Leeren`) bei Theme-Wechsel korrekt aktualisiert

---

## v7.0 / GUI v4.0 → v5.0

### Neue Features Script (v7.0)
- `--cronjob HH:MM` – Tägliche Sortierung als Cronjob einrichten
- `--cronjob-list` – Alle geplanten Sortierungen anzeigen
- `--cronjob-remove` – Alle geplanten Sortierungen entfernen
- `--bericht [DATEI]` – HTML-Bericht nach Sortierung exportieren
- HTML-Bericht mit Dark-Mode-Design, Karten und Balkendiagramm

### Neue Features GUI (v5.0)
- **Cronjob-Tab** – Visueller Assistent für geplante Sortierungen
- **Dark / Light Theme** – Umschalter oben rechts
- **Drag & Drop** – Ordner per Drag & Drop auswählen (erfordert `tkinterdnd2`)
- Statistiken-Tab mit Balkendiagramm nach Kategorien
- Abbrechen-Button während laufender Sortierung

### Bugfixes (v7.0/v5.0)
- `shopt -s nullglob` / `shopt -u nullglob` Asymmetrie behoben
- `inotifywait` Return-Code nach Variablen-Zuweisung verloren → `if ! NEUE_DATEI=$(...)` Pattern
- `drop_zone`/`drop_label` Farben bei Theme-Wechsel nicht aktualisiert
- `tag_config` für alle 5 Verlauf-Tags im Theme-Wechsel ergänzt
- Tab-Button Aktiv-Status via `_aktiver_tab`-Variable statt fehleranfälligem `cget("bg")`
- `widget.cget("fg")` auf `tk.Button` verursachte `TclError` → `isinstance`-Check ergänzt
- `_aktiver_tab` nicht initialisiert → in `__init__` ergänzt
- Doppelter `bericht_schreiben()`-Aufruf im Multi-Modus behoben
- `grep -v` ohne `-F` war unsicher bei Pfaden mit Sonderzeichen → `grep -Fv`
- ANSI-Escape-Codes kontaminierten Kategorie-Namen in Statistiken → `_ANSI_RE.sub()`
- Toter `cp1252`-Fallback in `Popen` entfernt
- `highlightbackground` für gerahmte Widgets bei Theme-Wechsel ergänzt
- Checkbutton-Farben bei Theme-Wechsel nicht aktualisiert → `_checkbuttons`-Liste
- Vorschau-Tabelle Canvas/Frame-Hintergrund bei Theme-Wechsel nicht aktualisiert
- `status_unten` Gelb wurde durch allgemeine Label-Schleife überschrieben

---

## v6.0

### Neue Features
- `--watch` – Ordner dauerhaft beobachten und neue Dateien automatisch sortieren
- `--watch-interval N` – Polling-Intervall konfigurierbar
- `--notify` – System-Benachrichtigungen (macOS, Linux)
- `--profil NAME` – Vordefinierte Konfigurationsprofile
- `--profile-list` – Profile auflisten
- `--ignore DATEI` – Eigene Ignorier-Liste
- `--ordner A B C` – Mehrere Ordner auf einmal sortieren
- Papierkorb-Unterstützung in der Duplikat-Suche
- Echtzeit-Überwachung via `inotifywait` mit Polling-Fallback

---

## v5.0 (Script)

### Neue Features
- `--duplikate` – Duplikat-Suche via MD5-Hash
- Interaktive Auswahl: Papierkorb, löschen, verschieben, überspringen
- Unterstützung für `gio trash`, `trash-put`, `~/.Trash`

---

## v4.0 (Script)

### Neue Features
- `--undo` – Letzte Sortierung rückgängig machen
- `--log` – Log der letzten Sortierung anzeigen
- Log mit Tab-Separator (sicher für Dateinamen mit Sonderzeichen)
- `--nach-datum` – Sortierung nach Erstelldatum in `Jahr/Monat/`-Struktur
- macOS-Kompatibilität (`stat -f`, `date -r`, `tac`-Fallback)

---

## v3.0 (Script)

### Neue Features
- `--config DATEI` – Eigene Konfigurationsdatei
- Standard-Kategorien als Fallback wenn keine config.txt vorhanden
- Glob-Muster in der Ignorier-Liste
- Farbige Ausgabe mit ANSI-Codes

---

## v1.0 / v2.0 (Script)

- Grundlegende Sortierung nach Dateityp
- Vorschau-Modus (`--dry-run`)
- Einfaches Kategorien-System