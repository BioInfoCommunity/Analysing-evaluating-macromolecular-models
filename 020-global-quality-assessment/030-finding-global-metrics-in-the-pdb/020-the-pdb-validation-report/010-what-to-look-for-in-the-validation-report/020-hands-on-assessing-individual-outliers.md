---
layout: default
title: 'Hands-on: Assessing individual outliers'
---

# Hands-on: Assessing individual outliers

Look at the following summary of outliers for a molecule of cystatin A in the validation report for PDB entry 3KSE. Let’s look at the detailed residue-level outliers underneath the percentile plots.

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
 <img loading="lazy" decoding="async" src="http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-01-at-12.33.06.png" alt="Outliers Summary"
       width="800"
       height="700"
       style="display: block; margin-left: auto; margin-right: auto;">
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">Summary of outliers for cystatin A (PDB entry 3KSE).</figcaption>

There are 11 residues with geometric outliers (bars coloured yellow) and one residue with a data (RSRZ) outlier.

We will focus on V48 and D61, both of which have single geometric outliers. The images below show the electron density for V48 (left) and D61 (right).





WordPress Style Accordion



![Electron Density V48](http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-01-at-12.47.05.png)


Electron density for V48

![Electron Density D61](http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-01-at-12.49.13.png)


Electron density for D61

* Which of these outliers would you trust as being a true outlier and which would you expect is an incorrect modelling of the amino acid in the structure?
* Did the information in the validation report give you enough information to determine this without direct visualisation of the fit of the structure to the map?