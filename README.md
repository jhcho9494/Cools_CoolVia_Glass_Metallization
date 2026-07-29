# CoolVia™ — Continuous Sidewall Seed and Radial High-Speed Filling Platform for TGV

> **Filling a via with copper and securing reliability are different events.**  
> **CoolVia first creates a continuous glass–metal interface, then turns the entire via wall into a cathode and changes the direction of copper growth itself.**

[한국어](README_KR.md) | [中文](README_ZH.md)

## 1. Core definition

CoolVia is a two-stage integrated platform for through-glass vias (TGVs).

1. **Continuous metallization interface**  
   Polyethyleneimine (PEI) and ethoxylated polyethyleneimine (PEIE) eliminate discontinuities among glass, metal-oxide anchor regions, catalytic nuclei, and electroless copper.
2. **Sidewall-powered radial filling**  
   A continuous seed spanning the top surface, sidewall, and bottom surface is powered from the substrate surface, placing the entire via wall at cathodic potential and growing copper radially toward the center axis.

This is neither a simple adhesion primer nor an additive optimization for conventional bottom-up plating. It removes the physical assumption that forced the industry to use bottom-up filling: **electrical discontinuity of the seed in the middle of a high-aspect-ratio via.**

## 2. Why the industry adopted bottom-up filling

Because glass is insulating, electroplating requires a continuous conductive seed on the via wall. Physical vapor deposition (PVD), reduced metal-oxide seeds, and conventional Sn–Pd electroless activation tend to lose continuity in the middle of high-aspect-ratio vias.

When the sidewall seed is open-circuited, current applied from the substrate surface reaches only the regions near the via openings. Plating then closes the upper and lower entrances first and traps a sealed cavity in the center. This is not primarily an additive problem; it is an **electrical-disconnection problem**.

The industry therefore placed a Cu foil or conductive carrier on the lower surface and grew copper axially from one bottom feeding plane.

> **Bottom-up filling was not selected because it is intrinsically optimal. It was the remaining path under the assumption that the full sidewall could not be electrically powered.**

## 3. The two technology layers

```mermaid
flowchart LR
    G[OH-rich glass via wall] --> P[PEI / PEIE amine-rich interface]
    P --> A[Metal-oxide anchor regions]
    P --> N[Uniform catalyst / metal-ion capture]
    A --> S[Continuous electroless Cu seed]
    N --> S
    S --> C[Full-length sidewall cathode]
    C --> R[Radial Cu growth toward center axis]
```

### 3.1 Continuous interface layer

- Metal-oxide anchors provide an inorganic load-transfer path with a coefficient of thermal expansion close to that of glass.
- Primary, secondary, and tertiary amines in PEI form multipoint adsorption on glass and oxide surfaces and coordinate Pd or Cu ions.
- Ethoxylated chains in PEIE improve aqueous wetting and coating uniformity inside high-aspect-ratio vias.
- Continuous electroless Cu connects isolated anchor islands into one metallic body and blocks wet chemistry from attacking exposed anchor edges.

### 3.2 Radial filling layer

Once the seed is continuous from top surface to sidewall to bottom surface, surface feeding makes the full sidewall behave as an approximately equipotential cathode. Instead of growing copper through the full substrate thickness from one bottom plane, the process only needs to grow copper by the via radius from the entire circumference.

## 4. Structural conversion of the growth distance

Geometric comparison for a 1.0 mm-thick glass substrate with a 60 μm-diameter via:

| Item | Conventional bottom-up | CoolVia radial filling | Basis |
|---|---:|---:|---|
| Growth direction | One axial direction | Radially from full circumference | Geometry |
| Required growth distance | 1,000 μm | 30 μm | Geometry |
| Growth-distance ratio | 33.3 | 1 | Geometry |
| Initial growth area | 2,827 μm² | 188,500 μm² | Geometry |
| Fill volume | 2.83 × 10⁶ μm³ | 2.83 × 10⁶ μm³ | Same volume |
| Lower feeding electrode | Required | Not required for pure radial mode | Architecture |

**The 33.3× difference is a geometric result, not measured process data.** Actual cycle time depends on current density, additives, flow conditions, and suppression of preferential growth near the openings.

## 5. Product configurations

### CoolVia-R — Pure radial complete filling

A continuous sidewall seed is powered from the substrate surface and copper grows simultaneously along the full via length.

- No lower feeding electrode
- Growth distance changes from substrate thickness to via radius
- Simplified process and maximum productivity potential
- Intended for general interposers, antenna-in-package, and radio-frequency substrates

### CoolVia-RB — Radial prefill plus bottom-up finishing

Radial plating fills most of the via volume first. The remaining center channel is then converted into a blind microchannel and closed by selective axial growth from the bottom.

For a 60 μm-diameter, 1.0 mm-thick via with a residual channel diameter of 3–5 μm, the copper volume assigned to the bottom-up finishing step is approximately **1/400 to 1/140** of full-cross-section bottom-up filling.

- Preserves the productivity advantage of radial prefill
- Removes center seam and fine voids
- Intended for power modules, automotive use, and high-current-density interposers

### Compatibility routes for existing lines

| Route | Insertion point | Function |
|---|---|---|
| **CoolVia S** | Before Ti/TiN sputter | Improves initial nucleation and lowers the continuous-film threshold |
| **CoolVia W** | Wet anchor + PEI/PEIE + electroless Cu | Creates a continuous sidewall seed independent of directional PVD coverage |
| **CoolVia F** | Continuous seed + lower Cu feeding plane | Compatibility route for existing bottom-up lines |
| **CoolVia R/RB** | After continuous sidewall seed formation | Pure radial filling or radial–bottom-up hybrid filling |

## 6. Conditions required for radial filling

Radial filling requires more than the mere presence of a seed layer.

