---
id: dateidownload-oder-api
title: Dateidownload oder API?
sidebar_label: Dateidownload oder API?
sidebar_position: 1
---
# Dateidownload oder API?

OGD müssen offen und maschinenlesbar bereitgestellt werden. Maschinenlesbar heisst: Computersysteme können die Daten ohne manuelle Nacharbeit einlesen, verarbeiten und auswerten.

Dafür gibt es zwei Wege: eine offene, gut dokumentierte Schnittstelle (API) oder eine Datei in einem offenen, nicht-proprietären Format. Unabhängig vom Weg gelten für die Inhalte dieselben Regeln, etwa die [Namenskonventionen](../daten/namenskonventionen) und [Datentypen](../daten/datentypen).

---

## Dateidownload

Eine Datei enthält den Datensatz als Ganzes und wird heruntergeladen. Es erleichtert den schnellen Einstieg und Auswertungen ohne Programmierkenntnisse.

Welche Dateiformate sich eignen und wie eine Datei aktualisiert wird, steht unter [Datei](./dateiformate).

## API

Eine API (Application Programming Interface) ermöglicht den direkten, automatisierten Zugriff auf Daten ohne manuellen Download. Sie ist die richtige Wahl, wenn Daten (unter anderem) für die maschinelle Weiterverarbeitung gedacht sind, etwa für Anwendungen, Dashboards oder automatisierte Auswertungen (siehe «[DevOps for Data](https://do4ds.com/chapters/sec1/1-2-proj-arch.html#choose-the-right-presentation-layer)»).
Da OGD grundsätzlich maschinenlesbar und weiterverwendbar sein sollen, sind APIs nicht nur für laufend aktualisierte Daten ideal, sondern für alle Datensätze empfehlenswert. Sie lösen statische Dateidownloads schrittweise ab und machen Verwaltungsdaten zu jederzeit aktuellen Distributionen. 

Am besten wird die offene API direkt im Quellsystem umgesetzt, also dort, wo die Daten entstehen und gepflegt werden (z. B. in einer Fachapplikation). Die API greift dann auf die Originaldaten zu und ist automatisch aktuell. Auch Daten, die nicht in einem System, sondern in Tabellen liegen, lassen sich per API bereitstellen. Dazu werden sie in eine Datenbank geladen und über ein Framework als API veröffentlicht. Die Aktualisierung bleibt dabei aber manuell: Die Daten müssen nachgeführt und neu geladen werden.

Wie eine gute API aufgebaut ist, beschreibt die Seite [API](./schnittstellen-api).

:::info API direkt aus dem Quellsystem
Stammen die Daten aus einer spezifischen Fachapplikation, bietet die Software häufig bereits eine API an. Es lohnt sich, dies gemeinsam mit dem Softwarehersteller zu prüfen.
:::