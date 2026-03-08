# ↩️ Undo – Sortierung rückgängig machen

Der Undo-Befehl macht die **letzte Sortierung** vollständig rückgängig: Alle verschobenen Dateien werden in ihre ursprünglichen Positionen zurückgebracht, leere Unterordner werden entfernt.

## Verwendung

```bash
bash datei_sortieren.sh ~/Downloads --undo
```

Ausgabe:
```
Rueckgaengig...
--------------------------------------------
Wiederhergestellt: foto.jpg
Wiederhergestellt: musik.mp3
Wiederhergestellt: rechnung.pdf
--------------------------------------------
Undo: 3 wiederhergestellt, 0 Fehler.
```

---

## In der GUI

Im Tab **🕐 Verlauf** auf **↩ Rückgängig** klicken.

---

## Wie funktioniert das Log?

Bei jeder Sortierung schreibt das Script eine versteckte Log-Datei `.sortier_log.txt` direkt in den sortierten Ordner. Sie enthält für jede Datei:

- Ursprünglichen Pfad (Quelle)
- Zielpfad (nach der Sortierung)
- Datum und Uhrzeit

Das Log verwendet Tab-Zeichen (`\t`) als Trennzeichen, da Tabs in Dateinamen nicht vorkommen können.

---

## Log anzeigen

```bash
bash datei_sortieren.sh ~/Downloads --log
```

```
── Log der letzten Sortierung ──
  foto.jpg      ->  Bilder/     (08.03.2026 20:15)
  musik.mp3     ->  Audio/      (08.03.2026 20:15)
  rechnung.pdf  ->  Dokumente/  (08.03.2026 20:15)
Gesamt: 3  |  --undo zum Rueckgaengig machen
```

---

## Grenzen des Undo

| Situation | Verhalten |
|---|---|
| Datei wurde nach Sortierung manuell gelöscht | Fehler – Datei kann nicht wiederhergestellt werden |
| Datei wurde nach Sortierung umbenannt | Fehler – Pfad stimmt nicht mehr überein |
| Zweimal sortiert ohne Undo | Nur die **letzte** Sortierung kann rückgängig gemacht werden |
| `--kopieren` verwendet | Kein Undo möglich – Originale wurden nicht verschoben |
| Watch-Modus | Kein gemeinsames Undo-Log verfügbar |
| Duplikat-Suche | Undo gilt **nicht** für gelöschte Duplikate |

---

## Nach dem Undo

- Die Log-Datei `.sortier_log.txt` wird nach erfolgreichem Undo gelöscht.
- Leere Unterordner (die durch die Sortierung entstanden sind) werden automatisch entfernt.
- Ein erneutes `--undo` ist danach nicht mehr möglich, bis eine neue Sortierung durchgeführt wurde.

---

## Tipps

- Immer zuerst `--dry-run` verwenden, um sicherzugehen.
- Das Log bleibt nach der Sortierung bestehen – es besteht kein Zeitdruck beim Undo.
- Bei kritischen Ordnern vorher ein Backup erstellen.
