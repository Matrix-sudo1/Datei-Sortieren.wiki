# 🤝 Beitragen

Beiträge sind willkommen! Egal ob Bugfix, neues Feature oder Dokumentationsverbesserung.

## Schnellstart

```bash
# 1. Repository forken (auf GitHub)

# 2. Fork klonen
git clone https://github.com/DEIN-USERNAME/Datei-Sortieren.git
cd Datei-Sortieren

# 3. Feature-Branch erstellen
git checkout -b feature/mein-feature

# 4. Änderungen machen und committen
git add .
git commit -m "feat: kurze Beschreibung der Änderung"

# 5. Push und Pull Request öffnen
git push origin feature/mein-feature
```

---

## Was kann ich beitragen?

| Art | Beschreibung |
|---|---|
| 🐛 Bugfix | Fehler im Script oder der GUI beheben |
| ✨ Feature | Neue Funktionalität hinzufügen |
| 📄 Dokumentation | Wiki verbessern, README aktualisieren |
| 🌍 Übersetzung | GUI in andere Sprachen übersetzen |
| 🧪 Tests | Testfälle für neue oder bestehende Features |
| 💡 Ideen | Issues mit Feature-Requests öffnen |

---

## Issues melden

1. [Bestehende Issues](https://github.com/Matrix-sudo1/Datei-Sortieren/issues) prüfen – vielleicht gibt es das Problem schon
2. **Neues Issue** öffnen mit:
   - Klarer Titel
   - Beschreibung des Problems
   - Schritte zur Reproduktion
   - Erwartetes vs. tatsächliches Verhalten
   - System-Informationen (OS, bash-Version, Python-Version)

---

## Code-Stil

### Bash-Script

- Einrückung: 2 Leerzeichen
- Variablen: `GROSSBUCHSTABEN` für globale, `kleinbuchstaben` für lokale
- Lokale Variablen immer mit `local` deklarieren
- Strings mit doppelten Anführungszeichen: `"$VAR"`
- Kommandos bevorzugen: `${VAR##*/}` statt `$(basename "$VAR")`
- Fehlerbehandlung: Rückgabewerte prüfen oder `|| { ...; }`
- Kommentare auf Deutsch (entspricht dem Projektstil)

```bash
# Gut
local DATEINAME="${DATEI##*/}"
local ENDUNG="${DATEINAME##*.}"; ENDUNG="${ENDUNG,,}"

# Vermeiden
local DATEINAME=$(basename "$DATEI")
local ENDUNG=$(echo "${DATEINAME##*.}" | tr '[:upper:]' '[:lower:]')
```

### Python (GUI)

- PEP 8 – Standard Python Style Guide
- Methoden: `_snake_case` für private, `snake_case` für öffentliche
- GUI-Updates immer über `self._nach()` (thread-sicher)
- Alle Farben aus `self._F[...]` – nie hartcodierte Hex-Werte in Widgets
- Widgets die Theme-fähig sein müssen registrieren: `self._reg(widget, "card")`
- Exception-Handling: `except tk.TclError: pass` für Widget-Operationen

```python
# Gut
def _meine_methode(self):
    try:
        self.irgendwas.configure(bg=self._F["card"])
    except tk.TclError:
        pass

# Für Theme-fähige Widgets
frame = tk.Frame(parent, bg=F["card"])
self._reg(frame, "card")
```

---

## Pull Request Checkliste

Vor dem Öffnen eines PRs bitte prüfen:

- [ ] Script: `bash -n datei_sortieren.sh` gibt keine Fehler
- [ ] GUI: `python3 -m py_compile gui.py` gibt keine Fehler
- [ ] Neue Features sind im [Changelog](Changelog) dokumentiert
- [ ] Neue Flags sind in der `hilfe()`-Funktion und in [Kommandozeilen-Optionen](Kommandozeilen-Optionen) ergänzt
- [ ] Theme-fähige Widgets sind über `_reg()` registriert oder in `_theme_anwenden()` berücksichtigt
- [ ] Keine `grep -oP` oder andere nicht-portable Befehle (macOS-Kompatibilität!)

---

## Commit-Nachrichten

```
feat: neues Feature hinzugefügt
fix: Bugbeschreibung behoben
docs: Dokumentation aktualisiert
refactor: Code umstrukturiert ohne Funktionsänderung
style: Formatierung, kein Code-Impact
```

---

## Lizenz

Mit einem Beitrag stimmst du zu, dass dein Code unter der [MIT-Lizenz](https://github.com/Matrix-sudo1/Datei-Sortieren/blob/main/LICENSE) veröffentlicht wird.
