---
layout: default
title: 'Validador de intervalo'
---

# Deslizante de Validação

Na página principal de entrada para cada ID PDB, encontrará um resumo gráfico de “Validação”, frequentemente apresentado como um deslizante. Este resumo visual mostra rapidamente como as principais métricas globais da estrutura (por exemplo, R-free, clashscore e percentagens de outliers) se comparam com as de outras estruturas no PDB.

O quadrado preto reporta sobre como a entrada dada se posiciona relativamente a todas as estruturas no PDB. O deslizante branco ou aberto reporta sobre a comparação com estruturas derivadas usando a mesma técnica (estruturas de raios-X são comparadas com outras estruturas de raios-X resolvidas a uma resolução similar, enquanto estruturas de NMR e EM são classificadas relativamente a outras estruturas de NMR e EM no PDB, respetivamente).

Em geral, desejará que todos os deslizantes estejam posicionados o mais a direito possível nas áreas azuis, indicando qualidade “Melhor” (especialmente para estruturas recentemente determinadas, e particularmente os deslizantes específicos da resolução).

Embora o deslizante forneça um instantâneo e comparação úteis, este não fornece a informação detalhada necessária para uma avaliação completa.

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
  <img loading="lazy" decoding="async" src="http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/06/2xhh_multipercentile_validation.png"
       alt=""
       width="500"
       height="600"
       style="display: block; margin-left: auto; margin-right: auto;">
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">ID PDB:
  <a href="https://www.wwpdb.org/pdb?id=pdb_00002xhh" target="_blank" rel="noreferrer noopener">2xhh</a>. Este deslizante de validação representa um excelente exemplo de uma estrutura de cristal de raios-X de alta qualidade. Todas as métricas (R-free, Clashscore, outliers de Ramachandran, outliers de Cadeia Lateral e outliers de RSRZ) mostram os seus marcadores posicionados longe na região azul &#8220;Melhor&#8221;. Tanto o indicador preto (comparação com todas as estruturas de raios-X) como o branco (comparação com estruturas de raios-X de resolução similar) estão bem à direita, significando que esta estrutura tem um desempenho excecional em todos os critérios de validação chave relativamente a outras entradas no PDB.
</figcaption>

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
  <img loading="lazy" decoding="async" src="http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/06/3lnn_multipercentile_validation.png"
       alt=""
       width="500"
       height="600"
       style="display: block; margin-left: auto; margin-right: auto;">
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">ID PDB:
  <a href="https://www.wwpdb.org/pdb?id=pdb_00003lnn" target="_blank" rel="noreferrer noopener">3lnn</a>. Este deslizante de validação demonstra um exemplo de uma estrutura de cristalografia de raios X de baixa qualidade com problemas de validação significativos. O valor de R-free é notavelmente alto (0,337) e o Clashscore é muito alto, em 49. Crucialmente, os valores atípicos de Ramachandran estão em 10,3% e os valores atípicos de cadeia lateral em 17,7%. Todos os marcadores estão consideravelmente deslocados para a região vermelha “Pior”, indicando que esta estrutura tem um desempenho inferior em quase todas as métricas quando comparada com outras estruturas de raios X, mesmo aquelas com resolução semelhante. Esta estrutura deve ser interpretada com cautela e sujeita a uma reavaliação completa antes de ser utilizada para quaisquer conclusões científicas.
</figcaption>
