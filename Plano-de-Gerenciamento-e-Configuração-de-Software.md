# Histórico de Revisões
|Data|Versão|Descrição|Autor|
|---|---|---|---|
|   |   |   |   |

***

# Sumário
[1. Introdução](https://github.com/labhackercd/linguagem-simples/wiki/_new#1-introdu%C3%A7%C3%A3o)

[2. Ferramentas](https://github.com/labhackercd/linguagem-simples/wiki/_new#2-ferramentas)

[3. Diagrama de integração entre as ferramentas](https://github.com/labhackercd/linguagem-simples/wiki/_new#3-diagrama-de-integra%C3%A7%C3%A3o-entre-as-ferramentas)

[4. Políticas](https://github.com/labhackercd/linguagem-simples/wiki/_new#4-pol%C3%ADticas)

[5. Uso de Issues](https://github.com/labhackercd/linguagem-simples/wiki/_new#5-uso-de-issues)

***

## 1. Introdução
O presente documento tem como objetivos definir as ferramentas que serão utilizadas durante o desenvolvimento do software servindo de suporte para o mesmo. Aqui será abordado também como será os procedimentos de gerência e configuração de software que será seguida no projeto.

***

## 2. Ferramentas
|Ferramenta|Versão|Descrição|
|---|---|---|
|Django|3.0.8|Framework para desenvolvimento backend|
|React|16.13.1|Framework para desenvolvimento frontend|
|PostgreSQL|12|Banco de dados|
|Docker|19.03.6|Ferramenta de isolamento de ambiente|
|Docker-Compose|1.25.5|Ferramenta de gerenciamento de containers Docker|

### 2.1 Django
Framework voltado para desenvolvimento web, utiliza-se da tecnologia de Python. A escolha desta framework se deu por ela atender todas as necessidades do cliente, ótima documentação e experiência da equipe.

### 2.2 React
O React é uma biblioteca JavaScript de código aberto com foco em criar interfaces de usuário em páginas web. É mantido pelo Facebook, Instagram, outras empresas e uma comunidade de desenvolvedores individuais.

### 2.3 PostgreSQL
Ferramenta gerenciadora de banco de dados escolhida pela equipe. A escolha da ferramenta se deu pelo fato da mesma atender as necessidades do projeto e já ter sido utilizada anteriormente pelos integrantes em outros projetos mostrando um resultado satisfatório.

### 2.4 Docker
O Docker é um plataforma que permite que a criação, execute e faça deploy de containers. De maneira simples, um container é o empacotamento da sua aplicação mais as dependências dela. A plataforma será utilizada para executar a aplicação sem precisar instalar as dependências de forma direta em uma máquina, assim facilitando o desenvolvimento quando o deploy para o ambiente de produção.

### 2.5 Docker-Compose
Ferramenta utilizada para a criação de ambientes isolados, que execute e faça deploy de containers. De maneira simples, um container é o empacotamento da sua aplicação mais as dependências dela. A plataforma será utilizada para executar a aplicação sem precisar instalar as dependências de forma direta em uma máquina, assim facilitando o desenvolvimento quando o deploy para o ambiente de produção.

***

## 3. Diagrama de integração entre as ferramentas

***

## 4. Políticas
### 4.1 Política de Commits
Os commits devem ser feitos de forma sucinta descrevendo o que foi feito, portanto o commit deve ser atômico descrevendo a funcionalidade que foi implementada. Cada commit deve ser ligado a alguma issue aberta no repositório do projeto, logo é necessário iniciar o commit com uma hash indicando qual a issue que o commit está relacionada. As issues representarão casos de uso durante a primeira release e história de usuário na segunda release. A mensagem deve seguir o seguinte padrão: <#(Número da Issue) - Mensagem com a primeira letra da frase maiúscula, verbo no gerúndio, terminando com ponto final.>.

* Exemplo: “#1 - Creating user structure.”

### 4.2 Política de Branches
O repositório do projeto contará com duas branches principais para o desenvolvimento, sendo elas: master e dev, e as branches auxiliares contendo as funcionalidades desenvolvidas.

A branch master conterá a versão estável do produto, tendo seu conteúdo proveniente da branch de desenvolvimento (dev) após a aprovação do pull request.Por decisões de projeto, nenhum commit poderá ser feito pelos membros diretamente na branch master.

A branch dev será utilizada para o desenvolvimento do produto, onde a integração das funcionalidades desenvolvidas pela equipe nas branches auxiliares ocorrerá.

As branches auxiliares serão utilizadas para o desenvolvimento das funcionalidades.Essas branches serão nomeadas de acordo com a rastreabilidade e na língua inglesa, tendo o seu padrão de acordo com a metodologia adotada no momento.

Na metodologia tradicional, o nome das branches auxiliares seguirão o padrão de casos de uso.O formato será: UC< número do caso de uso conforme foram priorizados >-< Descrição breve composta pelo nome do caso de uso sempre iniciado com letra maiúscula e em inglês >.

* Exemplo : "UC01-UseCase".

Na metodologia ágil, o nome das branches auxiliares seguirão o padrão de histórias de usuário.O formato será: US< número da história>-< Nome definido para a história pela equipe >.

* Exemplo : "US01-UserStories".

Os bugs seguirão o formato padrão no projeto: Bug-< Nome do bug> e dentro dele uma descrição do problema e se necessário o fluxo que levou até o bug.

* Exemplo : "Bug-LoginName".

### 4.3 Política de Merging
O histórico deve ser sempre limpo e simples. Dito isso, antes de realizar o merge, deve ser feito o rebase na branch que receberá as alterações:
    
    [meu-branch] $ git fetch
    [meu-branch] $ git rebase origin/master
    # então merge

Isto resulta em um branch que pode ser diretamente aplicado no final do branch "dev" e resulta em um histórico bem simples.
Se seu branch inclui mais de um commit, não faça merge como um branch avançado:

    # bom - garante que o commit de merge seja criado
    $ git merge --no-ff meu-branch
    
    # ruim
    $ git merge meu-branch

Se o pull request for aceito pelo Github, usar o _squash and merge_ ao invés do _merge_.
### 4.4 Política de Aprovação do Código
Após o término da funcionalidade, seja ela um caso de uso ou uma história de usuário, o membro responsável por tal funcionalidade deve integrar a branch da funcionalidade a branch dev e requerer um pull request da dev para a branch principal (master), onde o nome do pull request deverá ser igual ao nome da funcionalidade desenvolvida.

O código do pull request deverá ser analisado por algum dos membros da equipe e caso cumpra as especificações do caso de uso o código será integrado a branch principal.

## 5. Uso de Issues
As issues do github serão usadas para se ter um maior controle sobre o que se é desenvolvido, portanto na metodologia tradicional as issues representarão os casos de uso e na metodologia ágil as issues representarão as histórias de usuário.

Na metodologia tradicional as issues serão cadastradas usando o seguinte padrão: UC< número do caso de uso conforme foram priorizados >-< Descrição breve composta pelo nome do caso de uso sempre iniciado com letra maiúscula e em inglês >.

* Exemplo : "UC01-UseCase".

Na metodologia ágil também serão cadastradas as tasks e os critérios de aceitação de cada história de usuário, além dessa ser especificada em voz de usuário. A especificação da história de usuário seguirá o seguinte padrão: Eu, como desejo , para .

* Exemplo: “Eu, como gerente, desejo cadastrar novos produtos, para manter meu estoque sempre atualizado.”

O nome das issues seguirão o padrão de histórias de usuário.O formato será: US< número da história>-< Nome definido para a história pela equipe >.

* Exemplo : "US01-UserStories".