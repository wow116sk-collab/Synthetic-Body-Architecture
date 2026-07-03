# Changelog

All notable changes to the Synthetic Body Architecture document.
Format: versions from V1.0 onward; the pre-1.0 development revisions (Rev 1–10) are preserved as history.

## [1.4] — 2026-07-03
Adds a scope clarification and a watchlist item; rolls up V1.3. Core conclusion unchanged (two biological bottlenecks — perfusion and neuron senescence — remain; the human ceiling is not lifted).
- **§16.1 two-fork scope clarification** `[USER'S OWN]`: Fork 1 (retain the original biological brain — this track; continuity preserved because the original process never stops) vs Fork 2 (transfer mind-data into a new substrate — a separate CoE track; yields a *copy*, manufactured continuity, not transported continuity). Death-first + single-copy verification removes the rival claimant, not the causal gap (cf. §9 #16).
- **Watchlist W6** — bottom-up synthetic cells (SpudCell, Adamala / UMN, July 2026 preprint). Adjacent capability; does not touch either bottleneck; watch, not fold.
- Detailed mind-transfer analysis (physics walls on residue-reading; record-during-life vs residue-read; Parfit / Olson identity question) captured in a separate CoE session log, not folded into this document.

## [1.3] — 2026-06-30
Folds in research that moved since V1.2.2. Core conclusion unchanged (two biological bottlenecks — long-term perfusion and neuron senescence — remain; the human lifespan ceiling is not lifted).
- **§16.6 (substantive):** added partial epigenetic reprogramming (cyclic Yamanaka factors) as the active route attacking neuron senescence — neuron-restricted, identity-preserving evidence in aged mice (Antón-Fernández, Ávila & Hernández et al. 2024, *Communications Biology*; foundational work Ocampo et al. 2016) and beginning clinical translation (YouthBio FDA feedback 2025; Life Biosciences ophthalmology to clinic 2026). Softened the earlier "outside any current paradigm" framing. Calibrated as mouse + early-clinical only — does **not** lift the human ceiling; added the cell-identity vs personal-identity distinction.
- **§7.3 (currency, no change to conclusions):** updated clinical BCI — Paradromics "Connexus" FDA-approved long-term trial; Neuralink N1 investigational status (PRIME study under FDA IDE; Breakthrough Device Designations for speech and vision, 2025). R6 fact-fix: corrected the device name from "Connect-One" to "Connexus". Flagged that multi-year *human* electrode durability is still unproven (sheep >2.5 yr; first U.S. prescription ~2028–2030).
- **§2.6 (currency, no change to conclusions):** updated solid-state-battery status — semi-solid packs now in production vehicles (NIO/WeLion); validated all-solid automotive cell (Stellantis–Factorial: 375 Wh/kg, 600+ cycles). Still short of the adoption trigger; battery was never a bottleneck.
- Appendix: four provenance rows added (partial reprogramming; clinical translation; Neuralink investigational status; solid-state validation).
- **§2.4 / §10.1 thermal scope:** separated the two thermal budgets — perfusion loop sustains + heat-clears the brain only (~20 W, blood-analog fluid path); body-frame actuator/compute heat (hundreds of W) rejected separately. Resolves the 100 W-spec vs whole-system-load mismatch.

## [1.2.2] — 2026-06-24
Cosmetic only — no content change.
- Removed a stale "(new, Rev 9)" marker from the §16.9 header.
- Note: `v1.2.1` was a release-only re-tag (identical content to V1.2) created to register the Zenodo DOI.

## [1.2] — 2026-06-24
- §16.1: added an explicit scope boundary — the project aims to *extend* healthy lifespan and capability enough for space exploration and to reduce physical limitations, **not** to achieve individual immortality (which would require defeating senescence, §16.6, and cannot come from substrate-copy/uploading — a closed route, §9 #16).

## [1.1] — 2026-06-24
Folds in mid-2026 fact updates. Core conclusion unchanged (long-term perfusion remains the binding constraint).
- §7.2: added hydrogel electrodes (Li et al., *Advanced Materials* 2026) and non-penetrating subdural thin-film arrays (Precision Neuroscience "Layer 7", FDA-cleared temporary) as real 2026 de-risking routes for the electrode foreign-body problem, with the honest caveat that these reduce but do not eliminate it.
- §7.3: added functional-ultrasound BCI (fUS) as a new non-penetrating reading modality, and Paradromics "Connect-One" / CorTec Brain Interchange as speech-restoration / closed-loop BCI milestones.
- §16.8 and the provenance appendix updated accordingly.
- Author and date now shown on the document.

## [1.0] — 2026-06-24
First consolidated, versioned public release. Consolidates development revisions Rev 1–10.
The filename now carries the version (`synthetic_body_design_V1.0`).

---

## Development history (pre-1.0)

### Rev 10
- Fact-fix (R6): corrected the BrainEx perfusion ceiling from "~36 h" to the primary-source figure (Vrselja & Sestan, *Nature* 2019: restoration up to 4 h post-mortem, ~6 h perfusion) at every occurrence; 37 °C set-point unchanged.
- Added the "Adopted paths — what was chosen and why" table to §9, alongside the existing rejected-options table.

### Rev 9
- Added §16.9 Expanded Sensorium (optional upgrade): broad-spectrum sensors via sensory substitution (Bach-y-Rita; Eagleman), with a physics firewall (known-spectrum signals only; no hidden new wave channel).

### Rev 8
- Radiation correction (§16.3): secondary-particle showers mean thick shielding can raise dose (hydrogen-rich material needed); compute must be rad-hardened independently; residual HZE risk does not vanish.
- Lifespan-ceiling correction (§16.6, §10.2): perfusion fixes acute ischemic death, not chronic neuron senescence — two biological bottlenecks, not one.
- Minor engineering caveats (compressor COP, bandwidth order-of-magnitude, R744 transcritical pressure).

### Rev 7
- Defined project scope (§16): a human brain in an actively used synthetic body for space exploration / lifespan extension.
- Added closed-loop adaptive perfusion, inline immune filtration, the Phase 1→3 roadmap, space advantages, localized radiation shielding, and the limits of nano tissue replacement.

### Rev 1–6
- Built the three-architecture comparison (A/B/C); shared subsystems (perfusion, biometal frame, neural interface, active cooling, maintenance, power).
- Added the transfer protocol (§11), modular neural port (§12), dual thermal mode (§13), double containment + buffer (§14), maintenance architecture (§15).
- Established the epistemic tag system, the design decision log, and the concept provenance appendix.
