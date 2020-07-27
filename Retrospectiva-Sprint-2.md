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
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/pontosCompletoBack2.png)

### _Frontend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/pontosCompletoFront2.png)

As histórias planejadas para a _sprint_ de devops foram entregues, entretanto houve uma história de integração do _frontend_ com as ferramentas de análise estática que não foi entregue durante a sprint. Todas as demais histórias foram entregues e finalizadas o que demonstrou que o estudo inicial feito pela equipe apresentou resultados.

## 1.2 _Burndown_
**OBS** Como houve a decisão de separar os repositórios do projeto em _frontend_ e _backend_, o ZenHub ferramenta utilizada para gerar as métricas de qualidade do processo de desenvolvimento gera _burndown_ por repositório. Para não haver retrabalho da equipe optou-se por deixar os _burndowns_ separados por repositório. 

### _Backend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/BurnDownBack2.png)

### _Frontend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/BurnDownFront2.png)

Toda as histórias foram entregues dentro do prazo estipulado, os pontos começaram a ser queimados no meio para o fim da semana por conta de muitas das histórias demandarem um estudo inicial de como seriam feitas.

## 1.3 _Sprint daily commits_

### _Backend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/CommitsBack2.png)

### _Frontend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/CommitsFront2.png)

Os gráficos de _commit_ mostram que a equipe de fato começou a implementar as histórias no meio da _sprint_ devido ao estudo que foi necessário no começo da sprint, mas devido aos estudos realizados no começo da _sprint_ quando o time de desenvolvimento começou a realizar a codificação as histórias foram quase todas fechadas rapidamente.

## 1.4 _Velocity_
**OBS** Do mesmo modo que o _burndown_ é separado por repositório o _velocity_ também ficou separado por repositório devido a forma como o ZenHub coleta essa métrica. 

### _Backend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/VelocityBack2.png)

### _Frontend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/VelocityFront2.png)

Como houve apenas uma sprint o velocity ainda não consegue refletir de fato a quantidade de pontos que a equipe consegue entregar em uma sprint. Com o passar das sprints essa métrica mostrará quantitativamente a força de trabalho que a equipe de desenvolvimento tem.

### 1.5 Retrospectiva

![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/retrospectiva2.png)

### 2. Análise do _Scrum Master_

O time de desenvolvimento analisou que algumas atividades ficaram subestimadas demandando mais tempo que o planejado no _planning poker_. As atividades que demandaram mais tempo que o esperado foram referente a configuração das ferramentas de análise estática, essa demora ocorreu pela decisão dos testes serem executados no Travis dentro do mesmo container utilizado para desenvolvimento. A equipe nunca tinha feito os testes serem executados dessa forma, portanto não tinha o conhecimento para fazer as configurações isso demandou um tempo de estudo.

Ocorreu a discussão de deixar documentado como foi o processo de implementação das técnicas e práticas de devops que foram adotadas para que em futuros projetos possam servir de base. Isso é algo que a equipe de desenvolvimento ainda está analisando devido ao fato de tomar certo tempo e nem sempre todas os projetos seguirem a mesma linha.

Os restultados desta sprint se mostraram satisfatórios, na retrospectiva quando foi apresentado ao _Product Owner Interno_ o motivo da construção do projeto seguindo os princípios de devops o mesmo se mostrou muito satisfeito e entusiasmado. Foi algo que ele sempre priorizou é a qualidade do produto que será entregue pela equipe de desenvolvimento, então se fazia necessário aplicar todas as técnicas que foram elencadas para esta segunda _sprint_.