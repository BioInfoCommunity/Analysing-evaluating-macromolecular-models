---
layout: default
title: 'O que procurar no relatório de validação'
---

# O que procurar no relatório de validação

Cada relatório de validação é adaptado ao método experimental utilizado (raios-X, criomicroscopia eletrónica ou RMN), mas inclui geralmente as seguintes secções:

### Qualidade geral à primeira vista

Esta secção fornece um “resumo executivo” conciso de indicadores-chave de qualidade globais, semelhante ao “Slider de Validação” discutido anteriormente. Apresenta uma visão gráfica geral de métricas importantes (como R-free, Clashscore, outliers de Ramachandran, outliers de cadeia lateral e outliers de RSRZ para raios-X, ou os seus equivalentes para criomicroscopia eletrónica/RMN), comparando a estrutura atual com todas as outras entradas no PDB e com aquelas determinadas pela mesma técnica ou a uma resolução semelhante. Esta é a sua primeira verificação rápida para problemas gerais graves.

### Composição da entrada

Esta secção resume as moléculas únicas na entrada (proteínas, ácidos nucleicos, ligandos, água) e como são modeladas, incluindo o número de átomos, resíduos e quaisquer problemas como ocupação zero ou conformações alternativas (que serão discutidas na Secção 3). Para relatórios de raios-X, também indica o número de átomos modelados com ocupação zero e resíduos com conformações alternativas. Para RMN, detalha o número de moléculas e instâncias únicas e se alguma cadeia é modelada com um conjunto reduzido de átomos (“Trace”).

### Gráficos de propriedades dos resíduos

Estes gráficos fornecem um resumo gráfico centrado na sequência de informações de qualidade a nível de cada resíduo para todas as cadeias poliméricas (proteína, ADN, ARN). São cruciais para identificar rapidamente regiões problemáticas na sequência linear. O primeiro gráfico para uma cadeia resume as proporções das várias classes de outliers apresentadas no segundo gráfico. O segundo gráfico mostra a vista da sequência anotada com problemas de geometria e inclusão.

E estes são codificados por cores (como se vê abaixo):

* Verde: Resíduos sem outliers de qualidade geométrica.
* Amarelo, laranja, vermelho: Indicam resíduos com 1, 2 ou 3 tipos de outliers de critérios de qualidade geométrica, respetivamente (por exemplo, comprimentos de ligação invulgares, contactos demasiado próximos).
* Ponto vermelho (raios-X) / Diamante vermelho (criomicroscopia eletrónica): Marca os resíduos com um ajuste pobre à densidade eletrónica experimental (outlier de RSRZ para raios-X, ou baixa inclusão de todos os átomos para criomicroscopia eletrónica).
* Segmento ciano (RMN): Indica os resíduos classificados como “mal definidos” dentro do conjunto de RMN (por exemplo, regiões altamente flexíveis que não adotam uma única conformação bem definida).
* Segmento cinzento: Representa os resíduos presentes na amostra, mas não modelados na estrutura final.

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
  <img loading="lazy" decoding="async" src="http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-01-at-12.00.07.png" alt=""
       width="800"
       height="700"
       style="display: block; margin-left: auto; margin-right: auto;">
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">Exemplo de gráfico de propriedades de resíduos para uma estrutura de criomicroscopia eletrónica (PDB ID: <a href="https://www.wwpdb.org/pdb?id=pdb_00006VJA" target="_blank" rel="noreferrer noopener">6VJA</a>, Cadeia C). Os segmentos coloridos (verde, amarelo, laranja, vermelho) indicam resíduos com valores atípicos na qualidade geométrica. Os diamantes vermelhos acima de certos resíduos marcam um ajuste pobre ao mapa de EM (inclusão de todos os átomos < 40%). Estretches de 2 ou mais resíduos consecutivos sem quaisquer valores atípicos são mostrados como um conector verde. Os resíduos presentes na amostra, mas não no modelo, são mostrados em cinzento.</figcaption>

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
  <img loading="lazy" decoding="async" src="http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-01-at-11.54.16.png" alt=""
       width="800"
       height="700"
       style="display: block; margin-left: auto; margin-right: auto;">
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">Exemplo de gráfico de propriedades de resíduos para uma estrutura de difração de raios X com problemas (PDB ID: <a href="https://www.wwpdb.org/pdb?id=pdb_00001FCC" target="_blank" rel="noreferrer noopener">1FCC</a>, Cadeia B). A presença de segmentos amarelos, laranja e vermelhos, juntamente com uma barra vermelha acima, indica resíduos com problemas geométricos e/ou ajuste pobre à densidade eletrónica (valores atípicos de RSRZ).</figcaption>

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
  <img loading="lazy" decoding="async" src="http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-01-at-11.48.50.png" alt=""
       width="800"
       height="700"
       style="display: block; margin-left: auto; margin-right: auto;">
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">Exemplo de gráfico de propriedades de resíduos para uma estrutura de RMN (PDB ID: <a href="https://www.wwpdb.org/pdb?id=pdb_00006QWR" target="_blank" rel="noreferrer noopener">6QWR</a>, Cadeia A). Este gráfico inclui segmentos verdes e amarelos para valores atípicos geométricos, e, importante, segmentos ciano que indicam regiões “mal definidas” dentro do conjunto de RMN.</figcaption>

