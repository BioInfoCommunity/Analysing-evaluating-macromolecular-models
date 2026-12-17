---
layout: default
title: 'Resumo'
---

# Resumo

Modelos macromoleculares são hipóteses sobre arranjos atómicos e devem ser validados com base em dados experimentais e princípios químicos/físicos fundamentais.

A avaliação global da qualidade fornece uma visão geral da fiabilidade de um modelo. É um passo crucial antes de analisar regiões específicas.

Procure estas métricas globais chave, especialmente no PDB Validation Slider e no PDB Validation Report:

* **Resolução (raios-X, criomicroscopia eletrónica):** Indica o nível de detalhe. Valores de Ångström mais baixos significam maior resolução e, geralmente, posições atómicas mais precisas.
* **R-free (raios-X):** Uma medida chave de quão bem o modelo se ajusta a dados experimentais não observados, ajudando a detetar o sobreajuste. Valores mais baixos são melhores.
* **Clashscore:** Quantifica sobreposições atómicas fisicamente improváveis (átomos demasiado próximos). Valores mais baixos são melhores.
* **Outliers de Ramachandran:** Percentagem de resíduos da cadeia principal da proteína com ângulos desfavoráveis. Percentagens mais baixas são melhores e podem indicar potenciais erros.
* **Outliers de cadeias laterais:** Percentagem de resíduos com arranjos de cadeias laterais invulgares. Percentagens mais baixas são melhores.
* **Outliers RSRZ (raios-X) / Outliers de inclusão de resíduos (criomicroscopia eletrónica):** Percentagem de resíduos que não se ajustam bem ao mapa de densidade experimental. Percentagens mais baixas são melhores.
* **Q-score (criomicroscopia eletrónica de alta resolução):** Mede quão bem os átomos/resíduos são resolvidos no mapa de ME. Valores mais altos indicam um melhor ajuste e maior fiabilidade nessa área.
* **RSCC e RSR do ligando (com ligandos):** Avaliam quão bem um ligando se ajusta à densidade experimental no seu sítio de ligação. RSCC alto (próximo de 1,0) e RSR baixo (próximo de 0) indicam um bom ajuste. Se um ligando tiver um valor de RSCC inferior a 0,8 e/ou um valor de RSR superior a 0,4, é destacado no relatório de validação como um potencial problema. Isto indica que os dados experimentais podem não suportar totalmente o ligando modelado e a sua interpretação deve ser abordada com cautela.
* **Completude da atribuição (RMN):** Percentagem de deslocamentos químicos esperados que foram atribuídos. Percentagens mais altas são melhores.
* **Violações de restrição (RMN):** Número e magnitude das restrições de distância e ângulo diedro violadas pelo modelo. Números e magnitudes mais baixos são melhores, especialmente para restrições “consistentemente violadas”.

Utilize o PDB Validation Slider para uma comparação rápida destas métricas com outras estruturas. O PDB Validation Report (PDF) fornece um resumo detalhado na sua primeira página e resumos visuais cadeia a cadeia que destacam regiões com problemas geométricos ou de ajuste de densidade.

Não existe uma métrica global perfeita; as pontuações globais podem, por vezes, ocultar problemas em regiões específicas do modelo. Considere sempre a resolução, o método experimental e a questão biológica que está a tentar responder ao avaliar a qualidade. A publicação científica original pode fornecer um contexto valioso.
