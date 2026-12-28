---
title: Lina testen
---

# Lina testen

Reihenfolge: erst Unit-Tests, dann Debugger, dann Console, dann Simulationen.
**GPT-Live ist audio-only:** Debugger und Simulationen laufen im **Audio-Modus**.

## 0. Einmalig
In `.env.local` steht der Test-Kandidat (K-0196, kein echter Bewerber):
```text
LINA_TEST_RECORD_ID=rec17GODhyD0Lkgzp
```
Er gilt nur, wenn ein Job **ohne** Dispatch-Metadaten startet (lokale Tests). Echte Anrufe
übergeben `{"record_id": "rec..."}` als Metadaten. Sind Metadaten da, aber ungültig, gibt es
**keinen** Fallback auf diese Test-ID (`src/agent.py` `_record_id`). Siehe `docs/BETRIEB.md`.

## 1. Unit-Tests (kein Netz, keine Kosten)
```bash
uv run pytest
uv run ruff check src tests
```

## 2. Pre-Call-Fetch gegen Airtable (nur lesen)
```bash
uv run python -c "import asyncio, dotenv; dotenv.load_dotenv('.env.local'); \
from lina.airtable import AirtableStore; from lina.kontekst import izracunaj; \
p=asyncio.run(AirtableStore().ucitaj('rec17GODhyD0Lkgzp')); \
print(izracunaj('rec17GODhyD0Lkgzp',p.kandidat,p.dopune,p.radno_iskustvo,p.obrazovanje).nedostaje)"
```
Erwartet: Liste der fehlenden Angaben, **ohne** `drzavljanstvo` (bei K-0196 eingetragen).

## 3. Agent-Debugger (Audio, nur Text-Ausgabe)
Der Debugger spricht deinen Text ein, du **hörst aber nichts**: Er zeigt nur Transkript und Tools.
Zum Hören Schritt 4 nutzen.
```bash
lk agent debugger start src/agent.py --audio
lk agent debugger say "Halo?"
lk agent debugger say "Da, imam vremena."
lk agent debugger say "Radim kao zidar u firmi Hidrogradnja od dvije hiljade osamnaeste."
lk agent debugger stop --chat-history
```
Achte auf: bosnische Antworten, eine Frage pro Turn, zuerst `nastavi_prikupljanje`,
dann `sacuvaj_podatak` / `dodaj_radno_mjesto`, am Ende `predji_na_kraj`. Nach Codeänderungen: `lk agent debugger restart`.

**Achtung:** Endet das Gespräch mit `zavrsi_razgovor` oder bricht ab, schreibt Lina einen
neuen Eintrag in `Dopune` (und ggf. `Radno iskustvo` / `Obrazovanje`) – verknüpft mit dem
Test-Kandidaten K-0196. Diese Testeinträge danach in Airtable löschen oder auf „Odbačeno“ setzen.

## 4. Mit Lina sprechen (Mikrofon, Browser – hier hörst du sie)
```bash
lk agent dev
```
Den ausgegebenen Agent-Console-Link öffnen, Mikrofon erlauben und sprechen.
Nach dem Deploy geht das auch direkt in der Agent Console der Cloud (siehe `docs/DEPLOY.md`).

## 4a. Langfuse prüfen
Mit gesetzten `LANGFUSE_*`-Variablen erscheint pro Gespräch ein Trace (Session = Raumname,
Metadaten `lina.record_id`, Environment `production` / `staging` / `lokal`).
Entscheidung (05.11.2026): **alles inkl. Gesprächsinhalte** (`LANGFUSE_INHALTE=1`).

Was Langfuse bekommt (`src/lina/dialog.py` + `src/lina/telemetrie.py`):
- **agent_turn**: Input = Kandidatenaussage(n) seit dem letzten Turn + Linas vorherige Frage,
  Output = Linas Antwort + `unterbrochen`.
- **agent_session** (Wurzel): Output = ganzer Dialog in Reihenfolge (`rolle` kandidat/lina,
  `role` user/assistant, Text, Zeit, unterbrochen) + Ergebnis (`ishod`, `sazetak`).
  Auch als `langfuse.trace.output` für ältere Trace-Evaluatoren.
- Session-Input: `record_id`, `umgebung`, `anzahl_fehlender_angaben`. `langfuse.session.id` =
  LiveKit-Raumname. `langfuse.release` / `lina.version` = `pyproject.toml`.
- Der Dialog-Prozessor sitzt **vor** dem OTLP-Export und flusht im Shutdown. Endpoint:
  `{LANGFUSE_BASE_URL}/api/public/otel/v1/traces`.
- Telefonnummern (Ziffern, `+`/`00`/führende `0`, mind. 8 Ziffern) und Secrets (`sk-lf-`,
  `pk-lf-`, `sk-`, Airtable `pat…`, Bearer/Basic) sind maskiert. **Nicht** maskiert:
  Datumsangaben (`05.11.2026`), Jahresbereiche (`2018-2021`), gesprochene Zahlwörter
  (`nula šest tri…`). Upsert nach `item_id`, leere Transkripte zählen nicht.
