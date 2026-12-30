# Übung 3: Inventar, Risiken und Business Impact

**Lektion 3** · 45 Minuten · Gruppen zu 2 bis 4 Personen · Grundlage: [Fallstudie](00-fallstudie-rheintal.md)

## Ziel

Sie finden undokumentierte Abhängigkeiten, bewerten Risiken und leiten Anforderungen an Ausfallzeiten ab.

## Material: Auszüge aus Interviews

> **Leiter Lager:** „Die Etikettendrucker hängen direkt am Versandclient. Wenn ORDIS steht, arbeiten wir mit den gedruckten Kommissionierlisten weiter. Das reicht etwa zwei Stunden.“

> **Vertriebsinnendienst:** „Angebote mache ich in Excel. Das Makro holt sich die Preise direkt aus der Tabelle `PREIS_KOND`. Das nutzen hier bestimmt 40 Leute.“

> **Buchhaltung:** „Die Datei aus der Fakturierung muss um 05:00 Uhr da sein. Ein Tag Verzug geht. Am Monatsende geht das nicht, da brauchen wir sie nach spätestens acht Stunden.“

> **Renate Behrens, Entwicklung:** „Der Trigger `TRG_BESTAND_UPD` bucht nicht nur Bestand. Er setzt auch den Auftragsstatus und schreibt bei Lieferungen in die Schweiz ins `ZOLL_LOG`. Das steht nirgends.“

> **IT-Betrieb:** „Nachts läuft noch ein Job `NACHT_07`. Der schickt eine Datei an eine IP-Adresse. Wem die gehört, weiß niemand mehr. Angenommen wird sie.“

> **Webshop-Agentur:** „Die Preise holen wir stündlich über die View `V_PREIS_SHOP`. Der nächtliche Export war uns zu alt.“

## Aufgabe 1: Abhängigkeiten finden (12 Minuten)

Tragen Sie alle Abhängigkeiten ein, die **nicht** in der Schnittstellenliste der Fallstudie stehen.

| Quelle | Ziel | Art des Zugriffs | Was passiert, wenn wir sie übersehen? | Nächster Schritt |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |
| | | | | |
| | | | | |

## Aufgabe 2: Risikoregister (15 Minuten)

Sammeln Sie sechs Risiken, davon mindestens je eines technisch, operativ und geschäftlich. Bewerten Sie Eintrittswahrscheinlichkeit (W) und Auswirkung (A) von 1 bis 5.

| Nr. | Risiko (Ursache → Ereignis → Folge) | Art | W | A | W × A | Maßnahme | Verantwortlich |
|---|---|---|---|---|---|---|---|
| R1 | | | | | | | |
| R2 | | | | | | | |
| R3 | | | | | | | |
| R4 | | | | | | | |
| R5 | | | | | | | |
| R6 | | | | | | | |

## Aufgabe 3: Business Impact Assessment (13 Minuten)

- **RTO:** Wie lange darf der Prozess höchstens ausfallen?
- **RPO:** Wie viel Datenverlust, gemessen in Zeit, ist höchstens tragbar?

| Prozess | Folge eines Ausfalls | RTO | RPO | Notverfahren |
|---|---|---|---|---|
| Auftragserfassung | | | | |
| Lager & Versand | | | | |
| Fakturierung | | | | |
| Reporting | | | | |

## Aufgabe 4: Fazit (5 Minuten)

Welche **eine** Erkenntnis verändert Ihre Reihenfolge aus Übung 2?
