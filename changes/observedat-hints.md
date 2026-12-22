---
section: Added
---
- `x-ngsi.observedAt` and `x-ngsi.unitCode` on an attribute: `toNormalized` (and `convert --normalized`) writes the attribute's NGSI-LD `observedAt` from the date-time attribute it names (such as `dateObserved`) and its `unitCode`, so a normalized example can show a measured value with its time and unit (#189). `datamodels check` checks the hints and that the normalized example carries what they ask for, and `catalog.json` lists both. `observedAtSource()` in `@geolonia/datamodels/ngsi` is the one rule for which time attribute a hint may name.
