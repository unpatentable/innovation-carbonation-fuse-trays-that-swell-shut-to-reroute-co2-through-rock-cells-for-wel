# Carbonation Fuse Trays That Swell Shut to Reroute CO2 Through Rock Cells for Well-Free Storage

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Energy & Environmental Technologies](https://unpatentable.org/innovation/?domain=energy-environmental-technologies)
**Subdomain:** [Carbon Sequestration](https://unpatentable.org/innovation/?domain=energy-environmental-technologies&subdomain=carbon-sequestration)

---

### Why We Invented This Technology
Docket: open problem #12307 from the problem list (no invention yet). Multi sibling 2/3.

### The Innovation
## Abstract
Carbonation fuse trays let banks of crushed alkaline rock store CO2 as solid carbonate without an injection well. Gas is drawn by suction through parallel rock cells. Each cell exhales through a cool, damp tray of magnesium hydroxide (brucite). While the rock is absorbing, little CO2 reaches the tray. When the cell is spent or channelled, escaping CO2 converts the brucite to nesquehonite, whose solid volume is about three times larger. The tray chokes, and flow moves to the remaining cells. Rising suction then breaks a water seal and brings a fresh cell online. Clogging, normally the failure mode of mineral carbonation, becomes both the valve and a weighable physical record supporting each storage claim.

## Background & Prior Work
The incumbent is saline-aquifer injection through Class VI wells. **This design is expected to reach its first verified stored tonne about 2.3 times sooner.**
Basis: 24 months' permit review (EPA target, recalled) + 12 months' drilling and testing (estimate) = 36 months. Here, 12 months' permit amendment and construction + 4 months' first cell run = 16 months (estimates). 36 ÷ 16 ≈ 2.3.

[US20100221163A1](https://patents.google.com/patent/US20100221163A1/en) describes six parallel carbonation beds sharing valved conduits. [US 12,643,086](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12643086) describes a brucite-pellet capture bed. [Harrison et al. (2015)](https://www.sciencedirect.com/science/article/abs/pii/S0016703714006280) studied passivation in brucite columns. In the excerpts reviewed, none uses carbonation swelling at a cell outlet to close that cell and redirect gas.

## Competitive Landscape & Strategic Edge
Cella pursues in-situ basalt storage, and pHathom is another funded project in this area. Carbfix (recalled) dissolves CO2 into basalt through wells. Stirred reactors carbonate quickly but need grinding, pressure or heat. Passive tailings weathering is cheap but slow and hard to measure. Large, cheap rock heaps have a control problem: gas favours easy channels, and hundreds of cells would each need an analyser and a corrosion-resistant actuated valve. The blind spot is treating carbonate clogging only as damage. Placed at the outlet, it supplies the missing control. The approach borrows from fire-resistant construction, where intumescent seals swell to close a breached compartment while neighbouring compartments keep working.

## Core Concept
**Inversion and layout.** Three assumptions are reversed: gas is pulled rather than pushed, clogging is wanted rather than avoided, and escaping CO2 closes its own exit. A reference cell is 10 × 10 × 3 m and holds 510 t of moist feedstock crushed below 10 mm, such as steel slag, brucite-bearing tailings, alkaline ash or concrete fines. It sits on a lined pad under a geomembrane cover. Design uptake is 80 kg CO2 per tonne of rock (qualify at 50–150 by column test), or 40.8 t CO2 per cell over about 120 days. Gas at 5% CO2 enters from the top at 0.044 m³/s, a superficial velocity of 0.44 mm/s, and leaves through a gravel base.

**Outlet train.** Gas passes, in order, through:
1. A water-trickled gravel quench, about 0.1 L/s, cooling it from roughly 45 °C to at most 30 °C.
2. The fuse tray.
3. A water seal, present only on waiting cells.
4. The common suction header and blower.

Quenching matters because hot gas would favour hydromagnesite, which swells much less. It also keeps the tray damp, and carbonation needs that water: Mg(OH)2 + CO2 + 2H2O → MgCO3·3H2O.

**Fuse tray.** The tray is a rigid 2.2 × 2.0 × 0.25 m box with grids above and below, so growth fills pores instead of lifting the bed. It contains 2–3 mm gravel coated with 5–20 µm brucite. Brucite occupies 18% of tray volume, gravel 60% and open pores 22%, giving about 467 kg brucite. A drip of 3–5 L/h supplies reaction water. Gravel size is adjusted until clean-tray pressure drop is about 100 Pa, comparable to the rock's 120 Pa.

**Closing law.** Recalled molar volumes are 24.6 cm³/mol for brucite and about 75 for nesquehonite. At brucite conversion X, open porosity is φ = 0.40 − 0.18(1 + 2.04X). Permeability follows the Kozeny–Carman relation, k ∝ φ³/(1−φ)². If κ is the resulting rise in tray resistance, the flow remaining at unchanged suction is:

F = (R_rock + R_tray) / (R_rock + κR_tray)

| Conversion X | Resistance rise κ | Flow remaining F |
|---|---|---|
| 0.3 | ~10× | ~19% |
| 0.4 | ~39× | ~5% |
| 0.5 | ~340× | <1% |

These are calculated values, not test results. At X = 0.5 the tray has absorbed 176 kg CO2, or 0.43% of the cell's design uptake. The tray therefore adds up leaked CO2 and closes on a chosen dose. Normal trace slip closes it only slowly, because brucite carbonation is much slower at trace CO2 levels. Full breakthrough could supply the closing dose in about 12 hours; reaction kinetics will probably extend closure to 1–7 days (estimate). Brucite loading or tray depth can set the dose between 0.4% and 2%.

**Feedback re-routing.** In ordinary parallel beds, a channelled cell takes more gas and wastes more. The tray reverses that feedback: more leakage produces more resistance and less flow. A bank has 16 active cells and 16 waiting cells. The blower holds total flow constant, so suction is approximately 220 Pa × 16/n when n cells are open. Each waiting cell is isolated by a 28 mm water seal, equal to 275 Pa. The sequence is:

1. Start 16 cells at 220 Pa.
2. As cells close, their gas shifts to the others. With 13 open, suction is 271 Pa and the seals hold.
3. With 12 open, suction reaches 293 Pa. The weakest seal spills over a weir and siphons into a catch pot, so it cannot re-form. A fresh cell opens and suction falls.
4. Repeat until no waiting cells remain. At 600 Pa a pressure switch closes the CO2 supply and stops the blower.
5. Manually isolate each closed cell, core its rock, weigh and core its tray, then rebuild it.

If a cell closes below 70% of design intake, it is flagged as channelled, then rewetted or remixed, given a new tray and returned to the queue.

**Gas loop and built-in evidence.** Blower discharge returns to the cell inlets, where direct air capture (DAC) CO2 or biomass flue gas (BECCS) is blended to 5%. CO2 slipping during closure is therefore recirculated. Purge nitrogen leaves through polishing cells of fresh rock and a metered stack. Inlets are held about 20 Pa below atmospheric pressure, so cover defects leak inward. Every batch receives three checks: metered CO2 in minus out, the rise in rock inorganic carbon (about 22 kg carbon per tonne of original rock), and dry tray mass gain (about 321 kg at closure, containing 176 kg CO2). Credit equals the lower 95% confidence bound of the gas or rock result, whichever is smaller, minus process emissions. The tray corroborates that breakthrough occurred and is never double-counted.

## Physics & Logical Feasibility
Mass closes: 510 t × 80 kg/t = 40.8 t CO2. Assuming about 100 kJ/mol, reaction heat averages roughly 9 kW per cell. Evaporation, warm gas and surface losses can carry this away with rock near 45 °C. The quench removes about 5–6 kW, mostly by condensing water that is returned to irrigation. Ideal fan work is about 13 W per cell. Allowing for ducts, pumps and inefficiency, electricity should stay below 15 kWh/t CO2 (estimate).

The critical assumption is at least 40% brucite conversion below 35 °C before passivation stops it. Harrison et al. identify nesquehonite-related passivation as a real concern. If hydromagnesite forms instead, half conversion raises resistance only about threefold. The tray need only remain closed until manual isolation; long-term storage depends on carbonate in the rock, not on the tray.

## Implementation Readiness & Key Constraints
All components exist: slag or tailings, brucite, liners, covers, blowers, water seals and gas meters. The integrated mechanism is untested.

- **Months 0–9, about $2M:** test trays at 0.04–10% CO2 and 15–50 °C. Proceed only if κ ≥ 39, closure takes under seven days, and trace gas does not close trays early.
- **Months 9–20, about $4M:** run six 100 m² cells, deliberately channelling two.
- **Months 20–42, about $12M:** operate two banks, storing roughly 4,000 t CO2/year.

The estimated $18M total is below the $50M ceiling. Permitting begins in month 0 at an already permitted slag yard or mine. Key dependencies are consistent feedstock, leachate control, brucite supply and enough space to rebuild cells. These development stages precede the 16-month deployment schedule used in Background.

## Utility & Purpose
Capture projects can be stranded when no permitted well is available nearby. This system provides a separate storage route using above-ground cells, near-atmospheric pressure and solid products. It suits DAC developers, biomass plants, steelworks, mines and regions without suitable saline formations. BECCS operators may also avoid concentrating and compressing CO2, because the cells accept diluted flue gas. The permitting workaround is structural: no fluid is injected underground, so there is no Class VI well to permit. The trust workaround is also structural: stored carbon can be weighed, cored and independently reanalysed instead of being inferred mainly from a subsurface plume model.

## Potential Applications & Impact
One 16-active-cell bank stores about 2,000 t CO2/year. A 100,000 t/year site needs about 50 banks, 8 hectares of active cells and 1.25 million tonnes of rock annually, plus waiting cells and handling space. First sites should be slag yards and mines where rock is already crushed. Higher-capacity feeds, including thermally activated silicates, could reduce rock movement and extend use beyond waste supplies.

The same dose-closing tray could sequence biogas-cleaning beds or other CO2 absorbers in places where analysers and powered valves are difficult to maintain. More broadly, it suggests designing reaction products as flow-control elements. In-situ storage is outside this embodiment; the design diversifies storage rather than replacing every geological option.

## Market/Adoption Feasibility (If Applicable)
Estimated storage cost is $55–90/t CO2. The central case is about $65: rock handling $38, reusable liner, cover and piping $12, tray $8, and measurement, water and power $7. Storage alone in a permitted saline reservoir is cheaper, at roughly $10–20/t (recalled), so the advantage is access and speed, not storage price. Direct flue-gas use could offset some of the difference by avoiding capture and compression. Extra crushing or long haulage could erase it. Adoption is most plausible where rock is on site and well access is delayed. Standard parts and open publication support local construction.

## Risk & Counterarguments
Trays may close early, crack, dry out or passivate before sealing. Mitigations are dose tuning, continuous dripping, rigid confinement and manual isolation. Coarse rock may absorb less than 80 kg/t, directly raising cost and land use. Slag can release alkaline water, chromium or vanadium, and ultramafic tailings may contain asbestos, so wet handling, lined pads and leachate treatment are required. Five-percent CO2 is hazardous, requiring alarms and restricted entry. Avoiding Class VI does not remove air, waste, water or mining permits, and regulators should confirm classification early. US 45Q eligibility must also be confirmed. Feedstock supply, not well permits, becomes the eventual limit at very large scale.

## Open Questions & Future Research Directions
The first question is whether nesquehonite grows into flow pores or mainly inside the brucite coating. X-ray tomography paired with permeability tests can answer this. Researchers should map closure against CO2 concentration, temperature, moisture and grain size, then publish a tray qualification curve. Bank trials should test whether water seals open singly despite uneven rock permeability. Other work includes recovering spent trays as feedstock, measuring carbonate stability under acidic rain, and qualifying low-emission brucite sources. An optional, higher-risk embodiment spreads fuse material across the entire cell base to close individual channels, but broad premature clogging could strand unreacted rock.

## Novelty Threshold Justification
**Medium Novelty**, as a cross-domain synthesis with a specific new control mechanism. The closest architecture found is [US20100221163A1](https://patents.google.com/patent/US20100221163A1/en), which switches parallel carbonation beds through valved conduits. [Harrison et al. (2015)](https://www.sciencedirect.com/science/article/abs/pii/S0016703714006280) provides the closest brucite chemistry. New relative to both is the combination of a cooled, confined outlet tray that closes at a chosen leaked-CO2 dose, constant-flow suction that shifts gas to surviving cells, and water seals that then admit fresh cells. The spent tray also corroborates cell-level breakthrough. Three searches found no direct match, but only excerpts were reviewed, so this is not a legal novelty opinion.

## References & Prior Art Checks
- [US20100221163A1](https://patents.google.com/patent/US20100221163A1/en), parallel carbonation beds.
- [US 12,643,086](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12643086), brucite-pellet bed.
- [US 9,266,061](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9266061), peridotite filter with gas recirculation.
- [US 6,364,938](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6364938), controller-switched sorbent beds.
- [Harrison et al. (2015)](https://www.sciencedirect.com/science/article/abs/pii/S0016703714006280), brucite passivation.
- [Hamilton et al. (2020)](https://hero.epa.gov/reference/7460211/), accelerated tailings carbonation.
- Recalled, not searched: Class VI timing and cost, 45Q, Carbfix, molar volumes, Kozeny–Carman.

**Prior art searched:**
1. "brucite carbonation nesquehonite volume expansion permeability reduction self-sealing plug CO2 breakthrough flow diversion packed bed mineral carbonation". Used: Harrison et al. (2015); US 12,643,086.
2. "patent heap or packed bed carbonation of mine tailings or slag with CO2 gas, multiple cells, breakthrough detection, redirect gas flow to fresh cell, passive valve self-closing". Used: US20100221163A1; US 9,266,061; Hamilton et al. (2020).
3. "passive end-of-life shutoff valve sorbent bed reactive swelling plug closes gas flow on breakthrough, magnesium hydroxide or MgO carbonation expansion, CO2-triggered self-closing flow diversion patent". Used: US 6,364,938; no direct match.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/carbonation-fuse-trays-that-swell-shut-to-reroute-co2-through-rock-cells-for-well-free-storage)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-carbonation-fuse-trays-that-swell-shut-to-reroute-co2-through-rock-cells-for-well-free-storage)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-carbonation-fuse-trays-that-swell-shut-to-reroute-co2-through-rock-cells-for-well-free-storage)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Carbonation-Fuse-Trays-That-Swell-Shut-to-Reroute-CO2-Through-Rock-Cells-for-Well-Free-Storage.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Carbonation-Fuse-Trays-That-Swell-Shut-to-Reroute-CO2-Through-Rock-Cel.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Carbonation-Fuse-Trays-That-Swell-Shut-to-Reroute-CO2-Through-Rock-C.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/4HqEc0ap0DTu0FCZHDSkFLMZGsIvkwlg50DNsoyjsz8)
- [View Implementation Guide on Arweave](https://arweave.net/XUHRzpdDHK9nCft2o88hNLnKELqDtU7XgnSVWcOAv_Q)

**Suggested Citation:**
> Unpatentable.org (2026). *Carbonation Fuse Trays That Swell Shut to Reroute CO2 Through Rock Cells for Well-Free Storage.* Defensive Publication Series.
> https://unpatentable.org/innovation/carbonation-fuse-trays-that-swell-shut-to-reroute-co2-through-rock-cells-for-well-free-storage

---

```json
{
  "domain": "Energy & Environmental Technologies",
  "subdomain": "Carbon Sequestration",
  "published": "2026-12-30",
  "arweave_main_tx": "4HqEc0ap0DTu0FCZHDSkFLMZGsIvkwlg50DNsoyjsz8",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "XUHRzpdDHK9nCft2o88hNLnKELqDtU7XgnSVWcOAv_Q",
  "value_unlocked": "$0.88B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
