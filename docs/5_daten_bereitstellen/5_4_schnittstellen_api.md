---
id: schnittstellen-api
title: Schnittstellen (API)
sidebar_label: Schnittstellen (API)
sidebar_position: 3
---

# Schnittstellen (API)

Diese Seite beschreibt, wie eine API für OGD aufgebaut sein soll, damit die Schnittstellen im Kanton Zürich einheitlich und für alle Nutzenden gut verwendbar sind. Ob eine API für deine Daten sinnvoll ist, klärt die Seite [Datei oder API?](./datei-oder-api).

## Grundprinzip

Für OGD haben sich APIs bewährt, die Daten über HTTP ausliefern, meist im JSON-Format. Sie orientieren sich am Architekturstil REST (Representational State Transfer): Daten werden als Ressourcen über verständliche URLs angesprochen, und es werden die bestehenden HTTP-Methoden und Statuscodes genutzt.

Für die Inhalte gelten dieselben Regeln wie für Dateien: [Namenskonventionen](../daten/namenskonventionen), [Datentypen](../daten/datentypen) und [Datenstruktur](../daten/datenstruktur). Die folgenden Best Practices ergänzen, was für APIs zusätzlich gilt.

## Best Practices

### API mit OpenAPI beschreiben
Die OpenAPI Specification ist der verbreitete Standard, um eine API maschinenlesbar zu beschreiben. Eine JSON- oder YAML-Datei hält für jeden Endpunkt fest: 
- HTTP-Methode, URL und Kurzbeschrieb
- Parameter (Feldname, Kurzbeschrieb und Parameter-Typ).
- Antworten (Statuscode, Beschreibung, Beispiel) und deren **Schema**, also welche Felder mit welchem Datentyp geliefert werden

Daraus lassen sich automatisch Dokumentation (z.B. mit Swagger UI), Tests und Client-Code erzeugen. Viele Frameworks (z.B. plumber in R) erstellen die Beschreibung direkt aus dem Code.

:::tip API in der Metadatenverwaltung (MDV) dokumentieren
Die Dokumentation der API wird in der [Metadatenverwaltung](../6_checklisten_anleitungen/6_5_anleitungen_metadatenverwaltung.md) im [Metadatenfeld](../4_metadaten/) «Weitere Informationen» verlinkt. Ist kein Link verfügbar wird sie als zusätzliche Distribution erfasst.
:::

### Benennung der Endpunkte

Endpunkte heissen wie die Ressource, die sie liefern: als Nomen im Plural. Verben gehören nicht in die URL, denn die Aktion steckt bereits in der HTTP-Methode (z. B. GET).

✅ `/gemeinden` ➡️ Liste aller Gemeinden

❌ `/getGemeinden` ➡️ Verb in der URL

Ein einzelnes Objekt wird über seine ID angesprochen. Diese kann eine Zahl oder ein sprechender Name sein, muss aber eindeutig und dauerhaft sein. Da sich Namen ändern können (z. B. bei Gemeindefusionen), eignen sich offizielle Nummern wie die BFS-Nummer meist besser.

✅ `/gemeinden/173` oder `/gemeinden/hittnau` ➡️ Eine bestimmte Gemeinde

### Verschachtelung der Endpunkte
Verschachteln ist sinnvoll, wenn es eine natürliche Hierarchie gibt, etwa Gebäude innerhalb einer Gemeinde. Der Kontext macht die URL verständlicher:

✅ `/gemeinden/hittnau-173/gebaeude/kirche-2987` ➡️ Ein bestimmtes Gebäude in einer Gemeinde

Verschachtelungen ohne echte Hierarchie sind zu vermeiden.

### Filtern, Sortieren und Suchen
Filtern, Sortieren und Suchen sind keine eigenen Endpunkte, sondern Query-Parameter. Ein klarer Parametername eignet sich, um die URL für Nutzende leicht verständlich zu machen.

✅ `/gebaeude?typ=kirche&baujahr_ab=1800&baujahr_bis=1900` ➡️ Kirchen mit Baujahr zwischen 1800 und 1900

✅ `/gemeinden?suche=ikon` ➡️ Alle Gemeinden mit "ikon" im Namen

