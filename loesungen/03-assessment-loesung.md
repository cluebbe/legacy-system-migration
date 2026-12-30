# Lösung zu Übung 3: Assessment

## Aufgabe 1: Versteckte Abhängigkeiten

| Quelle | Ziel | Art | Folge beim Übersehen | Nächster Schritt |
|---|---|---|---|---|
| Excel-Makro Vertrieb | Tabelle `PREIS_KOND` | direkter Lesezugriff | 40 Personen ohne Angebotspreise | Zugriffe protokollieren, Preis-API anbieten |
| Trigger `TRG_BESTAND_UPD` | Auftragsstatus und `ZOLL_LOG` | Seiteneffekt in der Datenbank | falscher Status, fehlende Zollnachweise | alle Trigger auslesen, Regel dokumentieren |
| Job `NACHT_07` | unbekannte IP-Adresse | Dateiversand | unbekannter Empfänger ohne Daten; mögliches Sicherheitsproblem | Inhalt und Empfänger klären, erst dann abschalten |
| Webshop | View `V_PREIS_SHOP` | stündlicher Lesezugriff | Shop ohne aktuelle Preise | Schnittstellenliste korrigieren |
| Etikettendrucker | VB6-Versandclient | Hardware-Kopplung | kein Versand möglich | Druckertypen und Treiber inventarisieren |

## Aufgabe 2: Beispielregister

| Nr. | Risiko | Art | W | A | W × A | Maßnahme | Verantwortlich |
|---|---|---|---:|---:|---:|---|---|
| R1 | Behrens geht, Preislogik unverstanden → falsche Preise | operativ | 5 | 4 | 20 | Wissenstransfer ab Monat 1, Testfälle aus Echtdaten | Leitung Entwicklung |
| R2 | API verspätet → Großkunde kündigt | geschäftlich | 3 | 5 | 15 | API als erster Schritt, Termin Monat 9 | Projektleitung |
| R3 | Unbekannte Zugriffe auf die Datenbank → Ausfall nach Umstellung | technisch | 4 | 4 | 16 | Zugriffe über mehrere Monatsabschlüsse protokollieren | IT-Betrieb |
| R4 | Dubletten und Altdaten → falsche Kundenkonditionen | technisch | 4 | 3 | 12 | Profiling, Bereinigung mit Fachbereich | Data Owner Vertrieb |
| R5 | Lager lehnt das System ab → langsamer Versand | operativ | 3 | 4 | 12 | Key User früh einbinden, Übungslager | Leiter Lager |
| R6 | Verzug über Monat 24 → Datenbank ohne Support | geschäftlich | 2 | 4 | 8 | Reserve im Plan, Supportverlängerung anfragen | IT-Leitung |

Die Zahlen sind Einschätzungen. Wichtiger als der exakte Wert sind die Rangfolge und die Begründung.

## Aufgabe 3: Beispiel

| Prozess | Folge | RTO | RPO | Notverfahren |
|---|---|---|---|---|
| Auftragserfassung | 14.000 € je Stunde, Kunden weichen aus | 2 h | nahe 0 | EDI-Dateien puffern, Telefonaufträge auf Formular |
| Lager & Versand | Versandstopp | 2 h (reicht für gedruckte Listen) | 15 min | gedruckte Kommissionierlisten |
| Fakturierung | verspäteter Zahlungseingang | 24 h, am Monatsende 8 h | 24 h (Lauf wiederholbar) | Lauf nachholen |
| Reporting | verzögerte Auswertungen | 3 Tage | 24 h | letzter Stand |

## Aufgabe 4

Häufige Erkenntnis: Die Preislogik wird von Webshop **und** Vertrieb direkt gelesen. Eine Preis-API muss daher vor oder mit der Ablösung von Artikel & Preise bereitstehen.

## Hinweise zur Moderation

- „Unwahrscheinlich, also egal“ trifft bei `NACHT_07` nicht zu: Unbekannt ist nicht dasselbe wie ungenutzt.
- RTO und RPO legt der Fachbereich fest. Die IT nennt dazu die Kosten.
