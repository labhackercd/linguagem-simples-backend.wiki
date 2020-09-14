**Número da _Sprint_**: 9

**Data de Início**: 07/09/2020

**Data de Término**: 11/09/2020

**Duração**: Uma Semana

**Pontos Planejados**: 68

**Pontos Adicionados**: 10

**Pontos Totais**: 78

-------
[1. Papéis](#1-papéis)

[2. Priorização](#2-priorização)

[3. Histórias da _Sprint_](#3-histórias-da-sprint)

-------

## 1. Papéis

|               Membro              |           Função           |
|:---------------------------------:|:-------------------------:|
| Erivânio Vasconselos | Desenvolvedor |
| João Paulo     |  Desenvolvedor  |
| Teógenes Moura    | Desenvolvedor |
| Thiago Nogueira Freire            | _Scrum Master_ |

## 2. Priorização

Nesta sprint as histórias do backend e frontend são compartilhadas, tornando boa parte do desenvolvimento do frontend dependendo da API do Linguagem Simples. Por conta destas características foi decidio que aconteceria pareamento entre as partes envolvidas quando necessário para que a história consiga ser realizada mais rapidamente.

No total foram prorizadas um total de 8 histórias, sendo 5 histórias para a equipe de frontend e 3 histórias para a equipe de backend. Sendo 23 pontos para a equipe de _backend_ e 55 pontos no _frontend_, com um total de 78 pontos.

No fim da _sprint_ 8 obtivemos a liberação e configuração do servidor onde ficará hospedado a aplicação do Linguagem Simples. Devido a migração de para o ambiente de produção foram necessárias algumas histórias para configuração do protocolo HTTPS nas urls do projeto e também configurar o projeto para poder rodar localmente com configuração HTTP.

Foi levantado um ponto junto aos desenvolvedores do _frontend_ que só seria aceito história que fossem testadas e fizessem a porcentagem da cobertura de código aumentar. Foi um problema que estava acontecendo em outras _sprints_ anteriores e estava impactando diretamente a qualidade do código. Foi acordado que esta _sprint_ os testes terão um foco maior que as anteriores.

## 3. Sprint Stories

### Backend

- [TS13-DeployProdução](https://github.com/labhackercd/linguagem-simples-backend/issues/48) [Dívida Técnica da sprint 6]
- [TS19-ConfigurarLetsEncryptV2](https://github.com/labhackercd/linguagem-simples-backend/issues/67)
- [TS20-ConfigurarRequestsTLS](https://github.com/labhackercd/linguagem-simples-backend/issues/68)

### Frontend

- [US27-SincronizarTrechosSessao](https://github.com/labhackercd/linguagem-simples-front/issues/73) [Dívida Técnica da sprint 8]
- [US28-AdicionarConteudoNaTimeline](https://github.com/labhackercd/linguagem-simples-front/issues/80)
- [US29-InformacoesPlenario](https://github.com/labhackercd/linguagem-simples-front/issues/81)
- [TS13-CorrigirDelayCaixaDeTexto](https://github.com/labhackercd/linguagem-simples-front/issues/83)
- [TS14-ConectarConteudoAoServidor](https://github.com/labhackercd/linguagem-simples-front/issues/86)

