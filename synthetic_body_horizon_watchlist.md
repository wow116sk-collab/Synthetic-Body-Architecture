# Synthetic Body — Horizon Watchlist

**Pitarn Rungsiyapornratana** · 3 July 2026 · V1.3 (updated 17 December 2026)
Companion tracker to `synthetic_body_design_V1.5`. May later merge into the Program Spine.

---

## Purpose

This file tracks external developments that could move the project's **biological bottlenecks**. It is deliberately kept **separate from the main document**.

**Fold-in rule (provenance gate):** an item enters the main document — as a new version, with proper attribution and the correct epistemic tag — **only when it becomes a verified deliverable** (a published result, a cleared device, a reproducible method), *not* when it is announced, promised, or hoped for. Items here carry **no** provenance weight until that gate is passed. This prevents news and optimism from contaminating the fact-spine.

Tags follow the document convention (`[ESTABLISHED]`, `[THEORETICAL]`, `[SPECULATIVE]`, etc.). A `[WATCHING]` marker here means "no deliverable yet; tracking only."

---

## Watchlist

| # | What we're watching | Why it matters (bottleneck) | Status (as of 2026-12-17) | Marker | Fold-in trigger |
|---|---|---|---|---|---|
| W1 | **Anthropic biology push — John Jumper (AlphaFold) → Anthropic** | AlphaFold-lineage protein design could accelerate **perfusate engineering** (neurotrophic / antioxidant / enzyme proteins) and the understanding of **proteinopathy** in neuronal aging | Announced June 2026 (Jumper's X post); Anthropic states biology is a priority (Amodei). Jumper "recharging"; no role or deliverable yet | `[SPECULATIVE]` `[WATCHING]` | A *published* tool/result that designs or predicts something usable for perfusate or anti-senescence → verify → fold into §7.1 / §16.6 with the right tag |
| W2 | **Long-term ex-vivo brain perfusion** beyond ~6 h (toward days/weeks/longer) | **Bottleneck #1 (acute)** — the single hard blocker; unlocks the whole project | Peer-reviewed ceiling still ~6 h (BrainEx, *Nature* 2019). **Moved, but not through the gate:** Bexorg (the same Yale group's company) reports ~**24 h** on >700 donated human brains, electrical activity suppressed with propofol — **no peer-reviewed paper yet**, a first one in preparation (*Science* news, May 2026). **ARPA-H** awarded up to **$28.3M** (ExOBrain, from 4 Sep 2026) to take 24 h to **14 days**. Currency folded into §2.1 as unpublished, flagged | `[WATCHING]` | A reproduced result extending the ceiling → update the ~6 h figure in §2.1, §7.1, §10.2 (R6: documents conform to the new number) |
| W3 | **Neuronal senescence reversal in consenting adults** — senolytics; *controlled* partial reprogramming (Yamanaka factors) that lowers neuronal age **without erasing identity** (e.g. Sinclair-lab-type work) | **Bottleneck #2 (chronic)** — the ethically-open route (adults choosing for themselves; not the rejected in-utero route, §9) | **Moved — partially folded into §16.6 (doc V1.3).** Identity-preserving neuronal rejuvenation shown *in aged mice* (Antón-Fernández et al. 2024, *Comm. Biology*); clinical translation beginning (YouthBio FDA feedback for first human brain trial 2025; Life Biosciences 2026). **First human data landed (2026):** Life Biosciences ER-100 — first patient dosed 9 Jun 2026; interim Phase 1 on 8 Oct 2026 (3 open-angle-glaucoma participants, lowest dose, tolerated to Day 56, visual-field improvement in 2 of 3, open-label, no control; NCT07290244). **Eye, not brain**, so the W3 trigger is *not* met; folded into §16.6 as currency. Personal-identity preservation across repeated cycles still unmeasured | `[ESTABLISHED]` (mouse) → `[THEORETICAL]` (human) | Animal gate met (folded V1.3). Remaining trigger: a *human* result showing neuronal-age reduction that preserves function and personal identity |
| W4 | **Durable human neural interface** — mesh / hydrogel electrode or non-penetrating array moving from temporary/animal to a multi-year human implant | **Blind spot 2** (de-risked, not solved) — electrode longevity | Neuralink N1 investigational (PRIME study, FDA IDE; Breakthrough Device Designations for speech + vision, 2025 — not cleared for general use); Paradromics "Connexus" FDA-approved long-term trial (implants early 2026); sheep >2.5 yr without signal loss. **Multi-year *human* durability still unproven — gate not passed**; currency folded into §7.3 (doc V1.3). First U.S. prescription implant ~2028–2030 | `[WATCHING]` | A multi-year durable human-implant result → update §7.2 |
| W5 | **Solid-state battery field-validation at scale** — the §2.6 switch trigger | Power subsystem (already de-risked; this is an upgrade, not a blocker) | Semi-solid now in production vehicles (NIO/WeLion); validated all-solid automotive cell (Stellantis–Factorial: 375 Wh/kg, 600+ cycles). Still short of the §2.6 switch trigger; large-scale all-solid >2030 per consensus. **V1.5 fact-fix:** the Stellantis–Factorial 375 Wh/kg cell is **FEST, quasi-solid**, not all-solid (Solstice is the all-solid line), and the ~6,000–8,000-cycle figure is a **manufacturer claim** (Pure Lithium New Energy, Beijing), not field validation — so the trigger remains **unmet on evidence class**, not merely on number. Donut Labs 100k-cycle claim still unverified | `[WATCHING]` | Field-validated cycle life confirmed → flip §2.6 primary from Li-ion to solid-state |
| W6 | **Bottom-up synthetic cells** — living-like cells assembled from defined non-living molecular components | *Adjacent capability, not a bottleneck* — relevant to the synthetic-biology / tissue-engineering trajectory, **not** to brain perfusion or neuron senescence | SpudCell (Adamala, U. Minnesota): grows, copies DNA, divides ~5 generations from ~150–200 molecules; **preprint, not peer-reviewed**; not yet classed a 'living organism'; minimal bacterium-scale (90 kbp genome) — astronomically far from a neural substrate (Jul 2026) | `[WATCHING]` | A *peer-reviewed* synthetic system relevant to **neural** tissue or brain-scale substrate — not minimal-cell milestones |

---

## Standing caveat (so hope stays calibrated)

Protein-structure prediction (AlphaFold lineage) **accelerates** the work biologists do; it does **not bypass** the tissue-level problems. Specifically, it does not by itself fix **microvascular degradation** (capillary deterioration — the real heart of the perfusion ceiling) or reverse **neuronal age**. A new tool is a faster route to a candidate, still requiring lab and clinical validation. Keep expectations on "accelerant," not "silver bullet."

## Rejected routes (do not re-add — see main doc §9)

- In-utero / pre-consent modification of a human to prepare for later brain transfer — **permanently rejected** (creates a person as an instrument without consent; also does not address bottleneck #2). The legitimate path to the same goal is W3 (consenting adults / tissue-level).
