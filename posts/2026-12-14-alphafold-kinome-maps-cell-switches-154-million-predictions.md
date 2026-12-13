---
title: AlphaFold mapped the cell's parts. Now it's guessing who flips the switches — 154 million times
date: 2026-12-14
subtitle: AlphaFold Kinome ranks which kinase likely switches each protein on or off. The shortlist shrinks from 33 candidates to 12 — but researchers get the answers, not the model.
tags: AI news, AI research, Google, explainer, biotech
excerpt: Google DeepMind's AlphaFold Kinome, released 10 December with EMBL-EBI, adds more than 150 million kinase predictions across six species to the AlphaFold Database. It is a hypothesis machine with unusually honest confidence scores, not a finished wiring diagram.
disclosure: false
sources:
- [Google DeepMind](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)
- [EMBL](https://www.embl.org/news/science-technology/alphafold-database-to-integrate-kinase-data/)
- [TechTimes](https://www.techtimes.com/articles/332490/20261211/alphafold-kinome-debuts-median-kinase-shortlist-falls-33-12-weights-unreleased.htm)
- [HOL](https://hol.org/blog/alphafold-kinome)
---

AlphaFold's original trick was shape. Give it a protein sequence, get back the folded structure, skip months of lab work. But a structure is a still photograph, and a living cell is not a gallery of shapes. It is a switchboard, constantly flipping proteins on and off in response to hunger, stress, damaged DNA and instructions to grow or divide.

The flipping is mostly done by enzymes called kinases. A kinase attaches a small chemical phosphate tag to a specific site on a target protein, and that tag can activate it, deactivate it or send it somewhere else. When that signalling goes wrong, the consequences include cancer, immune disorders and neurodegeneration, as [EMBL notes](https://www.embl.org/news/science-technology/alphafold-database-to-integrate-kinase-data/).

Here is the embarrassing part. Scientists have catalogued hundreds of thousands of these phosphate sites, yet for more than 95% of them nobody knows which kinase does the flipping. We know where the switches are; we mostly do not know who operates them. Confirming one pairing definitively means a complex wet-lab assay, and the faster shortcut — testing kinases against short protein fragments called peptides — is still slow, expensive, and blind to how full-length proteins meet in three dimensions.

That gap is what AlphaFold Kinome, introduced by [Google DeepMind on 10 December](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/), is built to fill. Built on AlphaFold 3, it models the kinase, the full-length target protein and the chemical cofactors the reaction needs together in 3D, then ranks every candidate kinase for a given site. Modelling the whole pair matters because kinases can grip targets at distant docking points, far from the tagged site — exactly what a peptide fragment cannot reveal.

The headline number is a ranking, not an accuracy percentage. On held-out human sites, scored against all 372 active human serine and threonine kinases, the true kinase typically landed in the top 12. The peptide-screen baseline put it in the top 33. A biologist's shortlist of candidates to test shrinks by nearly two-thirds. That is not an answer; it is a much shorter queue of experiments.

Just as important is what the model does when unsure. Every site gets a trust score across five tiers, from Very Low to Very High. The top four tiers cover roughly 80% of catalogued human sites, and in the Very High tier the true kinase reaches a median rank of 5. At the bottom, the model effectively abstains, flagging rankings nobody should lean on. Low trust also lined up with noisy lab measurements, warning researchers off artefacts as well as weak predictions.

The strongest evidence is not the human benchmark. It is yeast. Kinome was trained only on human and mouse data, then asked about fission yeast, which diverged from mammals more than a billion years ago. With zero yeast training examples, it placed the true kinase at a median rank of 4 across all 109 active yeast kinases and recovered known signalling pathways from scratch. Then came a live-cell test: Sir Paul Nurse's laboratory at the Francis Crick Institute engineered yeast so an essential kinase, Ark1, could be switched off on demand. Within minutes, newly predicted Ark1 targets lost their phosphate tags, suggesting a broader role for Ark1 in cell division than the record showed.

That experiment deserves credit and a caveat. It is a genuine check in living cells, not another held-out table. But it covers one kinase in one organism, run by collaborators on the paper, and the wider benchmarks are DeepMind's own, from a preprint not yet peer reviewed. [TechTimes' read](https://www.techtimes.com/articles/332490/20261211/alphafold-kinome-debuts-median-kinase-shortlist-falls-33-12-weights-unreleased.htm) of the preprint notes the test set held 617 human sites, and that the preprint calls the predictions mainly a hypothesis generator. A high rank is a lead, not proof — kinase and target must also share a tissue, compartment and moment, which chemistry alone cannot tell you.

What researchers received on 10 December is data, not software. With EMBL-EBI, DeepMind released 154,683,151 precomputed predictions covering 548,045 sites and 1,303 kinases across humans, mice, fruit flies, nematode worms, budding yeast and fission yeast, free for non-commercial research in the AlphaFold Database. The weights and code were not released; the preprint says they will come with the final publication. As [HOL's sceptical summary](https://hol.org/blog/alphafold-kinome) notes, nobody outside DeepMind can run Kinome on a seventh species or their own variant yet, and commercial users face a non-commercial licence. The release also covers serine and threonine sites only — 98–99% of phosphorylation events in human cells, but the excluded tyrosine kinases include medically important targets.

None of that diminishes the direction of travel: from parts list to wiring diagram, from what proteins look like to how they regulate each other across a billion years of evolution. DeepMind frames it as a step towards a virtual cell — a long way off, with its uncertainty labelled on the way.

For the 95% of switches with no known operator, biologists now have a ranked, confidence-scored shortlist instead of a shrug, including for neglected kinases and organisms where screening reagents do not exist. Months of screening become days of targeted experiments, if the rankings hold up in other labs. The next milestone is not more predictions. It is independent validation, peer review, and whether the weights ship. A map you can only look at is useful. A map you can redraw is science.
