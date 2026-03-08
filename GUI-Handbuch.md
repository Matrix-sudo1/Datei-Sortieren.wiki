# 🖼️ GUI-Handbuch

Die grafische Oberfläche (GUI v5.0) bietet eine benutzerfreundliche Alternative zum Kommandozeilen-Script.

## Starten

```bash
python3 gui.py
```

---

## Oberfläche im Überblick

```
┌─────────────────────────────────────────────────────┐
│ 🖥 DATEI-SORTIERER – GUI v5.0          [☀️ Light]   │
├─────────────────────────────────────────────────────┤
│ ● ● ●  📁 Datei-Sortierer v5.0                      │
├─────────────────────────────────────────────────────┤
│ 📁 Datei-Sortierer                              v5.0 │
├──────────────┬──────────────┬──────────┬───────────┤
│ 🗂 Sortieren │ 📊 Statistik │ 🕐 Verl. │ ⏰ Geplant│
├─────────────────────────────────────────────────────┤
│                   [TAB-INHALT]                      │
├─────────────────────────────────────────────────────┤
│ GUI v5.0 – Drag & Drop | Dark/Light | Cronjob       │
└─────────────────────────────────────────────────────┘
```

---

## Tab: 🗂 Sortieren

Der Haupt-Tab für alle Sortier-Aktionen.

### Drop-Zone

- **Klicken** öffnet den Ordner-Dialog
- **Drag & Drop** (wenn `tkinterdnd2` installiert) zieht Ordner direkt ins Fenster
- Nach Auswahl: grüner Rahmen und Ordnerpfad werden angezeigt

### Optionen (Checkboxen)

| Checkbox | Funktion |
|---|---|
| 📋 Kopieren | Dateien kopieren statt verschieben |
| 🔄 Unterordner | Dateien in Unterordnern einbeziehen |
| 🔔 Benachrichtigen | Desktop-Benachrichtigungen aktivieren |
| 📄 HTML-Bericht | Bericht nach Sortierung erstellen |

### Vorschau-Tabelle

Zeigt nach Klick auf **🔍 Vorschau**:
- Dateiname
- Erkannte Kategorie
- Ziel-Unterordner

### Buttons

| Button | Funktion |
|---|---|
| 🔍 Vorschau | Lädt Vorschau der Sortierung (kein Verschieben) |
| 🚀 Sortieren starten | Startet die Sortierung (mit Bestätigungsdialog) |
| 🗑 Reset | Setzt alle Felder zurück |
| ⬛ Abbrechen | Bricht laufende Sortierung ab (erscheint nur während der Sortierung) |

---

## Tab: 📊 Statistiken

Zeigt nach einer Sortierung:
- Gesamtanzahl sortierter Dateien
- Balkendiagramm nach Kategorien (sortiert nach Häufigkeit)

Die Statistiken werden beim Theme-Wechsel automatisch neu gerendert.

---

## Tab: 🕐 Verlauf

Zeigt die Live-Ausgabe des Scripts in Echtzeit:

| Farbe | Bedeutung |
|---|---|
| 🟢 Grün | Erfolgreiche Aktionen (OK, Fertig) |
| 🟡 Gelb | Hinweise (Sonstiges, ignoriert, Tipps) |
| 🔴 Rot | Fehler |
| Lila | Abschnitts-Header |
| Grau | Metainformationen |

### Buttons im Verlauf-Tab

| Button | Funktion |
|---|---|
| ↩ Rückgängig | Letzte Sortierung rückgängig machen |
| 📋 Log | Log-Datei der letzten Sortierung anzeigen |
| ✕ Leeren | Verlaufstext löschen |

---

## Tab: ⏰ Geplant

Cronjob-Assistent (nicht verfügbar auf Windows):

1. Uhrzeit mit Spinboxen einstellen
2. Ordner im Sortieren-Tab auswählen
3. **✅ Cronjob einrichten** klicken
4. Bestehende Einträge mit **📋 Alle anzeigen** prüfen
5. Mit **🗑 Alle entfernen** löschen

---

## Theme-Wechsel (Dark / Light)

Oben rechts auf **☀️ Light** oder **🌙 Dark** klicken.

Das Theme wird sofort auf alle Elemente angewendet:
- Hintergrund, Karten, Tabs
- Texte, Buttons, Rahmen
- Vorschau-Tabelle
- Statistiken
- Verlauf-Farben

---

## Drag & Drop

Drag & Drop erfordert `tkinterdnd2`:

```bash
pip install tkinterdnd2
```

Ohne das Paket erscheint statt der Drop-Zone ein einfacher Klick-Dialog.

---

## Statusleiste

Unten im Fenster:
- Aktueller Status (Aktion, Fehler, Bereit)
- Bash-Verfügbarkeit (`✅` oder `❌`)
- GUI-Version

---

## Tastaturkürzel

| Kürzel | Funktion |
|---|---|
| `Enter` in Drop-Zone | Ordner-Dialog öffnen |
| `Alt+F4` / `⌘W` | Fenster schließen (mit Bestätigung wenn Prozess läuft) |