### Paginierung

Grosse Ergebnismengen sollen seitenweise ausgeliefert werden. Nutzende steuern dies über Parameter, die Antwort zeigt, ob weitere Seiten folgen:

✅ `/gebaeude?limit=100&offset=200` ➡️ Einträge 201 bis 300

### HTTP-Methoden
HTTP kennt verschiedene Methoden ([Übersicht](https://de.wikipedia.org/wiki/Representational_State_Transfer#Umsetzung)). In APIs werden meist nur diese fünf verwendet, entsprechend dem CRUD-Prinzip (Create, Read, Update, Delete):

| Methode | Zweck |
|---|---|
| `GET` | Daten abrufen |
| `POST` | Daten anlegen |
| `PUT` / `PATCH` | Daten ersetzen bzw. teilweise ändern |
| `DELETE` | Daten löschen |

Bei OGD werden Daten nur abgerufen, deshalb genügt in aller Regel `GET`. Achtung: `GET` darf niemals verwendet werden, um Daten zu ändern!

### Statuscodes und Fehlermeldungen

Jede Antwort enthält einen passenden HTTP-Statuscode, z. B. `200` (erfolgreich), `400` (fehlerhafte Anfrage) oder `404` (nicht gefunden). Diese Codes sind durch HTTP standardisiert, Programme können deshalb automatisch darauf reagieren. Eine Übersicht gibt es [hier](https://do4ds.com/chapters/append/cheatsheets.html).

Bei Fehlern ist verständliche Meldung hilfreich, die erklärt, was schiefging. Als Vorlage für den Aufbau eignet sich [RFC 9457 (Problem Details)](https://www.rfc-editor.org/rfc/rfc9457):

```json
{
  "status": 404,
  "title": "Gemeinde nicht gefunden",
  "detail": "Es gibt keine Gemeinde mit der ID 9999."
}
```
Achtung: Der Status in der Meldung ersetzt den HTTP-Statuscode nicht, beide müssen übereinstimmen. Ein häufiger Fehler: Die API antwortet mit `200` (erfolgreich), im Inhalt steht aber `"status": 404`. Programme werten dann die Fehlermeldung als gültige Daten aus.

### Rückwärtskompatibilität
Sobald eine API veröffentlicht ist bauen User Skripte, Pipelines und Analysen darauf auf. Änderungen dürfen diese nicht unbemerkt brechen:

- **Unproblematisch:** neue Endpunkte, Parameter oder Felder hinzufügen
- **Brechend:** Endpunkte oder Felder entfernen, umbenennen oder deren Datentyp ändern

Sind kritische Änderungen nötig, erhält die API eine neue Hauptversion. Meist steht diese direkt in der URL:

✅ `https://example-api.ch/v1/gemeinden` ➡️ bisherige Version, bleibt während einer angekündigten Übergangszeit verfügbar

✅ `https://example-api.ch/v2/gemeinden` ➡️ neue Version mit grossen Änderungen

Vorbeugend hilft es auch, Listen nicht direkt als Array zurückzugeben, sondern in ein Objekt zu verpacken. Einem Objekt lassen sich später neue Felder hinzufügen, ohne dass bestehende Abfragen brechen.

### HTTPS
Alle API-Aufrufe müssen über HTTPS erfolgen. Auch wenn OGD öffentlich sind, stellt die Verschlüsselung sicher, dass die Daten unterwegs nicht verändert werden. Zudem blockieren viele Browser und Werkzeuge unverschlüsselte HTTP-Verbindungen.

### Offener Zugang
OGD-APIs sollen ohne Registrierung oder API-Schlüssel nutzbar sein. 

## Gutes Beispiel aus dem Kanton Zürich

Die [Gebietsstammdaten-API](https://gebietsstammdaten.statistik.zh.ch/api/__docs__/) des Amts für Daten und Statistik setzt viele dieser Empfehlungen um. Sie wurde mit [`plumber`](https://www.rplumber.io/) erstellt und ist mit einer OpenAPI-Beschreibung samt Swagger UI dokumentiert. Das R-Paket [zhGebiete](https://github.com/statistikZH/zhGebiete) vereinfacht die Abfragen.