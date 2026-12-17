---
layout: default
title: 'Para modelos de criomicroscopia eletrónica'
---

# Para modelos de criomicroscopia eletrónica

É importante notar que, por vezes, os modelos são construídos apenas para partes de um mapa 3DEM, especialmente se algumas regiões estiverem menos bem resolvidas. Um modelo ajustado ou construído num mapa pode ser pontuado quanto à sua correspondência com a densidade do mapa de várias formas.

### Correlação de Fourier Shell (FSC)

Esta é a forma primária e mais objetiva de estimar para métodos de média de partículas únicas e subtomogramas. Quantifica a correlação entre dois mapas meio reconstruídos independentes (cada um reconstruído utilizando metade dos dados) a diferentes níveis de detalhe (frequência espacial). Uma correlação mais alta (mais próxima de 1) a resoluções mais altas (i.e., números mais pequenos em Ångströms, representando mais detalhe) indica dados de melhor qualidade e mais fiáveis.

A forma da curva depende da simetria imposta, da máscara e de os dois mapas 3D reconstruídos terem sido processados a partir de uma referência comum. Uma curva FSC começa tipicamente alta (perto de 1,0) a baixas frequências espaciais (baixa resolução, características grandes) e diminui gradualmente para zero a altas frequências espaciais (alta resolução, detalhes finos). O ponto onde a curva cruza um limiar específico (o valor acordado pela comunidade é 0,143, mas 0,5 pode ser usado para uma estimativa mais conservadora) é normalmente considerado a resolução do mapa.

Uma curva FSC idealizada tende a ser pensada para imitar a segunda metade de uma distribuição normal. Quedas acentuadas ou secções irregulares podem sugerir problemas como sobreajuste ou artefactos introduzidos pela máscara.

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
  <img loading="lazy" decoding="async" src="http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/06/Screenshot-2025-06-30-at-15.45.09.png"
       alt=""
       width="500"
       height="600"
       style="display: block; margin-left: auto; margin-right: auto;">
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">Curva de Correlação de Fourier Shell (FSC) para (PDB ID:
  <a href="https://www.wwpdb.org/pdb?id=pdb_00006vja" target="_blank" rel="noreferrer noopener">6vja</a>). A resolução reportada (3,30 Å) é indicada por uma linha vertical preta, correspondendo à frequência espacial onde um limiar específico é cruzado. As linhas tracejadas horizontais representam critérios comuns de corte de resolução: o padrão ouro de 0,143 (verde) e um limiar mais conservador de 0,5 (vermelho), além do critério de meio-bit (roxo).</figcaption>

### Q-score

Este é um indicador muito útil especificamente desenhado para mapas de criomicroscopia eletrónica, fornecendo uma medida local (por átomo) de quão bem um átomo individual ou mesmo um único resíduo de aminoácido é resolvido dentro do mapa 3D. Indica principalmente a resolvabilidade atómica do mapa nessa localização. Os Q-scores podem ser calculados para átomos de proteínas e ácidos nucleicos, águas, iões, etc., utilizando modelos ajustados ou derivados de mapas de criomicroscopia eletrónica.

Se um modelo estiver desalinhado ou um átomo estiver deslocado, isto fará com que o Q-score seja calculado na localização errada, indicando assim um problema com a construção do modelo. Um Q-score mais elevado (mais próximo de 1) indica uma maior confiança na resolvabilidade atómica nessa região específica, enquanto valores mais próximos de 0 indicam baixa similaridade. Se o átomo não estiver bem resolvido no mapa, pode ser reportado um valor de Q-score negativo. Portanto, os valores de Q-score nos relatórios geralmente variam de -1 a +1.

![](http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/06/Screenshot-2025-06-30-at-14.46.03.png)

Q-score mapeado para um modelo de coordenadas de criomicroscopia eletrónica do PDB ID: [6vja](https://www.wwpdb.org/pdb?id=pdb_00006vja). Esta imagem mostra o modelo estrutural da molécula visualizado de diferentes ângulos (X, Y, Z), com os seus resíduos coloridos de acordo com o seu Q-score individual.

Os utilizadores também podem investigar o conjunto de dados ao aceder às imagens brutas armazenadas em [EMPIAR](https://www.ebi.ac.uk/empiar/), o Arquivo Público de Imagens de Microscopia Eletrónica.
