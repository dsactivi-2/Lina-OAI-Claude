---
title: Architektur und öffentliche Schnittstellen
---

# Architektur und öffentliche Schnittstellen

Stand: Code auf `main` (Commit `3555ea6`). Doku ergänzt 28.12.2026. Lina entscheidet nichts über Eignung; der Code hält Zustand, Freigaben und Schreibzugriffe.

## Einstieg

`src/agent.py` ist der einzige LiveKit-Entrypoint (`AgentServer`, Agent-Name `livekit-oai-gig-casting`).

1. Kandidat bestimmen (`_record_id`): JSON-Metadaten `{"record_id":"rec…"}`, sonst `LINA_TEST_RECORD_ID`.
2. Langfuse optional (`src/lina/telemetrie.py`), Metadaten `lina.record_id` und `lina.prompt_verzija`.
3. Pre-Call-Fetch **vor** `session.start`. Fehler → `shutdown`, kein Gespräch.
4. `izracunaj()` in `src/lina/kontekst.py` baut die Zusammenfassung `vorhanden` / `nedostaje` (inkl. nicht verworfener `Dopune`).
5. GPT-Live (`openai/gpt-live-1`) + Silero-VAD + ai-coustics `EnhancerModel.QUAIL_VF_S`. GPT-Live steuert Turns selbst; die VAD ist trotzdem nötig, damit Barge-in die Wiedergabe stoppt (`src/agent.py`).
6. Start mit `PozdravAgent` plus `EndCallTool(end_instructions=None, ignore_on_enter=True)`. Nach dem Connect: AMD, außer in Simulationen.

Ohne `record_id` loggt der Entrypoint den Fehler und startet die Session nicht.

## Gesprächsphasen

| Phase | Klasse | Aufgabe | Tools |
|---|---|---|---|
| Pozdrav | `PozdravAgent` | Warten auf Halo, Identität, hat der Kandidat eine Minute | `nastavi_prikupljanje`, `zakazi_povratni_poziv`, `zavrsi_razgovor`, `end_call` |
| Prikupljanje | `LinaAgent` | Fehlende Angaben, Stationen, Schulen | alle Datentools plus Abschluss |
| Kraj | Abschluss | Danke, speichern, auflegen | `zavrsi_razgovor`, `end_call` |

Handoff Pozdrav → Lina: klassischer Agent-Wechsel, `chat_ctx` **ohne** alte Instruktionen (`exclude_instructions=True`). Sonst startet GPT-Live eine neue Modell-Session mit doppelten Tool-Namen.

Handoff Lina → Kraj hängt von der Prompt-Version ab (`src/lina/agent_lina.py`, `predji_na_kraj`):

- **v2:** echter Handoff auf `KrajAgent` (wie Produktion).
- **v3:** Session bleibt offen. `append_instructions` (Kraj-Regeln, ≤ 500 Tokens) + `update_tools` (Daten-Tools weg, `zavrsi_razgovor` und `end_call` bleiben). Grund: Hörtest 11.11.2026, 13 s Stille bei neuem Handoff.

Nach erfolgreichem `zavrsi_razgovor` legt `zakazi_prekid()` die Leitung nach **14 s** auf (`agent_lina.py`, Default), falls das Modell `end_call` vergisst. 40 s nach `predji_na_kraj` (v3) legt der Code zusätzlich auf, falls `zavrsi_razgovor` nicht kam. Gespeichert wird dann über den Shutdown-Callback mit `ishod_bez_kraja()`.

## Öffentliche Tools (`LinaAgent`)

Nur Zustand im Speicher. Geschrieben wird einmal in `zavrsi_razgovor` bzw. beim Session-Ende.

