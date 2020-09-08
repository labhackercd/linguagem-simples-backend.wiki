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
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/sprint8_issues_back.png)

### _Frontend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/sprint8_issues_front.png)

As histórias planejadas para a _sprint_ foram em sua maioria entregues, apenas uma história não foi finalizada. Uma história de backend que dependia de atores externos e o critério de aceitação que a aplicação deveria ser servida em _https_. No decorrer da sprint descobrimos que o nosso servidor que gera os certificados com Letsencrypt ACMEv1 perdeu o suporte, com isso a TS13 passa a ter mais uma dependência que será uma nova TS para a sprint 9 que deverá atualizar a versão para o ACMEv2.
 
## 1.2 _Burndown_
**OBS** Como houve a decisão de separar os repositórios do projeto em _frontend_ e _backend_, o ZenHub ferramenta utilizada para gerar as métricas de qualidade do processo de desenvolvimento gera _burndown_ por repositório. Para não haver retrabalho da equipe optou-se por deixar os _burndowns_ separados por repositório. 

### _Backend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/burndown_sprint8_back.png)

### _Frontend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/burndown_sprint8_front.png)

## 1.3 _Sprint daily commits_

### _Backend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/commits_sprint8_back.png)

### _Frontend_

O gráfico de _commit_ do backend mostra que as duas _issues_ cadastradas foram feitas logo no começo da semana, o resto da semana ficou por conta do estudo da atualização do Letsencrypt ACMEv1 para o ACMEv2, dos pedidos a terceiros de liberação de firewall das máquinas e de endpoints necessários para a aplicação documentada na [TS13](https://github.com/labhackercd/linguagem-simples-backend/issues/48).

## 1.4 _Velocity_

### _Backend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/velocity_sprint8_backend.png)

### _Frontend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/velocity_sprint8_frontend.png)


### 1.5 Retrospectiva

![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/retrospectiva_sprint_8.png)

### 2. Análise do _Scrum Master_

A história de deploy no servidor que começou a ser resolvida na 6 _sprint_ ainda não foi finalizada. Devido ao fato de depender de atores externos para as configurações específicas que precisam ser realizadas no servidor, estas alterações foram solicitadas aos setores responsáveis entretanto não foi possível ser realizada até o fim da sprint 8. Também foi detectada a necessidade de criar uma nova TS para atualizar a versão do Letsencrypt que está em nosso servidor que gera os certificados para as aplicações em _https_.

Nas histórias do front houve uma queda na cobertura de testes, como solução foram criadas duas novas histórias para refatoração do código a [TS12-RefatorarTimeline](https://github.com/labhackercd/linguagem-simples-front/pull/75) e a [TS12-RefatorarTimelineAux](https://github.com/labhackercd/linguagem-simples-front/pull/79), as conclusões e explicações sobre a queda de corbertura e da manutenabilidade foram explicadas nos comentários das _issues_:
[Comentário 1](https://github.com/labhackercd/linguagem-simples-front/pull/75#issuecomment-685975064)
[Comentário 2](https://github.com/labhackercd/linguagem-simples-front/pull/79#issuecomment-687367239)
[Comentário 3](https://github.com/labhackercd/linguagem-simples-front/pull/67#issuecomment-683033803)