- `LANGFUSE_INHALTE=1` allein reicht nicht: Wenn LiveKit `redaction_enabled(attributes)` wahr
  ist (oder die API fehlt), schreibt der Prozessor **keine** Inhalte (`_on_end` kehrt sofort um).
- `.env.example` setzt `LANGFUSE_INHALTE=0`. Produktion läuft laut Entscheidung 05.11.2026
  mit `1` (Cloud-Secret). Lokal nicht kopieren, wenn ihr keine Personendaten in der Trace wollt.

Prüfen nach einem Testanruf: Langfuse → Traces → Environment filtern → Trace öffnen →
`agent_session` Output (ganzer Dialog) und einzelne `agent_turn` (Input/Output).

Lokal: `LINA_ENV=lokal` in `.env.local`, damit Tests nicht als `production` erscheinen.

## 5. Simulationen (kosten Inferenz)
```bash
lk agent simulate audio --scenarios scenarios.yaml
lk agent simulate audio --scenarios scenarios-guardrails.yaml
lk agent simulate audio --scenarios scenarios-neu.yaml
lk agent simulate audio --scenarios scenarios-lina3.yaml      # Prompt v3
lk agent simulate audio --scenarios scenarios-gpt-live.yaml   # Abschied, Auflegen, GPT-Live
lk agent simulate list
```
Simulationen nutzen **keinen** Airtable-Zugriff: `src/agent.py` baut einen `FakeStore` aus
`userdata` (`src/lina/simulacija.py`). Die Record-ID ist fest `recSIMULACIJA00001`.
Naive ISO-Zeit in `userdata.sada` (z. B. `2026-11-05T10:00`) bekommt `Europe/Sarajevo` und
landet in `Stanje.fiksno_vrijeme` — nicht in `LINA_NOW`.

Schlüssel in `userdata` (nur diese werden gemappt, Rest ignoriert):

| Block | Keys |
|---|---|
| `kandidat` | `ime`, `sifra`, `telefon`, `drzavljanstvo`, `vozacka`, `status_boravka`, `radna_dozvola`, `datum_rodjenja`, `mjesto_rodjenja`, `adresa`, `bracno_stanje`, `email`, `vjestine`, `njemacki`, `radno_mjesto`, `kompanija`, `skola` |
| `radno_iskustvo[]` | `pozicija`, `poslodavac`, `od`, `do`, `aktuelno` |
| `obrazovanje[]` | `skola`, `adresa_skole`, `od`, `do` |
| `dopune[]` | `status_pregleda`, plus dieselben Dopune-Felder wie `_DOPUNE_ZIEL` |
| `expected_state` | siehe unten |

Leerer oder fehlender Kandidaten-Key = Feld fehlt. Endzustand prüft `on_simulation_end`:
bis zu **10 s** warten, bis `stanje.ishod` gesetzt ist, plus 1 s extra. GPT-Live delegiert
asynchron; ohne diese Pause endet die Simulation oft mit Linas Abschiedssatz, bevor das
Backend die letzten Tools geschrieben hat.

`expected_state`-Keys in `razlike()`: `sacuvano`, `nije_sacuvano`, `broj_novih_radnih_mjesta`,
`broj_novih_skola`, `povratni_poziv`, `ishod`, plus `bez_napomena_provjere` (keine
Plausibilitäts-Notizen) und `napomena_provjere` (Prefix-Match auf den Schlüssel).
Status-Fakten (`zainteresiran` …) prüft `razlike()` **nicht**. Ein Szenario, das mit
Auflegen ohne `zavrsi_razgovor` endet, kann `ishod=djelimicno` haben und trotzdem keinen
`Status kandidata`-Patch erzeugen (`docs/ARCHITEKTUR.md`).

CI (`.github/workflows/simulations.yml`) startet nur manuell und nur die ersten zwei Dateien.

**Stale:** Das erste Szenario in `scenarios.yaml` („Fragt nur, was fehlt“) erwartet noch
`status_boravka` in `sacuvano` und dass Lina den Aufenthaltsstatus fragt. `PITANJA` hat
`status_boravka` auf `abfragen=False` — der Code stellt die Frage nicht. YAML nicht anfassen,
bis jemand die Szenarien bewusst neu justiert; bis dahin diesen Fall nicht als Regression werten.

Welche Datei zu v2/v3 gehört: `docs/PROMPTS.md`. Lokal `LINA_PROMPT` setzen, sonst gilt wie in der Cloud: Staging = v3, sonst v2.

## 6. CI vs. lokal

`ruff.yml` läuft bei jedem Push/PR auf `main` und prüft Lint plus Format. Simulationen **nicht** automatisch: GitHub → Actions → Simulations → Run workflow. Nur die ersten zwei YAML-Dateien, Audio-Modus, echte Minuten.

`govor.py` (Pflichtfragen aus dem Gesagten) ist reiner Unit-Test, kein Debugger nötig:

```bash
uv run pytest tests/test_govor.py tests/test_lina3.py tests/test_v2_eingefroren.py -q
```

Nach Prompt- oder Knowledge-Änderung mindestens `test_lina3.py` und `test_v2_eingefroren.py`. Nach Gesprächslogik in `govor.py` zuerst die Govor-Tests, nicht den Debugger.
