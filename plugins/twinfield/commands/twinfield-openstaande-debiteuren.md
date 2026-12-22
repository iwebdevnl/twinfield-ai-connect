---
description: Toon de openstaande debiteuren uit Twinfield
argument-hint: "[administratie]"
---
Roep eerst `get_started` aan om te authenticeren en de administratie te kiezen.
Haal de openstaande debiteuren op via `read_operation` op `OpenInvoice` en vat
samen als tabel: klant, factuurnummer, bedrag, vervaldatum, dagen open.
Optioneel argument (administratie): $ARGUMENTS
