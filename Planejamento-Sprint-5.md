**Número da _Sprint_**: 5

**Data de Início**: 10/08/2020

**Data de Término**: 14/08/2020

**Duração**: Uma Semana

**Pontos Planejados**: 

**Pontos Adicionados**: 

**Pontos Totais**:

-------
[1. Papéis](#1-papéis)

[2. Priorização](#2-priorização)

[3. Histórias da _Sprint_](#3-histórias-da-sprint)

-------

## 1. Papéis

|               Membro              |           Função           |
|:---------------------------------:|:-------------------------:|
| Erivânio Vasconselos | Desenvolvedor |
| João Paulo     | Desenvolvedor  |
| Teógenes Moura    | _Scrum Master_ |
| Thiago Nogueira Freire            | Desenvolvedor |

## 2. Priorização

Para a _sprint_ dessa semana, o objetivo das equipes de _frontend_ e _backend_ é começar a integrar ambas as partes para que no final da sprint o projeto já possua um fluxo básico para o usuário final. Deste modo, as histórias do _backend_ e do _frontent_ possuem relações, devendo ser executadas com atenção em relação a integração entre ambas as partes. Temos dois modos de interação do _frontend_ com o _backend_: O front consumindo dados providos pelo proxy provido pelo time de _backend_, e a submissão de novos dados pelo time de _frontend_ para o de _backend_ (como por exemplo texto, vídeos e imagens). Para esta semana decidimos priorizar a integração básica entre as partes, de modo que a história do frontend relacionada a submeter um novo conteúdo por meio do componente "Nova atualização" deverá enviar apenas informação textual para o _endpoint_ correspondente no _backend_. Do mesmo modo, a história relacionada a criar uma nova sessão deverá conectar-se com o endpoint necessário para que uma nova sessão seja criada com id correto e o usuário ser redirecionado para a página correta. Além disso, para desacoplar o fluxo de trabalho, principalmente da equipe de _backend_ dos terminais físicos localizados no laboratório hacker, no começo da sprint será realizado o pedido, junto a DITEC, de um novo nome de domínio e de um servidor para que o projeto começe a rodar já no local onde deverá ser mantido a longo prazo.

No total foram prorizadas um total de X histórias, sendo 3 histórias para a equipe de frontend e X histórias para a equipe de backend. Sendo 10(Falta atualizar) pontos para a equipe de backend e 34 pontos no frontend, com um total de 44 pontos.

## 3. Sprint Stories

### Backend

- [US02-RecuperarSenha](https://github.com/labhackercd/linguagem-simples-backend/issues/11)
- [TS10-ConfigurarFiltrosAPI](https://github.com/labhackercd/linguagem-simples-backend/issues/17)
- [US11-AdicionarCamposPublicacao](https://github.com/labhackercd/linguagem-simples-backend/issues/42)

### Frontend

- [US07-AtualizaçãoFeed](https://github.com/labhackercd/linguagem-simples-front/issues/7)
- [US10-VisualizarDashboardSessão](https://github.com/labhackercd/linguagem-simples-front/issues/10)
- [US11-TelaDashboard ](https://github.com/labhackercd/linguagem-simples-front/issues/11)
