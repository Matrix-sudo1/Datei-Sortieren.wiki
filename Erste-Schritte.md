# 🚀 Erste Schritte

## Script – Erster Sortiervorgang

### Schritt 1: Vorschau anzeigen

Bevor Dateien wirklich verschoben werden, immer zuerst eine Vorschau machen:

```bash
bash datei_sortieren.sh ~/Downloads --dry-run
```

Die Ausgabe zeigt, wohin jede Datei verschoben werden würde – ohne dass sich etwas ändert.

```
Konfiguration: config.txt
VORSCHAU-MODUS
--------------------------------------------
VORSCHAU: foto.jpg      ->  Bilder/
VORSCHAU: musik.mp3     ->  Audio/
VORSCHAU: rechnung.pdf  ->  Dokumente/
VORSCHAU: archiv.zip    ->  Archive/
VORSCHAU: unbekannt.xyz ->  Sonstiges/
--------------------------------------------
Vorschau: 4 sortiert, 1 Sonstiges, 0 ignoriert.
```

### Schritt 2: Sortieren starten

```bash
bash datei_sortieren.sh ~/Downloads
```

Die Dateien werden in Unterordner verschoben:

```
Downloads/
├── Audio/
│   └── musik.mp3
├── Bilder/
│   └── foto.jpg
├── Dokumente/
│   └── rechnung.pdf
├── Archive/
│   └── archiv.zip
└── Sonstiges/
    └── unbekannt.xyz
```

### Schritt 3: Rückgängig machen (falls nötig)

```bash
bash datei_sortieren.sh ~/Downloads --undo
```

Alle Dateien werden in ihre ursprünglichen Positionen zurückverschoben und die Unterordner werden geleert.

---

## GUI – Erster Sortiervorgang

### Schritt 1: GUI starten

```bash
python3 gui.py
```

### Schritt 2: Ordner auswählen

- Auf die Drag-&-Drop-Zone klicken **oder** einen Ordner per Drag & Drop hineinziehen.

### Schritt 3: Vorschau laden

- Auf **🔍 Vorschau** klicken, um zu sehen, wie die Dateien sortiert würden.
- Die Tabelle zeigt Dateiname, Kategorie und Zielordner.

### Schritt 4: Sortieren

- Auf **🚀 Sortieren starten** klicken.
- Den Bestätigungsdialog mit „Ja" bestätigen.
- Der Fortschritt wird im **Verlauf**-Tab live angezeigt.

### Schritt 5: Ergebnis prüfen

- Der **Statistiken**-Tab zeigt eine Übersicht nach Kategorien.
- Mit **↩ Rückgängig** im Verlauf-Tab kann die Sortierung rückgängig gemacht werden.

---

## Häufige erste Schritte

```bash
# Nur Vorschau
bash datei_sortieren.sh ~/Downloads --dry-run

# Sortieren und HTML-Bericht erstellen
bash datei_sortieren.sh ~/Downloads --bericht

# Fotos-Profil verwenden
bash datei_sortieren.sh ~/Fotos --profil fotos

# Kopieren statt Verschieben
bash datei_sortieren.sh ~/Downloads --kopieren

# Unterordner ebenfalls sortieren
bash datei_sortieren.sh ~/Downloads --unterordner
```

---

## Nächste Schritte

- [Konfiguration anpassen](Konfiguration) – eigene Kategorien definieren
- [Profile verwenden](Profile) – vorgefertigte Sortierregeln für Fotos, Büro, Code
- [Watch-Modus einrichten](Watch-Modus) – Ordner automatisch überwachen