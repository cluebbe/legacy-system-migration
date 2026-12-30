# Übung 8: Cut-over und Rollback planen

**Lektion 8** · 25 Minuten · Gruppen zu 2 bis 3 Personen

## Ziel

Sie berechnen den kritischen Pfad eines Umstellungswochenendes und bestimmen den letzten sicheren Zeitpunkt für den Rollback.

## Material

Auftragserfassung und Lager werden gemeinsam umgestellt. Das Zeitfenster reicht von **Samstag 18:00 Uhr bis Montag 05:00 Uhr**.

| Nr. | Schritt | Dauer | Vorgänger |
|---|---|---:|---|
| A | ORDIS sperren, EDI-Eingang puffern, letzte Dateien verarbeiten | 1 h | – |
| B | Vollständige Sicherung | 4 h | A |
| C | Daten extrahieren | 5 h | B |
| D | Transformieren und laden | 9 h | C |
| E | Datenabgleich | 3 h | D |
| F | Schnittstellen umschalten | 2 h | D |
| G | Fachlicher Smoke-Test | 4 h | E, F |
| H | Go/No-Go-Entscheidung | 1 h | G |
| I | Freischaltung und gepufferte EDI-Dateien einspielen | 1 h | H |

Ein Rollback dauert **8 Stunden**: 6 h Wiederherstellung und 2 h Prüfung. Am Montag um 05:00 Uhr muss in jedem Fall ein funktionierendes System bereitstehen.

## Aufgabe 1: Zeitplan (8 Minuten)

1. Tragen Sie Start und Ende jedes Schritts ein.
2. Welche Schritte liegen auf dem kritischen Pfad?
3. Wie viel Puffer bleibt bis Montag 05:00 Uhr?

| Schritt | Start | Ende | Kritisch? |
|---|---|---|---|
| A | Sa 18:00 | | |
| B | | | |
| C | | | |
| D | | | |
| E | | | |
| F | | | |
| G | | | |
| H | | | |
| I | | | |

## Aufgabe 2: Rollback (7 Minuten)

1. Wann muss ein Rollback spätestens beginnen?
2. Vergleichen Sie diesen Zeitpunkt mit dem Ende von Schritt H. Wie groß ist der Puffer wirklich?
3. Mit welchen zwei Änderungen am Plan gewinnen Sie Zeit?

## Aufgabe 3: Störfall (6 Minuten)

Es ist Sonntag, 13:00 Uhr. Das Laden (Schritt D) braucht drei Stunden länger. Was entscheiden Sie, und wer entscheidet es?

## Aufgabe 4: Go/No-Go-Kriterien (4 Minuten)

Formulieren Sie vier messbare Kriterien. „Tests erfolgreich“ genügt nicht.
