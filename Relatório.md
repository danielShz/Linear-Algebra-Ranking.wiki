## Introdução

Este documento trata-se da descrição de um projeto que analisa partidas de um campeonato do jogo chamado League of Legends. Anteriormente, foi feito um trabalho da disciplina de cálculo numérico (Brasileirão 2016 - Matheus Henrique Panno Guimarães). Com base nesse trabalho, surgiu a ideia de aplicar o mesmo método de comparação par a par em um jogo que não possui um dado indicativo de vitória, como a diferença de gols marcados numa partida de futebol.

### Sobre o jogo

Para começar a selecionar os dados e analisá-los, foi necessário entender o contexto do jogo League of Legends. Isso posto, trata-se um jogo em que todas partidas são jogadas por times — time azul e time vermelho — de 5 jogadores em um mapa que possui estruturas — torres —, monstros neutros — atacam ambos os times — e tropas dos times. A vitória é definida ao time que destruir uma estrutura chamada Nexus cuja localidade encontra-se na base adversária.

A partir disso, os jogadores tentam chegar na base inimiga por meio da destruição das torres. Geralmente, eles precisam obter vantagem de atributos — defesa, ataque, etc — para abater os adversários durante as lutas e, por conseguinte, penetrar na defesa inimiga que se esforça para defender as torres que bloqueiam a chegada do inimigo no Nexus. Nesse contexto, as equipes almejam conseguir ouro para a compra de itens os quais concedem esses atributos.

***Imagem 1: Mapa do jogo***

