---
layout: default
title: 'Prático: Interpretar o indicador de validação do PDB'
---

# Prática: Interpretar o cursor de validação do PDB

Nas secções anteriores, explorámos as várias métricas utilizadas para avaliar a qualidade das estruturas macromoleculares, como o R-free, o Clashscore e os valores atípicos de Ramachandran. O wwPDB fornece uma ferramenta visual poderosa, o Cursor de Validação, que condensa estas métricas complexas num resumo gráfico facilmente compreensível. Este cursor permite uma avaliação rápida da qualidade global de uma estrutura, comparando-a com um vasto conjunto de dados de todas as estruturas depositadas e, mais especificamente, com estruturas determinadas pelo mesmo método experimental e a resoluções semelhantes.

Uma estrutura “boa” mostrará tipicamente as suas métricas na região azul “Melhor”, indicando estereoquímica favorável e concordância com os dados experimentais. Por outro lado, as métricas na região vermelha “Pior” sinalizam potenciais problemas que merecem um exame mais atento.

Esta atividade prática irá guiá-lo através do processo de localização e interpretação do Cursor de Validação do PDB para uma entrada específica, permitindo-lhe praticar a avaliação de métricas de qualidade global num ambiente prático.

**Instruções**

1. Vá para o site do PDBe (<https://www.ebi.ac.uk/pdbe/>) e procure a entrada 3AM7.
2. Localize o resumo “Validação” (gráfico do cursor) na página principal da entrada. Se estiver a visitar as novas páginas de entrada, vá para o separador “Qualidade do modelo” para ver o cursor.
3. Identifique o valor “R-free” e o seu percentil (quadrado preto e cursor aberto). Está na região “Melhor” (azul) ou “Pior” (vermelha) em comparação com todas as estruturas de difração de raios X e estruturas de difração de raios X de resolução semelhante?
4. Repita isto para as métricas “Clashscore” e “valores atípicos de Ramachandran”.

Com base nestas três métricas, consideraria que esta estrutura tem uma qualidade global geralmente boa, média ou má?
