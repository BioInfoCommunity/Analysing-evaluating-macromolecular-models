---
layout: default
title: 'Para modelos AlphaFold'
---

# Para modelos AlphaFold

Os modelos computacionais, especialmente aqueles do AlphaFold, não têm métricas de ajuste de dados experimentais como fatores R ou FSC porque não são derivados diretamente de dados experimentais de dispersão ou ressonância. Em vez disso, a sua qualidade é avaliada pela sua precisão predita e pontuações de confiança.

### **Teste de Diferença de Distância Local Predita (pLDDT)**

O pLDDT é uma pontuação por resíduo (que varia de 0 a 100) que estima a confiança local do modelo em cada resíduo de aminoácido. Prediz o quão bem a estrutura predita do modelo para esse resíduo concordaria com a estrutura real.

Visualmente, o pLDDT é frequentemente codificado por cores na espinha dorsal da proteína (por exemplo, azul escuro para confiança muito alta, azul claro para alta, amarelo para baixa e vermelho para muito baixa). Preste muita atenção ao pLDDT da sua região de interesse.

### **Erro Alinhado Predito (PAE)**

Esta métrica mostra o erro esperado nas posições relativas de quaisquer dois resíduos. O PAE é definido como o erro posicional esperado no resíduo X, medido em Ångströms (Å), se as estruturas predita e real fossem alinhadas no resíduo Y.

O PAE é particularmente útil para compreender as orientações relativas de domínios ou subunidades em proteínas multidomínio, indicando quais partes estão posicionadas com confiança em relação umas às outras versus aquelas que podem ser flexíveis.

Para um aprofundamento sobre a utilização do AlphaFold e a interpretação dos modelos, consulte o curso online **[AlphaFold: A Practical Guide](https://www.ebi.ac.uk/training/online/courses/alphafold/inputs-and-outputs/evaluating-alphafolds-predicted-structures-using-confidence-scores/)**.
