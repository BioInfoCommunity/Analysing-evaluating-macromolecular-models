---
layout: default
title: 'Métricas baseadas na estereoquímica'
---

# Métricas baseadas na estereoquímica

Para além de ajustar os dados experimentais, um bom modelo deve também obedecer às leis químicas e físicas básicas que governam a geometria e as interações moleculares. Estas métricas avaliam a estereoquímica e a geometria do modelo.

Independentemente do método de determinação da estrutura, as formas e as interações das biomoléculas são definidas por (a) as propriedades químicas dos átomos na molécula e (b) a forma como estes átomos estão posicionados em 3D. A geometria do modelo 3D é utilizada para determinar a natureza das interações covalentes e não covalentes entre os átomos. Quaisquer distorções no que se segue merecem ser anotadas, uma vez que podem indicar limitações no modelo.

### Gráfico de Ramachandran

O gráfico de Ramachandran é uma ferramenta fundamental para avaliar a qualidade estereoquímica da espinha dorsal de uma proteína. Visualiza a distribuição dos dois principais ângulos diedros de cada resíduo de aminoácido da espinha dorsal: phi (φ) e psi (ψ). Estes ângulos definem a conformação da espinha dorsal do polipeptídeo em torno do átomo de carbono alfa.

Ao plotar os ângulos φ e ψ para cada resíduo (exceto o primeiro e o último) na cadeia proteica, o gráfico mostra quais combinações destes ângulos são estericamente e energeticamente favorecidas ou desfavorecidas com base em cálculos de estruturas de pequenas moléculas bem definidas e de alta resolução.

Os resíduos que caem nas regiões “favorecidas” ou “permitidas” do gráfico indicam geralmente uma conformação da espinha dorsal estereoquimicamente plausível. Os valores atípicos, que são resíduos que caem em regiões “desfavorecidas”, sugerem potenciais erros no traçado da espinha dorsal do modelo ou tensão significativa. Embora alguns resíduos em sítios funcionais ou regiões intrinsecamente flexíveis possam genuinamente ter conformações invulgares da espinha dorsal, cada valor atípico deve idealmente ser suportado por dados experimentais. Para verificar o suporte, examinaria o mapa de densidade eletrónica na região do valor atípico para ver se a densidade suporta claramente a conformação invulgar ou se o modelo parece forçado para essa posição sem evidência experimental suficiente. Resíduos tensos e atípicos podem, de facto, por vezes realçar regiões funcionalmente importantes, mas isto deve ser verificado experimentalmente.

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
<img loading="lazy" decoding="async" src="http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/06/Screenshot-2025-06-30-at-12.14.37.png" alt="" width="500" height="450"></div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">Gráfico de Ramachandran de caso geral (ID PDB: <a href="https://www.wwpdb.org/pdb?id=pdb_00001cbs" target="_blank" rel="noreferrer noopener">1cbs</A>), gerado usando <a href="http://molprobity.biochem.duke.edu/" target="_blank" rel="noreferrer noopener">MolProbity</a>).</figcaption>

**Nota:** A glicina é única entre os aminoácidos porque a sua cadeia lateral (grupo R) consiste apenas num único átomo de hidrogénio. Esta ausência de uma cadeia lateral volumosa confere-lhe uma liberdade conformacional muito maior do que outros resíduos, permitindo-lhe ocupar regiões do gráfico de Ramachandran que seriam estericamente desfavoráveis (não permitidas) para outros. A prolina é outro caso especial; a sua cadeia lateral é cíclica e está ligada de volta ao azoto da cadeia principal, o que restringe o seu ângulo phi (ϕ) a um intervalo limitado, colocando-o frequentemente num canto específico do gráfico. Estatísticas e gráficos separados são frequentemente apresentados para os resíduos de glicina e prolina.

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
<img loading="lazy" decoding="async" src="http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/06/Screenshot-2025-06-30-at-12.15.36.png" alt="" width="500" height="450"></div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">Gráfico de Ramachandran da glicina (ID PDB: <a href="https://www.wwpdb.org/pdb?id=pdb_00001cbs" target="_blank" rel="noreferrer noopener">1cbs</A>), gerado usando <a href="http://molprobity.biochem.duke.edu/" target="_blank" rel="noreferrer noopener">MolProbity</a>). A análise do MolProbity indica que 97,8% (132/135) de todos os resíduos estavam em regiões favorecidas (98%) e 100,0% (135/135) de todos os resíduos estavam em regiões permitidas (>99,8%), sem valores atípicos. Visualmente, o gráfico não desencadeia nenhum alarme importante.</figcaption>

