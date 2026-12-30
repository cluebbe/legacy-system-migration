# Übung 4: Daten profilieren, bereinigen, abbilden

**Lektion 4** · 40 Minuten · Zweiergruppen · Grundlage: Datenauszug unten

## Ziel

Sie erkennen Datenqualitätsprobleme, formulieren Transformationsregeln und weisen nach, dass nichts verloren geht.

## Material: Auszug aus `KUNDEN_ALT`

| KDNR | NAME | STRASSE | PLZ_ORT | LAND | TEL | STATUS | ANLAGE_DT | UMSATZ_VJ |
|---|---|---|---|---|---|---|---|---:|
| 10001 | Müller Elektro GmbH | Hauptstr. 5 | 50667 Köln | D | 0221/445566 | A | 12.03.1999 | 48.200,50 |
| 10002 | MÃ¼ller Elektro GmbH | Hauptstrasse 5 | 50667 Köln | DE | 0221 445566 | A | 1999-03-12 | 0,00 |
| 10003 | Kabel Schmitz KG | Ringstr. 12 | 1067 Dresden | D | info@kabel-schmitz.example | A | 05.11.2003 | 12.980,00 |
| 10004 | Weber & Sohn | Am Markt 1 | 04109 Leipzig | | 0341 998877 | G | 01.01.1900 | 7.310,20 |
| 10005 | TESTKUNDE NICHT LÖSCHEN | x | 99999 Test | D | 0 | A | 01.01.1900 | 0,00 |
| 10006 | Janssen Haustechnik | Deichweg 8 | 26721 Emden | BRD | 04921-3344 | X | 17.07.2008 | 0,00 |
| 10007 | Alpin Technik AG | Bahnhofstr. 22 | 8001 Zürich | CH | +41 44 5556677 | A | 22.02.2012 | 95.400,00 |
| 10008 | Kabel Schmitz KG (NEU!!) | Ringstr. 12 | 01067 Dresden | D | 0351 776655 | A | 14.01.2019 | 31.050,75 |
| 10009 | Otto Brandt | Lindenallee 3 | 80331 München | D | 089 112233 | 9 | 30.02.2015 | 1.120,00 |
| 10010 | Nordlicht Solar GmbH | Hafenstr. 40 | 24103 Kiel | D | 0431 665544 | A | 09.09.2021 | -2.450,00 |

Bekannt ist nur: `A` = aktiv, `G` = gesperrt.

**Zielstruktur `customer`**

| Feld | Typ und Regel |
|---|---|
| `customer_id` | neu vergeben, eindeutig |
| `legacy_ids` | Liste aller alten Kundennummern, Pflicht |
| `name` | Text, Pflicht |
| `street`, `postal_code`, `city` | getrennte Felder, Pflicht |
| `country` | ISO-Code mit zwei Buchstaben, Pflicht |
| `phone`, `email` | optional |
| `status` | `ACTIVE`, `BLOCKED` oder `INACTIVE` |
| `created_on` | Datum oder leer |
| `revenue_prev_year` | Dezimalzahl, darf negativ sein |

## Aufgabe 1: Profiling (10 Minuten)

Finden Sie mindestens acht Auffälligkeiten.

| Nr. | Feld und KDNR | Auffälligkeit | Fehler oder fachlich möglich? | Wer entscheidet? |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| … | | | | |

## Aufgabe 2: Transformationsregeln (12 Minuten)

Formulieren Sie Regeln so, dass zwei Personen sie gleich umsetzen würden.

| Zielfeld | Regel | Verhalten, wenn die Regel nicht greift |
|---|---|---|
| `postal_code` | | |
| `country` | | |
| `phone` / `email` | | |
| `status` | | |
| `created_on` | | |
| Dubletten | | |

**Achtung:** Funktioniert Ihre Regel für die Postleitzahl auch bei Kunde 10007?

## Aufgabe 3: Abgleich (10 Minuten)

Wenden Sie Ihre Regeln auf die zehn Datensätze an.

| Prüfung | Quelle | Verworfen | Zusammengeführt | Ziel | Stimmt es? |
|---|---:|---:|---:|---:|---|
| Anzahl Datensätze | 10 | | | | |
| Summe `UMSATZ_VJ` | | | | | |

## Aufgabe 4: Diskussion (8 Minuten)

1. Welche Probleme beheben Sie in ORDIS **vor** der Migration, welche in der Transformation?
2. Eine automatische Regel findet weitere 1.204 mögliche Dubletten. Führen Sie alle automatisch zusammen?
