# Roteiro da apresentação (10 min) — Redes de personagens em *Desencanto*, Parte 1

| Tempo | Conteúdo | Apoio visual |
|---|---|---|
| 0:00–1:00 | **A obra e o ineditismo.** Desencanto (Netflix), Parte 1 inteira (10 episódios). Não achamos estudo de redes de personagens sobre ela; aprovada pelo professor. | Título + frase de ineditismo |
| 1:00–3:00 | **Como construímos a base.** Nossas definições: interação = ação que impacta a cena, 1 por dupla/ambiente, ambíguo = neutro. 318 interações, 162 cenas, 26 personagens, 73 pares. Normalização de nomes, coluna `origem` para rastrear qualquer linha, validação automática. | Gráfico de interações por episódio e sinal |
| 3:00–4:30 | **Modelagem.** Não direcionada (a base não tem direção), peso = nº de interações, sinal pelo saldo; redes global, por sinal e por episódio. | Tabela de decisões |
| 4:30–8:00 | **Resultados.** (1) Bean participa de 56% das interações; betweenness 0,90; só Bean e Zog são pontos de articulação. (2) Rede desassortativa (r = −0,52), Gini 0,66: estrela em volta da Bean. (3) Comunidades "corte × jornada", mas fracas (Q = 0,17); sem a Bean, Q = 0,33. (4) Afeto concentrado (Bean–Elfo), conflito espalhado (Bean–Zog; Jo, Sven e Oona). (5) Balanço estrutural: 63% dos triângulos (p ≈ 0,04). (6) Lugares: floresta/quarto da Bean mais positivos; laboratório, entrada do castelo e salão de festas mais hostis. | Rede integrada (Análise 12); gráficos de saldo e temporal |
| 8:00–9:30 | **Limitações.** "Ambíguo = neutro" mistura neutro real com indecisão (fizemos teste de sensibilidade); sinal subjetivo sem concordância entre anotadores; amostra pequena; testes só indicativos. | Slide de limitações |
| 9:30–10:00 | **Conclusão.** Rede centrada na Bean, com núcleo de 10 personagens; conflito espalhado e afeto concentrado; próximo passo: direção das interações e outras partes da série. | Slide final |
