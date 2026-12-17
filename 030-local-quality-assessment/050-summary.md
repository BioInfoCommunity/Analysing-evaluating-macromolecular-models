---
layout: default
title: 'Resumo'
---

# Resumo

A avaliação local é crucial para avaliar a fiabilidade de regiões específicas numa estrutura (como locais de ligação ou alças), mesmo que as pontuações globais sejam boas. Diferentes questões de investigação requerem diferentes níveis de precisão local.

A inspeção visual num visualizador molecular (como [PyMOL](https://www.pymol.org/), [Chimera](https://www.cgl.ucsf.edu/chimera/download.html), [Moorhen](https://moorhen.org/), e [Coot](https://www2.mrc-lmb.cam.ac.uk/personal/pemsley/coot/) ) é essencial para a avaliação local.

**Para estruturas de raios-X e criomicroscopia eletrónica**, avalie visualmente o ajuste do modelo atómico aos dados experimentais:

* Preste atenção às áreas com densidade fraca ou ausente, pois os modelos nessas regiões são menos fiáveis.
* Identifique problemas de modelação local usando inspeção visual e informações detalhadas do Relatório de Validação do PDB:
  + Examine anomalias estereoquímicas específicas (Ramachandran, cadeia lateral, desvios de ligação/ângulo) assinaladas no relatório. A geometria invulgar é suportada pela densidade?
  + Localize e avalie o impacto de colisões atómicas, especialmente em regiões de interesse.
  + Compreenda que a ocupação e múltiplas conformações indicam flexibilidade ou presença parcial, afetando a certeza do modelo local. Uma ocupação mais baixa significa menos confiança nessa posição específica.

**Para estruturas com ligandos**, realize uma avaliação local cuidadosa:

* Verifique visualmente o ajuste do ligando à densidade.
* Consulte o relatório de validação para valores RSCC específicos do ligando.

Utilize as secções detalhadas e os gráficos de propriedades de resíduos no Relatório de Validação do PDB para identificar a localização e a natureza de problemas locais.

Considere **outros fatores** que influenciam a completude, a flexibilidade e a relevância de um modelo:

* Esteja ciente de partes não modeladas da cadeia proteica, especialmente se forem críticas para a sua investigação. As estruturas de RMN fornecem frequentemente conjuntos que capturam a flexibilidade em vez de simplesmente omitir regiões.
* Para proteínas grandes, as estruturas podem ser determinadas a partir de fragmentos individuais. Pode precisar de consultar dados de sequência e relatórios de biologia molecular para compreender a molécula funcional completa.
* Compreenda que as estruturas de raios-X frequentemente não têm átomos de hidrogénio explícitos, o que pode levar à ambiguidade em certas cadeias laterais (por exemplo, asparaginas, glutaminas). As estruturas de RMN incluem tipicamente todos os átomos de hidrogénio.
* Certifique-se de que a estrutura representa o estado biológico relevante para o seu estudo (por exemplo, ligado vs. não ligado, ativo vs. inativo).

Finalmente, ao escolher uma estrutura, considere a sua relevância para a sua questão de investigação específica, a técnica experimental, a resolução e a presença de quaisquer moléculas ou interações ligadas.
