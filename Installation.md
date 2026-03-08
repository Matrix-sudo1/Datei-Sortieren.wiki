# 🔧 Installation

## Voraussetzungen

### Pflicht

| Abhängigkeit | Zweck | Prüfen |
|---|---|---|
| `bash` ≥ 4.0 | Script ausführen | `bash --version` |
| `Python 3` ≥ 3.8 | GUI starten | `python3 --version` |
| `tkinter` | GUI-Toolkit | `python3 -c "import tkinter"` |

> **macOS-Hinweis:** Das vorinstallierte `bash` ist Version 3 (zu alt). Installation via Homebrew:
> ```bash
> brew install bash
> ```

> **tkinter auf Linux:** Oft nicht vorinstalliert:
> ```bash
> # Debian/Ubuntu
> sudo apt install python3-tk
> # Fedora
> sudo dnf install python3-tkinter
> # Arch
> sudo pacman -S tk
> ```

---

### Optional (empfohlen)

| Paket | Zweck | Installation |
|---|---|---|
| `inotifywait` | Echtzeit Watch-Modus (Linux) | `sudo apt install inotify-tools` |
| `tkinterdnd2` | Drag & Drop in der GUI | `pip install tkinterdnd2` |
| `notify-send` | System-Benachrichtigungen (Linux) | meist vorinstalliert |
| `gio` / `trash-put` | Papierkorb-Funktion | `sudo apt install gvfs-bin` |

---

## Installation

### 1. Repository klonen

```bash
git clone https://github.com/Matrix-sudo1/Datei-Sortieren.git
cd Datei-Sortieren
```

### 2. Script ausführbar machen

```bash
chmod +x datei_sortieren.sh
```

### 3. Optionale Python-Pakete installieren

```bash
pip install tkinterdnd2
```

### 4. Funktionstest

```bash
# Script testen
bash datei_sortieren.sh --help

# GUI testen
python3 gui.py
```

---

## Verzeichnisstruktur nach dem Klonen

```
Datei-Sortieren/
├── datei_sortieren.sh   # Haupt-Script
├── gui.py               # Grafische Oberfläche
├── config.txt           # Standard-Kategorien
├── ignore.txt           # Ignorier-Liste
├── LICENSE
├── README.md
└── profile/
    ├── fotos.txt
    ├── buero.txt
    └── entwickler.txt
```

---

## Windows

Das Script läuft auf Windows über **Git Bash**:

1. [Git für Windows](https://git-scm.com/download/win) installieren
2. Git Bash öffnen
3. Repository klonen und Script normal ausführen

Die GUI erkennt Git Bash automatisch. Der Cronjob-Tab ist auf Windows nicht verfügbar – stattdessen die Windows-Aufgabenplanung (`taskschd.msc`) verwenden.

---

## Aktualisieren

```bash
cd Datei-Sortieren
git pull