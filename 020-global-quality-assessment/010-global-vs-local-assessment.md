---
layout: default
title: 'Avaliação global vs. local'
---

# Avaliação Global vs. Local

Ao avaliar a qualidade de um modelo macromolecular, é importante considerar tanto a estrutura geral como partes específicas dentro dela. Isto leva a dois tipos complementares de avaliação: **global** e **local**.

* **Avaliação global** fornece uma medida geral da qualidade de uma estrutura macromolecular. Tipicamente, produz uma única pontuação ou um conjunto de pontuações que refletem o acordo geral do modelo com os dados experimentais subjacentes (por exemplo, R-free em cristalografia de raios-X) e o quão bem ele se conforma aos princípios estereoquímicos e físicos fundamentais (por exemplo, gráfico de Ramachandran). Isto informa se existem preocupações gerais, mas não necessariamente onde estão os problemas específicos.
* **Avaliação local** foca-se em partes específicas do modelo, como aminoácidos individuais, um sítio de ligação de um ligando ou um laço flexível. A avaliação local envolve frequentemente a inspeção visual de como o modelo se ajusta aos dados experimentais nessa área específica e a verificação da geometria local. Ajuda a identificar áreas de alta ou baixa confiança que podem não ser aparentes ao observar apenas as métricas globais. A avaliação local permite-lhe identificar áreas problemáticas que podem precisar de uma inspeção mais atenta ou indicar regiões funcionalmente flexíveis.

<div style="width:700px; margin: 0 auto; text-align: center;">
<img loading="lazy" decoding="async" width="793" height="382" src="https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-25-at-13.30.54.png" alt="" class="wp-image-1675" srcset="https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-25-at-13.30.54.png 793w, https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-25-at-13.30.54-300x145.png 300w, https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-25-at-13.30.54-768x370.png 768w" sizes="auto, (max-width: 793px) 100vw, 793px" />
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">Métricas de qualidade global e colisões atómicas no PDB ID <a href="https://www.ebi.ac.uk/pdbe/entry/pdb/2ANR" target="_blank" rel="noreferrer noopener">2ANR</a>.
O painel da esquerda apresenta as métricas de validação global, mostrando os seus percentis para vários indicadores de qualidade. O painel da direita destaca visualmente as colisões atómicas a vermelho, indicando áreas de impedimento estérico dentro da estrutura. Estas visualizações fornecem uma visão geral rápida da qualidade geral do modelo e identificam regiões com potenciais problemas.</figcaption>

Tanto a avaliação global como a local são essenciais para uma avaliação abrangente das estruturas macromoleculares. Um modelo com boas pontuações globais ainda pode ter problemas locais numa região crítica para a sua investigação. Inversamente, uma estrutura com algumas “bandeiras vermelhas” globais ainda pode ter um núcleo fiável relevante para o seu trabalho. A avaliação global é o seu ponto de partida para obter uma noção geral de confiança antes de examinar regiões específicas com mais detalhe.

---

É crucial lembrar que os modelos estruturais são interpretações de dados experimentais. O processo de construção e refinamento de modelos envolve algum grau de tomada de decisão subjetiva. Além disso, os modelos estruturais são criados por diferentes investigadores utilizando diferentes ferramentas em momentos diferentes. Os métodos de preparação da amostra, recolha de dados e construção do modelo melhoraram ao longo dos anos. Alguns modelos são feitos por investigadores experientes com bastante tempo, enquanto outros são feitos por investigadores mais jovens sob enorme pressão temporal.

Além disso, não existe uma única métrica simples que possa capturar e refletir perfeitamente todos os parâmetros de um modelo atómico, a sua concordância com diversos dados experimentais e a sua adesão a todos os princípios do ambiente químico simultaneamente. A definição do que constitui uma “má” estrutura depende inteiramente de como pretende utilizar o modelo.
