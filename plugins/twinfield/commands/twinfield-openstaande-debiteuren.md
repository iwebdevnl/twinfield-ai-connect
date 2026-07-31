---
description: Toon de openstaande debiteuren uit Twinfield
argument-hint: "[administratie]"
allowed-tools: ["mcp__plugin_twinfield-ai-connect_twinfield__get_started", "mcp__plugin_twinfield-ai-connect_twinfield__read_operation", "mcp__plugin_twinfield-ai-connect_twinfield__select_administration"]
---
Roep eerst `get_started` aan om te authenticeren en de administratie te kiezen.
Haal de openstaande debiteuren op via `read_operation` op `OpenInvoice` en vat
samen als tabel: klant, factuurnummer, bedrag, vervaldatum, dagen open.
Optioneel argument (administratie): $ARGUMENTS
