---
title: "Airtable: Schema, Pflichtunterlagen, Pre-Call-Fetch"
---

# Airtable: Schema, Pflichtunterlagen, Pre-Call-Fetch

Stand Schema: 05.11.2026 (Connector, nur Struktur). Schreibpfad, Status und Fragenkatalog `PITANJA`: Code `3555ea6` / 28.12.2026, siehe `docs/ARCHITEKTUR.md` und `src/lina/config.py`.
**[Startwert]** = meine Annahme für den ersten Entwurf, von Denis noch zu bestätigen bzw. anzupassen.

## Base
- **GIG Casting**, `appz3VFomHaWhuILV` (Interface „Recruiter dashboard“ `pagYwUjTjMwr86Ll7`)
- Haupttabelle **`Prijave (test)`**, `tbl7WHRtBkRX7tGxt`: ein Datensatz pro Bewerber. Trotz „(test)“ im Namen ist das faktisch die Arbeitstabelle mit **echten Bewerberdaten**: tägliche Excel-Importe, davor jeweils Backup-Tabellen.
- Weitere Tabellen: `Dopune` (`tblzvtVFXZHFgk8mq`), `Termini i zadaci` (`tblMTxAh92crqggAY`), `Radno iskustvo`, `Obrazovanje`, `Pozivi Lina` (`tblXnTENm7kts7wwT`), `Casting ocjene`, `BACKUP …` (nicht anfassen)

**Im Code immer Field-IDs verwenden, nicht Namen.** Namen können sich ändern.

## Lesen (Pre-Call-Fetch) aus `Prijave (test)`

### Identifikation und Anrede
| Zweck | Feld | ID |
|---|---|---|
| Vorname (Anrede) | `Ime` | `fldlWTDSvVwiOZDmM` |
| Kandidaten-Code | `Šifra kandidata` | `fldFtCLmRLempwjls` |
| Vorwahl | `Pozivni broj` | `fldHiAvs5PSf1mIVY` |
| Telefonnummer | `Broj telefona` | `fldydnGFUIkAGolln` |
| Status | `Status kandidata` (singleSelect) | `fldio94d9MyPTN6ZI` |

### Unterlagen (nur für Anruf 2, später; in Anruf 1 nur als Kontext lesen) [Startwert]
Eine Unterlage gilt als **vorhanden**, wenn das Dateifeld **nicht leer** ist **oder** die Option in `Dokumenti` (`fldk4qbnRt5gBcd8U`) gesetzt ist. [Startwert: `Dok. obrada` wird vorerst ignoriert]

| Unterlage | Dateifeld (ID) | Option in `Dokumenti` | Pflicht? |
|---|---|---|---|
| Diplom/Zeugnis | `Svjedočanstva` (`fldvyFpU2ucXmtaXi`) | DIPLOMA oder SVJEDOČANSTVO 1–4 | ja [Startwert] |
| Pass (Fotoseite) | `Pasoš` (`fldLJQ2VYmf4j7JtO`) | SLIKA PASOŠA | ja [Startwert] |
| Foto für CV | `Foto` (`fldfquHbXCqyobesM`) | FOTOGRAFIJA ZA CV | ja [Startwert] |
| Lebenslauf | `Životopis` (`fldN7DFMEC9ETZaFc`) | – | nein [Startwert] |
| Führerschein (Datei) | `Vozačka dozvola (prilog)` (`fldthIhgrw3T3ChPF`) | – | nein [Startwert] |

### Anruf 1: Angaben für die Eignungsprüfung [Startwert]

**Grundregel: Ein Feld wird nur abgefragt, wenn es (a) als „abfragen“ markiert ist UND (b) leer ist.** Vorhandenes wird nie erneut abgefragt.

**„Leer“ heißt** [Startwert]: leer oder nur Leerzeichen, „-“ oder „?“. Alles andere zählt als vorhanden.

**Vorhanden ist ein Wert auch, wenn er schon in `Dopune` wartet:** Der Fetch lädt zusätzlich die verknüpften `Dopune`-Einträge (Link-Feld `Dopune` `fldK7uywuxbPhzjGH`), deren `Status pregleda` **nicht** „Odbačeno“ ist. Ist das entsprechende Feld dort gefüllt, gilt es als vorhanden. Damit fragt Lina auch bei einem zweiten Anruf nichts doppelt ab.

**Im Gespräch:** Was der Kandidat schon beantwortet hat, auch ungefragt, wird nicht noch einmal gefragt.

Quelle der Wahrheit für Reihenfolge und Schalter: `PITANJA` in `src/lina/config.py`. `izracunaj()` in `src/lina/kontekst.py` baut daraus `nedostaje`. `abfragen=False` lässt den Key im Katalog, stellt die Frage aber nicht.

