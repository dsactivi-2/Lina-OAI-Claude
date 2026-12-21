---
paths:
  - "src/**/*.py"
  - "docs/airtable.md"
---

# Airtable-Regeln

- Einzige Datenquelle. Schema und Pflichtunterlagen: `docs/airtable.md`. Feldnamen nie raten, sondern gegen das echte Schema prüfen.
- **Pre-Call-Fetch** im Entrypoint **vor** `session.start`, mit Timeout. Schlägt er fehl: nicht anrufen bzw. Gespräch abbrechen und Fehler loggen. Nicht blind alles abfragen.
- Das Modell bekommt nur die berechnete Zusammenfassung (`vorhanden`/`fehlt` plus Vorname), nie den ganzen Datensatz.
- Schreiben nur über `sacuvaj()` (Tool `zavrsi_razgovor` oder Shutdown): **neue** Zeilen in Dopune / Radno iskustvo / Obrazovanje / Termini / Pozivi Lina. Der einzige PATCH auf den geladenen Prijave-Record ist `Status kandidata`, einmal, und nur wenn der Wert noch leer / `New Lead` / `NE JAVLJA SE` ist. Record-ID aus dem Dispatch bzw. Fetch, nie vom Modell. Nie bestehende Werte mit Leerwerten überschreiben. Details: `docs/airtable.md`.
- Token mit minimalen Scopes (`data.records:read`, `data.records:write`, `schema.bases:read`) und nur auf diese Base.
- Keine Kandidatendaten in Logs. Rate-Limits und Fehler behandeln.
