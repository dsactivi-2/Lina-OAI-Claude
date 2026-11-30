---
title: "ADR 0001: GPT-Live-Betrieb über LiveKit Inference"
---

# ADR 0001: GPT-Live-Betrieb über LiveKit Inference

- **Status:** Angenommen (in Produktion seit 1.0.0, 10.11.2026)
- **Datum:** 2026-11-05
- **Bestätigt:** 2026-11-30 gegen `src/agent.py` und Tag `lina-v2.0-prod`

## Kontext
Lina nutzt OpenAI GPT-Live 1. Laut LiveKit-Doku geht das auf zwei Wegen: über LiveKit Inference oder über das OpenAI-Plugin.

## Optionen
1. **LiveKit Inference:** `openai/gpt-live-1`. Kein eigener OpenAI-Key, Abrechnung über LiveKit Cloud, EU-Endpoint verfügbar, kein zusätzliches Paket.
2. **OpenAI-Plugin:** `livekit-agents[openai]` plus `OPENAI_API_KEY` mit Paid Tier. Eigene Abrechnung, OpenAI Hosted Tools verfügbar.

## Entscheidung (Vorschlag)
Option 1. Weniger Secrets und Pakete, EU-Endpoint, das reicht für den Entwurf. Wechsel zu 2 nur bei konkretem Bedarf, etwa Hosted Tools oder Kosten.

## Konsequenzen
- Kosten laufen über LiveKit Cloud (`get_pricing_info` prüfen)
- Für Option 2 später: Paket ergänzen, Key in `.env.local`

## Verifikation
Testanruf mit `lk agent console` und eine bosnische Antwort mit akzeptabler Latenz.

## Bestätigung im Code (30.11.2026)
Option 1 läuft. `src/agent.py` startet `inference.DuplexModel(model="openai/gpt-live-1")`. `pyproject.toml` enthält kein Extra `livekit-agents[openai]` und kein `OPENAI_API_KEY`. CHANGELOG 1.0.0 (Tag `lina-v2.0-prod`, LiveKit-Version `5b6DoCZ8oQ7X`) ist Production auf diesem Weg. Wechsel zu Option 2 nur bei konkretem Bedarf (Hosted Tools, eigene OpenAI-Rechnung).