| Tool | Wirkung |
|---|---|
| `sacuvaj_podatak` | Eine Angabe, Werte aus `docs/feldwerte.md` / `werte.py`. Adresse → Nominatim (`MAPA:adresa`). Alter ≥ Grenze in v3 → `KRAJ:`-Hinweis. |
| `dodaj_radno_mjesto` / `ispravi_radno_mjesto` | Station anlegen bzw. korrigieren. Nummern zählen **alle** Einträge (Airtable zuerst, dann neu). Bewerbungs-Einträge werden nicht überschrieben, sondern als `ISPRAVKA:…` notiert. Rückgabe kann `PREKLAPANJE/LOGIKA` enthalten (`_logika_odmah`). |
| `dodaj_skolu` / `ispravi_skolu` | analog, plus Schul-Check Nominatim (`MAPA:skola:N`) und `_logika_odmah` |
| `provjeri_podatke` | Plausibilität L1–L10, jede Auffälligkeit einmal (dieselbe Menge `pitani_nalazi` wie `_logika_odmah` und `govor.py`) |
| `zabiljezi_objasnjenje` | Antwort des Kandidaten zu einer Auffälligkeit |
| `trenutno_vrijeme` | Datum/Wochentag/Uhr über `stanje.sada()` |
| `zakazi_povratni_poziv` | ISO, nicht `<= stanje.sada()` |
| `predji_na_kraj` | Phasenwechsel, keine neuen Felder danach |
| `zavrsi_razgovor` | `ishod` + `sazetak` + drei Status-Fakten, dann `sacuvaj()` |

Zusätzlich `EndCallTool` (`end_call`) am Session-Objekt: `end_instructions=None`, `ignore_on_enter=True`.

`zavrsi_razgovor` nimmt drei Fakten, die `status_odluka.normalizuj` auf `da` / `ne` / `nepoznato` kürzt (`agent_lina._cinjenice`):

| Argument | Default | Bedeutung |
|---|---|---|
| `zainteresiran` | `nepoznato` | nur was der Kandidat gesagt hat |
| `negativan_komentar` | `nepoznato` | `da` nur bei klarem negativem Kommentar |
| `iskustvo_u_poslu` | `nepoznato` | Erfahrung in der Position aus diesem Gespräch, nicht raten |

Ohne `zavrsi_razgovor` bleiben die drei Felder `nepoznato`. Dann gilt in `odluka`: `javio_se` kann wahr sein (`djelimicno`), aber `zainteresiran != da` → **kein** Status-Patch. Pozivi/Dopune entstehen trotzdem. Dispatcher sieht dann oft noch `New Lead`.

`sacuvaj()` ist idempotent (`stanje.sacuvano`, `sprema_u_toku`, `zapisane_tabele`). `spremi_na_kraju` im Shutdown überspringt, wenn schon gespeichert. Transkript kommt aus `session.history` als Zeilen `Kandidat: …` / `Lina: …` — `javio_se` sucht genau `"Kandidat:"`. Fehlt `sazetak`, nimmt der Shutdown die ersten 240 Zeichen des Transkripts.

## AMD (Anrufbeantworter)

Nach `ctx.connect()`, nicht in Simulationen (`src/agent.py`).

- STT: `LINA_AMD_STT`, Standard `deepgram/nova-3:bs` (EU; Cartesia Ink-Whisper gibt es in eu-central nicht).
- `ivr_detection=False`.
- `machine-vm`: kurze Bosnisch-Nachricht, `ishod=prekinuto`, Shutdown `voicemail`.
- `machine-unavailable`: `ishod=prekinuto`, Shutdown ohne Ansage.
- Fehler im AMD: Log, Gespräch läuft weiter wie Mensch.

## Schreiben nach dem Gespräch

`src/lina/airtable.py` → `sacuvaj()`. Jede Tabelle höchstens einmal; ein späterer Shutdown holt nur fehlende Tabellen nach.

| Tabelle | Wann | Inhalt |
|---|---|---|
| `Pozivi Lina` (`tblXnTENm7kts7wwT`) | immer | Oznaka, Datum, Sažetak, Ishod, Okruženje, Link auf Kandidat |
| `Dopune` | sobald `_ima_podatke()` wahr ist (Angaben **oder** Stationen/Schulen **oder** Notizen **oder nur Rückruf**) | Status pregleda = Novo, Opis, `_DOPUNE_ZIEL`-Felder |
| `Radno iskustvo` / `Obrazovanje` | neue Stationen/Schulen | neue Datensätze, nie Patch auf bestehende |
| `Termini i zadaci` | Rückruf vereinbart | Status Todo |
| `Prijave (test)` | einmal, optional | nur `Status kandidata` |

`Prijave` wird **nicht** mit Personendaten beschrieben. Der einzige Patch ist der Status, und nur wenn der aktuelle Wert in `{leer, New Lead, NE JAVLJA SE}` liegt (`src/lina/status_odluka.py`). Spätere Stapel bleiben unangetastet.

