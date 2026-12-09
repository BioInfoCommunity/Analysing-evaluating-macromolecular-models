---
layout: default
title: 'Global vs. Local assessment'
---

# Global vs. Local assessment

When evaluating the quality of a macromolecular model, it is important to consider both the overall structure and specific parts within it. This leads to two complementary types of assessment: **global** and **local**.

* **Global assessment** methods provide an overall measure of a macromolecular structure’s quality. They typically yield a single score or a set of scores that reflect the model’s general agreement with the underlying experimental data (e.g. R-free in X-ray crystallography) and how well it conforms to fundamental stereochemical and physical principles  (e.g. Ramachandran plot). This tells you if there are overall concerns, but not necessarily where the specific problems are.
* **Local assessment** focuses on specific parts of the model, such as individual amino acids, a ligand binding site, or a flexible loop. Local assessment often involves visually inspecting how the model fits the experimental data in that specific area and checking local geometry. It helps identify areas of high or low confidence that might not be apparent from looking only at global metrics. Local assessment allows you to pinpoint problematic areas that might need closer inspection or indicate functionally flexible regions.

<div style="width:700px; margin: 0 auto; text-align: center;">
<img loading="lazy" decoding="async" width="793" height="382" src="https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-25-at-13.30.54.png" alt="" class="wp-image-1675" srcset="https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-25-at-13.30.54.png 793w, https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-25-at-13.30.54-300x145.png 300w, https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-25-at-13.30.54-768x370.png 768w" sizes="auto, (max-width: 793px) 100vw, 793px" />
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">Global quality metrics and atomic clashes in PDB ID <a href="https://www.ebi.ac.uk/pdbe/entry/pdb/2ANR" target="_blank" rel="noreferrer noopener">2ANR</a>.
The left panel displays the global validation metrics, showing its percentile ranks for various quality indicators. The right panel visually highlights atomic clashes in red, indicating areas of steric hindrance within the structure. These views provide a quick overview of the model&#8217;s overall quality and pinpoint regions with potential issues.</figcaption>

Both global and local assessments are essential for a comprehensive evaluation of macromolecular structures. A model with good global scores might still have local issues in a region critical to your research. Conversely, a structure with some global “red flags” might still have a reliable core relevant to your work. Global assessment is your starting point to get a general sense of confidence before you examine specific regions in more detail.

---

It is crucial to remember that structural models are interpretations of experimental data. The process of building and refining models involves some degree of subjective decision-making. Also, structure models are made by different researchers using different tools at different times. Methods for sample preparation, data collection, and model building have all improved over the years. Some models are made by experienced researchers with plenty of time, whereas other models are made by young researchers under enormous time pressure.

Furthermore, no single, simple metric exists that can perfectly capture and reflect all parameters of an atomic model, its agreement with diverse experimental data, and its adherence to all chemical environment principles simultaneously. The definition of what constitutes a “bad” structure depends entirely on how you intend to use the model.