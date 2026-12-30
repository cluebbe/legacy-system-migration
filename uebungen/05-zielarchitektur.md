# Übung 5: Zielplattform, Architektur und Integration

**Lektion 5** · 35 Minuten · Gruppen zu 3 bis 4 Personen · Grundlage: [Fallstudie](00-fallstudie-rheintal.md)

## Ziel

Sie treffen nachvollziehbare Architekturentscheidungen und entwerfen eine Übersetzung zwischen Alt und Neu.

## Aufgabe 1: Entscheidungsmatrix (10 Minuten)

Bewerten Sie jede Option von 1 (schlecht) bis 5 (sehr gut). Die Gewichte dürfen Sie mit Begründung ändern, die Summe bleibt 100 %.

| Kriterium | Gewicht | On-Premise, modernisiert | Cloud: virtuelle Maschinen (IaaS) | Cloud: verwaltete Dienste (PaaS) |
|---|---:|---:|---:|---:|
| Geringer Betriebsaufwand | 25 % | | | |
| Skalierbarkeit in der Saison | 15 % | | | |
| Datenschutz und Compliance | 20 % | | | |
| Integrationsfähigkeit | 20 % | | | |
| Kosten über 5 Jahre | 10 % | | | |
| Vorhandenes Know-how | 10 % | | | |
| **Gewichtete Summe** | **100 %** | | | |

Welche Gewichtung müsste sich ändern, damit eine andere Option gewinnt?

## Aufgabe 2: Microservices oder Monolith? (5 Minuten)

Das Entwicklungsteam umfasst fünf Personen. Welchen Architekturstil wählen Sie? Welchen Teil würden Sie trotzdem eigenständig betreiben?

## Aufgabe 3: Integrationsmuster (8 Minuten)

Wählen Sie: **synchrone API, Message Queue, Event (Publish/Subscribe)** oder **Datei/Batch**.

| Nr. | Situation | Muster | Begründung |
|---|---|---|---|
| 1 | Der Großkunde fragt den Bestand eines Artikels ab | | |
| 2 | EDI-Aufträge kommen auch nachts an, wenn das Zielsystem gewartet wird | | |
| 3 | Lager, Fakturierung und Statistik sollen von einem neuen Auftrag erfahren | | |
| 4 | Die FiBu importiert einmal pro Nacht und wird nicht geändert | | |
| 5 | Kundendaten werden im neuen System geändert, ORDIS braucht sie noch | | |

## Aufgabe 4: Anti-Corruption Layer (12 Minuten)

ORDIS liefert diesen Datensatz:

```text
AUFNR   = 00481516
KDNR    = 10007
STAT    = 4
LIEFSP  = J
WERT    = 125050
WAEHR   =
TERMIN  = 00000000
```

Bekannte Regeln aus ORDIS:

- `STAT`: 1 = erfasst, 3 = freigegeben, 4 = teilgeliefert, 7 = fakturiert, 9 = storniert. Bei Aufträgen vor 2009 bedeutet 9 „archiviert“.
- `WERT` ist in der kleinsten Währungseinheit gespeichert.
- `WAEHR` leer bedeutet EUR, bei Kunden in der Schweiz CHF. Kunde 10007 sitzt in Zürich.
- `LIEFSP`: J = Liefersperre.
- `TERMIN` 00000000 bedeutet „kein Wunschtermin“.

1. Entwerfen Sie das Objekt, das der neue Auftragsdienst sehen soll, zum Beispiel als JSON.
2. Welche zusätzlichen Informationen braucht die Übersetzung, die nicht im Datensatz stehen?
3. Was tut die Schicht bei `STAT = 5`?
