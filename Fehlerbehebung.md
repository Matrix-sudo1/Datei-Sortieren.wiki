# 🛠️ Fehlerbehebung (FAQ)

## Script-Probleme

### „bash nicht gefunden" oder `syntax error`

**Ursache:** Zu alte bash-Version (z.B. macOS bash 3.x).

```bash
bash --version
```

**Lösung:**
```bash
# macOS – neuere bash via Homebrew
brew install bash
/opt/homebrew/bin/bash datei_sortieren.sh ~/Downloads

# Oder: Pfad in der Shebang-Zeile anpassen
which bash  # Pfad herausfinden
```

---

### „Ordner nicht gefunden"

**Ursache:** Pfad enthält Tippfehler oder Leerzeichen ohne Anführungszeichen.

```bash
# Falsch
bash datei_sortieren.sh ~/Meine Downloads

# Richtig
bash datei_sortieren.sh ~/Meine\ Downloads
bash datei_sortieren.sh "~/Meine Downloads"
```

---

### Dateien landen alle in `Sonstiges/`

**Ursache:** Die `config.txt` wurde nicht gefunden oder enthält die Endungen nicht.

```bash
# Prüfen, welche config verwendet wird
bash datei_sortieren.sh ~/Downloads --dry-run
# Ausgabe: "Konfiguration: config.txt" oder "Keine config.txt – Standard-Kategorien"

# Eigene config angeben
bash datei_sortieren.sh ~/Downloads --config /pfad/zu/config.txt
```

---

### `--undo` sagt „Kein Log gefunden"

**Ursachen:**
- Die letzte Sortierung lief mit `--kopieren` (kein Log beim Kopieren)
- Die `.sortier_log.txt` wurde manuell gelöscht
- Es wurde noch keine Sortierung durchgeführt

---

### Watch-Modus reagiert nicht auf neue Dateien

**Ursache:** `inotifywait` fehlt → Polling-Modus aktiv, aber Intervall zu groß.

```bash
# inotify-tools installieren
sudo apt install inotify-tools

# Oder Intervall verringern
bash datei_sortieren.sh ~/Downloads --watch --watch-interval 3
```

---

### Cronjob läuft nicht

**Mögliche Ursachen:**

1. `cron`-Dienst läuft nicht:
```bash
sudo systemctl status cron
sudo systemctl start cron
```

2. Pfad im Cronjob stimmt nicht:
```bash
crontab -l  # Einträge prüfen
```

3. Skript hat keine Ausführungsrechte:
```bash
chmod +x datei_sortieren.sh
```

4. Log prüfen:
```bash
grep CRON /var/log/syslog | tail -20
```

---

## GUI-Probleme

### GUI startet nicht

**Fehler:** `ModuleNotFoundError: No module named 'tkinter'`

```bash
# Debian/Ubuntu
sudo apt install python3-tk

# Fedora
sudo dnf install python3-tkinter

# Arch
sudo pacman -S tk

# macOS
brew install python-tk
```

---

### Drag & Drop funktioniert nicht

**Ursache:** `tkinterdnd2` ist nicht installiert.

```bash
pip install tkinterdnd2
# oder
pip3 install tkinterdnd2
```

Ohne das Paket erscheint nur ein Klick-Dialog – die GUI funktioniert aber weiterhin.

---

### GUI zeigt „bash nicht gefunden" (❌)

**Windows:** Git Bash ist nicht installiert oder nicht im Standard-Pfad.

Lösung: [Git für Windows](https://git-scm.com/download/win) installieren.

**Linux/macOS:** `bash` ist nicht im `PATH`:
```bash
which bash  # Sollte einen Pfad zurückgeben
```

---

### Theme-Wechsel lässt manche Elemente falsch gefärbt

**Lösung:** Fenster schließen und neu öffnen, oder das Theme zweimal wechseln (zurück und wieder hin).

Bitte auch als [Issue melden](https://github.com/Matrix-sudo1/Datei-Sortieren/issues) mit Screenshot.

---

### Sortierung hängt / läuft nicht durch

**Ursache:** Lese-/Schreibrechte fehlen.

```bash
# Rechte prüfen
ls -la ~/Downloads

# Schreibrecht geben
chmod u+w ~/Downloads
```

---

## Allgemeine Tipps

- Immer zuerst `--dry-run` verwenden, um die Konfiguration zu prüfen
- Bei Problemen mit Sonderzeichen in Dateinamen: das Script unterstützt Leerzeichen, Umlaute und Sonderzeichen vollständig
- Große Ordner mit vielen Dateien können beim ersten Lauf etwas länger dauern

---

## Problem melden

Wenn das Problem hier nicht aufgeführt ist:

1. [Issue auf GitHub öffnen](https://github.com/Matrix-sudo1/Datei-Sortieren/issues)
2. Folgende Informationen mitangeben:
   - Betriebssystem und Version
   - `bash --version` Ausgabe
   - `python3 --version` Ausgabe
   - Vollständige Fehlermeldung
   - Verwendeter Befehl
