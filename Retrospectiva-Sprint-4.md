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

Nesta sprint conseguimos finalizar todas as histórias previstas, incluindo as histórias de dívida técnica da Sprint 3. A comunicação entre os times de desenvolvimento, designer e product owner ocorreu muito bem.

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
Porém a equipe trabalhou de forma continua durante toda a semana, evoluindo a cada dia no desenvolvimento das histórias

## 1.4 _Velocity_
**OBS** Do mesmo modo que o _burndown_ é separado por repositório o _velocity_ também ficou separado por repositório devido a forma como o ZenHub coleta essa métrica. 

### _Backend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/velocity_sprint3_backend.png)

### _Frontend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/velocity_sprint3_front.png)

Como houve apenas três sprints o velocity ainda não consegue refletir de fato a quantidade de pontos que a equipe consegue entregar em uma sprint. Com o passar das sprints essa métrica mostrará quantitativamente a força de trabalho que a equipe de desenvolvimento tem.

### 1.5 Retrospectiva

![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/retrospectiva_sprint_3.png)

### 2. Análise do _Scrum Master_

O time de desenvolvimento conseguiu estimar melhor as histórias para esta sprint, assim como fez uma melhor escolha na priorização das mesmas não tendo problemas de dependências entre histórias que se tornassem empecilhos para as histórias. No frontend foram realizadas histórias base para o desenvolvimento das próximas como autenticação e dashboard, e o backend conseguiu finalizar o proxy necessário para enviar dados ao frontend a partir de API's internas da câmara.