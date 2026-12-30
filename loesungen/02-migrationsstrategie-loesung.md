# Lösung zu Übung 2: Migrationsstrategie

> Beispiellösung. Andere Entscheidungen sind richtig, wenn die Begründung zur Fallstudie passt.

## Aufgabe 1

| Modul | Strategie | Begründung |
|---|---|---|
| M1 Kundenstamm | Repurchase | Standardprozess, am Markt gut abgedeckt; Alternative: Refactor als kleines Modul |
| M2 Artikel & Preise | Refactor | Die Preislogik unterscheidet RTH vom Wettbewerb |
| M3 Auftragserfassung | Refactor | Kern des Geschäfts, viele Kanäle |
| M4 Lager & Versand | Repurchase oder Refactor | Lagersoftware gibt es als Standard; die Auswahl kostet aber Zeit |
| M5 Fakturierung | Refactor | Hängt eng an Auftrag und Preis; Alternative: Standardmodul der FiBu |
| M6 Reporting | Retire und Replatform | 105 ungenutzte Berichte streichen, 35 auf eine BI-Plattform bringen |

## Aufgabe 2

1. **Dafür:** keine lange Koexistenz und keine doppelten Schnittstellen; klarer Schlusspunkt; kürzere Phase mit doppeltem Betrieb.
2. **Dagegen:** Der Großkunde braucht die API schon bis Monat 12. Der Saison-Freeze lässt wenige Termine zu. Nach dem gescheiterten Vorprojekt fehlt Vertrauen. Alle Module teilen eine Datenbank, ein Fehler trifft daher alles zugleich. Zum Rentenbeginn am Ende von Monat 18 wäre das neue System noch kaum erprobt.
3. **Entscheidung:** schrittweise. Eng gekoppelte Teile wie Auftrag und Lager dürfen innerhalb des Vorgehens gemeinsam umgestellt werden.

## Aufgabe 3

| Schritt | Abgelöst | Nutzen | Führendes System |
|---|---|---|---|
| 1 | noch nichts; API-Fassade mit lesender Bestandsabfrage | Großkunde bedient | ORDIS für alles |
| 2 | Reporting | Datenbank entlastet, Altlasten entfernt | ORDIS für alles; BI liest nur |
| 3 | Kundenstamm, Artikel & Preise | saubere Stammdaten, Preis-API | Neu für Kunden, Artikel, Preise; ORDIS für Bestände |
| 4 | Auftragserfassung, Lager & Versand | VB6-Client entfällt | Neu, auch für Bestände |
| 5 | Fakturierung | Nachtlauf entfällt | Neu für alles |
| 6 | ORDIS abschalten | Lizenz- und Supportkosten entfallen | Neu; Archiv nur lesend |

**Zur Fassade:** Neue Aufrufe (API, Webshop, EDI) laufen über ein API-Gateway beziehungsweise die Import-Schicht. Die Forms-Clients lassen sich dort nicht umleiten, weil sie direkt auf die Datenbank zugreifen. Hier braucht es Synchronisation, etwa Change Data Capture oder Views und Trigger an der Datenbank, bis das jeweilige Modul abgelöst ist.

**Bestands-API:** Schritt 1. Wegen des Freeze muss sie bis Ende September (Monat 9) live sein, nicht erst bis Monat 12.

## Hinweise zur Moderation

- Haken Sie nach, wenn eine Gruppe ein Datenobjekt in zwei Systemen gleichzeitig pflegt.
- Viele Gruppen beginnen mit M3, weil es das wichtigste Modul ist. Frage dazu: „Was lernen Sie vorher mit weniger Risiko?“
