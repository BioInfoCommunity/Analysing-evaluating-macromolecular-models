---
layout: default
title: 'Específico do método'
---

# Específico do método

### Ajuste do modelo e dos dados (específico para raios-X e criomicroscopia eletrónica)

Esta secção, principalmente para raios-X e criomicroscopia eletrónica, detalha o quão bem o modelo atómico se ajusta ao mapa de densidade eletrónica experimental. Para raios-X, encontrará detalhes sobre os valores atípicos de RSRZ, indicando resíduos com um ajuste pobre à densidade. Para criomicroscopia eletrónica, incluirá resumos de Q-score, mostrando o quão bem os átomos são resolvidos e se ajustam ao mapa de EM.

### Específico de RMN

#### Validação dos deslocamentos químicos

Esta secção é única para relatórios de RMN. Fornece detalhes sobre a Completude da Atribuição (quantos deslocamentos químicos foram atribuídos) e lista os Deslocamentos Químicos Estatisticamente Incomuns, que podem apontar para características estruturais interessantes ou potenciais erros na atribuição.

#### Composição e análise do conjunto

Esta secção fornece detalhes sobre o conjunto de RMN, incluindo o RMSD à estrutura/conjunto médio, que indica a precisão e a variabilidade conformacional da estrutura determinada.

#### Análise das restrições de RMN

Esta secção crucial para estruturas de RMN detalha as restrições experimentais. Irá encontrar:

* Restrições conformacionalmente restritivas. Um resumo dos tipos e números de restrições de distância e ângulo diedro utilizadas. Inclui frequentemente o número de restrições por resíduo.
* Violações residuais de restrições. Tabelas e gráficos que resumem o número e a magnitude das violações de distância e ângulo diedro em todo o conjunto de modelos. Preste atenção às restrições consistentemente violadas (aquelas violadas em mais de um modelo) e às grandes violações, pois estas indicam inconsistências com os dados experimentais.
* Análise da violação de distância/ângulo diedro. Lembre-se de que as estruturas de RMN são frequentemente representadas por um conjunto de múltiplos modelos. Cada um destes modelos deve idealmente satisfazer os dados experimentais. O relatório informar-lhe-á quantos modelos no conjunto violam uma restrição particular. Se uma restrição for violada em todos ou numa percentagem elevada dos modelos dentro do conjunto, isso é um sinal de alerta. Isto pode sugerir um problema fundamental com o modelo nessa região ou uma potencial má interpretação dos dados experimentais.

O número de violações de restrições listadas numa entrada PDB pode diferir do que foi obtido durante o cálculo da estrutura. Isto ocorre porque todas as violações são recalculadas independentemente pela PDB durante o processo de deposição, que pode utilizar software ou limiares diferentes.

Os resultados são reportados e agrupados em categorias de violação pequena, média e grande, com base na magnitude dos valores de violação. Em cada grupo, o número médio de violações por modelo é calculado dividindo o número total de violações em cada grupo pelo tamanho do conjunto. O valor máximo da violação em cada grupo também é reportado.

![](https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2026/08/image-1.png)

Número médio de violações de distância por modelo (PDB ID: [7M5T](https://www.wwpdb.org/pdb?id=pdb_00007m5t)).

Encontrará tabelas que resumem as restrições “Consistentemente violadas” em “Resumo das violações de distância” e “Resumo das violações de ângulos diedros”.

O relatório também lista as “Restrições de distância mais violadas” e as “Restrições de ângulos diedros mais violadas”. Se uma região crítica da proteína tiver muitas restrições altamente violadas, indica que o modelo não é bem suportado pelos dados experimentais nessa área. Isto é particularmente útil se esta cair na região que lhe interessa.

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
  <img loading="lazy" decoding="async" src="https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-24-at-16.08.09.png"
       alt=""
       width="800"
       height="800"
       style="display: block; margin-left: auto; margin-right: auto;">
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;"> Estatísticas de violação de restrições para o conjunto NMR de PDB ID<a href="https://www.wwpdb.org/pdb?id=pdb_00009G1W " target="_blank" rel="noreferrer noopener">9G1W </a>.
Tabela superior: Violações de Restrições de Distância. Esta tabela fornece as estatísticas de violação de distância para cada modelo no conjunto. Reporta o número de violações categorizadas por: intrarresidual (IR), sequencial (SQ), de médio alcance (MR), de longo alcance (LR) e intercadeia (IC). Violações inferiores a 0,1 Å não estão incluídas nas estatísticas.
Tabela inferior: Violações de Restrições de Ângulos Diedros. Esta tabela fornece o número de violações em diferentes tipos de ângulos diedros (ângulos PHI e PSI) para cada modelo, juntamente com a média, mediana, desvio padrão e o valor máximo de violação.
</figcaption>

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
  <img loading="lazy" decoding="async" src="http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-24-at-16.18.12.png"
       alt=""
       width="800"
       height="800"
       style="display: block; margin-left: auto; margin-right: auto;">
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;"> Distribuição em gráfico de barras de restrições de distância (esquerda) e ângulos diedros (direita) de PDB ID <a href="https://www.wwpdb.org/pdb?id=pdb_00009G1W" target="_blank" rel="noreferrer noopener">9G1W</a>. As porções violadas e consistentemente violadas são mostradas em diferentes padrões de hachura.</figcaption>
