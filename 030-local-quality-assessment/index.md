---
layout: default
title: 'Avaliação local da qualidade'
---

# Avaliação da qualidade local

Na secção anterior, explorámos métricas globais que fornecem uma ideia geral da qualidade de um modelo. No entanto, uma boa pontuação global não garante que todas as partes do modelo sejam igualmente fiáveis. Regiões flexíveis, laços de superfície ou bolsas de ligação específicas podem ter uma precisão inferior à do núcleo mais rígido da molécula. É por isso que a avaliação da qualidade local é essencial; permite-lhe avaliar a fiabilidade de regiões específicas relevantes para a sua questão de investigação.

Diferentes questões biológicas exigem diferentes níveis de precisão do modelo. Por exemplo, se estiver apenas interessado no dobramento geral de uma proteína ou na forma como dois domínios grandes estão dispostos, um modelo de baixa resolução com algumas imprecisões locais pode ser suficiente. No entanto, se estiver a estudar como um ligando se liga a uma bolsa específica, a conceber mutações num sítio ativo ou a analisar a dinâmica de um laço flexível, precisa de ter confiança na precisão do modelo nessa região específica.

A avaliação da qualidade local fornece as ferramentas para determinar se os detalhes do modelo são fiáveis para o seu uso pretendido.

Nesta secção, focaremos na avaliação de regiões específicas da estrutura, principalmente utilizando inspeção visual com software de gráficos moleculares e examinando indicadores locais derivados de dados experimentais e princípios estereoquímicos.

### No final desta secção, será capaz de:

* Utilizar inspeção visual no visualizador molecular, Mol\*, para avaliar a qualidade de regiões específicas numa estrutura.
* Interpretar mapas de densidade eletrónica (para raios-X e criomicroscopia eletrónica) para avaliar o quão bem o modelo se ajusta aos dados experimentais a nível local.
* Identificar indicadores comuns de problemas de modelação local, como um ajuste pobre à densidade, valores atípicos estereoquímicos e colisões atómicas.
* Compreender como fatores como a ocupação e múltiplas conformações afetam a fiabilidade local do modelo.
* Avaliar a qualidade de ligandos ligados, o que é particularmente importante para estudos de descoberta de fármacos.
