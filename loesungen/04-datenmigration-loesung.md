# Lösung zu Übung 4: Datenmigration

## Aufgabe 1: Auffälligkeiten

| Nr. | Feld und KDNR | Auffälligkeit | Bewertung | Wer entscheidet? |
|---|---|---|---|---|
| 1 | NAME, 10002 | „MÃ¼ller“: UTF-8 als Latin-1 gelesen | Fehler | IT |
| 2 | 10001 / 10002 | gleiche Firma, Adresse, Telefonnummer | Dublette | Vertrieb |
| 3 | 10003 / 10008 | gleiche Firma und Adresse, abweichende PLZ-Schreibweise | wahrscheinliche Dublette | Vertrieb |
| 4 | PLZ_ORT, 10003 | führende Null fehlt (01067) | Fehler | IT |
| 5 | TEL, 10003 | E-Mail-Adresse im Telefonfeld | Fehler, Inhalt aber wertvoll | IT |
| 6 | LAND, 10004 | leer | Fehler, aus PLZ ableitbar | Vertrieb bestätigt Regel |
| 7 | ANLAGE_DT, 10004 und 10005 | 01.01.1900 als Platzhalter | „unbekannt“ | IT |
| 8 | 10005 | Testdatensatz | verwerfen | Vertrieb |
| 9 | LAND, mehrere | D, DE, BRD | uneinheitlich | IT |
| 10 | STATUS, 10006 und 10009 | undokumentierte Codes X und 9 | unklar | Fachbereich, Renate Behrens |
| 11 | ANLAGE_DT, 10009 | 30.02.2015 existiert nicht | Fehler | IT |
| 12 | ANLAGE_DT, 10002 | anderes Datumsformat | Fehler | IT |
| 13 | UMSATZ_VJ, 10010 | negativ | fachlich möglich (Gutschriften) | Buchhaltung |
| 14 | PLZ, 10007 | vierstellig | **korrekt**, Schweizer PLZ | – |

## Aufgabe 2: Regeln

| Zielfeld | Regel | Wenn sie nicht greift |
|---|---|---|
| `country` | D, DE, BRD → DE; CH → CH; leer und fünfstellige PLZ → DE, protokollieren | Fehlerliste |
| `postal_code` | Text vor dem ersten Leerzeichen. **Erst Land bestimmen:** bei DE auf 5 Stellen mit führender Null auffüllen, bei CH 4 Stellen prüfen | Fehlerliste |
| `phone` / `email` | enthält „@“ → `email`; sonst Ziffern in internationales Format; „0“ → leer | Feld leer, protokollieren |
| `status` | A → ACTIVE, G → BLOCKED; X und 9 erst nach Klärung | Datensatz **anhalten**, nicht raten |
| `created_on` | beide Formate lesen; 01.01.1900 → leer | ungültiges Datum → leer, protokollieren |
| Dubletten | gleicher normalisierter Name **und** gleiche normalisierte Adresse → Kandidat; der Fachbereich bestätigt; Umsätze addieren, alle alten Nummern in `legacy_ids` | getrennt lassen |

## Aufgabe 3: Abgleich

Annahme: Der Fachbereich hat beide Dubletten bestätigt und X sowie 9 als `INACTIVE` festgelegt.

| Prüfung | Quelle | Verworfen | Zusammengeführt | Ziel | Stimmt? |
|---|---:|---:|---:|---:|---|
| Anzahl | 10 | 1 | 2 | 7 | ja: 10 − 1 − 2 = 7 |
| Summe | 193.611,45 | 0,00 | 0,00 | 193.611,45 | ja, wenn Umsätze addiert werden |

Kabel Schmitz hat nach der Zusammenführung 44.030,75 €. Wer nur den „neueren“ Datensatz behält, verliert 12.980,00 €.

Ist die Bedeutung von X und 9 noch offen, werden 10006 und 10009 angehalten. Der Bericht muss sie dann als eigene Spalte „angehalten“ zeigen.

## Aufgabe 4

1. **In ORDIS vorab:** Dubletten, Testdaten, fehlende Länder; das nützt sofort und der Fachbereich kennt die Masken. **In der Transformation:** Formate, Codes, Zeichensatz, führende Nullen.
2. Nein. Automatisch nur bei eindeutiger Übereinstimmung, zum Beispiel gleicher USt-IdNr. Den Rest prüft der Fachbereich: Zusammenführen lässt sich später kaum rückgängig machen.
