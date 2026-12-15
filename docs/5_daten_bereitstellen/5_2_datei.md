---
id: dateiformate
title: Datei
sidebar_label: Datei
sidebar_position: 2
---

# Datei

Diese Seite beschreibt, welche offenen Dateiformate sich für OGD eignen, wie eine CSV-Datei aufgebaut sein soll und wie Dateien bei neuen Daten aktualisiert werden. 

---

## Tabellarische Daten

<table>
<thead>
<tr><th>Format</th><th>Endung</th><th>Verwendung</th></tr>
</thead>
<tbody>
<tr>
<td><strong>CSV</strong></td>
<td><code>.csv</code></td>
<td>

CSV ist das **Standardformat** für tabellarische Daten und wird für die meisten OGD-Datensätze genutzt. Es ist einfach, offen und gut für die Weiterverwendung geeignet. Auf Folgendes muss geachtet werden:
- **Zeichenkodierung:** UTF-8, bevorzugt UTF-8 BOM (verbessert die Darstellung in Programmen wie Excel)
- **Trennzeichen:** Komma `,` (kein Semikolon)
- **Dezimaltrennzeichen:** Punkt `.` (kein Komma)
- **Erste Zeile:** Spaltenüberschriften (Header) nach den [Namenskonventionen](../daten/namenskonventionen), ab der zweiten Zeile folgen die Daten
- **Keine Nicht-Daten-Zeilen:** keine Leerzeilen, Kommentare oder Fussnoten
- **Zeilenlänge:** max. ca. 160 Zeichen (technisches Maximum 8000 Zeichen)

</td>
</tr>
<tr>
<td><strong>Parquet</strong></td>
<td><code>.parquet</code></td>
<td>Für sehr grosse Datenmengen</td>
</tr>
</tbody>
</table>

:::warning Warum Excel nicht geeignet ist
Excel-Dateien sind im Verwaltungsalltag verbreitet, für OGD jedoch ungeeignet. Das Format ist proprietär, enthält oft Formatierungen, Formeln oder mehrere Tabellenblätter und erschwert damit die maschinelle Verarbeitung.
:::


## Strukturierte und verschachtelte Daten

| Format | Endung | Verwendung |
|--------|--------|------------|
| **JSON** | `.json` | Verschachtelte oder hierarchische Strukturen |
| **XML** | `.xml` | Strukturierte Daten |

---

## Dateien aktualisieren

Wenn sich Daten über die Zeit verändern, können Dateien auf zwei Arten im Datenkatalog aktualisiert werden:

**Strategie 1: Bestehende Distribution erweitern**:
Die bestehende Datei wird laufend ergänzt. Neue Daten kommen hinzu, der Link zum Datensatz bleibt gleich.
Dies ist geeignet für Daten geringer Grösse, die kontinuierlich wachsen.

**Strategie 2: Separate Distribution pro Zeitraum**: Für jeden Zeitraum (z. B. Jahr) wird eine eigene Distribution erstellt. Historische Daten bleiben unverändert erhalten. Dies ist geeignet für grosse Datensätze sowie Daten, die periodisch abgeschlossen werden.