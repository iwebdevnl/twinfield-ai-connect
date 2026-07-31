---
description: Omzet per klant per maand uit Twinfield
argument-hint: "[jaar]"
allowed-tools: ["mcp__plugin_twinfield-ai-connect_twinfield__get_started", "mcp__plugin_twinfield-ai-connect_twinfield__read_operation", "mcp__plugin_twinfield-ai-connect_twinfield__analyze_data"]
---
Roep eerst `get_started` aan. Bepaal de omzet per klant per maand. Gebruik bij
grote datasets of aggregaties over een langere periode `analyze_data`
(Analytics-plan of trial). Is dat niet beschikbaar, val dan terug op
`read_operation`: `GLTotals` voor gesommeerde bedragen per periode, of
`GLTransactions` voor de onderliggende mutaties. Toon de top-resultaten als
tabel. Optioneel argument (jaar): $ARGUMENTS