![Map](https://github.com/danielShz/Trabalho-Final-ALA/blob/main/assets/league_of_legends_map.png)

O ouro, por sua vez, é obtido de diversas formas: abates inimigos, abates de tropas inimigas — monstros que atacam apenas o time adversário — e abates de monstros neutros. Além disso, há monstros neutros especiais, como o dragão, que concede acréscimo nos atributos ao time que o abate, e o barão que dá tanto atributos, temporariamente, quanto ouro.

### Sobre o campeonato

O torneio analisado é o CBLOL 2022 split 1 que possui duas fases: fase de grupos e as eliminatórias. A fase de grupos é jogada por 10 times que se enfrentam duas vezes entre si durante 9 semanas, sendo organizadas em 10 partidas por semana, 5 partidas por rodada e 2 rodadas por semana. Portanto, há 90 partidas nessa etapa do torneio que classifica os times melhores classificados para as eliminatórias.

### Objetivo

O objetivo do trabalho é analisar os diversos dados das partidas de modo a identificar aqueles que são fatores decisivos para a obtenção de vitória numa partida e, quando trabalhados extensivamente, a classificação num campeonato.

## Dados

Os dados selecionados, referentes ao final da partida, para a análise foram:

- Ouro total dos times (Dividido por mil)
- Torres destruídas
- Dragões abatidos
- Barões abatidos
- Monstros abatidos

Além disso, foi buscada a classificação final do campeonato.

### Fonte

A busca foi feita numa Wiki chamada Leaguepedia por meio de um scrapper feito em NodeJS. O programa recebe um URL referente à página principal do campeonato e realiza a busca dos dados das partidas. Por fim, são gerados os arquivos csv que comportam os dados acima citados.

### Formato

O arquivo de classificação final (Teams.csv) possui o **nome** do time e a **colocação** obtida na competição.

***Tabela 1: Teams.csv***

| Name | Rank |
| --- | --- |
| KaBuM! e-Sports | 1 |
| FURIA Esports | 2 |
| RED Canids | 3 |
| PaiN Gaming | 4 |
| Netshoes Miners | 5 |
| Liberty | 6 |
| LOUD | 7 |
| Rensga Esports | 8 |
| Flamengo Esports | 9 |
| INTZ | 10 |

Os outros arquivos possuem a mesma estrutura: o **id do time azul**, referente ao rank do arquivo Teams.csv, a **diferença do dado** entre os times — time azul menos o time vermelho — e o **id do time vermelho**. Supondo que o **time azul** obteve **66.6 mil** de ouro e o **time vermelho** **60 mil** de ouro, teríamos como a **diferença** o valor de **6.6 mil**.

***Tabela 2: Gold.csv***

| BlueTeam | Gold | RedTeam |
| --- | --- | --- |
| 7 | 6.6 | 2 |
| 5 | 13.29 | 9 |
| 1 | 10.89 | 10 |
| 8 | 0.19 | 3 |

## Metodologia

O trabalho apoiou-se em dados estatísticos básicos e no processo de comparação par a par por meio de sistemas lineares.

### Dados estatísticos

Como não há um dado objetivo acerca da vitória de um time, surgiu a motivação de analisar a quantidade relativa da ocorrência de vantagem nos critérios em relação às partidas vencidas. Em resumo, tentou-se fazer a seguinte verificação: o time que conseguiu mais ouro, por exemplo, venceu a partida?

***Tabela 3: Vantagem no dado por vitória***

| Dado | Porcentagem |
| --- | --- |
| Gold | 97.7% |
| Kills | 93.3% |
| CS | 45.5% |
| Tower | 96.6% |
| Baron | 77.7% |
| Dragon | 74.4% |

### Comparação par a par via sistemas lineares

Essa modelagem consiste na estruturação das partidas do campeonato de modo a obter relações dessas diferenças entre os times azul e vermelho apresentadas ao final das partidas. Dessa forma, é possível representar essas relações de duas formas: grafo direcional e equações lineares. 

O grafo direcional possui como vértices um valor associado aos times e como arestas essa diferença apresentada ao final da partida.

***Imagem 2: Grafo de abates***

![Graph](https://github.com/danielShz/Trabalho-Final-ALA/blob/main/assets/graph.png)

No exemplo acima, temos que o time 4 **(T4)** possui 7 abates a mais que o time 5 **(T5)** e o time 1 conseguiu 15 abates a mais que o time 4. A partir disso, é possível inferir que o time 1 teve 22 abates a mais que o time 5 por intermédio da partida que ambos tiveram contra o time 4. Consequentemente, é possível estabelecer uma ordenação entre os times cujo critério é a quantidade de abates no campeonato.

Além disso, há a estruturação dessas relações em equações lineares, tal que **T4 - T5 = 7**, generalizando: **Time Azul** - **Time Vermelho** = **Diferença de abates.** Com essas equações organizadas, é possível resolver um sistema linear, cujo resultado é a ordenação citada anteriormente.

### Estrutura do sistema

- Sistema Px = d
- Matriz P: representa as partidas do campeonato, onde cada linha retrata uma partida e cada coluna corresponde a um time.
- Vetor x: representa o resultado da ordenação, onde cada linha corresponde a um valor geral do time em relação a todas partidas expressadas na matriz P
- Vetor d: representa as diferenças entre os times apresentadas nas partidas

### Construção da matriz P e do vetor d

A matriz P e o vetor d foram construídos com base nos arquivos csv cujos formatos são idênticos ao **Gold.csv (tabela 2)** apresentado acima. Os ids das colunas **BlueTeam** e **RedTeam**, presentes em **Gold.csv**, representam quais são as colunas da matriz P que os times correspondem, enquanto que a coluna Gold equivale ao vetor d. Nesse contexto, a matriz P terá dimensões [nº de partidas x 10], o vetor x terá dimensões [10 x 1] e o vetor d terá dimensões [nº de partidas x 1].

Por conseguinte, o sistema, dependendo da quantidade de partidas analisadas, pode ter uma solução **(1)**, nenhuma solução **(2)** ou muitas soluções **(3)**. 

**Casos**

1. Ocorrerá quando o número de partidas for igual ao número de times. Possui resposta exata.
2. Ocorrerá quando o número de partidas for maior que o número de times. Nesse caso, é necessária a utilização do método de mínimos quadrados que transforma o sistema em um caso de uma solução, resultando em uma resposta aproximada.
3. Ocorrerá quando o número de partidas for menor que o número de times. Tem infinitas soluções.

## Execução

Após o cálculo dos dados estatísticos, foi decidido que os dados analisados seriam ouro, abates e torres destruídas devido a maior quantidade relativa expressada no campeonato. Cada dado será testado ao longo do campeonato, rodada a rodada, observando apenas o primeiro e último colocado do *ranking*.

## Resultado

A seguir vem o resultado dos sistemas lineares, executados rodada a rodada, observando o melhor e o pior time em determinado critério.

### Critério de ouro

<table>
<tr><th>Tabela 4: Melhores times</th><th>Tabela 5: Piores times</th></tr>
<tr><td>

| Rodada | Id |
| --- | --- |
| 1 | 6 |
| 2 | 1 |
| 3 | 1 |
| 4 | 1 |
| 5 | 1 |
| 6 | 1 |
| 7 | 1 |
| 8 | 1 |
| 9 | 1 |
| 10 | 1 |
| 11 | 3 |
| 12 | 3 |
| 13 | 3 |
| 14 | 1 |
| 15 | 1 |
| 16 | 1 |
| 17 | 1 |
| 18 | 1 |

</td><td>

| Rodada | Id |
| --- | --- |
| 1 | 9 |
| 2 | 9 |
| 3 | 9 |
| 4 | 9 |
| 5 | 9 |
| 6 | 9 |
| 7 | 9 |
| 8 | 8 |
| 9 | 8 |
| 10 | 9 |
| 11 | 9 |
| 12 | 9 |
| 13 | 10 |
| 14 | 10 |
| 15 | 10 |
| 16 | 10 |
| 17 | 10 |
| 18 | 10 |

</td></tr> </table>

### Critério de torres destruídas

<table>
<tr><th>Tabela 6: Melhores times</th><th>Tabela 7: Piores times</th></tr>
<tr><td>

| Rodada | Id |
| --- | --- |
| 1 | 6 |
| 2 | 1 |
| 3 | 1 |
| 4 | 6 |
| 5 | 1 |
| 6 | 1 |
| 7 | 2 |
| 8 | 2 |
| 9 | 2 |
| 10 | 7 |
| 11 | 2 |
| 12 | 2 |
| 13 | 2 |
| 14 | 1 |
| 15 | 1 |
| 16 | 1 |
| 17 | 1 |
| 18 | 1 |

</td><td>

| Rodada | Id |
| --- | --- |
| 1 | 9 |
| 2 | 9 |
| 3 | 8 |
| 4 | 9 |
| 5 | 9 |
| 6 | 9 |
| 7 | 9 |
| 8 | 9 |
| 9 | 8 |
| 10 | 9 |
| 11 | 9 |
| 12 | 9 |
| 13 | 10 |
| 14 | 9 |
| 15 | 9 |
| 16 | 10 |
| 17 | 10 |
| 18 | 10 |

</td></tr> </table>

### Critério de abates

<table>
<tr><th>Tabela 8: Melhores times</th><th>Tabela 9: Piores times</th></tr>
<tr><td>

| Rodada | Id |
| --- | --- |
| 1 | 6 |
| 2 | 1 |
| 3 | 1 |
| 4 | 1 |
| 5 | 1 |
| 6 | 1 |
| 7 | 1 |
| 8 | 1 |
| 9 | 1 |
| 10 | 1 |
| 11 | 3 |
| 12 | 3 |
| 13 | 3 |
| 14 | 3 |
| 15 | 1 |
| 16 | 1 |
| 17 | 1 |
| 18 | 1 |

</td><td>

| Rodada | Id |
| --- | --- |
| 1 | 9 |
| 2 | 8 |
| 3 | 8 |
| 4 | 9 |
| 5 | 9 |
| 6 | 9 |
| 7 | 9 |
| 8 | 10 |
| 9 | 10 |
| 10 | 8 |
| 11 | 9 |
| 12 | 9 |
| 13 | 8 |
| 14 | 9 |
| 15 | 10 |
| 16 | 10 |
| 17 | 10 |
| 18 | 10 |

</td></tr> </table>

## Análise

De início vale ressaltar que o primeiro lugar da fase de grupos foi a equipe da Kabum **(id 1)** e o último colocado foi a equipe da INTZ **(id 10)**.

Em geral, todos os critérios analisados revelaram o primeiro e o último colocados da fase de grupos do campeonato. No entanto, os critérios de ouro e de abates acusaram com mais frequência o real primeiro colocado, sinal que a Kabum trabalhou com mais consistência esses critérios. Além disso, todos elegeram a Kabum como primeiro lugar, pela primeira vez, na segunda rodada do campeonato.

Em relação ao último colocado, o mesmo ocorre, todos critérios revelaram o primeiro e último colocados ao longo das rodadas. Da mesma forma, os critérios de ouro e abates acusaram com mais frequência o real último colocado. Por outro lado, houve uma discrepância no que se refere à primeira vez em que os critérios revelaram a INTZ como último lugar. Os critérios de ouro, torres e abates revelaram o último colocado nas rodadas 13, 13 e 8, respectivamente.

Para validar as aproximações feitas pelo método de mínimos quadrados, segue abaixo as tabelas de erros absolutos e relativos. Em todos os critérios analisados, os erros foram bem relevantes, tanto o absoluto quando o relativo, revelando que a solução encontrada pelo mínimos quadrados não foi tão próxima do esperado.

***Obs: Os valores estão aproximados em 3 casas decimais***

### Critério de ouro

<table>
<tr><th>Tabela 10: Erro absoluto</th><th>Tabela 11: Erro relativo</th></tr>
<tr><td>

| Rodada | Erro |
| --- | --- |
| 1 | 5.756054031998179e-15 |
| 2 | 10.024 |
| 3 | 21.882 |
| 4 | 31.694 |
| 5 | 35.102 |
| 6 | 42.039 |
| 7 | 46.899 |
| 8 | 48.806 |
| 9 | 50.399 |
| 10 | 55.491 |
| 11 | 61.207 |
| 12 | 64.198 |
| 13 | 66.743 |
| 14 | 69.990 |
| 15 | 71.602 |
| 16 | 73.785 |
| 17 | 75.671 |
| 18 | 77.327 |

</td><td>

| Rodada | Erro |
| --- | --- |
| 1 | 1.0000000000000002 |
| 2 | 0.939 |
| 3 | 0.788 |
| 4 | 0.639 |
| 5 | 0.700 |
| 6 | 0.635 |
| 7 | 0.584 |
| 8 | 0.600 |
| 9 | 0.624 |
| 10 | 0.563 |
| 11 | 0.510 |
| 12 | 0.478 |
| 13 | 0.496 |
| 14 | 0.490 |
| 15 | 0.495 |
| 16 | 0.464 |
| 17 | 0.469 |
| 18 | 0.491 |

</td></tr> </table>

### Critério de torres destruídas

<table>
<tr><th>Tabela 12: Erro absoluto</th><th>Tabela 13: Erro relativo</th></tr>
<tr><td>

| Rodada | Erro |
| --- | --- |
| 1 | 5.475099487534308e-15 |
| 2 | 5.059 |
| 3 | 14.974 |
| 4 | 21.832 |
| 5 | 23.977 |
| 6 | 27.372 |
| 7 | 31.006 |
| 8 | 31.983 |
| 9 | 33.084 |
| 10 | 35.869 |
| 11 | 40.652 |
| 12 | 42.615 |
| 13 | 43.714 |
| 14 | 45.560 |
| 15 | 46.534 |
| 16 | 48.287 |
| 17 | 49.234 |
| 18 | 49.973 |

</td><td>

| Rodada | Erro |
| --- | --- |
| 1 | 0.999 |
| 2 | 0.965 |
| 3 | 0.813 |
| 4 | 0.669 |
| 5 | 0.704 |
| 6 | 0.686 |
| 7 | 0.627 |
| 8 | 0.660 |
| 9 | 0.684 |
| 10 | 0.648 |
| 11 | 0.577 |
| 12 | 0.549 |
| 13 | 0.560 |
| 14 | 0.548 |
| 15 | 0.540 |
| 16 | 0.504 |
| 17 | 0.509 |
| 18 | 0.538 |

</td></tr> </table>

### Critério de abates

<table>
<tr><th>Tabela 14: Erro absoluto</th><th>Tabela 15: Erro relativo</th></tr>
<tr><td>

| Rodada | Erro |
| --- | --- |
| 1 | 2.8435583831733384e-15 |
| 2 | 12.965 |
| 3 | 20.818 |
| 4 | 34.227 |
| 5 | 37.291 |
| 6 | 44.482 |
| 7 | 50.106 |
| 8 | 53.889 |
| 9 | 56.444 |
| 10 | 64.401 |
| 11 | 69.076 |
| 12 | 72.916 |
| 13 | 75.493 |
| 14 | 79.791 |
| 15 | 81.727 |
| 16 | 84.916 |
| 17 | 87.520 |
| 18 | 89.305 |

</td><td>

| Rodada | Erro |
| --- | --- |
| 1 | 0.999 |
| 2 | 0.914 |
| 3 | 0.844 |
| 4 | 0.666 |
| 5 | 0.711 |
| 6 | 0.647 |
| 7 | 0.578 |
| 8 | 0.592 |
| 9 | 0.611 |
| 10 | 0.513 |
| 11 | 0.470 |
| 12 | 0.428 |
| 13 | 0.432 |
| 14 | 0.403 |
| 15 | 0.403 |
| 16 | 0.352 |
| 17 | 0.362 |
| 18 | 0.378 |

</td></tr> </table>

## Considerações finais

A realização do projeto foi pode ser separada em 4 processos: estudo, modelagem, busca dos dados e implementação. Nesse contexto, todas etapas demandaram bastante esforço, principalmente, pelo fato de haverem diferentes formas de expressar a ideia do trabalho. Dessa forma, a maior dificuldade foi o intercâmbio entre teoria, prática com dados brutos e o desenvolvimento do modelo na aplicação.

Apesar de não existir um dado objetivo acerca da vitória numa partida e da solução não ter sido tão próxima da exatidão, esses dados analisados conseguiram indicar o primeiro e o último colocado na fase de grupos antes das rodadas finais. Além disso, foi interessante a comparação entre esses critérios, uma vez que revelou uma proximidade do ouro e dos abates entre si, quando analisados rodada a rodada, enquanto que as torres destruídas tiveram um comportamento diferente, indicando o campeão com menos frequência.

A particularidade curiosa desse trabalho é que a criação de um *ranking* entre os times consegue ser feita antes mesmo dos times terem se enfrentado, além do fato de não ser uma simples ordenação de dados absolutos sem relação entre as equipes. Por fim, foi possível reforçar que aqueles times que trabalharem essas vantagens específicas durante o campeonato podem obter resultados satisfatórios na classificação da fase de grupos, embora seja possível obter a vitória por outros meios.

## Referências bibliográficas

- Statistical ranking and combinatorial Hodge theory, X. JIANG, L.-H. LIM, Y. YAO, AND Y. YE, Nov 2008. Disponível em: [https://arxiv.org/abs/0811.1067](https://arxiv.org/abs/0811.1067)
- Identificação de Parâmetros pelo Método dos Mínimos Quadrados Não Linear, Roberta de Queiroz Lima, Pontifícia Universidade Católica do Rio de Janeiro (PUC), Ago 2009. Disponível em: [http://www.puc-rio.br/pibic/relatorio_resumo2009/relatorio/mec/roberta.p](http://www.puc-rio.br/pibic/relatorio_resumo2009/relatorio/mec/roberta.p)