# ⏰ Cronjob – Geplante Sortierungen

Der Cronjob-Assistent richtet automatische Sortierungen zu einer bestimmten Uhrzeit ein – täglich, ohne manuellen Eingriff.

> **Windows:** Cronjobs sind auf Windows nicht verfügbar. Bitte die [Windows-Aufgabenplanung](#windows) verwenden.

---

## Cronjob einrichten

```bash
bash datei_sortieren.sh ~/Downloads --cronjob 20:00
```

Richtet eine tägliche Sortierung von `~/Downloads` um **20:00 Uhr** ein.

```
✓ Cronjob: taeglich um 20:00 Uhr → /home/user/Downloads
  --cronjob-list | --cronjob-remove
```

### Mit Optionen kombinieren

```bash
# Mit Benachrichtigung und HTML-Bericht
bash datei_sortieren.sh ~/Downloads --cronjob 08:00 --notify --bericht

# Fotos-Profil täglich um Mitternacht
bash datei_sortieren.sh ~/Fotos --cronjob 00:00 --profil fotos
```

---

## Alle Cronjobs anzeigen

```bash
bash datei_sortieren.sh --cronjob-list
```

```
── Geplante Sortierungen ──
  20:00 Uhr  →  /home/user/Downloads
  08:30 Uhr  →  /home/user/Dokumente
```

---

## Alle Cronjobs entfernen

```bash
bash datei_sortieren.sh --cronjob-remove
```

```
2 Cronjob(s) entfernt.
```

> Nur vom Datei-Sortierer erstellte Einträge werden entfernt – andere Cronjobs bleiben unangetastet.

---

## GUI – Cronjob-Tab

In der GUI gibt es den Tab **⏰ Geplant**:

1. Uhrzeit mit den Spinboxen einstellen (Stunde : Minute)
2. Ordner vorher im **Sortieren**-Tab auswählen
3. **✅ Cronjob einrichten** klicken
4. Mit **📋 Alle anzeigen** prüfen, ob der Eintrag gesetzt wurde
5. Mit **🗑 Alle entfernen** wieder löschen

---

## Wie funktioniert es technisch?

Das Script verwaltet Einträge in der Crontab des aktuellen Benutzers. Jeder Eintrag wird mit dem Kommentar `# datei-sortierer-managed` markiert, damit er sicher identifiziert und entfernt werden kann.

Beispiel-Crontab-Eintrag:
```
0 20 * * * bash "/home/user/Datei-Sortieren/datei_sortieren.sh" "/home/user/Downloads" # datei-sortierer-managed
```

---

## Windows

Auf Windows die **Aufgabenplanung** verwenden:

1. `taskschd.msc` öffnen (Win+R → `taskschd.msc`)
2. **Aufgabe erstellen** → Name: `Datei-Sortierer`
3. **Trigger:** Täglich zur gewünschten Uhrzeit
4. **Aktion:** Programm starten
   - Programm: `C:\Program Files\Git\bin\bash.exe`
   - Argumente: `"C:\Pfad\zu\datei_sortieren.sh" "C:\Users\Name\Downloads"`
5. Speichern

---

## Fehlerbehebung

| Problem | Lösung |
|---|---|
| `crontab nicht gefunden` | `cron` installieren: `sudo apt install cron` |
| Cronjob läuft nicht | `crontab -l` prüfen; Log unter `/var/log/syslog` |
| Pfade mit Leerzeichen | Pfad in Anführungszeichen setzen |
| Kein Output | `--bericht` hinzufügen, HTML prüfen |