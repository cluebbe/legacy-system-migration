# Fallstudie: Rheintal Technikhandel GmbH und das System ORDIS

> Unternehmen, Personen und Zahlen sind frei erfunden. Alle Übungen bauen auf dieser Fallstudie auf. Bitte vor Übung 1 lesen (ca. 5 Minuten) und griffbereit halten.

## Das Unternehmen

Die Rheintal Technikhandel GmbH (RTH) ist ein Großhändler für Elektro- und Haustechnik.

| Kennzahl | Wert |
|---|---|
| Mitarbeitende | 620 an 3 Standorten |
| Jahresumsatz | 180 Mio. € |
| Deckungsbeitrag | im Mittel 18 % vom Umsatz |
| Aufträge pro Arbeitstag | 4.500 (60 % EDI, 25 % Webshop, 15 % Telefon/E-Mail) |
| Kundenstamm | rund 38.000 Datensätze |
| Artikelstamm | rund 210.000 Datensätze |
| Hauptsaison | Oktober bis Dezember |
| Interne IT | 14 Personen, davon 5 in der Entwicklung |

## Das Altsystem ORDIS

ORDIS wickelt seit 1998 Aufträge, Lager und Fakturierung ab. Es besteht aus Oracle Forms, rund 420.000 Zeilen PL/SQL und einem Versandclient in Visual Basic 6. Alle Module teilen sich **eine** Datenbank.

| Modul | Aufgabe | Technik und Besonderheiten |
|---|---|---|
| M1 Kundenstamm | Adressen, Konditionen, Sperren | Forms; viele Dubletten |
| M2 Artikel & Preise | Artikel, Staffelpreise, Rabatte | Forms, Preislogik in PL/SQL-Packages |
| M3 Auftragserfassung | Aufträge aus allen Kanälen | Forms, PL/SQL; Kern des Systems |
| M4 Lager & Versand | Bestand, Kommissionierung, Etiketten | VB6-Client auf 6 Versand-PCs |
| M5 Fakturierung | Rechnungen, Gutschriften | Nachtlauf, Dauer 3 bis 4 Stunden |
| M6 Reporting | Auswertungen | 140 Berichte, davon 35 im letzten Jahr benutzt |

### Dokumentierte Schnittstellen

| Nr. | Partner | Verfahren |
|---|---|---|
| S1 | EDI-Gateway | Dateiimport nach M3, alle 15 Minuten |
| S2 | Webshop | nachts: Aufträge nach M3, Preise und Bestände zurück zum Shop |
| S3 | Finanzbuchhaltung (FiBu) | nachts: CSV-Export aus M5 |
| S4 | Paketdienst | Aufruf aus dem VB6-Client in M4 |

## Kosten

| Position | ORDIS heute, pro Jahr | Zielsystem, pro Jahr (Schätzung) |
|---|---:|---:|
| Lizenzen, Support, Betrieb, Hardware | 420.000 € | 210.000 € |
| Wartung (intern und extern) | 310.000 € | 230.000 € |
| Ungeplante Ausfälle (14.000 € je Stunde) | 22 h = 308.000 € | 4 h = 56.000 € |
| **Summe** | **1.038.000 €** | **496.000 €** |

Einmalige Projektkosten laut erster Schätzung: **2,4 Mio. €** über **18 Monate**. Der Budgetrahmen liegt bei höchstens **2,5 Mio. €**.

## Rahmenbedingungen

Projektstart ist im Januar. „M1“ bezeichnet bei Zeitangaben den ersten Projektmonat; in der Modulliste ist M1 das Modul Kundenstamm. Zur Unterscheidung steht bei Zeitangaben immer „Monat“.

1. **Wissen:** Renate Behrens kennt die Preis- und Auftragslogik als Einzige vollständig. Sie geht Ende von Monat 18 in Rente.
2. **Support:** Der erweiterte Hersteller-Support für die Datenbank endet mit Monat 24.
3. **Großkunde:** Ein Kunde mit 11 % Umsatzanteil verlangt bis Ende von Monat 12 eine Bestandsabfrage in Echtzeit über eine API. Sonst wechselt er den Lieferanten.
4. **Saison-Freeze:** Vom 1. Oktober bis 15. Januar sind keine produktiven Umstellungen erlaubt.
5. **Betriebszeiten:** Auftragserfassung Mo bis Sa 05:00 bis 18:00 Uhr. EDI-Dateien kommen rund um die Uhr.
6. **Aufbewahrung:** Buchungsbelege und Bücher müssen über die gesetzlichen Fristen lesbar bleiben.
7. **Vorgeschichte:** Vor sechs Jahren ist ein Ablöseprojekt nach 14 Monaten gescheitert. Im Lager und im Vertrieb ist die Skepsis groß.
