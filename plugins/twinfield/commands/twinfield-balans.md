---
description: Balans / grootboeksaldi uit Twinfield
argument-hint: "[periode]"
---
Roep eerst `get_started` aan. Haal de balans (grootboeksaldi) op via
`read_operation` op `GLTotals`: dat endpoint geeft al gesommeerde bedragen per
grootboekrekening per periode, dus tel zelf niets bij elkaar op. Filter op de
gevraagde periode. Toon per grootboekrekening het saldo, gegroepeerd naar
balanspost. Kom je er niet uit, gebruik dan `search_endpoints` en
`get_entity_schema`. Optioneel argument (periode): $ARGUMENTS
