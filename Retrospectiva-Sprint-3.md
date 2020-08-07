------

[1. Indicadores de Qualidade do Processo](#1-indicadores-de-qualidade-do-processo)

* [1.1 Fechamento da _Sprint_](#11-fechamento-da-sprint)
* [1.2 _Burndown_](#13-burndown)
* [1.3 Gráfico de _commits_](#14-grafico-de-commits)
* [1.4 _Velocity_](#15-velocity)
* [1.5 Retrospectiva](#16-retrospectiva)

[2. Análise do _Scrum Master_](#4-análise-do-scrum-master) 


------

# 1. Indicadores de Qualidade do Processo

## 1.1 Fechamento da _Sprint_

### _Backend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/sprint3_issues_back.png)

### _Frontend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/sprint3_issues_front.png)

Algumas histórias acabaram ficando como dividas técnicas para a sprint 4, sendo as do backend por motivos de força maior onde é necessário aguardar uma definição de arquitetura com os stakeholders e histórias do frontend não foram finalizadas totalmente.

## 1.2 _Burndown_
**OBS** Como houve a decisão de separar os repositórios do projeto em _frontend_ e _backend_, o ZenHub ferramenta utilizada para gerar as métricas de qualidade do processo de desenvolvimento gera _burndown_ por repositório. Para não haver retrabalho da equipe optou-se por deixar os _burndowns_ separados por repositório. 

### _Backend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/burndown_sprint3_back.png)

### _Frontend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/burndown_sprint3_front.png)

O Burndown acabou não refletindo o real andamento do projeto, pois a ferramenta ZenHub acaba não lidando bem com a existência de dívidas técnicas no cálculo.

## 1.3 _Sprint daily commits_

### _Backend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/commits_sprint3_back.png)

### _Frontend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/commits_sprint3_front.png)

Os gráficos de _commit_ mostram que a equipe de fato começou a implementar as histórias no meio da _sprint_ devido ao estudo que foi necessário no começo da sprint, mas devido aos estudos realizados no começo da _sprint_ quando o time de desenvolvimento começou a realizar a codificação as histórias foram quase todas fechadas rapidamente. Porém os commits acabam sendo o squash merge, o que somente acontece no pull request e não reflete a realidade da realização de commits.

## 1.4 _Velocity_
**OBS** Do mesmo modo que o _burndown_ é separado por repositório o _velocity_ também ficou separado por repositório devido a forma como o ZenHub coleta essa métrica. 

### _Backend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/velocity_sprint3_backend.png)

### _Frontend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/velocity_sprint3_front.png)

Como houve apenas duas sprints o velocity ainda não consegue refletir de fato a quantidade de pontos que a equipe consegue entregar em uma sprint. Com o passar das sprints essa métrica mostrará quantitativamente a força de trabalho que a equipe de desenvolvimento tem.

### 1.5 Retrospectiva

![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/retrospectiva_sprint_3.png)

### 2. Análise do _Scrum Master_

O time de desenvolvimento analisou que algumas atividades ficaram subestimadas demandando mais tempo que o planejado no _planning poker_. As atividades que demandaram mais tempo que o esperado foram referente a configuração das ferramentas de análise estática, essa demora ocorreu pela decisão dos testes serem executados no Travis dentro do mesmo container utilizado para desenvolvimento. A equipe nunca tinha feito os testes serem executados dessa forma, portanto não tinha o conhecimento para fazer as configurações isso demandou um tempo de estudo.

Algumas histórias acabaram não podendo ser finalizadas por não terem alguns empecilhos previstos anteriormente, não sendo possível prosseguir em seu desenvolvimento pois teriam diferentes meios de serem implementadas porém essa decisão deveria ser compartilhada com outros setores ficando assim essas histórias como dividas técnicas e ficou decidido que será implementado um proxy para serem finalizadas.