Ishod-Werte im Code (`src/lina/stanje.py`): `zavrseno`, `djelimicno`, `povratni_poziv`, `nije_zainteresiran`, `ne_zovite_vise`, `pogresna_osoba`, `prekinuto`. Gesprächsende ohne `zavrsi_razgovor` → `ishod_bez_kraja()`:

| Vorhanden | Ishod |
|---|---|
| Rückruftermin | `povratni_poziv` |
| Angaben, neue Stationen oder Schulen | `djelimicno` |
| sonst | `prekinuto` |

Ohne diese Unterscheidung würde ein Dispatcher denselben Kandidaten erneut anrufen. Shutdown-Callback `spremi_na_kraju` setzt `ishod` nur, wenn er noch leer ist, und kürzt ein fehlendes `sazetak` aus dem Transkript auf 240 Zeichen.

Status-Namen setzt der Code aus Fakten, nicht das Modell (`status_odluka.odluka`, aufgerufen in `airtable._status_einmal`):

`javio_se` ist wahr, wenn `ishod` nicht `None`/`prekinuto` ist **oder** das Transkript `"Kandidat:"` enthält (`airtable._status_einmal`). AMD-Mailbox (`ishod=prekinuto`, oft ohne Kandidaten-Turn) zählt als nicht gemeldet. Ein Abbruch nach Teilangaben (`ishod_bez_kraja` → `djelimicno`) zählt als gemeldet, setzt den Status aber nur, wenn `zavrsi_razgovor` `zainteresiran=da` gemeldet hat.

| Bedingung | Status |
|---|---|
| `javio_se` falsch | `NE JAVLJA SE` |
| negativ + kein Interesse + keine Erfahrung | `Odustao` |
| Interesse, Unterlagen vollständig | `Pre-casting` |
| Interesse, Teil der Unterlagen oder `licni_popunjeni` | `Zeleni / obrada` |
| Interesse, sonst | `Zainteresiran` |
| Interesse ≠ da | kein Schreibzugriff |

`licni_popunjeni()` prüft Name, Vorwahl, Telefon, E-Mail, Adresse, Geburt, Geburtsort, Staatsangehörigkeit, Führerschein, Familienstand — **nicht** `status_boravka` / `radna_dozvola`. Unterlagen: Dateifeld **oder** Option in `Dokumenti` (`DIPLOMA`/`SVJEDOČANSTVO 1–4`, `SLIKA PASOŠA`, `FOTOGRAFIJA ZA CV`).

v3 und `ishod=nije_zainteresiran` plus Alter ≥ 45: `Sažetak` in Pozivi bekommt das Prefix `Dob 45+ – ne ispunjava uslov.` (`airtable.napravi_zapise`). Das Tool `sacuvaj_podatak` liefert bei `datum_rodjenja` über der Grenze den `KRAJ:`-Hinweis (`nije_zainteresiran`).

## Transkript nach R2 (optional)

Nach dem `Pozivi`-Datensatz versucht `r2.stavi()` einen Upload. Fehlen Secrets, ist der Text leer, oder schlägt PUT fehl, bleibt die Pozivi-Zeile trotzdem stehen.

Schlüssel: `{staging|production}/{record_id}/{pozivi_id}.txt`. Öffentliche URL landet in `Pozivi Lina` → Link (`fld1cRL36FOnMHXRT`).

