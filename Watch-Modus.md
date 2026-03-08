# 👁️ Watch-Modus

Der Watch-Modus überwacht einen Ordner dauerhaft und sortiert neu hinzukommende Dateien automatisch – ohne manuellen Eingriff.

## Grundlegende Verwendung

```bash
bash datei_sortieren.sh ~/Downloads --watch
```

Der Watch-Modus läuft solange, bis er mit `Strg+C` beendet wird.

---

## Zwei Überwachungs-Modi

### Echtzeit (inotifywait) – empfohlen

Wenn `inotifywait` installiert ist, reagiert das Script sofort auf neue Dateien:

```
Echtzeit-Ueberwachung (inotifywait)
[14:32:01] dokument.pdf
OK: dokument.pdf  ->  Dokumente/
[14:35:44] foto.jpg
OK: foto.jpg  ->  Bilder/
```

Installation:
```bash
# Debian/Ubuntu
sudo apt install inotify-tools

# Arch
sudo pacman -S inotify-tools
```

### Polling-Modus – Fallback

Ohne `inotifywait` überprüft das Script den Ordner in regelmäßigen Abständen:

```
Polling-Modus (alle 10s)
5 bestehende Datei(en) ignoriert.
......[14:40:10] neues_video.mp4
OK: neues_video.mp4  ->  Videos/
```

Der Punkt (`.`) zeigt an, dass das Script noch läuft – aber keine neuen Dateien gefunden wurden.

---

## Optionen

### Polling-Intervall einstellen

```bash
# Alle 30 Sekunden prüfen
bash datei_sortieren.sh ~/Downloads --watch --watch-interval 30

# Alle 5 Sekunden prüfen (schneller, mehr CPU)
bash datei_sortieren.sh ~/Downloads --watch --watch-interval 5
```

Standardwert: `10` Sekunden.

### System-Benachrichtigungen aktivieren

```bash
bash datei_sortieren.sh ~/Downloads --watch --notify
```

Bei jeder sortierten Datei erscheint eine Desktop-Benachrichtigung.

### Mit Profil kombinieren

```bash
bash datei_sortieren.sh ~/Fotos --watch --profil fotos --notify
```

### Nach Datum sortieren

```bash
bash datei_sortieren.sh ~/Kamera --watch --nach-datum
```

---

## Verhalten beim Start

Beim Start des Watch-Modus werden **bereits vorhandene** Dateien im Ordner inventarisiert und ignoriert – nur neu hinzukommende Dateien werden sortiert. So wird verhindert, dass bereits sortierte Dateien doppelt verarbeitet werden.

---

## Im Hintergrund laufen lassen

### Mit nohup (Linux/macOS)

```bash
nohup bash datei_sortieren.sh ~/Downloads --watch --notify > ~/watch.log 2>&1 &
echo "Watch-PID: $!"
```

### Als systemd-Service (Linux)

Datei erstellen: `~/.config/systemd/user/datei-sortierer.service`

```ini
[Unit]
Description=Datei-Sortierer Watch-Modus
After=default.target

[Service]
ExecStart=/bin/bash /pfad/zu/datei_sortieren.sh /home/user/Downloads --watch --notify
Restart=on-failure

[Install]
WantedBy=default.target
```

```bash
systemctl --user enable datei-sortierer
systemctl --user start datei-sortierer
```

---

## Beenden

```
Strg+C
```

```
Watch-Modus beendet.
```

---

## Hinweise

- Der Watch-Modus schreibt keine Logs (nur normales Sortieren mit `--log` nachvollziehbar).
- `--undo` funktioniert **nicht** im Watch-Modus, da jede Datei einzeln ohne gemeinsames Log sortiert wird.
- Für geplante Sortierungen zu festen Uhrzeiten → [Cronjob](Cronjob) verwenden.