Em geral, quanto menos vermelho, laranja, amarelo e cinzento estes gráficos contiverem, melhor. É importante perceber que os resíduos que são valores atípicos num ou mais critérios de validação do modelo podem ser erros no modelo ou refletir características genuínas da estrutura. Uma análise cuidadosa dos dados experimentais é normalmente necessária para fazer a distinção. Os resíduos atípicos que são importantes para a estrutura ou função (por exemplo, resíduos enzimáticos, resíduos de interface, resíduos de ligação de ligandos) devem ser inspecionados com especial cuidado.

### Qualidade do modelo

Esta secção detalha a qualidade geométrica do modelo, decompondo as métricas globais em questões específicas.

* **Geometria padrão**: fornece tabelas que resumem comprimentos de ligação, ângulos de ligação, quiralidade e desvios de planaridade. Estas tabelas indicam os valores RMSZ (Root Mean Squared Z-score) e o número de valores atípicos (desvios fora de um intervalo estatisticamente esperado). Valores atípicos individuais (por exemplo, uma ligação específica que é demasiado longa) serão listados em sub-tabelas.
* **Contactos demasiado próximos** (Detalhes do Clashscore): esta secção lista cada colisão atómica identificada (átomos embalados demasiado próximos, violando o espaço físico). O “clashscore” é um resumo global, mas aqui vê os contactos problemáticos individuais. Vale a pena notar que o cálculo do clashscore do MolProbity adiciona átomos de hidrogénio à estrutura antes da análise, o que ajuda a identificar potenciais melhorias, mesmo que os átomos de hidrogénio não tenham sido explicitamente modelados na estrutura original.
* **Ângulos de torção** (Coluna vertebral da proteína, cadeias laterais da proteína, ARN): fornece resumos detalhados e listas de valores atípicos para ângulos de Ramachandran, rotâmeros (cadeias laterais da proteína) e ângulos de torção da coluna vertebral do ARN, suportando as percentagens globais de valores atípicos.
* **Geometria do ligando**: isto é particularmente importante para moléculas pequenas. Avalia comprimentos de ligação, ângulos, quiralidade, torções e anéis de ligandos ligados em relação à [Base de Dados Estrutural de Cambridge (CSD)](https://www.ccdc.cam.ac.uk/solutions/software/webcsd/) de estruturas orgânicas de moléculas pequenas.
  + Se estiver a usar informações sobre um ligando de molécula pequena numa entrada PDB para tirar conclusões funcionais sobre as suas interações, então é importante verificar a qualidade desse ligando específico no relatório de validação. O relatório também destacará se um ligando é um “Ligando de Interesse (LOI)”, o que significa que foi especificamente sinalizado pelos autores durante a deposição como central para a sua investigação.