Benötigte Variablen (alle oder keine): `R2_BUCKET`, `R2_PUBLIC_BASE`, `R2_ENDPOINT`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`. `R2_ENDPOINT` ohne Schema, ohne `..` und ohne `<`. PUT-Timeout **8 s**, Signatur AWS4 `auto/s3`. Leerer Text oder fehlendes `aiohttp` → kein Upload, kein Exception-Pfad nach oben. Nicht in Logs schreiben.

Umgebung für Pozivi/`_okruzenje()`: `LIVEKIT_DEPLOYMENT` oder `LINA_OKRUZENJE`, sonst `staging`. Das ist **nicht** dasselbe wie `LIVEKIT_AGENT_DEPLOYMENT` (Prompt-Wahl, siehe `docs/PROMPTS.md`).

## Laufzeit-Helfer (kein LLM)

| Modul | Rolle |
|---|---|
| `govor.py` | Pflichtnachfragen aus dem Gesagten (Schule, Jahres-Überlappung, Behauptung ohne Station in der Bewerbung), ohne auf ein Tool zu warten |
| `jezik.py` | v3: kroatische/ekavische Wörter und DE/EN-Floskeln in Linas **gesprochener** Antwort → `append_instructions`, max. 2 Hinweise pro Anruf |
| `datumi.py` | `parse_datum`: `YYYY`, `YYYY-MM`/`MM.YYYY`, `YYYY-MM-DD`, `DD.MM.YYYY`. `kraj=True` füllt zum Periodenende (31.12. / Monatsende), sonst Anfang. Unscharf → `approx=True` |
| `mapa.py` | Nominatim `countrycodes=ba`, Timeout 4 s, UA `JobStep-Lina/1.0 (plausibilnost adrese)`, In-Memory-Cache. `None` = Netz weg, nicht nachfragen. `False` = kein Treffer, einmal nachfragen. Offensichtlich fake (`test`, `asdf`, `qwerty`, …) → nachfragen. Nur Straße ohne Stadt nach dem Komma zählt als ok |
| `plausibilitaet.py` | L1–L10 |
| `dialog.py` | Gespräch beider Seiten für Langfuse, Telefonnummern/Secrets maskiert |

### `govor.py`: Pflichtfrage ohne Tool-Aufruf

`PozdravAgent` und `LinaAgent` hängen in `on_user_turn_completed` über `_ubaci_obavezno` eine Developer-Nachricht in den Turn (`src/lina/agent_lina.py`). Das Modell muss die Frage als **nächsten Satz** stellen und warten. Es läuft **nicht** über `provjeri_podatke`.

Reihenfolge in `obavezno_pitanje()` (`tests/test_govor.py`):

| Schlüssel | Wann | Beispiel |
|---|---|---|
| `GOVOR:preklop` | Jahreszahlen im Gesagten überlappen eine schon bekannte Station (L1 oder Jahr in der Mitte) | „Radio sam od 2016 do 2018“ bei Job 2014–2020 |
| `GOVOR:skola` | Vorherige oder aktuelle Äußerung enthält „skol“, die Antwort sieht nicht nach Schule aus | Lina: „U koju školu si išao?“ · Kandidat: „Ciganska mahala“ |
| `GOVOR:tvrdnja` | Kandidat nennt Maschine/Bagger/LKW/Optik, und das Wort steht weder in `poznato_iskustvo` noch in den Stationen | „Radio sam na mašinama“ bei nur „Prodavac, JYSK“ |

Constraints:

- Jeder Schlüssel höchstens **einmal** pro Anruf (`stanje.pitani_nalazi`).
- Kurze Antworten (`da`, `ne`, `aha`, `u redu`, …) lösen die Schulprüfung nicht aus.
- Grenzjahr ohne Überlappung (Job bis 2020, nächster ab 2021) ist absichtlich kein Treffer.
- Feste Jahreszahl im L1-Check: `date(2026, 11, 9)` in `pitanje_preklapanje` — nicht die Session-Uhr.

Prompt-Änderung an der Gesprächsführung ändert diese Nachfragen nicht. Verhalten hier: zuerst `tests/test_govor.py`, dann `govor.py`.

Dieselbe Menge `stanje.pitani_nalazi` teilen zwei weitere Pfade, **ohne** dass das Modell `provjeri_podatke` aufrufen muss:

| Pfad | Wann | Schlüssel | Form |
|---|---|---|---|
| `govor.py` | nach jedem Kandidaten-Turn (`on_user_turn_completed`) | `GOVOR:preklop`, `GOVOR:skola`, `GOVOR:tvrdnja` | Developer-Nachricht: nächster Satz = Frage |
| `_logika_odmah()` | Rückgabe von `dodaj_radno_mjesto` / `ispravi_radno_mjesto` / `dodaj_skolu` / `ispravi_skolu` | L1–L10-Schlüssel aus `provjeri()` | Tool-Text `PREKLAPANJE/LOGIKA [kljuc] … PITAJ ODMAH` |
| `_mjesto_odmah()` | nach `sacuvaj_podatak(adresa)` bzw. Schule anlegen/korrigieren | `MAPA:adresa`, `MAPA:skola:N` | Tool-Text `PITAJ [kljuc] …` nur bei Nominatim-`False` (kein Treffer). `None` (Netz weg) → nicht nachfragen |

`provjeri_podatke` ist der dritte, explizite Aufruf derselben L1–L10-Prüfung. Schon gesetzte Schlüssel kommen nicht noch einmal. Deshalb klingt Lina nach `dodaj_radno_mjesto` oft nach Überlappung, obwohl kein `provjeri_podatke` im Trace steht.

### `jezik.py`: Korrektur ohne Keyword-Biasing

GPT-Live über Inference hat kein Keyword-Biasing, Bosnisch keine eigene Stimme. Deshalb hängt `src/agent.py` in v3 an `conversation_item_added` (nur `role=assistant`):

1. `jezik.nalazi()` scannt Linas Text gegen `_PRAVILA` (Wortgrenzen, case-insensitive).
2. Schon gesehene **Ersatzwörter** (`zamjena`) werden übersprungen — `tisuće` und `tisuću` teilen `hiljada`.
3. `duplex_session.append_instructions(jezik.napomena(…))`, Grenze 500 Tokens. Die Note listet höchstens vier Paare und sagt: nicht laut korrigieren, nur weiter bosnisch.
4. Höchstens `MAX_ISPRAVKI=2` **gesendete Hinweise** pro Anruf, nicht zwei Wörter.
5. Schlägt `append_instructions` fehl: Debug-Log, Zähler bleibt. Geloggt werden nur Ersatzwörter, nicht der Originalsatz.

Der Listener ist immer registriert, kehrt in v2 aber sofort um (`not verzija.je_v3()`). Wortliste nicht im Prompt duplizieren; Quelle ist `jezik.py`. Tests: `tests/test_jezik.py`.

Zwei Uhren, absichtlich getrennt:

| Wer | Uhr | Wirkung |
|---|---|---|
| Prompt `kontekst.za_instrukcije()` | `date.today()` auf dem **Host**, ohne TZ, ohne `LINA_NOW` | Alters-Hinweis im Prompt (45 in v3, 60 in v2). Zusätzlich: schon bekannte Schule, deren Name nicht nach Schule klingt (`_skola_ok`: `skol`/`gimnaz`/`fakultet`/`univerzitet`/`akademij`) → einmal nachfragen |
| Tools / Speichern | `stanje.sada()` = `fiksno_vrijeme` oder `zeit.sada()` (`LINA_NOW` oder `Europe/Sarajevo`) | `dob_iznad_granice`, `provjeri`, Rückruf-Vergangenheit, Pozivi-Datum |

Lokal um Mitternacht MEZ/MESZ oder mit `LINA_NOW` kann der Prompt „45+“ sagen, während das Tool noch unter der Grenze liegt — oder umgekehrt. Simulationen pinnen meist `userdata.sada` → `Stanje.fiksno_vrijeme`, nicht die Env. Simulationen nutzen `FakeStore` und die feste Record-ID `recSIMULACIJA00001`. AMD läuft nach `session.start` + `ctx.connect()` und kehrt in Simulationen sofort um.

Langfuse (`src/lina/telemetrie.py`): nur wenn alle drei `LANGFUSE_*`-Keys gesetzt sind. `DialogProzessor` sitzt **vor** dem OTLP-`BatchSpanProcessor`; Shutdown flusht. Environment: `LINA_ENV` > `LIVEKIT_AGENT_DEPLOYMENT` > `production`, dann nur `[a-z0-9_-]`, max. 40 Zeichen; Werte, die mit `langfuse` beginnen, werden `production`. `langfuse.session.id` = Raumname, `langfuse.release` = Version aus `pyproject.toml`. Maskierung: `docs/TESTEN.md`.

## Dispatch / n8n

Pro Kandidat ein Job. Metadaten genau `{"record_id":"<Airtable-Record-ID>"}`. Lina wählt die Nummer nicht selbst; Outbound läuft über SIP (`docs/TELEFONIE.md`).

Ungültige Metadaten (kein JSON, kein `record_id`) starten die Session **nicht** und fallen nicht auf `LINA_TEST_RECORD_ID` zurück. Vertrag, Umgebungsvariablen und Fallstricke: `docs/BETRIEB.md`.
