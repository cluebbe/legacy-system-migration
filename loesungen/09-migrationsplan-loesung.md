# Lösung zu Übung 9: Migrationsplan

> Ein möglicher Plan. Bewerten Sie Begründungen und die Einhaltung der Rahmenbedingungen, nicht die Übereinstimmung im Detail.

## 1. Ziele und Umfang

- Bestands-API bis Ende von Monat 9 produktiv
- ORDIS bis Ende von Monat 21 abgeschaltet
- Ungeplante Ausfälle auf höchstens 4 Stunden pro Jahr gesenkt
- Nicht im Umfang: Ablösung der FiBu, neuer Webshop, neue Preismodelle

## 2. Strategie

Schrittweise nach Strangler Fig, Auftrag und Lager gemeinsam. Modularer Monolith auf verwalteten Cloud-Diensten, eigenständige Bestands-API, Anti-Corruption Layer zu ORDIS.

## 3. Phasenplan

| Phase | Monate | Ergebnis | Meilenstein | Budget |
|---|---|---|---|---:|
| 1 Assessment und Fundament | 1–3 | Inventar, Risikoregister, Wissenstransfer gestartet | alle Datenbankzugriffe erklärt oder als Risiko geführt | 200.000 € |
| 2 Plattform und Bestands-API | 3–8 | API live im August | Großkunde nutzt API produktiv | 450.000 € |
| 3 Stammdaten und Preise, Reporting | 6–9 | Kunden, Artikel, Preise im neuen System; 35 Berichte abgelöst | Abgleich ohne unerklärte Abweichung, live bis 30. September | 500.000 € |
| Freeze | 10 bis Mitte 13 | Bau und Schattenbetrieb für Auftrag und Lager, keine Umstellung | Saison ohne projektbedingten Ausfall | in Phase 4 |
| 4 Auftrag, Lager & Versand | 10–16 | gemeinsamer Cut-over im April (Monat 16) | höchstens 0,1 % nicht akzeptierte Abweichungen | 750.000 € |
| 5 Fakturierung | 15–18 | Nachtlauf entfällt | ein vollständiger Monatsabschluss parallel gerechnet | 300.000 € |
| Schulung und Change | 1–18 | Key User, Übungslager | 90 % der Betroffenen vor dem Cut-over geschult | 200.000 € |
| 6 Hypercare und Abschaltung | 19–21 | Archiv geprüft, ORDIS aus | Lesezugriff auf Altbelege nachgewiesen | aus Reserve/Betrieb |
| | | | **Summe** | **2.400.000 €** |

**Reserve:** Es bleiben 100.000 €, also rund 4 %. Das ist für ein Vorhaben dieser Art sehr knapp. Die Gruppe sollte mehr Budget, weniger Umfang oder eine stufenweise Freigabe vorschlagen.

## 4. bis 7. Kernpunkte

- **Daten:** Je Datenobjekt führt immer genau ein System. Aktive Daten werden migriert, alte Belege in ein lesbares Archiv überführt.
- **Test:** Dreistufiger Abgleich, Parallelbetrieb, Regressionstests aus echten Aufträgen, mindestens zwei Generalproben.
- **Go-Live:** Wochenend-Cut-over mit vorab geladenem Bestand. Hypercare vier Wochen; Ende, wenn zwei Wochen lang kein kritischer Fehler auftritt.
- **Menschen:** Wissenstransfer mit Renate Behrens ab Monat 1, abgeschlossen vor dem Cut-over in Monat 16; danach Reserve. Ein Beratervertrag für die Zeit danach ist möglich, darf aber nicht die Grundlage des Plans sein.

## 8. Entscheidungen

1. Freigabe der Phasen 1 und 2 (650.000 €)
2. Umgang mit der zu kleinen Reserve
3. Benennung eines Data Owners je Datenobjekt

## Bonus

| Top-Risiko | Frühwarnsignal | Gegenmaßnahme | Fallback |
|---|---|---|---|
| API nicht bis Ende September live | Abnahmetest mit dem Großkunden im Juli nicht möglich | Umfang auf Bestandsabfrage begrenzen | abgestimmte Zwischenlösung: Bestandsdatei alle 15 Minuten |
| Cut-over Auftrag/Lager scheitert | Generalprobe überschreitet das Zeitfenster | Vorab-Laden, zweite Generalprobe | Rollback auf ORDIS, Ausweichtermin im Mai |
| Preislogik falsch verstanden | Quote im Parallelbetrieb sinkt nicht | Testfälle mit Renate Behrens | Preisberechnung vorübergehend weiter aus ORDIS |

**Abbruch nach der Hälfte (Monat 9):** API, Stammdaten und Berichte laufen im neuen System, Aufträge in ORDIS. Der Zustand ist betreibbar, wenn die Synchronisation überwacht und einem Team zugeordnet ist. Der Support für die ORDIS-Datenbank endet trotzdem mit Monat 24.

## Typische Schwächen in Gruppenplänen

- API erst für Monat 12 geplant: Das liegt im Freeze.
- Umstellung im Oktober oder Dezember.
- Kein Schritt zur Abschaltung von ORDIS.
- Schulung erst kurz vor dem Go-Live.
