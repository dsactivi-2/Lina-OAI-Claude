---
title: Backlog – Lina Outbound
---

# Backlog – Lina Outbound

## Offene Entscheidungen
- [x] **ADR 0001:** GPT-Live über LiveKit Inference — in Produktion seit 1.0.0 (`src/agent.py` `inference.DuplexModel`, kein OpenAI-Plugin)
- [x] **Airtable-Schema:** am 05.11.2026 ausgelesen; Katalog = `PITANJA` in `src/lina/config.py` (`docs/airtable.md`)
- [ ] **Jobbeschreibung** in `docs/knowledge/job-angebot.md` (Entwurf, **wird nicht geladen**; geladenes Wissen steht in `znanje-lina.md` / `jobstep.md`)
- [x] **Job-Step-Wissen** in `docs/knowledge/jobstep.md` (v3, Stand 11.11.2026)
- [x] **KI-Hinweis:** nur auf Nachfrage (Plan Lina 3, E1); ehrlich bei direkter Frage (`prompts.py` Iskrenost)
- [ ] **Aufzeichnung:** ja oder nein, Einwilligungsformulierung
- [ ] **Eignungskriterien** festlegen (wer geht in Anruf 2?)
- [ ] **Anruf 2 (Unterlagen):** später, eigener Ablauf, nutzt `Kratki link za dopunu`
- [ ] **Trigger:** n8n-Workflow liegt **nicht** im Repo. Aktuell: CLI in `docs/TELEFONIE.md`, ein Job pro `record_id`
- [x] **Status-Logik:** `src/lina/status_odluka.py` schreibt einmal `Status kandidata` (nur leer / New Lead / NE JAVLJA SE)
- [x] **Telefonie outbound:** SIP-Pfad in `docs/TELEFONIE.md` (LiveKit → FusionPBX → TG400). Inbound und eigene LiveKit-Nebenstelle offen
- [ ] **Anrufzeiten** und Wiederholversuche
- [ ] **YAML-Frontmatter** aus Knowledge-Dateien vor dem Prompt strippen (Branch `test/znanje-frontmatter`, nicht auf `main`)
- [ ] **AMD/Dispatch-Tests** mergen (Branch `test/amd-stt-und-dispatch`; Verhalten auf `main` ist schon da, Tests noch nicht)
- [ ] **Status-Option „nicht gemeldet“:** Code schreibt `NE JAVLJA SE`; Plan L10 behauptet Airtable-Option `NE JAVLJAJU SE`. Gegen Live-Select prüfen.
- [ ] **`scenarios.yaml` SCN_ulkbtr58v3dF** erwartet noch `status_boravka`; Katalog hat `abfragen=False` (`docs/TESTEN.md`)

## Entschieden (05.11.2026, Betrieb 10.–11.11.2026)
- Mehrfache Erfahrung und Ausbildung: Option B (direkt in `Radno iskustvo` / `Obrazovanje`)
- Vorerst NICHT: berechnete Berufsjahre, Markierung „nije provjereno“
- Alle Plausibilitätsregeln L1–L10 inklusive Lücken-Regel
- Keine Sprach-Kontrollfrage
- Zeitzone `Europe/Sarajevo`
- GPT-Live 1 über LiveKit Inference, Region eu-central
- Production = Prompt v2, Staging = Prompt v3 (kein `LINA_PROMPT`-Cloud-Secret)

## Aufgaben (Reihenfolge)
0. [ ] Neue Airtable-Felder anlegen (Liste in `docs/airtable.md`), **nach Freigabe**
1. [x] Airtable-Schema über den Connector ausgelesen (05.11.2026) → `docs/airtable.md`; Katalog danach an `PITANJA` angeglichen
2. [x] Szenarien: `scenarios.yaml`, `scenarios-guardrails.yaml`, plus `scenarios-neu.yaml`, `scenarios-lina3.yaml`, `scenarios-gpt-live.yaml`
3. [x] Pre-Call-Fetch, Write-Tools, `provjeri_podatke`, `trenutno_vrijeme` – Fetch gegen K-0196 getestet (nur lesend), Schreiben nur mit Fake-Store getestet
4. [x] Instruktionen Voice bosnisch / Backend englisch, GPT-Live per Inference; v2 eingefroren, v3 auf Staging
5. [x] Hörtest 11.11.2026 (CHANGELOG 1.1.0); Debugger/Console-Ablauf in `docs/TESTEN.md`
5a. [ ] Schreibtest gegen Testkarte K-0196 bewusst aufräumen — Production schreibt schon über `sacuvaj()`, Debugger hinterlässt Dopune an K-0196
6. [ ] Feinschliff Persona, Wissen und Einwände (v3-Prompt, noch nicht abgenommen)
7. [x] SIP-Outbound (`docs/TELEFONIE.md`)
8. [ ] Später: Inbound-Agent
9. [ ] Docs-Branch mergen: README/ARCHITEKTUR/BETRIEB/PROMPTS liegen noch nicht auf `main` (`docs/betrieb-runbook-pitanja`, Stand 22.12.2026). Vergleich: https://github.com/dsactivi-2/Lina-OAI-Claude/compare/main...docs/betrieb-runbook-pitanja?expand=1
