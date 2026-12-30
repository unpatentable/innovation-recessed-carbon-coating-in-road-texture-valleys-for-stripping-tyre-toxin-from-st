# Recessed Carbon Coating in Road Texture Valleys for Stripping Tyre Toxin from Stormwater

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Construction & Infrastructure](https://unpatentable.org/innovation/?domain=construction-infrastructure)
**Subdomain:** [Transportation Infrastructure](https://unpatentable.org/innovation/?domain=construction-infrastructure&subdomain=transportation-infrastructure)

---

### Why We Invented This Technology
Adult coho salmon returning to spawn in urban streams of the US Pacific Northwest lose their balance, gasp at the surface and die within hours of rain, often before laying eggs. The cause is 6PPD-quinone, a tyre-wear chemical that kills coho at roughly 41-95 billionths of a gram per litre, and losses in some Puget Sound runs have been reported as high as 90%. The number of adults killed each year is not well counted, but repeated losses on this scale can wipe out a local run, along with the food it brings to bears, eagles and streamside forests. Tribal nations and fishing communities who depend on these fish lose food, income and culture too. Today's best answer, filtering runoff through engineered soil beds, does protect coho, but it needs land, excavation and upkeep that many built-up roads, bridges and small outfalls cannot provide. Regional retrofit needs are estimated in the billions of dollars, against about $500 million over 16 years approved in Washington in 2022. Porous paving helps but must wait for resurfacing, and a safer tyre ingredient would still take years to replace the tyres already in use.

### The Innovation
## Abstract
Tyre-derived 6PPD-quinone kills coho salmon at tens of nanograms per litre, yet a road square metre sheds only a fraction of a milligram yearly. The bottleneck is contact area, not sorbent capacity. This concept inverts the usual approach: instead of piping runoff to a filter, the existing road becomes the contactor. A porous activated-carbon coating is squeegeed into pavement macrotexture so that it sits below the tyre contact plane but inside the water film. Tyres touch bare aggregate; water touches carbon. The coating is renewed each September, before coho return. Modelled removal in 2 mm/h rain is 74–86%, with no added footprint, negligible weight and roughly one-thirteenth the up-front cost of a porous overlay.

## Background & Prior Work
Bioretention removes 6PPD-quinone well but needs land. For roads without room, the best available option is a porous asphalt overlay. Side-by-side road sections reportedly showed about [80% lower 6PPD-quinone with an overlay and 90% with full-depth porous pavement](https://mavensnotebook.com/2026/07/30/porous-pavement-shows-promise-for-reducing-roadway-runoff-pollution/). Overlays require repaving, added deck load and adjusted drainage. Sweeping is common, but my search found no measured removal rate for it.

**Margin:** against a porous overlay, this design offers comparable modelled removal in typical rain at about 1/13 of the up-front cost, so one season's budget reaches about 13 times more road.

**Basis:** overlay, 80 kg/m² × $175/t = $14/m² (recalled typical figures); this design, $1.10/m² (estimate); 14 ÷ 1.10 ≈ 13. Over ten years the gap narrows: ten annual coats cost $11/m², against $14/m² for one overlay lasting about ten years.

## Competitive Landscape & Strategic Edge
Proprietary media vaults, catch-basin inserts, bioretention and porous paving all move water into a medium. Small filter passages clog with road grit; large passages give too little contact. The missed opportunity is that a road already spreads its runoff into a film under a millimetre thick over hundreds of square metres per drain. No purchased filter offers that geometry so cheaply. Pavement engineers treat texture as a friction property, while stormwater engineers treat pavement as the pollutant source, so neither discipline would naturally design texture valleys as a mass-transfer surface. The edge is reach: dense pavements with remaining service life, kerbed streets and weight-limited bridges can be treated using adapted sealcoating equipment.

## Core Concept
**Collision-layer principle.** Game engines assign objects to collision layers, so that a player may strike a wall while passing through a trigger zone in the same space. Pavement has two physical layers of this kind. Tyres contact the aggregate peaks; draining water occupies the valleys. The invention places sorbent only on the "water layer" and keeps it off the "tyre layer". Three assumptions are reversed: the polluting surface becomes the treatment surface, sorbent goes to the water, and the medium is seasonal rather than permanent.

**Structure.** On asphalt or chip seal with mean profile depth (MPD) of at least 0.8 mm, the coating covers an area fraction f ≈ 0.6 at 50 g/m² dry, averaged over the lane. Its top surface lies at least 0.3 mm below adjacent peaks. A continuous band along the low-side shoulder, outside the wheel paths, receives 120 g/m² at f ≈ 0.9. On grooved concrete, the coating lines groove floors and lower walls.

**Composition (dry mass).**
- 75% powdered activated carbon, median size 20–40 µm, iodine number ≥900 mg/g
- 5% attapulgite or bentonite, to prevent settling
- 20% styrene-acrylic binder containing no 6PPD-type antiozonant

This gives a pigment volume concentration near 87%, using a carbon envelope density of 0.6 g/cm³. That is deliberately above the critical level (typically 50–65%), so there is too little binder to fill the voids and the pores stay open. Conventional sealers do the opposite. Target porosity is ≥50% and dry density 0.4–0.5 g/cm³. Potassium silicate is the alternative binder for concrete and avoids polymer shedding.

**Application.**
1. Measure MPD (ASTM E1845). Exclude sites below 0.8 mm unless grooved.
2. In late August or September, vacuum-sweep, then wash with full water recovery. Clean catch-basin sumps.
3. Flood the lane with 25%-solids slurry at 0.2 kg/m² wet.
4. Within 60 seconds, draw a 60–70 Shore A polyurethane blade across the surface, followed by a damp foam roller that wipes the peaks.
5. Apply the shoulder band in two passes. Mask lane markings.
6. Dry for 30–60 minutes above 10°C with no rain forecast for 24 hours.
7. Press an inked rubber block onto the surface at about 700 kPa. Accept if coating occupies less than 5% of the inked contact area.
8. Reopen only after friction testing meets the road agency's limit.

**Governing model.** Rain falls at intensity i on a lane of drainage length L, with toxin released uniformly along it. A steady mass balance over the coated lane gives:

C/C₀ = 1 / (1 + f·k/i)

The lane result does not depend on catchment size. Water then crosses a shoulder of width W, which adds little new toxin:

C_out/C_in = exp[−f_s·k·W/(i·L)]

The overall coefficient k combines film and coating resistances: 1/k = 1/k_f + 1/k_s.

- **Film side:** k_f = 2√(D/πt_r), where t_r is the time between raindrop impacts that remix a given spot. Assuming 1.5 mm drops, each mixing a footprint four diameters wide, t_r ≈ 112 s at 2 mm/h. With D ≈ 3.5×10⁻¹⁰ m²/s at 10°C, k_f ≈ 2.0×10⁻⁶ m/s.
- **Coating side:** k_s = √(D_e·ρ_b·K_d/πt), where t is cumulative wet time. With D_e = 8.75×10⁻¹¹ m²/s, ρ_b = 0.4 kg/L, K_d = 10⁶ L/kg and 10⁶ s (278 wet hours), k_s ≈ 3.3×10⁻⁶ m/s.

**Modelled removal of dissolved toxin** (L = 10 m, W = 2.5 m; estimates, not test results):

| Rain intensity | Fresh | After 278 wet hours |
|---|---|---|
| 2 mm/h | 86% | 74% |
| 5 mm/h | 75% | 54% |
| 10 mm/h | 64% | 39% |

Runoff at 200 ng/L would therefore leave at about 28–52 ng/L in 2 mm/h rain, before stream dilution. Grooved decks have less coated area (f ≈ 0.25); the estimate there is about 69% fresh at 2 mm/h, most of it from the shoulder.

**First-flush advantage.** Early rain first fills the valleys. Diffusion across a 0.3 mm film takes about 0.4h²/D ≈ 100 s, whereas filling that depth at 2 mm/h takes about 540 s. The first and most dangerous water therefore gets the longest contact, the reverse of a flow-through filter at peak loading.

**Renewal rule.** Seal a 100 mm ring to the pavement, add a 2 mm depth of water with a surrogate dye calibrated in the laboratory against 6PPD-quinone, and stir. Calculate k = −(h/t)·ln(C/C₀). Recoat if the calibrated value falls below 1.2×10⁻⁶ m/s, or annually by default.

**Optional embodiment.** Adding 5% magnetite could allow a magnetic sweeper to recover shed coating. Risks are rust staining and weaker bonding, so it is not part of the primary design.

## Physics & Logical Feasibility
**Mass balance:** 1,000 mm of annual rain at 200 ng/L carries 0.2 mg/m². Spread over 37.5 g/m² of lane carbon, that is about 5 µg/g, well below the [134–719 µg/g activated-carbon capacities compiled in a recent review](https://www.sciencedirect.com/science/article/pii/S2405665025000812). Capacities measured at higher concentrations do not prove uptake at nanogram levels, however. The controlling assumption is an effective K_d near 10⁶ L/kg after fouling by dissolved organic matter, and this must be measured first.

**Energy and geometry:** Gravity and rainfall supply all motion. Laminar film theory gives a depth near 0.5 mm at 2 mm/h, 10 m length and 2% slope, so most water stays within the texture. In heavier rain, water rises above the valleys and contact falls, as the table shows. Average coating thickness is about 0.1 mm, so the expected texture loss is of similar size.

## Implementation Readiness & Key Constraints
**Estimated development budget, $92,000:**
- Slabs and rainfall simulator: $12,000
- About 120 toxin analyses: $40,000
- Friction and wear testing: $10,000
- 1,000 m² field strip with traffic control: $15,000
- Juvenile coho bioassays: $15,000

**Roadmap:** months 0–6, measure K_d in real runoff and reject formulations below target; months 6–12, slab rainfall and wear tests; year 2, paired treated and untreated road strips through one autumn; years 3–5, agency specification and wider pilots.

**Constraints:** the method needs a dry application window, adequate texture and a shoulder band for full performance. Heavily studded-tyre, snow-ploughed or badly ravelled roads are poor early candidates. Performance on trafficked lanes is the largest unknown, because tyres pump water through the valleys, which improves mixing but also scours the coating.

## Utility & Purpose
The coating targets the interval when returning adult coho meet the first autumn storms. It serves road agencies, tribes, fisheries managers and cities whose roads discharge directly to salmon streams but have no space for soil filters. Immediate uses are high-traffic arterials, kerbed streets and bridge approaches or decks upstream of known spawning reaches. Because toxicity depends on the combined stream concentration, treating one isolated outfall may save no fish. A low up-front cost matters here: an agency can cover most of the contributing high-traffic area in a small catchment within one season, rather than fully treating a few sites.

## Potential Applications & Impact
The same structure could be tuned for other hydrophobic runoff contaminants, including polycyclic aromatic hydrocarbons, by changing the sorbent. Car parks, bus depots and loading yards are simpler early sites, with lower speeds and easier access. Researchers could use the model to rank any pavement by a single number, f·k/i, before field trials.

The broader effect would be to make pavement texture a multifunctional design variable. Specifications could reserve texture depth for water treatment as well as friction, and new pavements could be cast with deeper, protected valleys. It would also give regulators an interim measure while tyre makers seek a safer 6PPD replacement. If replacement succeeds, the seasonal coating can simply be discontinued, leaving no stranded infrastructure.

## Market/Adoption Feasibility (If Applicable)
Estimated cost is $1.10/m²: about $0.15 for materials and $0.95 for cleaning, application, testing and traffic control. A hectare costs about $11,000 per season. Carbon, clay and binders are commodities, and sealcoating contractors would mainly need a blade-and-wipe attachment. Work can be combined with autumn sweeping and night closures. The main barriers are friction liability, recurring operating budgets and the lack of stormwater credit for surface treatments. Where repaving is already due and the structure permits it, a porous overlay may be the better long-term choice. The coating's niche is roads and decks that will not be repaved soon.

## Risk & Counterarguments
**Skid resistance:** residue on peaks or lost texture could endanger drivers, so friction acceptance is mandatory before opening. **Particle-bound toxin:** the coating treats dissolved toxin; washed-off tyre particles may leach downstream, so sweeping and sump cleaning remain necessary. **Shedding:** worn coating releases carbon and binder, possibly with sorbed toxin; pilots must measure both, and silicate binder reduces the polymer concern. **Fouling:** oil, silt and organic matter may cut performance faster than modelled. **Heavy rain:** late-season removal at 10 mm/h is only about 39%, so this is risk reduction, not guaranteed protection. **Regulatory:** pilots need road-authority approval and may require water-quality and endangered-species review.

## Open Questions & Future Research Directions
Key questions are the fouled K_d at 10–500 ng/L, coating survival in wheel paths, and whether raindrop and tyre mixing match the film model. Trials should separate dissolved from particle-bound toxin and test whether sorbed toxin desorbs into cleaner rain. Other work includes biochar qualified against the same K_d target, compostable binders, groove shapes that increase wetted area, and faster surrogate-dye tests. A catchment model could identify the smallest set of road segments needed to bring stream concentrations below lethal levels. Fish survival, not percentage removal, should be the final measure.

## Novelty Threshold Justification
**Medium Novelty**, a cross-domain synthesis. The closest functional art is porous overlays, which drain water through new pavement voids. The closest geometric art found is [US20130029036A1](https://patents.google.com/patent/US20130029036), which combines retexturing with a protective densifier. [EP2966130B1](https://patents.google.com/patent/EP2966130B1/es) coats asphalt with a photocatalyst for airborne pollutants. The search summaries did not show any of these using a sorbent for runoff. New here is the combination of: porous sorbent confined below the tyre plane and within the water film; binder content deliberately below void-filling level; sizing by f·k/i; and seasonal renewal timed to fish return. Three searches cannot prove absence, so a full patent search is advisable.

## References & Prior Art Checks
- Tian et al., *Science*, 2021: 6PPD-quinone identified as the coho toxicant (recalled).
- Tian et al., *Environmental Science & Technology Letters*, 2022: revised coho toxicity (recalled).
- [WSU permeable pavement tests](https://www.stormwater.com/green-infrastructure/press-release/53095967/permeable-pavements-could-reduce-6ppd-quinone-from-stormwater): 68% average 6PPD-quinone capture.
- [King County bioretention media report](https://your.kingcounty.gov/dnrp/library/2025/kcr4110/kcr4110.pdf).
- ASTM E1845 (recalled).

**Prior art searched** (result summaries reviewed, not full documents):
1. "activated carbon or biochar coating applied to road pavement surface to adsorb 6PPD-quinone stormwater runoff sorptive pavement seal". Used: ScienceDirect review; King County report.
2. "patent pavement surface treatment sorbent in macrotexture recesses grooves activated carbon binder removes pollutants from road runoff skid resistance". Used: US20130029036A1; EP2966130B1.
3. "6PPD-quinone removal at source on road surface: permeable pavement overlay, sorbent-amended asphalt or concrete surface, street sweeping, bridge deck runoff treatment retrofit cost per acre". Used: Maven's Notebook; WSU press release.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/recessed-carbon-coating-in-road-texture-valleys-for-stripping-tyre-toxin-from-stormwater)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-recessed-carbon-coating-in-road-texture-valleys-for-stripping-tyre-toxin-from-stormwater)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-recessed-carbon-coating-in-road-texture-valleys-for-stripping-tyre-toxin-from-stormwater)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Recessed-Carbon-Coating-in-Road-Texture-Valleys-for-Stripping-Tyre-Toxin-from-Stormwater.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Recessed-Carbon-Coating-in-Road-Texture-Valleys-for-Stripping-Tyre-Tox.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Recessed-Carbon-Coating-in-Road-Texture-Valleys-for-Stripping-Tyre-T.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/AiZDobR07dsxhZ3x6GhgOfMiO3bHuNdcad_qtOF8S-Y)
- [View Implementation Guide on Arweave](https://arweave.net/xaTaqrTtdqTOgiYw-eAz2BV0rcPC7y6CScxkqx6G42Y)

**Suggested Citation:**
> Unpatentable.org (2026). *Recessed Carbon Coating in Road Texture Valleys for Stripping Tyre Toxin from Stormwater.* Defensive Publication Series.
> https://unpatentable.org/innovation/recessed-carbon-coating-in-road-texture-valleys-for-stripping-tyre-toxin-from-stormwater

---

```json
{
  "domain": "Construction & Infrastructure",
  "subdomain": "Transportation Infrastructure",
  "published": "2026-12-30",
  "arweave_main_tx": "AiZDobR07dsxhZ3x6GhgOfMiO3bHuNdcad_qtOF8S-Y",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "xaTaqrTtdqTOgiYw-eAz2BV0rcPC7y6CScxkqx6G42Y",
  "value_unlocked": "$0.5B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