| Key | Label im Prompt | `abfragen` | Vorhanden, wenn … |
|---|---|---|---|
| `radno_iskustvo` | radno iskustvo (sva radna mjesta) | ja | verknüpfte `Radno iskustvo`-Zeilen, Flachfelder `RADNO MJESTO`/`KOMPANIJA`/`Od`/`Do`, oder offene Dopune `Radno iskustvo 1` |
| `obrazovanje` | školovanje (sve škole) | ja | verknüpfte `Obrazovanje`-Zeilen, Flachfeld `Tačan naziv škole…`, oder offene Dopune-Schule |
| `njemacki` | znanje njemačkog jezika | ja | `Poznavanje njemačkog jezika` (`fldjoM8wtCi3IOm4E`) |
| `engleski` | znanje engleskog jezika | ja | noch kein Airtable-Feld → immer „fehlt“, landet in der Dopune-Notiz |
| `vozacka` | vozačka dozvola (kategorije) | ja | `Vozačka dozvola` oder Dopune `fldoeHwM4FaEwjvzQ` |
| `status_boravka` | status boravka | **nein** | — |
| `radna_dozvola` | radna dozvola | **nein** | — |
| `drzavljanstvo` | državljanstvo | ja | `Državljanstvo` / Dopune `fldniTfnsKFYqFvzh` |
| `datum_rodjenja` | datum rođenja | ja | Text- oder Datumsfeld / Dopune |
| `mjesto_rodjenja` | mjesto rođenja | ja | `Mjesto rođenja` / Dopune |
| `adresa` | adresa stanovanja | ja | `Adresa` oder `Ulica` / Dopune |
| `bracno_stanje` | bračno stanje | ja | `Bračno stanje` / Dopune |
| `djeca` | djeca (da/ne, koliko, koliko godina) | ja | noch kein Feld → immer „fehlt“, Notiz |
| `email` | e-mail adresa | ja | `Email` / Dopune |
| `vjestine` | posebne vještine | ja | `Vještine` / Dopune |

- **Nicht** im Katalog: „Diplom vorhanden?“ (`Da li je diploma dostupna?`). Unterlagen werden in Anruf 1 nicht angefordert; der Status-Code liest Dateien/`Dokumenti` nur für `Pre-casting` / `Zeleni / obrada`.
- Die Formel `Lični podaci – nedostaje` (`fldkpncNkxR0efZv4`) ist Kontext für Recruiter, kein Fragenfilter. Personendaten (Adresse, Geburt, Familie, E-Mail, Staatsangehörigkeit) **fragt Lina**, sofern das Feld leer ist.
- Flache Excel-Importfelder (`RADNO MJESTO`, `KOMPANIJA`, `Tačan naziv škole…`) zählen als „schon bekannt“, werden aber nicht überschrieben.
- Die tatsächlichen Anforderungen (wer ist geeignet) sind **offen** und gehören in `docs/knowledge/job-angebot.md`.

### Weg zum Nachreichen
- `Kratki link za dopunu` (`fldMh2dBsJXf3PMA2`): persönlicher Upload-Link
- `Poslan link za dopunu` (`fldzh5zVs29i3SWO7`, Da/Ne): wurde er schon per WhatsApp gesendet?
- Wird erst in **Anruf 2** genutzt. Lina sendet selbst nichts, das läuft über die bestehende Automation.

### Wen Lina anruft
**Statusfrei beim Dispatch.** Ein manueller oder n8n-Trigger übergibt Record-IDs, je ID ein Job. Nach dem Gespräch setzt der Code **einmal** `Status kandidata`, und nur wenn der Wert noch leer, `New Lead` oder `NE JAVLJA SE` ist (`src/lina/status_odluka.py`). Spätere Stapel rührt Lina nicht an.

## Neue Felder (vorgeschlagen, noch NICHT angelegt, wartet auf Freigabe)
Geprüft am 05.11.2026: Keiner der Namen existiert in der Zieltabelle. Bestehende Felder werden nicht verändert. Die Maske zeigt nur fest eingestellte Felder und bleibt deshalb unverändert.

| Tabelle | Feld | Typ |
|---|---|---|
| Prijave (test) und Dopune | `Djeca` | Auswahl Da / Ne |
| Prijave (test) und Dopune | `Broj djece` | Zahl |
| Prijave (test) und Dopune | `Dob djece` | Text (z. B. „4, 9“) |
| Prijave (test) und Dopune | `Njemački – nivo` | Auswahl (siehe `docs/feldwerte.md`). Neues Feld, `Poznavanje njemačkog jezika` bleibt unverändert |
| Prijave (test) und Dopune | `Engleski – nivo` | Auswahl wie oben |
| Radno iskustvo | `Napomena provjere` | Langtext (Hinweise aus `provjeri_podatke`) |
| Obrazovanje | `Smjer / zanimanje` | Text |
| Obrazovanje | `Stepen obrazovanja` | Auswahl (siehe `docs/feldwerte.md`) |

