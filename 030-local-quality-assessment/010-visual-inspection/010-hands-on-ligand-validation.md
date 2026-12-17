---
layout: default
title: 'Prática: Validação de Ligandos'
---

# Exercício Prático: Validação de Ligandos

Ao tirar conclusões funcionais sobre as interações de um ligando de pequena molécula com uma proteína, é fundamental garantir a qualidade e fiabilidade do modelo desse ligando específico dentro da entrada PDB. O relatório de validação fornece informações críticas para avaliar isso.

Neste exercício, examinaremos os dados de validação para o NADPH (ID do ligando: NDP) em duas entradas PDB distintas: [7C83](https://www.ebi.ac.uk/pdbe/entry/pdb/7c83) e [5B1Y](https://www.ebi.ac.uk/pdbe/entry/pdb/5b1y). Focaremos em dois aspetos principais: geometria do ligando e ajuste à densidade eletrónica.

## **Parte 1: Avaliação da Geometria do Ligando**

A tabela abaixo apresenta os dados de comprimento de ligação e ângulo de ligação anómalos para a molécula de NADPH da entrada PDB 7C83 (superior) e 5B1Y (inferior).

* Pontuação Z: A pontuação Z para um comprimento de ligação ou ângulo quantifica quantos desvios padrão o valor observado se desvia do seu valor ideal esperado. Um comprimento de ligação ou ângulo com uma pontuação Z absoluta (∣Z∣>2) é sinalizado como um valor anómalo, justificando uma inspeção mais atenta.
* RMSZ: A Pontuação Z Raiz Quadrática Média (RMSZ) fornece uma medida geral dos desvios para todos os comprimentos de ligação ou ângulos dentro do ligando, resumindo a qualidade geométrica.

Ao explorar interativamente estas opções de visualização, pode identificar e focar-se rapidamente em áreas da estrutura que requerem uma inspeção mais atenta devido às marcações de validação.

<div style="max-width: 850px; margin: 0 auto; text-align: center;"><img decoding="async" src="http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-04-at-13.19.38.png" alt="table 7c83" class="w-[600px] max-w-full rounded-md shadow-sm mb-2" onerror="this.onerror=null;this.src='https://placehold.co/200x200/cccccc/333333?text=Image+Load+Error';">
</div>
                        <figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">Dados de geometria do ligando para 7C83</figcaption>

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
<img decoding="async" src="http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-04-at-13.16.49.png" alt="table 5b1y" class="w-[600px] max-w-full rounded-md shadow-sm mb-2" onerror="this.onerror=null;this.src='https://placehold.co/200x200/cccccc/333333?text=Image+Load+Error';"> </div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">Dados de geometria do ligando para 5B1Y</figcaption>

As imagens abaixo, extraídas dos respetivos relatórios de validação, fornecem uma representação visual destes valores anómalos geométricos. Nestes diagramas, todos os átomos e ligações do ligando são mostrados, codificados por cores para indicar valores anómalos: o verde significa que não há valores anómalos, enquanto o rosa destaca ligações ou átomos problemáticos.

![table 7c83](http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-04-at-13.25.03.png)

Representação gráfica da análise de qualidade dos comprimentos de ligação e
ângulos de ligação para 7C83

![table 7c83](http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-04-at-13.25.03.png)

Representação gráfica da análise de qualidade dos comprimentos de ligação e
ângulos de ligação para 7C83

**Questão 1.** Usando a informação fornecida acima, qual destas moléculas de NADPH tem a geometria mais fiável?

## Parte 2: Ajuste à densidade eletrónica

Para além da geometria, um aspeto crucial da qualidade de um ligando é o quão bem se ajusta aos dados experimentais de densidade eletrónica. As seguintes imagens dos relatórios de validação ilustram o ajuste destes ligandos para 7c83 (superior) e 5b1y (inferior). As malhas verde e roxa representam o mapa de diferença Fo-Fc de densidade.

* A densidade verde indica áreas onde existe densidade eletrónica positiva não contabilizada pelo modelo atual, sugerindo átomos em falta ou átomos posicionados demasiado longe do pico de densidade real.
* A densidade roxa (ou vermelha) indica áreas onde o modelo tem átomos, mas existe uma falta de densidade eletrónica correspondente, sugerindo átomos modelados incorretamente ou átomos posicionados onde não pertencem.

**Pergunta 2.** Com base nestas imagens, o NADPH de qual entrada foi modelado utilizando dados de densidade eletrónica mais fiáveis?
