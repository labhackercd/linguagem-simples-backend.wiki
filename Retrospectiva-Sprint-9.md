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
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/sprint9_issues_back.png)

### _Frontend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/sprint9_issues_front.png)

As histórias planejadas para a _sprint_ foram todas entregues em sua maioria ficando apenas uma história pendente do frontend por conta dos testes, um fato muito importante dessa sprint foi a finalização da história de deploy no servidor. A cobertura de código aumentou um pouco, mas tiveram alguns problemas com testes de componentes no _frontend_.
 
## 1.2 _Burndown_
**OBS** Como houve a decisão de separar os repositórios do projeto em _frontend_ e _backend_, o ZenHub ferramenta utilizada para gerar as métricas de qualidade do processo de desenvolvimento gera _burndown_ por repositório. Para não haver retrabalho da equipe optou-se por deixar os _burndowns_ separados por repositório. 

### _Backend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/burndown_sprint9_back.png)

### _Frontend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/burndown_sprint9_front.png)

## 1.3 _Sprint daily commits_

### _Backend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/commits_sprint9_back.png)

### _Frontend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/commits_sprint9_front.png)

O gráfico de _commit_ do backend mostra que as _issues_ cadastradas foram feitas mais do meio pro fim da semana. O motivo de terem sido feitas mais pro fim da semana é que no começo da semana foram feitas as configurações do servidor, que não geram _commits_ no Github entetanto demandam um tempo considerável pra serem executadas. Já no _frontend_ algumas histórias foram aceitas sem testes, pois era necessário entregar a história e um dos membros da equipe não tinha familiaridade com testes para testá-la em tempo hábil.

## 1.4 _Velocity_

### _Backend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/velocity_sprint9_backend.png)

### _Frontend_
![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/velocity_sprint9_frontend.png)


### 1.5 Retrospectiva

![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/retrospectiva_sprint_9.png)

### 2. Análise do _Scrum Master_

A história de deploy no servidor foi finalmente finalizada o que possibilitou um desenvolvimento mais tranquilo por parte do _frontend_, agora não é mais necessário _mockar_ os dados. Os problemas relacionados aos testes em histórias do _frontend_ continuou nessa _sprint_, foram adicionados mais testes entretanto a cobertura de código ainda permaneceu a baixo dos 70%. Foi conversado com o time de desenvolvimento que seria necessário mudar algumas abordagens para melhorar isso para as próximas _sprints_

Uma das histórias do _frontend_ não foi entregue devido a não ter tido os testes necessários para ser aprovada. Essa história ficará como dívida técnica para a próxima _sprint_. É uma história que durante o desenvolvimento levantou alguns pontos importantes que apontam a necessidade de uma refatoração na arquitetura dos componentes da timeline. Existem padrões de projeto como o _Observer_ que consegue atender a necessidade da timeline e é algo que já é adotado na área da programação a tempo.