1. **Electrical continuity from top to bottom:** zero open circuits through the middle of the via.
2. **Controlled potential drop:** target potential difference between the opening and the center below 5% of the Cu deposition overpotential.
3. **Suppression of opening growth:** target opening-to-center growth-rate ratio of 1.2 or less.
4. **Spatial additive control:** competition among polyethylene glycol (PEG)–chloride suppressor complexes and 3-mercapto-1-propanesulfonate (MPS) or bis(3-sulfopropyl) disulfide (SPS) accelerators.
5. **Seam management:** CoolVia-R for general applications and CoolVia-RB where center-seam elimination is required.

## 7. Why interface reliability must be solved at the same time

A via may appear completely filled in a cross-section or X-ray computed-tomography image while connected unbonded channels remain along the glass wall. Under thermal cycling or reflow, these discontinuities act as free edges for delamination initiation.

**The key variable is not average adhesion strength. It is the maximum connected unbonded length along the via wall.**

| Metric | Conventional discontinuous interface | CoolVia target / model prediction |
|---|---:|---:|
| Maximum connected unbonded length | 200–400 μm | 2–10 μm |
| −55 to +125 °C, 1,000 cycles | Resistance drift and intermittent opens possible | ΔR within ±3%, zero intermittent opens target |
| 90° peel at low roughness | 0.2–0.4 kgf/cm | 0.7–1.1 kgf/cm target |
| MSL3 / 260 °C ×3 reflow | Connected delamination path possible | Zero delamination target |
| Via-resistance coefficient of variation | 8–20% | 3–5% target |
| Via-wall roughness | Often increased for mechanical anchoring | Ra ≤ 30 nm target |

These reliability values are engineering targets and physics-model predictions to be verified by customer-specific design of experiments and qualification testing.

## 8. Representative process flow

```mermaid
flowchart LR
    A[Clean and hydroxylate] --> B[Self-limited PEI / PEIE adsorption]
    B --> C[Catalyst or metal-oxide anchor]
    C --> D[Continuous electroless Cu seed]
    D --> E[Top-to-bottom continuity test]
    E --> F[Radial sidewall electroplating]
    F --> G{Reliability class}
    G -->|General| H[CoolVia-R complete fill]
    G -->|High reliability| I[Convert residual channel to blind geometry]
    I --> J[CoolVia-RB selective bottom growth]
    H --> K[CMP planarization]
    J --> K
```

Representative starting conditions:

| Process | Representative starting condition |
|---|---|
| PEI/PEIE treatment | 0.02–0.10 wt% total active content; initial PEI:PEIE ratio 70:30 |
| Adsorbed layer | 1–3 nm target |
| Electroless Cu seed | Approximately 0.2–0.8 μm, controlled for continuity and sheet resistance |
| Via-wall roughness | Ra ≤ 30 nm target |
| Radial plating | Acid copper bath with three-component additive system; direct, pulse, or pulse-reverse current |
| Complete-fill time | Design target of 60 minutes or less |
| Surface overburden | Design target of 5 μm or less |

## 9. Verification priorities

| Priority | Verification item | Primary criterion |
|---:|---|---|
| 1 | Four-terminal top-to-bottom continuity | Zero opens across 300 vias |
| 2 | FIB-SEM seed cross-section | Opening-to-center thickness ratio target ≥ 0.8 |
| 3 | Radial growth uniformity | Opening-to-center growth-rate ratio target ≤ 1.2 |
| 4 | Complete-fill time | Target ≤ 60 minutes with matched bottom-up control |
| 5 | X-ray CT and cross-section | Voids below detection limit; controlled center seam |
| 6 | Interface reliability | Thermal cycling, peel, reflow, and high-temperature humidity |

Publicly stated values are identified as geometric calculations, ranges from public literature, design targets, or process-model predictions. Measured values will replace targets after prototype validation.

## 10. Strategic meaning

CoolVia is not a technology for making conventional bottom-up filling slightly faster.

> **It secures reliability through a continuous interface and converts the full via wall into an electrode, changing the rate-limiting copper-growth distance from substrate thickness to via radius.**

Applications include:

- glass-core substrates
- through-glass interposers
- high-bandwidth-memory packaging
- chiplet and co-packaged-optics substrates
- antenna-in-package and radio-frequency substrates
- high-reliability power and automotive interposers
- microelectromechanical-system glass feedthroughs

## Intellectual property and transaction options

The continuous metallization interface, sidewall powering, pure radial filling, and radial–bottom-up hybrid filling architectures are protected by pending patent applications and proprietary process know-how of Cools Inc.

Cools is open to structured discussions with qualified strategic partners, including:

- exclusive or non-exclusive patent licensing
- field-of-use or territory-limited rights
- transfer of formulations, processes, equipment interfaces, and architecture
- joint development, prototyping, customer qualification, and commercialization
- strategic investment in or transfer of the relevant technology business
- assignment of relevant patents and patent applications where commercially appropriate

**Negotiations are not limited to a licence. The relevant patent portfolio itself may be included in an appropriate transaction.**

---

**Cools Co., Ltd.**  
Process Chemistry for Advanced Metallization  
Technology: CoolVia™ / CoolSeed™ / CoolSputter™

## Contact

**Dr. Jinhyun Cho — Founder & CEO, Cools Inc.**  
Email: [jhcho@cools.co.kr](mailto:jhcho@cools.co.kr)

For technical review, patent licensing, patent-inclusive transactions, technology transfer, investment, customer evaluation, or joint development, please contact Cools Inc.

## Notice

Publication of this repository grants no express or implied licence. All related patent rights, pending application rights, technical materials, formulations, process know-how, and commercial rights are reserved by Cools Inc.

© 2026 Cools Inc. All rights reserved.