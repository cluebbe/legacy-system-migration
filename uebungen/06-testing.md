# Übung 6: Abgleich und Parallelbetrieb auswerten

**Lektion 6** · 30 Minuten · Gruppen zu 2 bis 3 Personen

## Ziel

Sie lesen Abgleichsberichte kritisch, klassifizieren Abweichungen und geben eine Freigabeempfehlung ab.

## Material A: Bericht der dritten Probemigration

| Prüfung | Quelle | Geplant ausgeschlossen | Ziel |
|---|---:|---:|---:|
| Kunden, Anzahl | 38.412 | 1.204 Dubletten, 96 Testkunden | 37.112 |
| Artikel, Anzahl | 210.300 | 18.450 ausgelaufen | 191.850 |
| Artikel mit Preis 0,00 € (migrierter Bestand) | 45 | – | 320 |
| Offene Aufträge, Anzahl | 6.240 | 0 | 6.228 |
| Offene Posten, Summe | 4.816.233,10 € | 0 | 4.816.195,60 € |
| Lagerplätze, Anzahl | 188.400 | 0 | 188.400 |
| Lagerbestand, Summe Stück | 2.914.500 | 0 | 2.902.500 |

## Aufgabe 1: Bericht lesen (12 Minuten)

| Prüfung | Erwarteter Zielwert | Abweichung | Vermutete Ursache | Kritisch? |
|---|---:|---:|---|---|
| Kunden | | | | |
| Artikel | | | | |
| Artikel mit Preis 0,00 € | | | | |
| Offene Aufträge | | | | |
| Offene Posten | | | | |
| Lagerplätze | | | | |
| Lagerbestand | | | | |

Welche Fehler wären bei einem reinen Zählabgleich **nicht** aufgefallen?

## Material B: Parallelbetrieb über drei Tage

ORDIS und das neue System haben dieselben 13.500 Aufträge verarbeitet. 81 Ergebnisse weichen ab:

| Klasse | Anzahl | Beobachtung |
|---|---:|---|
| 1 | 54 | Differenz genau 0,01 €; ORDIS rundet je Position, das neue System am Ende |
| 2 | 20 | neues System wendet Staffelpreise ab der falschen Menge an |
| 3 | 7 | ORDIS berechnet bei Teillieferung doppelte Versandkosten |

Vereinbartes Kriterium: höchstens **0,1 %** Abweichungen, die nicht fachlich akzeptiert sind.

## Aufgabe 2: Abweichungen bewerten (12 Minuten)

1. Welche Klasse ist ein Fehler im neuen System, welche ein Fehler im Altsystem, welche eine Entscheidung des Fachbereichs?
2. Wie hoch ist die Quote insgesamt? Wie hoch ist sie, wenn der Fachbereich Klasse 1 akzeptiert? Wie hoch, wenn zusätzlich Klasse 3 akzeptiert ist?
3. Geben Sie eine Empfehlung: Freigabe, Freigabe mit Auflagen oder keine Freigabe.

## Aufgabe 3: Regressionstests (6 Minuten)

Nennen Sie fünf Geschäftsvorfälle, die Sie als automatisierten Regressionstest festhalten würden. Mindestens einer soll aus der Hauptsaison stammen.
