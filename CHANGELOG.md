# Changelog

All notable changes to the Synthetic Body Architecture document.
Format: versions from V1.0 onward; the pre-1.0 development revisions (Rev 1–10) are preserved as history.

## [1.6] — 2026-12-27
Currency pass against **primary sources only** (ClinicalTrials.gov registry records and PubMed metadata, not press summaries). Core conclusion unchanged — the two biological bottlenecks (perfusion, neuron senescence) stand and the human ceiling is not lifted.
- **§16.6 added** — partial reprogramming targeted to **engram (memory-trace) neurons** restored learning and memory to healthy-young levels in aged and Alzheimer's-model mice, reversing senescence hallmarks and AD hyperexcitability (Berdugo-Vega, …, Sandi & Gräff, EPFL, *Neuron* 114(6):1102–1116.e7, 2026, doi:10.1016/j.neuron.2025.11.028). The route now aims at the exact population §9 #16 calls unreplaceable. Explicitly flagged: this restores a *capacity* in mice and does **not** measure whether one individual's stored content survives repeated cycles — personal identity stays `[SPECULATIVE]`.
- **§16.3(c) added** — measured dose anchor for residual HZE: **10 cGy** of simulated GCR already alters reward-guided decision-making in rats of both sexes, against a Mars-class cumulative estimate of **~1–1.2 Sv (~200 cGy)**, i.e. ~20× the dose that produced a measurable deficit (Britten et al., *Life Sci Space Res* 53:34–41, 2026, doi:10.1016/j.lssr.2026.03.008).
- **§2.1 corrected** — the Bexorg ~24 h human figure is tagged `[THEORETICAL]` (company-reported, not third-party verified) instead of `[ESTABLISHED]`, matching how §2.6 treats manufacturer claims; the ARPA-H award is dated to the company announcement (7 Oct 2026) and the unverified *ExOBrain* / 4 Sep 2026 detail is held at arm's length.
- **§7.3 rebuilt from the registries** — **Connexus®** is the device, **Connect-One** the study (NCT07357428, start 31 Mar 2026, **n=2 estimated**, first chronic implant company-announced 17 Jun 2026); Neuralink has entered a **pivotal** study (LINK, NCT07990801, ALS, n=20 est., start Nov 2026, primary completion Dec 2028) while remaining investigational; "no market authorization" is scoped to **chronically implanted** devices, since Precision's Layer 7 is cleared for ≤30-day use.
- **§10.1** heading dated late 2026 to match §10.2. Four appendix rows added or amended.
- Companion watchlist → V1.4: W1 retired the "no biology model announced" wording (Claude Conjectures shipped 17 Dec 2026 but touches neither bottleneck — gate not passed); W2, W4 updated; W6 flags our own unverified SpudCell figures for re-checking.

## [1.5] — 2026-12-17
A fact-fix pass (R7) against primary sources, in the spirit of Rev 10's R6 pass. **Core conclusion unchanged** — two biological bottlenecks (perfusion and neuron senescence) remain; the human ceiling is not lifted. Net effect: accuracy / honesty-tightening.
- **§11.1, §10.2 (safety, binding):** the "hours of ischemia margin" from accidental-hypothermia cases holds only **while circulation is maintained** — those patients had mechanical CPR and extracorporeal support throughout (Forti et al. 2019). With flow fully stopped, deep hypothermic circulatory arrest is safe for **30–40 min at most** (Gocoł et al. 2021; ~29 min predicted at 15 °C from cerebral Q₁₀ = 2.3, McCullough et al. 1999). At the protocol's own 18–26 °C the same Q₁₀ gives less: ~24 min at 18 °C, ~12 min at 26 °C. Perfusion must therefore be flowing **before** native circulation is cut.
- **§2.1 / §7.1 / §10.2 (currency):** beside the peer-reviewed ~6 h (BrainEx 2019), the document now records Bexorg's unpublished **~24 h** human-brain figure (>700 brains; propofol-suppressed, no consciousness claimed; *Science* news, May 2026) and the **ARPA-H** award (up to $28.3M, from 4 Sep 2026) to extend 24 h toward **14 days**. Watchlist W2 gate not yet passed (no peer-reviewed human paper).
- **§10.2:** removed the stale "stability number < 2 days" (a leftover from the pre-Rev-10 "~36 h" figure that contradicted the ~6 h in the same paragraph).
- **§16.6:** first **human** partial-reprogramming data folded in — Life Biosciences ER-100, first patient dosed 9 Jun 2026, interim Phase 1 on 8 Oct 2026 (3 open-angle-glaucoma participants, lowest dose, well tolerated to Day 56, visual-field improvement in 2 of 3, open-label, no control; NCT07290244). Eye, not brain — bottleneck #2 unchanged; the earlier "no human results yet" was out of date.
- **§4.3 fact-fix:** Kim et al. 2018 (*Science* 360:998) built an artificial afferent nerve driving a **hybrid reflex arc in an isolated insect-leg preparation** — it did **not** relay sensation to a brain.
- **§2.6 fact-fix + downgrade:** the Stellantis–Factorial 375 Wh/kg cell is Factorial's **FEST, quasi-solid-state**, not all-solid (its all-solid line is Solstice); the ~6,000–8,000-cycle figure is a **manufacturer claim** by Pure Lithium New Energy (Beijing), not third-party field validation — the same evidence class as the rejected Donut Labs claim — so it drops from `[ESTABLISHED]` to `[THEORETICAL]`.
- **§7.2 fact-fixes:** neural dust was demonstrated as a **mm-scale** (0.8 × 3 × 1 mm) mote on a rat's **peripheral** nerve and muscle (Seo et al., *Neuron* 91:529, 2016) — sub-100 µm cortical dispersal is a goal, not a result; Precision **Layer 7** has been in humans since **June 2023** (37 patients by April 2025; FDA 510(k) April 2025, ≤30 days), not "2025–2026".
- **§7.5 fact-fix:** adrenaline acts within seconds, but ACTH peaks ~15 min and the adrenal hormone ~30–60 min after a stressor starts (rodent data; Herman et al. 2016) — the two loops are now separated, which the hormone controller has to reflect.
- **§7.4 fact-fix:** at rest a person loses heat mainly by **radiation (~60%)**, with evaporation ~20%, convection ~15%, conduction ~3%; sweat leads only in heat or exercise.
- **§5.2 fact-fix:** brain inflow is **four** arteries (2 internal carotid + 2 vertebral), not "4 carotid + 2 vertebral".
- **§4.2 fact-fix:** the **respiratory** rhythm is generated in the brainstem (pre-Bötzinger complex; Smith et al., *Science* 254:726, 1991), not in the spinal cord — emulating breathing belongs to the artificial-brainstem problem, not the spinal CPG emulator.
- **§10.3 citation fix:** aldehyde-stabilized cryopreservation is Song & Fahy, *Cryobiology* 71(3):448–458, **2015** (doi:10.1016/j.cryobiol.2015.09.003), not 2016.
- **§2.1 cross-reference fix:** the hormone-loop pointer went to §2.6 (Power); it now points to §7.5.
- Filename carries the version (`synthetic_body_design_V1.5`). `CITATION.cff` brought up to date (it had stood at 1.2.2).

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
