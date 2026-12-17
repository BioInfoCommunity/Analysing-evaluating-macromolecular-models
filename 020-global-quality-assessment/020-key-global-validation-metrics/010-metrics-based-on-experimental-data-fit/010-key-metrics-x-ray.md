---
layout: default
title: 'Estruturas de cristalografia de raios-X'
---

# Para estruturas de cristalografia de raios-X

### Fator R e R-livre

O fator R é uma medida que quantifica a discordância geral entre os dados de difração observados e os dados de difração calculados a partir das coordenadas atómicas do modelo. Um fator R mais baixo indica uma melhor concordância entre o modelo e os dados experimentais.

No entanto, o fator R pode ser enganador se um modelo estiver “sobreajustado” aos dados. O sobreajuste ocorre quando o modelo é ajustado para corresponder ao ruído ou a pequenas flutuações no conjunto de dados específico utilizado para o refinamento, em vez de representar a verdadeira estrutura subjacente. Isto pode levar a um modelo que se ajusta ao conjunto de dados específico utilizado para o refinamento, mas não é uma boa representação geral.

Para identificar e proteger contra o sobreajuste, foi introduzido o **fator R-livre (R-livre)** ([Brünger, A. , 1992](https://doi.org/10.1038/355472a0)). Esta métrica utiliza um pequeno subconjunto dos dados de difração experimentais (tipicamente 5-10%) que é selecionado aleatoriamente e nunca utilizado durante o processo de construção e refinamento do modelo. O R-livre é então calculado comparando as amplitudes previstas do modelo com este subconjunto de dados não utilizado. Essencialmente, o R-livre é uma medida de quão bem o modelo prevê dados “novos”.

Para um modelo bem refinado que reflete com precisão os dados sem sobreajuste, o R-livre será semelhante ao fator R, tipicamente ligeiramente superior (frequentemente por ~0,02 – 0,05). Um valor R-livre baixo sugere que o modelo é uma boa representação dos dados e não foi apenas “sobreajustado” para corresponder ao ruído nos dados utilizados para a construção. Valores R-livre mais baixos indicam geralmente um modelo de raios-X mais preciso e fiável.

### Valores Atípicos RSRZ

O valor R do espaço real (RSR) é uma medida da qualidade do ajuste entre uma parte de um modelo atómico (neste caso, um resíduo) e o mapa de densidade eletrónica.

O score Z RSR (RSRZ) é uma normalização de RSR específica para um tipo de resíduo e um intervalo de resolução. O RSRZ é calculado apenas para aminoácidos e nucleótidos padrão em cadeias de proteínas, ADN e ARN. Um resíduo é considerado um valor atípico RSRZ se o seu valor RSRZ for superior a 2. O score global de valores atípicos RSRZ (percentagem de valores atípicos) informa a proporção geral de resíduos que não se ajustam bem à densidade.

Existe um compromisso entre ter menos valores atípicos RSRZ e construir um modelo mais completo nas partes do mapa que são mais difíceis de interpretar. Diferentes construtores de modelos têm diferentes preferências.

Uma percentagem mais baixa de outliers RSRZ é melhor. Este é um indicador fundamental de potenciais problemas, especialmente em resoluções mais baixas onde o ajuste do modelo à densidade é mais ambíguo. Existe frequentemente um compromisso entre ter menos outliers RSRZ e construir um modelo mais completo nas partes do mapa que são mais difíceis de interpretar. Diferentes modeladores têm diferentes preferências.

### Ajuste do ligando aos dados experimentais (RSCC e RSR)

Para estruturas que contêm ligandos ligados (pequenas moléculas), é crucial avaliar o quão bem o modelo do ligando se ajusta aos dados experimentais. Duas métricas chave para isto são o Coeficiente de Correlação no Espaço Real (RSCC) e o Valor R no Espaço Real (RSR).

* **Coeficiente de Correlação no Espaço Real (RSCC):** Esta métrica quantifica a correlação entre a densidade eletrónica calculada a partir do modelo do ligando e o mapa de densidade eletrónica experimental na região do ligando. Um valor mais próximo de 1,0 indica um bom ajuste, o que significa que o modelo do ligando está bem alinhado com a densidade eletrónica observada. Um valor em torno de 0,90 é geralmente aceitável, mas valores em torno ou abaixo de 0,80 podem indicar um ajuste pobre, sugerindo que os dados experimentais não suportam fortemente a colocação do ligando.
* **Valor R no Espaço Real (RSR):** Esta métrica mede a discordância entre as densidades eletrónicas observadas e calculadas para o ligando. Valores mais baixos indicam uma melhor concordância. Valores RSR que se aproximam ou excedem 0,4 sugerem tipicamente um ajuste pobre e/ou baixa resolução dos dados, indicando potenciais problemas com a modelação do ligando ou a sua presença nos dados experimentais.

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
  <img loading="lazy" decoding="async" src="http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-10-at-15.05.46.png"
       alt=""
       width="700"
       height="700"
       style="display: block; margin-left: auto; margin-right: auto;">
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">Representação gráfica do ajuste do modelo à densidade eletrónica experimental de todas as instâncias do Ligando de Interesse (LOI)</figcaption>