## Mehrfache Erfahrung und Ausbildung (Option B, entschieden)
- Lina legt pro Station **einen neuen Datensatz** an: in `Radno iskustvo` (`tblbRG7v8pTRqVTqH`, Felder `Pozicija`, `Poslodavac`, `Od`, `Do`, `Aktuelno`, `Grad`, `Država`, `Opis`, Link `Kandidat veza` `fldZQZunKe7uh3Crr`) bzw. in `Obrazovanje` (`tblyAQ6ud95RW76Ym`, Felder `Škola`, `Adresa škole`, `Od`, `Do`, Link `Kandidat` `fldkiFDfqWQCmF0RQ`).
- **„Leer“** bedeutet für diese Bereiche: Es gibt noch keinen verknüpften Datensatz. Gibt es schon Einträge, liest Lina sie vor und fragt nur: „Je li to sve, ili ima još nešto?“
- Bestehende Datensätze überschreibt Lina nie.

## Schreiben (nach dem Gespräch)

Lina schreibt Personendaten **nicht** als neue Zeile in `Prijave (test)`. **Personendaten** gehen nach `Dopune` (Prüfung durchs Team), **Erfahrung und Ausbildung** als neue Datensätze in `Radno iskustvo` bzw. `Obrazovanje`. **Gesprächsprotokoll** nach `Pozivi Lina`. Der einzige Patch auf `Prijave (test)` ist `Status kandidata` (einmal, siehe oben).

1. **Neuer Datensatz in `Dopune`** (`tblzvtVFXZHFgk8mq`), sobald `_ima_podatke()` wahr ist — also bei erfassten Angaben **oder** neuen Stationen/Schulen **oder** Plausibilitäts-Notizen **oder nur einem Rückruf** (`src/lina/airtable.py`):
   - `Kandidat` (`fldDZ1Ik9Xq7vm0f3`) → Link auf genau den geladenen Record
   - `Šifra kandidata` (`fldmOjzIemaOoizeT`), wenn bekannt
   - `Status pregleda` (`fldLmjPcpFyO6O1Ro`) = **Novo**
   - nur Keys aus `_DOPUNE_ZIEL`, die im Gespräch in `stanje.podaci` stehen: `status_boravka`, `radna_dozvola`, `vozacka`, `drzavljanstvo`, `datum_rodjenja`, `mjesto_rodjenja`, `adresa`, `bracno_stanje`, `email`, `vjestine`
   - **nicht** geschrieben (alte Entwurfsannahme): `Tačan naziv struke`, `Da li je diploma dostupna?`, Schulname in Dopune, flache `Radno iskustvo 1 – …`. Schulen und Jobs gehen als **neue** Zeilen in `Obrazovanje` / `Radno iskustvo`.
   - Gesprächsergebnis, Zusammenfassung, Sprach-Niveaus, Kinder und `ISPRAVKA:`/`Provjera` in `Opis iskustva ili obrazovanja` (`fldejrE05pgkiVOY1`).
2. **Bei Rückrufwunsch:** neuer Datensatz in `Termini i zadaci` (`tblMTxAh92crqggAY`): `Name`, `Datum i vrijeme termina`, `Kandidat` (Link), `Status` = Todo. Der Rückruf allein erzeugt zusätzlich die Dopune-Zeile oben.
3. **Immer** neuer Datensatz in `Pozivi Lina` (`tblXnTENm7kts7wwT`): Oznaka, Datum, Sažetak, Ishod, Okruženje, Link auf den Kandidaten; optional Transkript-URL.

Ishod in `Pozivi Lina` (Code `src/lina/stanje.py`): `zavrseno` · `djelimicno` · `povratni_poziv` · `nije_zainteresiran` · `ne_zovite_vise` · `pogresna_osoba` · `prekinuto`.
Ohne `zavrsi_razgovor` gilt `ishod_bez_kraja()`: Rückruf oder schon erfasste Angaben sind kein Abbruch.
v3, Alter ≥ 45 und `nije_zainteresiran`: Prefix `Dob 45+ – ne ispunjava uslov.` vor dem Sažetak.

