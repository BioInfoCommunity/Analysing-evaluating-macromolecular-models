---
layout: default
title: 'For cryo-EM models'
---

# For cryo-EM models

It’s important to note that sometimes models are only built for parts of a 3DEM map, especially if some regions are less well-resolved. A model fitted or built into a map can be scored on how well it matches the map density in several ways.

### Fourier Shell Correlation (FSC)

This is the primary and most objective way to estimate for single-particle and subtomogram averaging methods. It quantifies the correlation between two independently reconstructed half-maps (each reconstructed using half the data) at different levels of detail (spatial frequency). A higher correlation (closer to 1) at higher resolutions (i.e., smaller numbers in Ångströms, representing more detail) indicates a better quality and more reliable data.

The shape of the curve depends on the imposed symmetry, mask and whether or not the two 3D reconstructions used were processed from a common reference. An FSC curve typically starts high (near 1.0) at low spatial frequencies (low resolution, large features) and gradually drops towards zero at high spatial frequencies (high resolution, fine details). The point where the curve crosses a specific threshold (The community agreed value is 0.143, but 0.5 can be used for a more conservative estimate) is typically taken as the map’s resolution.

An idealised FSC curve tends to be thought to mimic the second half of a normal distribution. Sharp drops or jagged sections can suggest problems such as overfitting or artefacts introduced by masking.

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
  <img loading="lazy" decoding="async" src="http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/06/Screenshot-2025-06-30-at-15.45.09.png"
       alt=""
       width="500"
       height="600"
       style="display: block; margin-left: auto; margin-right: auto;">
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">Fourier Shell Correlation (FSC) curve for (PDB ID:
  <a href="https://www.wwpdb.org/pdb?id=pdb_00006vja" target="_blank" rel="noreferrer noopener">6vja</a>). The reported resolution (3.30 Å) is indicated by a black vertical line, corresponding to the spatial frequency where a specific threshold is crossed. Horizontal dashed lines represent common resolution cut-off criteria: the 0.143 gold standard (green) and a more conservative 0.5 threshold (red), in addition to the half-bit criterion (purple).</figcaption>

### Q-score

This is a very useful metric specifically designed for cryo-EM maps, providing a local (per-atom) measure of how well an individual atom or even a single amino acid residue is resolved within the 3DEM map. It primarily indicates the atomic resolvability of the map at that location. Q-scores can be calculated for protein and nucleic acid atoms, waters, ions, etc., using models fitted to or derived from cryo-EM maps.

If a model is misaligned or an atom is misplaced, it will cause the Q-score to be calculated in the wrong location, thus indicating a problem with the model building. A higher Q-score (closer to 1) indicates a higher confidence in the atomic resolvability in that specific region, whilst closer to 0 indicates low similarity. If the atom is not well resolved in the map, then a negative Q-score value may be reported. Therefore, Q-score values in the reports will typically range from -1 to +1.

![](http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/06/Screenshot-2025-06-30-at-14.46.03.png)

Q-score mapped onto a cryo-EM coordinate model from PDB ID: [6vja](https://www.wwpdb.org/pdb?id=pdb_00006vja). This image displays the structural model of the molecule viewed from different angles (X, Y, Z), with its residues colored according to their individual Q-score.

Users can also investigate the dataset by accessing the raw images stored at [EMPIAR](https://www.ebi.ac.uk/empiar/), the Electron Microscopy Public Image Archive.