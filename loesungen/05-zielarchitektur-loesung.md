# Lösung zu Übung 5: Zielarchitektur

## Aufgabe 1: Beispielbewertung

| Kriterium | Gewicht | On-Premise | IaaS | PaaS |
|---|---:|---:|---:|---:|
| Geringer Betriebsaufwand | 25 % | 2 | 3 | 5 |
| Skalierbarkeit | 15 % | 2 | 3 | 5 |
| Datenschutz und Compliance | 20 % | 5 | 4 | 4 |
| Integrationsfähigkeit | 20 % | 3 | 3 | 5 |
| Kosten über 5 Jahre | 10 % | 3 | 2 | 3 |
| Know-how | 10 % | 4 | 3 | 2 |
| **Gewichtete Summe** | | **3,10** | **3,10** | **4,30** |

**Sensitivität:** Bei 1,2 Punkten Abstand ist PaaS robust. On-Premise gewinnt erst, wenn Compliance und Know-how das Ergebnis dominieren, etwa mit je 40 % Gewicht und je 5 % für die übrigen vier Kriterien: 4,10 gegen 3,30. Ein hartes Verbot, Daten extern zu halten, gehört als K.-o.-Kriterium **vor** die Matrix.

## Aufgabe 2

**Modularer Monolith.** Fünf Personen können nicht viele Dienste einzeln betreiben, überwachen und ausliefern. Klare Modulgrenzen halten den Weg zu eigenständigen Diensten offen. Eigenständig sinnvoll sind die Bestands-API (andere Last, externer Kunde) und die Integrationsschicht zu EDI und ORDIS.

## Aufgabe 3

| Nr. | Muster | Begründung |
|---|---|---|
| 1 | synchrone API | Anfrage braucht sofort eine Antwort |
| 2 | Message Queue | puffert, bis der Empfänger bereit ist |
| 3 | Event | mehrere unabhängige Empfänger, der Auftrag kennt sie nicht |
| 4 | Datei/Batch | funktioniert, Partner ändert sich nicht |
| 5 | Event plus Anti-Corruption Layer | entkoppelt und übersetzt ins ORDIS-Modell; Übergangslösung mit Enddatum |

## Aufgabe 4

```json
{
  "legacyOrderNumber": "00481516",
  "legacyCustomerNumber": "10007",
  "status": "PARTIALLY_DELIVERED",
  "deliveryBlocked": true,
  "total": { "amount": "1250.50", "currency": "CHF" },
  "requestedDeliveryDate": null
}
```

1. Das Objekt verwendet Begriffe der neuen Fachsprache. Codes wie `4` oder `J` kommen darin nicht vor. Der Betrag steht als Text, damit keine Gleitkommafehler entstehen.
2. Zusätzlich nötig: das **Land des Kunden** für die Währung und das **Auftragsdatum** für die Bedeutung von Status 9.
3. `STAT = 5` ist unbekannt. Die Schicht lehnt den Datensatz sichtbar ab oder legt ihn zur Klärung beiseite, protokolliert und alarmiert. Sie erfindet keinen Standardwert.

## Hinweis zur Moderation

Prüfen Sie, ob Gruppen EUR statt CHF eingetragen haben. Das ist der beabsichtigte Stolperstein.
