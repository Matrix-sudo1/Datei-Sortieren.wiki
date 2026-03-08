# 🖥️ Kommandozeilen-Optionen

## Verwendung

```bash
bash datei_sortieren.sh [ORDNER] [OPTIONEN]
```

---

## Alle Optionen

### Basis

| Option | Beschreibung | Beispiel |
|---|---|---|
| `--dry-run` | Vorschau – nichts wird wirklich verschoben | `--dry-run` |
| `--kopieren` | Dateien kopieren statt verschieben (kein Undo) | `--kopieren` |
| `--unterordner` | Dateien in Unterordnern einbeziehen | `--unterordner` |
| `--nach-datum` | Sortierung nach Erstelldatum in `Jahr/Monat/` | `--nach-datum` |
| `--undo` | Letzte Sortierung rückgängig machen | `--undo` |
| `--log` | Log der letzten Sortierung anzeigen | `--log` |
| `--duplikate` | Duplikate suchen und interaktiv verwalten | `--duplikate` |
| `--help` | Hilfe anzeigen | `--help` |

---

### Konfiguration

| Option | Beschreibung | Beispiel |
|---|---|---|
| `--config DATEI` | Eigene Konfigurationsdatei verwenden | `--config ~/meine.txt` |
| `--ignore DATEI` | Eigene Ignorier-Liste verwenden | `--ignore ~/ignore.txt` |
| `--profil NAME` | Vorgefertigtes Profil laden | `--profil fotos` |
| `--profile-list` | Alle verfügbaren Profile auflisten | `--profile-list` |

---

### Watch-Modus

| Option | Beschreibung | Standard |
|---|---|---|
| `--watch` | Ordner dauerhaft beobachten und sortieren | – |
| `--watch-interval N` | Polling-Intervall in Sekunden | `10` |
| `--notify` | System-Benachrichtigung bei neuen Dateien | – |

---

### Mehrere Ordner

| Option | Beschreibung | Beispiel |
|---|---|---|
| `--ordner A B C` | Mehrere Ordner auf einmal sortieren | `--ordner ~/Downloads ~/Desktop` |

---

### Cronjob

| Option | Beschreibung | Beispiel |
|---|---|---|
| `--cronjob HH:MM` | Tägliche Sortierung einrichten | `--cronjob 20:00` |
| `--cronjob-list` | Alle geplanten Sortierungen anzeigen | `--cronjob-list` |
| `--cronjob-remove` | Alle geplanten Sortierungen entfernen | `--cronjob-remove` |

---

### Berichte

| Option | Beschreibung | Beispiel |
|---|---|---|
| `--bericht [DATEI]` | HTML-Bericht nach Sortierung speichern | `--bericht ~/bericht.html` |

---

## Beispiele

```bash
# Einfaches Sortieren
bash datei_sortieren.sh ~/Downloads

# Nur Vorschau
bash datei_sortieren.sh ~/Downloads --dry-run

# Sortieren mit Kopieren (Original bleibt)
bash datei_sortieren.sh ~/Downloads --kopieren

# Unterordner einbeziehen
bash datei_sortieren.sh ~/Downloads --unterordner

# Nach Erstelldatum sortieren
bash datei_sortieren.sh ~/Kamera --nach-datum

# Fotos-Profil + Bericht
bash datei_sortieren.sh ~/Fotos --profil fotos --bericht

# Watch-Modus mit Benachrichtigungen
bash datei_sortieren.sh ~/Downloads --watch --notify --watch-interval 5

# Mehrere Ordner
bash datei_sortieren.sh --ordner ~/Downloads ~/Desktop ~/Dokumente

# Cronjob täglich um 20 Uhr
bash datei_sortieren.sh ~/Downloads --cronjob 20:00

# Rückgängig machen
bash datei_sortieren.sh ~/Downloads --undo

# Log anzeigen
bash datei_sortieren.sh ~/Downloads --log

# Alle Profile anzeigen
bash datei_sortieren.sh --profile-list

# Duplikate finden
bash datei_sortieren.sh ~/Downloads --duplikate

# Kombiniert: eigene Config, Bericht, Benachrichtigung
bash datei_sortieren.sh ~/Downloads --config ~/meine.txt --bericht --notify
```

---

## Reihenfolge der Argumente

Der Ordner kann an beliebiger Stelle stehen:

```bash
# Alle gleichwertig
bash datei_sortieren.sh ~/Downloads --dry-run
bash datei_sortieren.sh --dry-run ~/Downloads
```

Bei `--ordner` werden alle folgenden Argumente bis zum nächsten Flag als Ordner interpretiert:

```bash
bash datei_sortieren.sh --ordner ~/A ~/B ~/C --bericht
```
