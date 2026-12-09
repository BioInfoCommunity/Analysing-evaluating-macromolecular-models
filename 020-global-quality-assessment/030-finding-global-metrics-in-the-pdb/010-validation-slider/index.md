---
layout: default
title: 'Validation slider'
---

# Validation slider

On the main entry page for each PDB ID, you will find a graphical “Validation” summary, often presented as a slider. This visual summary quickly shows you how the structure’s key global metrics (e.g. R-free, clashscore and outlier percentages) compare to those of other structures in the PDB.

The black square reports on how the given entry ranks relative to all structures in the PDB. The white or open slider reports on the comparison with structures derived using the same technique (X-ray structures are compared with other X-ray structures solved at a similar resolution, while NMR and EM structures are ranked relative to other NMR and EM structures in the PDB, respectively).

In general, you would want all sliders to lie far to the right in the blue areas, indicating “Better” quality (especially for recently determined structures, and particularly the resolution-specific sliders).

While the slider provides a useful snapshot and comparison, it does not provide the detailed information needed for a thorough assessment.

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
  <img loading="lazy" decoding="async" src="http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/06/2xhh_multipercentile_validation.png"
       alt=""
       width="500"
       height="600"
       style="display: block; margin-left: auto; margin-right: auto;">
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">PDB ID:
  <a href="https://www.wwpdb.org/pdb?id=pdb_00002xhh" target="_blank" rel="noreferrer noopener">2xhh</a>. This validation slider represents an excellent example of a high-quality X-ray crystal structure. All metrics (R-free, Clashscore, Ramachandran outliers, Sidechain outliers, and RSRZ outliers) show their markers positioned far into the blue &#8220;Better&#8221; region. Both the black (comparison to all X-ray structures) and white (comparison to X-ray structures of similar resolution) indicators are well to the right, signifying that this structure performs exceptionally well across all key validation criteria relative to other entries in the PDB.
</figcaption>

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
  <img loading="lazy" decoding="async" src="http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/06/3lnn_multipercentile_validation.png"
       alt=""
       width="500"
       height="600"
       style="display: block; margin-left: auto; margin-right: auto;">
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">PDB ID:
  <a href="https://www.wwpdb.org/pdb?id=pdb_00003lnn" target="_blank" rel="noreferrer noopener">3lnn</a>. This validation slider demonstrates an example of a low-quality X-ray crystal structure with significant validation issues. The R-free value is notably high (0.337), and the Clashscore is very high at 49. Crucially, the Ramachandran outliers are at 10.3% and Sidechain outliers at 17.7%. All markers are shifted considerably into the red &#8220;Worse&#8221; region, indicating that this structure performs poorly across nearly all metrics when compared to other X-ray structures, even those of similar resolution. This structure should be interpreted with caution and subjected to thorough re-evaluation before being used for any scientific conclusions.
</figcaption>