# 🔍 Duplikat-Suche

Die Duplikat-Suche findet Dateien mit identischem Inhalt (unabhängig vom Dateinamen) per MD5-Hash-Vergleich und ermöglicht, diese zu verwalten.

## Starten

```bash
bash datei_sortieren.sh ~/Downloads --duplikate
```

---

## Wie funktioniert es?

1. Das Script berechnet für jede Datei im Ordner (inkl. Unterordner) einen **MD5-Hash**.
2. Dateien mit demselben Hash haben exakt denselben Inhalt.
3. Jede Gruppe von Duplikaten wird zur Entscheidung vorgelegt.

> MD5 ist für diesen Zweck ausreichend schnell und zuverlässig. Es geht nicht um kryptografische Sicherheit, sondern um Inhaltsvergleich.

---

## Interaktive Auswahl

Für jede Duplikat-Gruppe erscheint:

```
Gruppe 1  [a1b2c3d4...]  2.4M
  [ORIGINAL] /home/user/Downloads/foto.jpg
  [DUPLIKAT] /home/user/Downloads/foto_kopie.jpg
  [DUPLIKAT] /home/user/Bilder/foto.jpg

[1] Papierkorb  [2] Endgültig löschen  [3] nach 'Duplikate/'  [4] Überspringen
```

### Optionen

| Taste | Aktion |
|---|---|
| `1` | Alle Duplikate (nicht das Original) in den Papierkorb verschieben |
| `2` | Alle Duplikate dauerhaft und unwiderruflich löschen (Bestätigung erforderlich) |
| `3` | Alle Duplikate in den Unterordner `Duplikate/` verschieben |
| `4` oder Enter | Überspringen – nichts tun |

> **Original** = die zuerst gefundene Datei in der alphabetischen Suchreihenfolge.

---

## Welche Datei ist das Original?

Das Script markiert die **erste** gefundene Datei als Original. Dies basiert auf der Suchreihenfolge von `find`. Es gibt keine automatische „beste" Auswahl – bei Unsicherheit lieber `4` (Überspringen) wählen und manuell entscheiden.

---

## Papierkorb-Unterstützung

| Plattform | Methode |
|---|---|
| macOS | `~/.Trash/` |
| Linux (GNOME/KDE) | `gio trash` |
| Linux (alternativ) | `trash-put` |
| Linux (Fallback) | `~/.local/share/Trash/files/` |

---

## Timeout

Im nicht-interaktiven Betrieb (z.B. als Cronjob oder in Pipes) wird nach 5 Sekunden automatisch **Überspringen** gewählt, um Hängen zu verhindern.

---

## Hinweise

- Die Duplikat-Suche durchsucht **alle Unterordner** rekursiv.
- Sehr große Ordner können je nach Dateigröße und Anzahl länger dauern.
- `.sortier_log.txt` wird bei der Suche übersprungen.
- Einmal gelöschte Dateien (Option 2) können **nicht** wiederhergestellt werden – `--undo` funktioniert hier nicht.

---

## Beispiel-Workflow

```bash
# 1. Erst prüfen (kein Löschen)
bash datei_sortieren.sh ~/Downloads --duplikate
# → Alle mit [4] überspringen, nur schauen

# 2. Dann gezielt aufräumen
bash datei_sortieren.sh ~/Downloads --duplikate
# → [1] Papierkorb oder [3] in 'Duplikate/' sammeln
```