`javio_se` für den Status-Patch: wahr, wenn `ishod` nicht `None`/`prekinuto` ist **oder** das Transkript `"Kandidat:"` enthält (`airtable._status_einmal`). Mailbox ohne Kandidaten-Turn → `NE JAVLJA SE`. Ein Gespräch, das mit Teilangaben endet (`djelimicno`), zählt als gemeldet — der Status-Name folgt trotzdem nur, wenn `zavrsi_razgovor` die drei Fakten gesetzt hat (`zainteresiran` / `negativan_komentar` / `iskustvo_u_poslu`, Default `nepoznato`). Ohne `zainteresiran=da` bleibt `Status kandidata` unverändert, auch wenn Dopune und Pozivi schon da sind. `tests/test_status_odluka.py`: ein unklarer Fakt verhindert `Odustao`; `zainteresiran != da` verhindert `Zainteresiran` / `Zeleni` / `Pre-casting`.

## Umsetzung (Stand Code `3555ea6`)
- Werte ohne eigenes Airtable-Feld (Deutsch- und Englisch-Niveau, Kinder, Smjer/Stepen der Schule, Erklärungen zu Logikprüfungen, Gesprächsergebnis, Zusammenfassung) stehen bis zum Anlegen der neuen Spalten als Notiz in `Dopune` → `Opis iskustva ili obrazovanja`.
- `Pozivi Lina` entsteht immer. Dopune entsteht, sobald `_ima_podatke()` wahr ist — nicht nur bei Personendaten, sondern auch bei Rückruf oder Notizen allein.
- HTTP: Timeout 8 s, bei 429 vier Versuche mit `1.5 * (Versuch+1)` s Pause, verknüpfte Records in Batches von 40, POST-Creates in Batches von 10. Fehlerlogs enthalten nur Airtable-`type`, keine Feldwerte (`AirtableStore._req`).
- Jede Tabelle wird pro Gespräch höchstens einmal geschrieben. Bei einem Fehler holt das Sitzungsende nur fehlende Tabellen nach.
- Optional: Transkript nach R2, URL in `Pozivi Lina` → Link. Secrets fehlen → Zeile bleibt, kein Upload (`src/lina/r2.py`).

## Pre-Call-Fetch-Vertrag
1. Der Trigger (manuell oder n8n) übergibt pro Kandidat `record_id` als Dispatch-Metadaten.
2. Der Entrypoint lädt den Record **vor** `session.start` (Timeout 8 s, Fehler → kein Gespräch).
3. `Kontekst.za_instrukcije()` (`src/lina/kontekst.py`) baut den Prompt-Block. Es gibt **keine** Keys `nedostaje_podaci` / `nedostaje_dokumenti`. Unterlagen stehen nicht im Prompt; der Status-Code liest sie erst nach dem Gespräch.
   ```text
   Ime kandidata: <Ime>
   Podaci koji NEDOSTAJU (pitaj samo ovo, ovim redom):
   - <PITANJA-Label, nur Keys mit abfragen=True und leerem Feld>
   ```
   `status_boravka` und `radna_dozvola` sind `abfragen=False` und erscheinen deshalb **nicht** in `nedostaje`. Zusätzlich, wenn vorhanden: bekannte Stationen/Schulen (nur Kurzzeilen), in v3 Feld**namen** unter „Već imamo iz prijave“, Alters-Hinweis wenn `date.today()` ≥ Grenze (45 in v3, 60 in v2). Das Alter nutzt das Host-Datum, nicht `Europe/Sarajevo`.
4. Nur dieser Text geht in die Instruktionen, keine Rohdaten.
5. Nach dem Gespräch: neue Zeilen in `Dopune` / `Radno iskustvo` / `Obrazovanje` / `Termini` / `Pozivi Lina`. Auf `Prijave (test)` nur der eine Status-Patch.

**Status-Option:** Der Code schreibt `"NE JAVLJA SE"` (`status_odluka.py`). In `docs/PLAN-lina-3.md` L10 steht die Airtable-Option als `"NE JAVLJAJU SE"`. Wenn die Live-Option so heißt, scheitert der Patch ohne typecast. Vor dem nächsten produktiven No-Answer-Lauf gegen das echte Select prüfen.

## Offen
- Alle [Startwert]-Punkte bestätigen
- **Test-Datensatz angelegt (05.11.2026):** „Test Lina“, `K-0196`, Record `rec17GODhyD0Lkgzp`. Die Formel `Test oznaka` zeigt „Moguć test“. Entwicklung **nur** mit diesem Datensatz. Die Telefonnummer trägt Denis selbst ein.
- Airtable-Token: Scopes `data.records:read`, `data.records:write`, `schema.bases:read`, **nur** Base `appz3VFomHaWhuILV`
