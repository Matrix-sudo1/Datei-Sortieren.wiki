# 🗺️ Roadmap

Geplante Features und Ideen für zukünftige Versionen. Reihenfolge ist kein Versprechen.

---

## v8.0 – Script

### Geplant

- **`--statistik`** – Detaillierte Ausgabe (Anzahl pro Kategorie, Gesamtgröße, größte Datei)
- **`--simulate`** – Wie `--dry-run`, aber mit Ausgabe als strukturierte Tabelle
- **`--seit DATUM`** – Nur Dateien sortieren, die nach einem bestimmten Datum geändert wurden
- **`--max-alter TAGE`** – Nur Dateien sortieren, die älter als N Tage sind
- **`--flatten`** – Alle Dateien aus Unterordnern in den Hauptordner verschieben (vor Sortierung)
- **`--trash`** – Dateien in Sonstiges direkt in Papierkorb verschieben statt zu verschieben
- **Konfigurations-Validierung** – Warnung bei doppelten Endungen in config.txt

### Verbesserungen

- `--watch` mit Echtzeit-Logging in Datei (`--watch-log DATEI`)
- `--bericht` mit JSON-Export als Alternative zu HTML
- Mehrsprachige Ausgabe (EN/DE umschaltbar)

---

## v6.0 – GUI

### Geplant

- **Einstellungen-Tab** – Konfiguration direkt in der GUI bearbeiten (config.txt, ignore.txt)
- **Profil-Editor** – Eigene Profile erstellen und bearbeiten ohne Texteditor
- **Verlaufs-Export** – Verlauf als .txt oder .log speichern
- **Fortschrittsbalken** – Visuelle Anzeige bei großen Ordnern
- **Datei-Vorschau** – Miniaturansicht für Bilder in der Vorschau-Tabelle
- **Mehrsprachigkeit** – EN/DE Umschalter in der GUI

### Verbesserungen

- Fensterposition und -größe merken (zwischen Sitzungen)
- Zuletzt verwendete Ordner (History-Dropdown)
- Tastaturkürzel für häufige Aktionen

---

## Langfristig / Ideen

- **Plugin-System** – Eigene Sortier-Regeln als Python-Skripte
- **Netzwerk-Ordner** – Sortierung auf gemounteten Netzlaufwerken
- **Cloud-Integration** – Direkte Verbindung zu Nextcloud / WebDAV
- **Regelbasiertes Sortieren** – Dateien nach Name-Mustern oder Regex sortieren
  ```
  # Beispiel: Dateien mit "Rechnung" im Namen → Rechnungen/
  Rechnungen=*.pdf wenn "Rechnung" in Name
  ```
- **Windows-nativer Cronjob-Assistent** – Aufgabenplanung direkt aus der GUI steuern
- **Batch-Umbenennen** – Dateien beim Sortieren umbenennen (z.B. Datum-Präfix)

---

## Abgeschlossen ✅

| Version | Feature |
|---|---|
| v7.1 | `--kopieren` und `--unterordner` vollständig implementiert |
| v7.1 | `profil_laden()` Bug behoben (Profile nie geladen) |
| v7.1 | JAHR=1970-Fallback bei fehlenden Erstelldaten |
| v7.0 | Cronjob-Assistent (`--cronjob`, `--cronjob-list`, `--cronjob-remove`) |
| v7.0 | HTML-Bericht (`--bericht`) |
| v5.0 (GUI) | Dark/Light Theme |
| v5.0 (GUI) | Drag & Drop |
| v5.0 (GUI) | Cronjob-Tab |
| v6.0 | Watch-Modus (`--watch`) |
| v6.0 | Profile (`--profil`) |
| v6.0 | Mehrere Ordner (`--ordner`) |
| v5.0 | Duplikat-Suche (`--duplikate`) |
| v4.0 | Undo (`--undo`) und Log (`--log`) |
| v4.0 | Datum-Sortierung (`--nach-datum`) |

---

## Mitgestalten

Ideen für neue Features? [Issue öffnen](https://github.com/Matrix-sudo1/Datei-Sortieren/issues) mit dem Label `enhancement` – oder direkt einen Pull Request einreichen. Siehe [Beitragen](Beitragen).
