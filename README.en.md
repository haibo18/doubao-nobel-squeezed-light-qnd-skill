# Squeezed Light and Quantum Nondemolition (QND) Interferometry: Caves-Braginsky-Kimble Noise Engineering for Precision Measurement

> **Date:** 2026-12-14 10:15 (Asia/Shanghai)
> **Field:** Physics
> **Status:** Open — formal statement, NOT proved
> **Repository:** haibo18/doubao-nobel-squeezed-light-qnd-skill

This repository is a **Nobel-track research survey archive** for a "candidate topic considered Nobel-worthy this year." It records public literature and technical history; it reports no original research and makes no prize prediction.

---

## 1. Background

The sensitivity of high-precision optical interferometers (such as the kilometre-scale laser interferometers that detect gravitational waves) is ultimately bounded by the quantum nature of light. When the arm-length difference is mapped to a phase change of the output light, two fundamental quantum-noise sources set the sensitivity ceiling: photon-counting (shot) noise from fluctuations in the output photon number, dominant at high frequency, and radiation-pressure noise from the light acting back on the test-mass mirrors, dominant at low frequency. In the 1970s the Soviet physicist Vladimir Braginsky introduced the Standard Quantum Limit (SQL) and the Quantum Nondemolition (QND) concept, pointing out that continuous measurement of a mechanical observable feeds the measurement back through a conjugate degree of freedom and contaminates the same observable; QND design aims to evade this back-action.

In 1980 Carlton M. Caves analyzed the quantum-mechanical radiation-pressure fluctuations in an interferometer (Phys. Rev. Lett. 45, 75-79, 1980); in 1981, in "Quantum-mechanical noise in an interferometer" (Phys. Rev. D 23, 1693, 1981), he proposed the key technique: the normally unused input port of the 50/50 beamsplitter, which receives vacuum in a standard interferometer, should instead be fed a squeezed state — a state whose quantum uncertainties in the two quadrature phases are unequal — so that shot noise in the measured phase/amplitude quadrature is reduced at the cost of shifting uncertainty into the other (radiation-pressure) quadrature. Squeezed states were first described theoretically by Stoler and E. Y. C. Lu in the early 1970s and developed further by Yuen (1976); at that time squeezed light had not yet been produced in the laboratory.

## 2. Open Question

The open question recorded here is:

> Can frequency-dependent squeezed-vacuum injection (using one or two carefully tuned Fabry-Perot filter cavities to rotate the squeeze angle so that shot noise is suppressed at high frequency and radiation-pressure noise at low frequency), combined with quantum-nondemolition readout, suppress both classes of quantum noise over a broad audio band and beat the Standard Quantum Limit, yielding an engineering-ready quantum-enhanced scheme for next-generation gravitational-wave detectors (Voyager, Cosmic Explorer, Einstein Telescope)?

In `Topic.lean`, `candidateStatement` is only a placeholder `True`; `sorry` marks an open goal and the proof is **NOT completed**.

## 3. Expected Contribution

- Organize the timeline and primary literature of squeezed-state theory (Stoler/Lu/Yuen), Caves's interferometer-noise analysis and injection scheme, Braginsky's SQL/QND framework, Unruh's frequency-dependent squeezing (1982), and Kimble's filter-cavity scheme (2002).
- Record the experimental realization: Slusher et al. produced squeezed light for the first time by four-wave mixing in 1985 (about 0.3 dB), and Kimble gave an early demonstration in 1986; GEO600 became in 2010 the first kilometre-scale detector to inject squeezed light (Abadie et al., Nature Physics 7, 962, 2011), followed by LIGO Hanford (2013), Virgo (2019), and LIGO O3 (2019); in 2023 LIGO announced beating the quantum limit.
- Provide traceable background for the quantum-metrology track, and distinguish this direction from the 2017 Nobel Prize in Physics awarded for the direct detection of gravitational waves (Weiss/Barish/Thorne) — squeezed-light injection is a later quantum-noise enhancement technique, not the same award object.

## 4. Limitations and Risks

- "Nobel-worthy" here is a topic-selection judgment based on public visibility and influence; it is not a prize prediction and reports no original research. Squeezed light / QND has not received the Nobel Prize in Physics; the evaluating committees work in secrecy and publish no nomination list, and this repository claims no verifiable formal nomination.
- The LIGO instrument itself (direct gravitational-wave detection, 2017) was already awarded; squeezed injection is regarded by some commentators as ancillary engineering, and whether the committee would separately honour quantum metrology is uncertain.
- Squeeze factors (dB), audio-band stability, optical loss and coherent control vary across detectors and eras; this repository records milestones only and makes no quantitative comparison claim.
- The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass, and `sorry` does not mean a proof has been completed.

## 5. References

- LIGO Lab / Caltech official news "LIGO Surpasses the Quantum Limit" (2023-10-23; Braginsky-Thorne-Caves 1970s theory, Kimble 1986 first demonstration, 2010 GEO600, 2019 LIGO injection): https://www.ligo.caltech.edu/MIT/news/ligo20231023
- Review "The Success Story of Squeezed Light" (arXiv:2307.08394; Stoler/Lu 1970s theory, Yuen, Slusher 1985 first measurement, audio-band engineering): http://arxiv.org/pdf/arXiv:2307.08394v1.pdf
- Nobel Lecture, Rev. Mod. Phys. 90, 040503 (Caves 1980/1981 noise analysis, Unruh 1982 frequency-dependent squeezing, Kimble 2002 filter-cavity QND scheme): https://journals.aps.org/rmp/abstract/10.1103/RevModPhys.90.040503
- GEO600 official squeezed-light page (first kilometre-scale detector to inject squeezed light in 2010, AEI source): https://www.geo600.org/86941/squeezing
- OSTI record for C. M. Caves, "Quantum-mechanical noise in an interferometer," Phys. Rev. D 23, 1693 (1981): https://www.osti.gov/biblio/6535594
- Carlton M. Caves official curriculum vitae (1980 PRL 45:75, 1981 PRD 23:1693, 2011 OSA Max Born Award, 2020 Micius Quantum Prize): https://cquic.unm.edu/people/carlton-caves/vita.pdf
- Nobel Prize in Physics laureate directory (to check awarded prizes and avoid duplication): https://www.nobelprize.org/prizes/physics/

## 6. Repository Structure

```
doubao-nobel-squeezed-light-qnd-skill/
├── README.md          # Chinese summary (this file's counterpart)
├── README.en.md       # English summary aligned section by section with the Chinese
├── Topic.lean        # Lean 4 open-problem stub (namespace NobelDaily, sorry unproved)
├── lakefile.toml     # Lean project config (lean_lib NobelDaily)
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # ignores /.lake, *.olean, *.ilean, lake-manifest.json, /.lakebuild
└── CHANGELOG.md      # 0.1.0 initial entry (bilingual)
```

## 7. License

The content of this repository is provided under the **Apache-2.0** license, for public-information compilation and Nobel-track research records only.

---

### Honesty Note

"Nobel-worthy" is a topic-selection judgment based on public visibility and influence; it is not a prize prediction and reports no original research. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed, and `sorry` does not mean a proof has been completed.
