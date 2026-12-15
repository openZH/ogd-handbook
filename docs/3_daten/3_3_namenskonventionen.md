---
id: namenskonventionen
title: Namenskonventionen
sidebar_label: Namenskonventionen
sidebar_position: 3
---

# Namenskonventionen

import Tag from '@site/src/components/Tag';

Diese Regeln gelten für alle Variablennamen: für Spaltenüberschriften in Dateien (z. B. CSV) ebenso wie für Feldnamen in APIs.

## Variablennamen

Für Spaltenüberschriften (Header) und Feldnamen gelten folgende Empfehlungen:

| Empfehlung | <Tag text="✓ Gut" variant="good" /> | <Tag text="✗ Vermeiden" variant="bad" /> |
|------------|------------------------------------------------|------------------------------------------------------|
| Keine reine Zahlen | `code_3725` | `3725` |
| Eindeutig und selbsterklärend | `flaeche_ha` | `flaeche` |
| Konsequent Kleinbuchstaben | `gebiet_code` | `Gebiet_Code` |
| Keine Leerzeichen. Wörter mit Underscore verbinden | `gesuche_total` | `gesuche total` |
| Keine Sonderzeichen (ausser `_`) | `anteil_prozent` | `anteil_%`, `anteil\nprozent` |
| Umlaute sind nicht empfohlen | `bevoelkerung` | `bevölkerung` |
| Maximal 32 Zeichen lang | `bevoelkerung_reformiert` | `bevoelkerung_ohne_oder_andere_konfession` |

---

## Werte

Für die Werte selbst gelten folgende Empfehlungen:

| Empfehlung | <Tag text="✓ Gut" variant="good" /> | <Tag text="✗ Vermeiden" variant="bad" /> |
|------------|------------------------------------------------|------------------------------------------------------|
| Sonderzeichen und Umlaute erlaubt | `Zürich`, `Ärztekammer` | - |
| Nicht übermässig lange Zeilen | Max. ~160 Zeichen | Mehr als 8000 Zeichen (technisches max.) |
| Keine Nicht-Daten-Zeilen | Nur Header + Datenzeilen | Leerzeilen, Kommentare, Fussnoten |

---

:::tip CSV mit KI prüfen
Mit dem [CSV-Check](/checklisten_anleitungen/csv-mit-ki-pruefen) kannst du deine Distribution auf die Einhaltung des OGD-Datenstandards prüfen.
:::