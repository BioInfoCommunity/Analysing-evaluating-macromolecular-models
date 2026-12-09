---
layout: default
title: 'Method specific'
---

# Method specific

### Fit of model and data (X-ray and cryo-EM specific)

This section, primarily for X-ray and cryo-EM, details how well the atomic model fits the experimental electron density map. For X-ray, you’ll find details on RSRZ outliers, indicating residues with poor fit to density. For cryo-EM, it will include Q-score summaries, showing how well atoms are resolved and fit within the EM map.

### NMR specific

#### Chemical shifts validation

This section is unique to NMR reports. It provides details on Assignment Completeness (how many chemical shifts have been assigned) and lists Statistically Unusual Chemical Shifts, which can point to interesting structural features or potential errors in assignment.

#### Ensemble composition and analysis

This section provides details about the NMR ensemble, including the RMSD to mean structure/ensemble, which indicates the precision and conformational variability of the determined structure.

#### NMR restraints analysis

This crucial section for NMR structures details the experimental restraints. You’ll find:

* Conformationally restricting restraints. A summary of the types and numbers of distance and dihedral angle restraints used. It often includes the number of restraints per residue.
* Residual restraint violations. Tables and graphs summarising the number and magnitude of distance and dihedral angle violations across the ensemble of models. Pay close attention to consistently violated restraints (those violated in more than one model) and large violations, as these indicate inconsistencies with the experimental data.
* Distance/Dihedral-angle violation analysis. Remember that NMR structures are often represented by an ensemble of multiple models. Each of these models should ideally satisfy the experimental data. The report will tell you how many models in the ensemble violate a particular restraint. If a restraint is violated in all or a high percentage of the models within the ensemble, that’s a red flag. This could suggest a fundamental problem with the model in that region or a potential misinterpretation of the experimental data.

The number of restraint violations listed in a PDB entry can differ from what was obtained during structure calculation. This is because all violations are independently recalculated by the PDB during the deposition process, which may use different software or thresholds.

The results are reported and binned into small, medium, and large violation categories based on the magnitude of the violation values. In each bin, the average number of violations per model is calculated by dividing the total number of violations in each bin by the size of the ensemble. The maximum value of the violation in each bin is also reported.

![](https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2026/08/image-1.png)

Average number of distance violations per model (PDB ID: [7M5T](https://www.wwpdb.org/pdb?id=pdb_00007m5t)).

You’ll find tables summarising “Consistently violated” restraints in the “Summary of distance violations” and “Summary of dihedral-angle violations”.

The report also lists the “Most violated distance restraints” and “Most violated dihedral angle restraints”. If a critical region of the protein has many highly violated restraints, it indicates that the model is not well-supported by the experimental data in that area. This is particularly useful if this falls in the region that you are interested in.

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
  <img loading="lazy" decoding="async" src="https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-24-at-16.08.09.png"
       alt=""
       width="800"
       height="800"
       style="display: block; margin-left: auto; margin-right: auto;">
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;"> Restraint violation statistics for the NMR ensemble of PDB ID<a href="https://www.wwpdb.org/pdb?id=pdb_00009G1W " target="_blank" rel="noreferrer noopener">9G1W </a>. 
Top Table: Distance Restraint Violations. This table provides thedistance violation statistics for eachmodel in the ensemble. It reports the number of violations categorized by: intraresidual (IR), sequential (SQ), medium-range (MR), long-range (LR), and inter-chain (IC). Violations less than 0.1 Å arenot included in the statistics.
Bottom Table: Dihedral Angle Restraint Violations. This table provides the number of violations in diﬀerent dihedral-angle types (PHI and PSI angles) for each model, along with the mean, median, standard deviation, and the maximum violation value.
</figcaption>

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
  <img loading="lazy" decoding="async" src="http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-24-at-16.18.12.png"
       alt=""
       width="800"
       height="800"
       style="display: block; margin-left: auto; margin-right: auto;">
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">Bar graph distribution of distance (left) and dihedral angle restraints (right) from PDB ID <a href="https://www.wwpdb.org/pdb?id=pdb_00009G1W" target="_blank" rel="noreferrer noopener">9G1W</a>. Violated and consistently violated portions are shown in different hash patterns.</figcaption>