---
description: Ouderdomsanalyse openstaande posten uit Twinfield
argument-hint: "[peildatum]"
allowed-tools: ["mcp__plugin_twinfield-ai-connect_twinfield__get_started", "mcp__plugin_twinfield-ai-connect_twinfield__read_operation"]
---
Roep eerst `get_started` aan. Maak een ouderdomsanalyse van de openstaande
debiteuren: haal de openstaande posten op via `read_operation` op `OpenInvoice`,
groepeer de bedragen naar ouderdomsbucket (0-30, 31-60, 61-90 en 90+ dagen) en
toon per bucket het totaal. Optioneel argument (peildatum): $ARGUMENTS
