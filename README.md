# Englisch Vokabeltrainer (5. Klasse)

Ein schlanker, browserbasierter Vokabeltrainer als einzelne HTML-Datei (`index.html`) ohne Backend oder Installation.

## Funktionen

- **Abfragemodi:** Freitexteingabe (inkl. Lückentext mit `___`), Tippfehler-Erkennung (Levenshtein-Distanz) und Multiple-Choice-Auswahl (3 Optionen).
- **Filter:** Nach Unit, Überschrift und maximaler Seitenzahl (`Bis Seite`). Automatische Zuordnung von Unit und Überschrift über die Seitenzahl (ab Seite 8).
- **Lernhilfen & Audio:** Bis zu 5 Hilfen pro Session (nach 10 Sekunden Wartezeit) und englische Sprachausgabe (`en-GB` über Web Speech API).
- **Session-Timer:** 15-Minuten-Timer mit Pause-Dialog und Zusammenfassung.
- **Vokabelverwaltung & Backup:** Import per Text (`deutsch ; englisch ; seite`), Löschen einzelner Einträge, Zurücksetzen des Lernstands sowie JSON-Export/-Import.
- **Lokale Speicherung:** Lernstand und Vokabeln bleiben im `localStorage` des Browsers erhalten.

## Nutzung

1. `index.html` in einem modernen Browser öffnen (oder über GitHub Pages bereitstellen).
2. Im Tab **Lernen** optional Unit, Überschrift oder Seitenzahl filtern.
3. Im Tab **Vokabeln & Backup** eigene Vokabeln hinzufügen oder ein JSON-Backup sichern.

## Technische Hinweise

- **Speicherschlüssel:** `englisch_vokabeln_5kl_v4` im `localStorage`.
- **Sprachausgabe:** Abhängig von den im Browser/Betriebssystem installierten `en-GB`-Stimmen.
- **Datenschutz:** Keine Server-Übertragung; Backups liegen lokal (z. B. in iCloud Drive).
