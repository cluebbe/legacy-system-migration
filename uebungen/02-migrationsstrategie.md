# Übung 2: Migrationsstrategie wählen

**Lektion 2** · 40 Minuten · Gruppen zu 3 bis 4 Personen · Grundlage: [Fallstudie](00-fallstudie-rheintal.md)

## Ziel

Sie wählen für jedes ORDIS-Modul eine passende Strategie und legen eine begründete Reihenfolge fest.

## Aufgabe 1: Strategie je Modul (12 Minuten)

Wählen Sie je Modul eine der sieben Optionen: **Retire, Retain, Rehost, Replatform, Repurchase, Refactor, Relocate**.

| Modul | Strategie | Begründung in einem Satz |
|---|---|---|
| M1 Kundenstamm | | |
| M2 Artikel & Preise | | |
| M3 Auftragserfassung | | |
| M4 Lager & Versand | | |
| M5 Fakturierung | | |
| M6 Reporting | | |

## Aufgabe 2: Big Bang oder schrittweise? (8 Minuten)

Die Projektleitung schlägt vor, alles an einem Wochenende umzustellen: „Dann haben wir es hinter uns.“

1. Nennen Sie zwei Argumente, die **für** diesen Vorschlag sprechen.
2. Nennen Sie drei Rahmenbedingungen der Fallstudie, die **dagegen** sprechen.
3. Treffen Sie eine Entscheidung.

## Aufgabe 3: Strangler-Fig-Reihenfolge (15 Minuten)

1. In welcher Reihenfolge lösen Sie die Module ab? Skizzieren Sie 4 bis 6 Schritte.
2. Wo sitzt die Fassade, die Aufrufe an Alt oder Neu verteilt? Bedenken Sie, dass Forms-Clients direkt auf die Datenbank zugreifen.
3. Welcher Schritt liefert dem Großkunden rechtzeitig die Bestands-API?
4. Welches System ist nach Ihrem **ersten** Schritt führend für Kunden, Artikel, Preise und Bestände?

| Schritt | Was wird abgelöst? | Nutzen nach diesem Schritt | Führendes System je Datenobjekt |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |

## Aufgabe 4: Vorstellung (5 Minuten)

Jede Gruppe nennt ihren ersten Schritt und das größte Risiko darin.
