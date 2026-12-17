---
layout: default
title: 'Principais conclusões'
---

# Principais conclusões

Já explorou os principais conceitos, ferramentas e métricas utilizadas para avaliar a qualidade de estruturas macromoleculares experimentais depositadas no PDB. Lembre-se que cada modelo é uma representação dos dados experimentais e da forma como foram processados, e a sua fiabilidade pode variar. A sua capacidade de avaliar criticamente estas estruturas é vital para o sucesso e validade da sua investigação.

Para utilizar um modelo estrutural com confiança, precisa de sintetizar informações de várias fontes. Aqui estão as principais conclusões e questões orientadoras para o ajudar a “juntar tudo”.

Comece por uma **[visão geral global](https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/global-quality-assessment/key-global-validation-metrics/)**; obtenha uma noção geral da qualidade global da estrutura utilizando métricas globais.

* Verifique a resolução.
* Consulte o Validation Slider na página de entrada do PDB para um resumo visual rápido e comparação com outras estruturas. As principais métricas (R-free, Clashscore, percentagens de outliers, RSRZ/Inclusão de Resíduos) estão nas regiões azul (melhor que a média) ou vermelha (pior que a média)?
* Consulte a página de resumo do PDB Validation Report para valores específicos e percentis para métricas como R-free, clashscore, Ramachandran e outliers de cadeia lateral, outliers RSRZ, completude da atribuição, violações de restrições ou Q-score.
* Se a sua estrutura tiver ligandos, verifique rapidamente o ajuste geral utilizando métricas como Ligand RSCC e RSR.

Realize uma **[avaliação local](https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/local-quality-assesment/)** nas regiões de interesse; as métricas globais podem mascarar problemas locais. Tem de avaliar a qualidade das partes específicas da estrutura relevantes para a sua investigação.

* Utilize visualização molecular (como [PyMol](https://www.pymol.org/), [ChimeraX](https://www.cgl.ucsf.edu/chimerax/) ou [YASARA](https://www.yasara.org/)) para examinar o modelo em 3D.
* Crucialmente, inspecione a adequação do modelo aos dados experimentais. O modelo segue o mapa de densidade? Existem sinais de átomos em falta ou densidade onde o modelo não deveria estar?
* Verifique a geometria local de resíduos ou ligandos na sua região de interesse. Existem valores atípicos de Ramachandran, valores atípicos de cadeia lateral ou comprimentos/ângulos de ligação invulgares listados no Relatório de Validação para estes resíduos específicos? Esta geometria invulgar é suportada por dados experimentais claros?
* Identifique e avalie a importância de colisões atómicas na sua região de interesse utilizando o Relatório de Validação ou visualizadores moleculares.
* Se estiver a estudar um ligando, avalie cuidadosamente a sua adequação à densidade (valores RSCC/RSR) e a sua estereoquímica.
* Esta região está modelada apesar de uma densidade experimental fraca ou inexistente? Se sim, esteja ciente da menor confiança na sua precisão.
* Para estruturas de RMN, verifique se existem violações de restrições nesta região. Estas violações indicam que o modelo é inconsistente com os dados experimentais e sugerem potenciais imprecisões na estrutura local.

**Considere outros fatores importantes**; pense em fatores que influenciam a completude, flexibilidade e relevância do modelo.

* Existem regiões em falta no modelo, especialmente em áreas importantes para a sua investigação? Lembre-se, estas são frequentemente regiões desordenadas ou flexíveis não visíveis nos dados experimentais.
* A estrutura representa o estado conformacional correto da molécula para o seu estudo (por exemplo, ligado vs. não ligado)?
* Esteja ciente de como os átomos de hidrogénio são tratados por diferentes métodos experimentais, pois isso pode afetar a interpretação das interações e da identidade da cadeia lateral.
* Se estiver a lidar com proteínas muito grandes, lembre-se que podem ser montadas a partir de fragmentos ou domínios resolvidos separadamente.

O artigo científico fornece um contexto essencial sobre o experimento, os dados, as escolhas de modelação e a interpretação da estrutura pelos autores. Isto é crucial para compreender os pontos fortes e as limitações do modelo no seu contexto biológico.

Ao avaliar sistematicamente as estruturas utilizando esta abordagem multifacetada, começando globalmente, verificando localmente, considerando outros fatores e consultando a literatura original, pode ganhar confiança nos modelos que utiliza e garantir a sua adequação para as suas questões de investigação.

Lembre-se que a validação é um processo contínuo. O wwPDB fornece guias de utilizador abrangentes para o [Relatório de Validação](https://www.wwpdb.org/validation/validation-reports) no seu website se desejar aprofundar métricas ou secções específicas do relatório.

Por vezes, a qualidade de uma estrutura pode ser melhorada através de um novo refinamento utilizando procedimentos automatizados como os disponíveis através do [PDB-REDO](https://pdb-redo.eu/). Este serviço refina novamente as estruturas depositadas no PDB utilizando software e protocolos atualizados e, por vezes, pode resultar em modelos com estatísticas de validação melhoradas, especialmente para entradas mais antigas ou aquelas determinadas a menor resolução. Comparar a entrada PDB original com uma entrada PDB-REDO correspondente (se disponível) pode ser outra forma de avaliar potenciais melhorias do modelo.