Esta métrica avalia a conformação da cadeia principal da proteína. O [slider PDB](https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/global-quality-assessment/finding-global-metrics-in-the-pdb/validation-slider/) (para saber mais sobre isto, consulte a secção: [Slider de validação](https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/global-quality-assessment/finding-global-metrics-in-the-pdb/validation-slider/)) relata a percentagem de resíduos de aminoácidos cujos ângulos da cadeia principal (ϕ e ψ) caem em regiões “não permitidas” do gráfico de Ramachandran (combinações de ângulos que são fisicamente desfavoráveis devido a colisões atómicas).

Uma percentagem mais baixa de valores atípicos de Ramachandran é melhor. Embora alguns valores atípicos possam ser características genuínas da estrutura, muitas vezes destacam potenciais erros, especialmente se não forem suportados por dados experimentais sólidos. Esta informação também pode ser visualizada diretamente na própria estrutura 3D, frequentemente acessível no separador “Qualidade do modelo” dentro de uma visualização de entrada PDB. Para ver como visualizá-lo, vá para: o tutorial [Prático: Visualização de métricas de validação na estrutura](https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/global-quality-assessment/finding-global-metrics-in-the-pdb/the-pdb-validation-report/what-to-look-for-in-the-validation-report/walkthrough-visualising-validation-metrics-on-structure/).

### Valores atípicos da cadeia lateral (rotâmeros)

Semelhante à cadeia principal da proteína que adota ângulos de Ramachandran preferidos, as cadeias laterais dos aminoácidos tendem a adotar arranjos tridimensionais específicos dos seus átomos, chamados rotâmeros, que são energeticamente favorecidos.

Esta métrica relata a percentagem de cadeias laterais que estão em conformações invulgares em comparação com bibliotecas (baseadas em entradas PDB de alta qualidade) de rotâmeros favorecidos. Isto pode indicar potenciais erros de modelação, particularmente em resoluções mais baixas, onde as posições da cadeia lateral são menos restringidas pelos dados experimentais.

Uma percentagem mais baixa é melhor. Outliers de cadeia lateral podem indicar erros de modelação, especialmente a resoluções mais baixas. Tal como os outliers de Ramachandran, rotâmeros genuinamente invulgares em regiões funcionais devem ser suportados por dados experimentais.

### Clashscore

O clashscore é uma métrica que mede quantos átomos no modelo estão compactados demasiado próximos uns dos outros, violando os princípios físicos básicos de que dois átomos não podem ocupar o mesmo espaço ao mesmo tempo. Esta métrica é comunicada como o número de colisões por 1000 átomos. Isto fornece um único número que resume a densidade geral de colisões no modelo.

Um clashscore mais baixo é melhor, indicando menos colisões estéricas e um empacotamento mais plausível fisicamente dos átomos ao longo da estrutura. Um clashscore elevado sugere problemas geométricos significativos ao longo do modelo.

### Espinha Dorsal do ARN (para estruturas de ARN)

Semelhante aos ângulos de Ramachandran para as espinhas dorsais das proteínas, a espinha dorsal das cadeias de ARN é definida por uma série de ângulos de torção (α, β, γ, δ, ϵ, ζ e o ângulo χ que descreve a orientação da base). Estes ângulos também adotam conformações preferidas.

As ferramentas de validação avaliam os ângulos de torção de resíduos individuais de ARN em relação a valores estatisticamente favorecidos derivados de estruturas de ARN conhecidas ([Richardson et al., 2008](https://doi.org/10.1016/bs.mie.2015.01.007)). É calculada uma métrica global para avaliar a qualidade geral da conformação da espinha dorsal do ARN, frequentemente comunicada como uma pontuação média ou percentagem de outliers para toda a cadeia(s) de ARN. Esta métrica fornece um resumo global da plausibilidade da espinha dorsal do ARN.
