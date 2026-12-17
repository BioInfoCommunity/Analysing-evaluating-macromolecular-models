---
layout: default
title: 'Modelos computacionais'
---

# Modelos computacionais

Os modelos computacionais são gerados utilizando vários algoritmos computacionais e dependem de dados biológicos existentes, principalmente a sequência de aminoácidos de uma proteína ou a sequência de nucleótidos de ácidos nucleicos. Não dependem de dados experimentais de dispersão ou ressonância da molécula que está a ser modelada, embora frequentemente aprendam a partir de estruturas experimentais existentes.

### Modelagem por homologia

Este método, também conhecido como modelagem comparativa, baseia-se no princípio de que se duas proteínas tiverem sequências suficientemente semelhantes, provavelmente dobram-se em estruturas 3D semelhantes. A modelagem por homologia prediz a estrutura de uma proteína “alvo” utilizando a estrutura experimental conhecida de uma proteína relacionada (i.e. modelo) como guia. A precisão do modelo resultante depende fortemente do grau de similaridade da sequência entre o alvo e o modelo (maior similaridade geralmente significa maior precisão esperada) e da qualidade da estrutura do modelo em si.

### *De novo* ou *ab initio*

Esta abordagem visa prever a estrutura 3D de uma proteína unicamente a partir da sua sequência de aminoácidos, sem depender de um modelo estrutural pré-existente de uma proteína relacionada. Historicamente, isto era desafiante, especialmente para proteínas maiores.

No entanto, avanços significativos recentes, particularmente com métodos baseados em aprendizagem profunda como AlphaFold e RosettaFold, melhoraram drasticamente a precisão da predição *de novo* para muitas proteínas, frequentemente atingindo uma qualidade comparável a estruturas experimentais. No entanto, a precisão destas predições ainda pode variar dependendo da proteína, e prever as estruturas de complexos ou regiões altamente flexíveis continua a ser uma área ativa de desenvolvimento de métodos.

Para mais informações sobre o AlphaFold, pode explorar o módulo de formação *online* dedicado disponível, [AlphaFold: A practical guide.](https://www.ebi.ac.uk/training/online/courses/alphafold/)
