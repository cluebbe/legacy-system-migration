# Lösung zu Übung 6: Testing

## Aufgabe 1

| Prüfung | Erwartet | Abweichung | Vermutete Ursache | Kritisch? |
|---|---:|---:|---|---|
| Kunden | 37.112 | 0 | – | nein |
| Artikel | 191.850 | 0 | – | nein |
| Preis 0,00 € | 45 | +275 | fehlende Preiszuordnung oder Standardwert | **ja**, falsche Rechnungen |
| Offene Aufträge | 6.240 | −12 | vermutlich verworfen, z. B. unbekannter Status oder fehlender Kunde | **ja**, Kunden warten auf Ware |
| Offene Posten | 4.816.233,10 € | −37,50 € | fehlender Posten oder Rundung | **ja**, Buchhaltung braucht eine Erklärung |
| Lagerplätze | 188.400 | 0 | – | nein |
| Lagerbestand | 2.914.500 | −12.000 | Einheit verwechselt, z. B. Packung statt Stück | **ja** |

Ein reiner Zählabgleich hätte Nullpreise, offene Posten und Lagerbestand **nicht** gefunden.

## Aufgabe 2

1. Klasse 1: fachliche Entscheidung. Klasse 2: Fehler im neuen System. Klasse 3: Fehler im Altsystem; der Fachbereich muss trotzdem bestätigen, dass das neue Verhalten gewollt ist.
2. Quoten:
   - insgesamt: 81 / 13.500 = **0,60 %**
   - ohne Klasse 1: 27 / 13.500 = **0,20 %**
   - ohne Klassen 1 und 3: 20 / 13.500 = **0,15 %**
3. **Keine Freigabe.** Auch der beste Fall liegt über 0,1 %. Klasse 2 betrifft außerdem Kundenpreise und wäre selbst unterhalb der Schwelle zu beheben. Danach Lauf mit denselben Aufträgen wiederholen.

## Aufgabe 3: Beispiele

1. EDI-Auftrag mit Staffelpreis genau an der Mengengrenze
2. Teillieferung mit Versandkosten
3. Lieferung in die Schweiz mit CHF und Zollprotokoll
4. Auftrag eines gesperrten Kunden
5. Saisonlast: Auftragsmenge des stärksten Dezembertags mit parallelem Nachtlauf

## Hinweis zur Moderation

Der Altsystemfehler (Klasse 3) führt gut zur Frage, ob man Fehler nachbaut. Empfehlung: bewusst entscheiden, dokumentieren und nicht mitten in der Migration nebenbei ändern.
