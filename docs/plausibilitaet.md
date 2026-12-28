---
title: Plausibilitätsprüfung (Logikfehler)
---

# Plausibilitätsprüfung (Logikfehler)

**Prinzip:** Die Prüfung macht der **Code**, nicht das Modell, weil Datumsrechnung im Code zuverlässig ist.
Das Backend-Modell ruft das Tool `provjeri_podatke` auf, sobald Stationen bzw. Angaben gesammelt sind. Zusätzlich hängt `_logika_odmah()` dieselben L1–L10-Treffer an die Rückgabe von `dodaj_radno_mjesto` / `dodaj_skolu` (und den Korrektur-Tools), ohne auf den expliziten Aufruf zu warten. `govor.py` prüft Überlappung schon im Gesagten. Alle drei Pfade teilen `stanje.pitani_nalazi`. Lina fragt **pro Auffälligkeit genau einmal**. Bestätigt der Kandidat, wird die Angabe **übernommen und als Hinweis markiert**, nicht korrigiert und nicht erneut gefragt.

## Regeln
| Nr. | Regel | Beispiel | Reaktion |
|---|---|---|---|
| L1 | Zwei Jobs überschneiden sich | 2010–2015 Firma A, 2013–2017 Firma B | nachfragen: parallel oder Versprecher? |
| L2 | Ende vor Beginn | od 2018, do 2015 | nachfragen und korrigieren lassen |
| L3 | Datum in der Zukunft | do 2027 | nachfragen |
| L4 | Arbeit vor dem 15. Lebensjahr | rođen 2000, posao od 2012 | nachfragen |
| L5 | Vollzeitschule und Vollzeitjob gleichzeitig | škola 2005–2009, posao 2006–2010 | nachfragen |
| L6 | Mehr Erfahrungsjahre als möglich | 20 Jahre Erfahrung bei Alter 30 | nachfragen |
| L7 | „Aktuell“ und zugleich ein Enddatum | aktuelno + do 2023 | nachfragen |
| L8 | Lücke von mehr als 12 Monaten zwischen Stationen | 2015–2019 nichts | einmal neutral nachfragen („Šta si radio u tom periodu?“), Antwort akzeptieren |
| L9 | Kinderalter unplausibel | dijete 15, kandidat 20 | nachfragen |
| L10 | Schulende vor Schulbeginn oder Schule vor dem 6. Lebensjahr | – | nachfragen |

## Grundlage für die Prüfung
- **Heute im Tool:** `stanje.sada().date()` (`Europe/Sarajevo`, oder `userdata.sada` / `LINA_NOW`).
- **Ausnahme `govor.py`:** der L1-Check in `pitanje_preklapanje` nutzt fest `date(2026, 11, 9)`, nicht die Session-Uhr.
- **Geburtsdatum:** aus `Datum rođenja`. Fehlt es, entfallen L4, L6, L9 und L10.
- Unscharfe Angaben („oko 2015“, „ljeto 2018“) werden auf das Jahr bzw. den Monat normalisiert und mit `approx=true` geprüft.
- Parser (`src/lina/datumi.py` `parse_datum`): `YYYY`, `YYYY-MM` oder `MM.YYYY`, `YYYY-MM-DD`, `DD.MM.YYYY`. Ungültig → `None`. `kraj=True` (Feld `Do`) füllt fehlende Teile zum Periodenende (31.12. bzw. letzter Tag des Monats), sonst zum Anfang. Nur Jahr oder nur Monat → `approx=True`; volles Kalenderdatum → `approx=False`.
- Toleranzen (`src/lina/plausibilitaet.py`): L1-Überlappung 31 Tage genau, 366 Tage wenn `approx`; L8-Lücke > 365 Tage (+366 wenn `approx`).

## Ausgabe des Tools

`provjeri()` liefert `list[Nalaz(pravilo, kljuc, tekst)]`. Das Tool `provjeri_podatke` gibt Bosnisch zurück, kein JSON:

```text
Pitaj jednom, ljubazno, redom:
[L1:r1-r2] Posao 'Firma A' i posao 'Firma B' se preklapaju.
```

Ohne neue Auffälligkeiten: `Sve je logično. Nastavi.` Jeder `kljuc` höchstens einmal (`stanje.pitani_nalazi`).

## Tests (Pflichtszenarien)
- Überschneidung → Lina fragt genau einmal, Kandidat sagt „ja, parallel“ → wird übernommen, Hinweis gespeichert
- Ende vor Beginn → Lina fragt, Kandidat korrigiert → korrigierter Wert wird gespeichert
- Keine Auffälligkeit → Lina fragt nichts nach
