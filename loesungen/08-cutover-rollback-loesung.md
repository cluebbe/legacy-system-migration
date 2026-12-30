# Lösung zu Übung 8: Cut-over und Rollback

## Aufgabe 1

| Schritt | Start | Ende | Kritisch? |
|---|---|---|---|
| A | Sa 18:00 | Sa 19:00 | ja |
| B | Sa 19:00 | Sa 23:00 | ja |
| C | Sa 23:00 | So 04:00 | ja |
| D | So 04:00 | So 13:00 | ja |
| E | So 13:00 | So 16:00 | ja |
| F | So 13:00 | So 15:00 | nein, 1 h Puffer |
| G | So 16:00 | So 20:00 | ja |
| H | So 20:00 | So 21:00 | ja |
| I | So 21:00 | So 22:00 | ja |

Kritischer Pfad: A-B-C-D-E-G-H-I = **28 h**. Das Fenster umfasst 35 h, der scheinbare Puffer beträgt **7 h**.

## Aufgabe 2

1. Montag 05:00 minus 8 h = **Sonntag 21:00 Uhr**.
2. Schritt H endet genau um 21:00 Uhr. Für eine Entscheidung mit Rückweg beträgt der Puffer **0 h**.
3. Möglichkeiten:
   - Historische und unveränderte Daten vorab laden, am Wochenende nur noch das Delta. Das verkürzt C und D am stärksten.
   - ORDIS nur sperren und unverändert stehen lassen. Dann entfällt die Wiederherstellung und der Rollback besteht vor allem aus dem Zurückschalten der Schnittstellen.
   - Speicher-Snapshot statt vollständiger Sicherung.
   - Automatischer Abgleich, der schon während des Ladens läuft.

## Aufgabe 3

D endet um 16:00 Uhr statt um 13:00 Uhr. Danach: E bis 19:00, G bis 23:00, H bis 24:00, I bis Montag 01:00 Uhr. Der Go-Live wäre pünktlich, aber die Entscheidung fällt **drei Stunden nach** dem letzten sicheren Rollback-Zeitpunkt.

Empfehlung: Um 13:00 Uhr sofort eskalieren und einen Zwischenentscheid festlegen, spätestens um 21:00 Uhr. Liegen Abgleich und die wichtigsten Smoke-Tests bis dahin nicht grün vor, wird zurückgerollt. Es entscheidet die vorab benannte Cut-over-Leitung gemeinsam mit dem Fachbereich, nicht das Technikteam allein.

## Aufgabe 4: Beispiele

1. Alle Mengen- und Summenabgleiche ohne unerklärte Abweichung
2. 20 von 20 festgelegten Kernvorfällen im Smoke-Test bestanden
3. Alle vier dokumentierten Schnittstellen und die Webshop-Preisabfrage mit je einem echten Vorgang geprüft
4. Rollback bis Sonntag 21:00 Uhr startbereit, Verantwortliche erreichbar

## Hinweis zur Moderation

Die Einsicht „7 Stunden Puffer sind in Wahrheit null“ ist der Kern der Übung. Lassen Sie die Gruppen selbst darauf kommen.
