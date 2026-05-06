# Alleviative Effects of Isoorientin on Alzheimer's Disease Progression via the Nt5c1a Pathway

> A high school research project investigating the therapeutic potential of bamboo leaf flavonoids in an APP/PS1 transgenic mouse model of Alzheimer's disease.

**Authors:** Zhang Jiashu, Shi Haokun, Zhao Shuhan
**Affiliation:** Shanghai Pinghe School (high school, 2023)
**Supervisor:** Prof. Li, Beijing Forestry University

---

## Background and Motivation

This project began as part of a much larger question I had been circling since middle school: **what is consciousness, and how does cognition emerge from biology?**

At the time, my approach was unapologetically reductionist. I reasoned — somewhat naively — that if I could trace a clear causal chain from molecules to cognition along a *cognitive degeneration pathway*, I might be able to invert it and learn something about how normal cognition is constructed in the first place. Alzheimer's disease was the natural entry point: it is one of the few conditions where cognitive decline maps (at least apparently) onto well-characterized molecular pathology — Aβ plaques, tau tangles, synaptic loss. If something as ineffable as memory could be eroded by something as concrete as a misfolded peptide, then surely the reverse direction — building cognition up from molecules — should be tractable too.

It wasn't. Working on this project taught me that real AD research is enormously messier than the textbook cascade suggests, that the molecular layer and the cognitive layer are separated by many levels of organization that don't reduce cleanly to one another, and that "borrowing" a degeneration pathway to reverse-engineer cognition is, in retrospect, a fairly absurd proposition. The pathology is real and important on its own terms, but it is not a shortcut to consciousness.

That realization is what eventually pushed me to **pivot toward neuroimaging and top-down models of human cognition** — fMRI, EEG, network-level dynamics, and ultimately brain-computer interfaces — where the unit of analysis matches the phenomenon I actually care about. So while the science in this paper stands on its own, for me personally it is also a marker of where my thinking shifted from molecular reductionism to a more systems-level view of the brain.

---

## What the Study Did

The work investigated whether **isoorientin**, the principal flavonoid in bamboo leaves, could alleviate AD-like pathology in an APP/PS1 double-transgenic mouse model, and aimed to identify a molecular target through unbiased proteomics.

**Pipeline:**

1. **Animal model.** APP/PS1 double-transgenic mice (AD model) and C57BL/6 controls, randomized into four groups: normal, normal + drug, AD, AD + drug. Eight weeks of intervention with nano-encapsulated isoorientin.
2. **Proteomics.** DIA/DDA mass spectrometry (Q-Exactive HF-X) on brain tissue, processed in Spectronaut and DIA-NN with the MaxLFQ algorithm.
3. **Bioinformatics.** GO classification, KEGG enrichment, subcellular localization, and PPI network analysis on differentially expressed proteins. **Nt5c1a** emerged as the candidate target.
4. **Active compound screening.** Four bamboo leaf flavonoids (orientin, homoorientin, vitexin, isovitexin) tested on primary neurons and microglia. Isoorientin was the most potent at 10 μM, with reduced Aβ adhesion on immunostaining.
5. **Nano-encapsulation.** Isoorientin loaded into oleanolic acid nanoparticles (UA-NPs), verified by HPLC. Effective concentrations dropped to 5 μM, with a modest increase in cytotoxicity at high doses.
6. **Validation.** Western blot and qPCR on Nt5c1a in all four groups. AD mice showed sharply reduced Nt5c1a; embedded isoorientin restored expression to roughly 2× (mRNA) and 3× (protein) of untreated AD levels, though still below normal controls.

The headline takeaway: nano-encapsulated isoorientin partially rescues a proteomics-identified target (Nt5c1a) that is downregulated in AD, suggesting a candidate therapeutic axis worth further investigation.

---

## My Contribution

I was a high school student throughout this project, and the work I personally did was a subset of the full pipeline:

- **Bioinformatics and target screening.** I worked through the DIA/DDA proteomics output, ran the GO / KEGG / PPI / subcellular localization analyses, and identified Nt5c1a as the candidate target from the differential expression results.
- **Western blot and qPCR validation.** I performed the protein- and mRNA-level validation of Nt5c1a expression at Beijing Forestry University, under the direct hands-on guidance of Prof. Li and her PhD student.

I did **not** carry out the animal model construction, the mass spectrometry acquisition, or the nano-encapsulation chemistry — those were done by collaborators with the appropriate training and equipment.

---

## What I Learned

Beyond the specific techniques (running a Western blot without ruining the membrane, designing qPCR primers, reading a volcano plot without lying to yourself about it), the more lasting lessons were methodological and epistemic:

- **Wet lab discipline is its own kind of rigor.** Pipetting, timing, replicates, controls — none of it is glamorous, and all of it determines whether your figures mean anything. I had a lot of respect for this before; I have considerably more now.
- **Bioinformatics is not a substitute for biology.** A target that pops out of an enrichment analysis is a hypothesis, not a finding. The WB/qPCR step was a useful reminder of how far an in silico signal can be from a biological one.
- **Reductionism has limits, and noticing those limits is itself progress.** As described above, this project is partly the reason I no longer believe you can reach cognition by walking up the molecular ladder. That belief change is, in some ways, the most valuable thing I took from the work.
- **High school students can do real research if someone is willing to make space for them.** This project would not have existed without that.

---

## Acknowledgements

I am deeply grateful to **Prof. Li** at Beijing Forestry University for opening her lab to a high school student and treating the work seriously rather than as an exercise. The opportunity to perform Western blots and qPCR in a real research environment, with real reagents and real consequences for sloppy technique, is not something most students at my stage get, and I do not take it for granted. Her PhD student spent a substantial amount of time guiding me through the validation experiments, and the patience required to do that on top of one's own dissertation is something I appreciate much more now than I did then.

I also thank my co-authors Shi Haokun and Zhao Shuhan for the collaboration, and the broader team that handled the animal work and nano-encapsulation chemistry that I was not qualified to perform myself.

---

## Data Availability

Most of the raw data are not in this repository:

- **Mass spectrometry raw files** (.raw) are retained on the servers of the proteomics service company that performed the acquisition and primary analysis.
- **Western blot scans, qPCR plates, HPLC chromatograms, and immunostaining images** are archived at the collaborating laboratory at Beijing Forestry University.
- **Animal experiment records** are held by the institution that hosted the in vivo work (ethics approval ZYZC202307007S).

This repository is intended as a record of the manuscript and the analytical workflow, not as a primary data archive. Researchers interested in the underlying data are welcome to contact me and I can attempt to help locate the relevant materials.

---

## Repository Contents

```
.
├── README.md           # This file
├── paper/              # Manuscript PDF
└── figures/            # Figures from the paper
```

---

## Citation

If you reference this work, please cite it as:

> Zhang J., Shi H., Zhao S. (2023). *The Alleviative Effects of Isoorientin on the Progression of Alzheimer's Disease through Regulating Nt5c1a-Related Pathway in a Murine Model.* Shanghai Pinghe School.
