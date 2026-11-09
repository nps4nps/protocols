Mesophilic soil isolation
=======


| Version | Date       | Changes | Changed by | 
|---------|------------| --------|------------|
| 1       | 20-07-2026 | Initial version | [Mitja M. Zdouc](https://orcid.org/0000-0001-6534-6609) |
| 2       | 19-10-2026 | Adjusted amount of soil and use of antibiotics post-plate | [Mitja M. Zdouc](https://orcid.org/0000-0001-6534-6609) |
| 3       | 05-11-2026 | Added clarifications and adjusted conditions | [Mitja M. Zdouc](https://orcid.org/0000-0001-6534-6609), [Andrea Vizek](https://orcid.org/0009-0001-5846-812X) |


**Authors:**

- [Stanislava Kralova](https://orcid.org/0000-0003-3384-5328)
- [Mitja M. Zdouc](https://orcid.org/0000-0001-6534-6609)

**License:**

- [MIT License](licenses/MIT)


# Protocol

## Overview

This protocol focuses on the isolation of spore-forming Gram-positive bacteria from mesophilic soils.

It strikes a balance between the isolation of fastidious strains that are still reasonably easy to process. 

A stepwise post-processing procedure eliminates co-cultures/contaminated isolates while keeping costs low.

A selection of suitable media can be found in the [Appendix](#appendix)

## Prerequisites

### Stock solutions

- Nalidixic acid (CAS Nr. 389-08-2):
  - Stock solution 4 mg/mL (100x) in 0.1 M NaOH, sterile filtration 0.22 µm
  - 10 mL is sufficient for 50 units of 92 mm petri dishes (20 mL per petri dish) OR 100 units of 60 mm petri dishes (10 mL per petri dish)
  - Unstable in aqueous conditions, should be frozen asap
- Cycloheximide (CAS Nr. 66-81-9; caution - toxic!):
  - Stock solution 5 mg/mL (100x) in H20, sterile filtration 0.2 µm 
  - 10 mL is sufficient for 50 units of 92 mm petri dishes (20 mL per petri dish) OR 100 units of 60 mm petri dishes (10 mL per petri dish)
- Sterile 0.9% NaCl solution
- Sterile 50% glycerol/water mixture

### Consumables

- Agar plates (92 mm) w antibiotics and soil extract, 4 per [medium](#appendix) (to plate four dilution steps; see below)
  - Nalidixic acid 40 µg/mL (0.2 mL of stock solution per plate) and cycloheximide 50 µg/mL (0.2 mL of stock solution per plate).
  - [Soil extract](../cultivation_media/soil-extract-260721.md) at 5% (1 mL of stock solution per plate).
- Agar plates (60 mm) of the same medium and antibiotics as above (0.1 mL of each stock solution per plate), but with 1 mL/L [Trace Element Solution](../cultivation_media/trace-element-solution-260720.md) (0.01 mL of TES per plate) instead of soil extract.
- Liquid variant of isolation medium, **without** antibiotics, but with 1 mL/L [Trace Element Solution](../cultivation_media/trace-element-solution-260720.md) instead of soil extract.
- Sterile toothpicks
- Sterile micropestles compatible with 1.5 mL tubes
- Agar plates (60 mm) with an unspecific medium (e.g. LB agar, Mueller-Hinton agar) for contamination testing.

## Steps

### Pre-cultivation

1) Add 1 G of dried, crushed soil in 50 mL flask
2) Add 15 mL of liquid medium
3) Heat in a water bath at 50 °C for exactly 10.0 mins. Rapidly cool to RT using an ice bath.
4) (Optional: Add cycloheximide to 40 µg/mL (0.15 mL of stock) and nalidixic acid to 50 µg/mL (0.15 mL of stock) to the medium. Pre-cultivate at 20 °C (room temperature) at 150 RPM for one week.) [1]
5) Decant slurry into 50 mL falcon tube.
6) Allow to settle for 10 mins but do NOT centrifuge.
7) Perform a serial dilution to -8 using sterile 0.9% saline, starting from 100 µL of the pre-culture.
8) Plate 100 µL of dilution step -5 to -8 on previously prepared 92 mm agar plates (i.e. 4 solid medium plates per soil sample). These plats should contain [soil extract](../cultivation_media/soil-extract-260721.md) previously created from the respective soil sample.
9) Cultivate plates at 20 °C (room temperature) for ~ 2 weeks. Plates should be checked daily for growth. Colonies can be picked and processed whenever they appear.

### From plate to cryostock

1) Before picking the colony, document it in text and picture. Pick single colonies with a sterile toothpick and put them in 0.5 mL of sterile saline in 1.5 mL tube. 
2) If colony is solid, crush colony with a sterile micropestle.
3) Perform a dilution streak on a 60 mm agar plate using a 10 µL sterile loop. The plate should contain the medium the strain has initially grown on, with antibiotics, with [TES](../cultivation_media/trace-element-solution-260720.md) replacing [soil extract](../cultivation_media/soil-extract-260721.md).
4) Incubate at 28 °C until colonies appear, for ~ two weeks. Plates should be checked daily. [2]
5) Pick a single colony, crush it if necessary (described in step 2), and inoculate a 50 mL flask containing 15 mL of liquid medium (containing the medium the strain has initially grown on, with [TES](../cultivation_media/trace-element-solution-260720.md) replacing [soil extract](../cultivation_media/soil-extract-260721.md)). Omit antibiotics. Also inspect the inoculum by light microscopy (1000x magnification, oil immersion) and note morphology and cell density.
6) Cultivate at 200 RPM at 28 °C for three days (fast growers) or seven days (slow growers).
7) After three days, store 1.5 mL aliquots of the culture at 25% glycerol. Also prepare an aliquot for [16S colony PCR](../molecular_biology/16S-colony-pcr-260722.md).
8) Continue with [post-processing](#post-processing)

### Post-processing [3]

1) Inspect the culture using light microscopy (1000x magnification, oil immersion). If the culture is visibly mixed (expect for putative spores), discard the isolate, else continue with 2).
2) Streak an aliquot of the culture on unspecific medium and cultivate at 37 °C overnight. If a visible contamination appears, discard the isolate, else continue with 3).
3) Perform [16S colony PCR](../molecular_biology/16S-colony-pcr-260722.md) and sequence the PCR product. Any contamination/co-culture should be visible in the sequencing data.

## Outcomes

This protocol results in isolate aliquots ready for [strain cultivation](../cultivation/actinobacterial-strain-cultivation-260719.md), followed by [extract plate preparation](../analytical_chemistry/actinobacterial-extraction-protocol-260720.md) and [bioactivity testing](../assays/microbial-growth-inhibition-260721.md).

## Notes

- [1] From experience, pre-cultivation of the soil samples at RT strongly selects for fast-growing Gram-positive bacteria (e.g. *Bacillus*)
- [2] Drop-outs at this stage are incapable of adapting to mesophilic conditions and can be considered incompatible with a medium throughput natural product drug discovery approach.
- [3] The cleanup of co-cultures/contaminated isolates is very costly and should only be attempted in exceptional cases.

## Appendix

| Medium                                       | Specificity                                                         |
|----------------------------------------------|---------------------------------------------------------------------|
| [SN](../cultivation_media/SN-260721.md)      | Selects for degraders of complex carbohydrates, such as actinomycetes |
| [ISP2](../cultivation_media/ISP2-260721.md)  | Rich medium, suitable for actinomycetes                               |
