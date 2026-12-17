---
layout: default
title: 'Prático: Avaliar valores atípicos individuais'
---

# Prática: Avaliar valores atípicos individuais

Observe o seguinte resumo de valores atípicos para uma molécula de cistatina A no relatório de validação para a entrada PDB 3KSE. Vamos analisar os valores atípicos ao nível dos resíduos por baixo dos gráficos percentis.

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
 <img loading="lazy" decoding="async" src="http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-01-at-12.33.06.png" alt="Resumo de Valores Atípicos"
       width="800"
       height="700"
       style="display: block; margin-left: auto; margin-right: auto;">
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">Resumo de valores atípicos para cistatina A (entrada PDB 3KSE).</figcaption>

Existem 11 resíduos com valores atípicos geométricos (barras coloridas a amarelo) e um resíduo com um valor atípico de dados (RSRZ).

Vamos focar em V48 e D61, ambos com valores atípicos geométricos únicos. As imagens abaixo mostram a densidade eletrónica para V48 (esquerda) e D61 (direita).

WordPress Style Accordion

![Densidade Eletrónica V48](http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-01-at-12.47.05.png)

Densidade eletrónica para V48

![Densidade Eletrónica D61](http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-01-at-12.49.13.png)

Densidade eletrónica para D61

* Qual destes valores atípicos confiaria como sendo um valor atípico verdadeiro e qual esperaria que fosse uma modelação incorreta do aminoácido na estrutura?
* A informação no relatório de validação forneceu-lhe informações suficientes para determinar isto sem visualização direta do ajuste da estrutura ao mapa?
