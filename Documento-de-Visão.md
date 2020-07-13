# Histórico de Versões

# Sumário

1. [Introdução](#1)
    - 1.1 [Propósito](#1_1)
    - 1.2 [Escopo](#1_2)
    - 1.3 [Definições, acrônimos e abreviações](#1_3)
    - 1.4 [Visão Geral](#1_4)
2. [Posicionamento](#2)
    - 2.1 [Oportunidade de Negócio](#2_1)
    - 2.2 [Descrição do Problema](#2_2)
3. [Descrições da parte interessada e dos Usuários](#3)
    - 3.1 [Resumo dos Usuários](#3_1)
    - 3.2 [Ambiente do Usuário](#3_2)
    - 3.3 [Perfis dos Envolvidos](#3_3)
    - 3.4 [Perfis dos Usuários](#3_4)
    - 3.5 [Principais Necessidades dos Usuários ou dos Envolvidos](#3_5)
4. [Visão Geral do Produto](#4)
5. [Recursos do Produto](#5)
6. [Restrições](#6)
    - 6.1 [Restrições de Design](#6_1)
    - 6.2 [Restrições de Implementação](#6_2)
    - 6.3 [Restrições de Segurança](#6_3)
    - 6.4 [Restrições de Uso](#6_4)

___

### 1.<a name="1"> Introdução</a>

##### 1.1<a name ="1_1"> Propósito</a>

O documento presente tem a finalidade de apresentar e estabelecer uma visão ampla sobre a aplicação Linguagem Simples de modo a deixar claro sua proposta, características e utilidade.

##### 1.2<a name="1_2"> Escopo</a>

Este projeto tem como finalidade um painel interativo para criação, edição e gestão de publicações do ACOMPANHE, com acesso rápido a informações e conteúdos produzidos pela casa e por canais de interesse.

##### 1.3<a name=1_3> Definições, acrônimos e abreviações</a>

* SEMID - Secretaria de Participação, Interação e Mídias Digitais
* LABHacker - Laboratório Hacker da Câmara dos Deputados

##### 1.4 <a name="1_5"> Visão geral</a>
 Este documento é dividido em 7 tópicos descrevendo os detalhes das características do software proposto.
Sendo dividido em:

* **Introdução:** no qual é introduzido os detalhes gerais sobre a visão do projeto;
* **Posicionamento:** descrevendo o problema e a oportunidade de negócio;
* **Descrições dos Envolvidos e dos Usuários:** esta seção descreve o perfil das partes interessadas no projeto;
* **Visão Geral do Produto:** Esta seção fornece uma visualização de alto nível das capacidades do produto, interfaces para outros aplicativos e configurações dos sistemas;
* **Recursos do Produto:** breve descrição dos recursos do produto;
* **Restrições:** as restrições de *design*, restrições externas, como requisitos operacionais ou regulamentares;

___

### 2. <a name="2"> Posicionamento</a>

##### 2.1 <a name="2_1"> Oportunidade de Negócio</a>
Atualmente, um jornalista servidor da SEMID tem dificuldade para encontrar rapidamente os conteúdos que são necessários para realizar a cobertura em tempo real de uma sessão de plenário ou comissão.

O projeto Linguagem Simples oferecerá uma automatização do processo de busca e publicação dos conteúdos referentes a uma cobertura de transmissão da sessão de plenário ou comissão.

##### 2.2 <a name="2_2"> Descrição do problema</a>

|**O problema de**| **cobertura de transmissão de uma sessão de maneira simples para o cidadão** |
|:---|:---|
|**afeta**| O jornalista servidor da SEMID |
|**cujo impacto é**| tempo que se gasta para organizar e cobrir uma sessão |
|**uma boa solução seria**| um sistema que possibilitasse de maneira simples fácil gerenciar e cobrir uma sessão  de plenária ou comissão|
___

### 3. <a name="3">Descrições da parte interessada e dos Usuários</a>


Nome|Descrição|Responsabilidade
--|--|--
Equipe de Desenvolvimento | Desenvolvedores do LABHacker. | Gestão, Desenvolvimento, Testes, Documentação e Implementação do Software.
_Product Owner Interno_ | Servidor da Câmara dos Deputados alocado no LABHacker | Entender as regras de negócios internas da Câmara dos Deputados e remover empecilhos de negócios
_Product Owner Externo_| Servidor da Câmara dos Deputados alocado no SEMID| Esclarecer os requisitos, validar o software e resolver problemas de negócio junto com o _Product Owner Interno_. 
Cliente | Jornalistas servidores da Câmara do Deputados alocados na SEMID	| Esclarecer os requisitos e validar o software.


##### 3.1 <a name="3_1">Resumo dos Usuários</a>

Nome|Descrição
-|-
Jornalista| Pessoa que realiza a cobertura da sessão de plenário ou comissão 
Administrador | Pessoa que realiza configurações na ferramenta de dashboard

##### 3.2 <a name="3_2">Ambiente do Usuário</a>

<p align = "justify">O sistema será utilizado nos <i>browsers</i> Google Chrome, Safari, Firefox, Opera e Edge.</p>

##### 3.3 <a name="3_3">Perfis dos Envolvidos</a>

###### 3.3.1 Equipe de Desenvolvimento

Representante|Erivânio Vasconselos, João Paulo, Teógenes Moura, Thiago Nogueira.
-|-
**Descrição**|Desenvolvedores.
**Responsabilidade**|Desenvolvimento, Testes, Documentação, Implementação do *software* e Gerenciamento.
**Critérios de Sucesso**|Finalizar o desenvolvimento e realizar entrega do *software* em tempo estipulado.
**Envolvimento**|Alto.
**Problemas/Comentários**| Um dos envolvidos nessa área será responsável por ser o _Scrum Master_ e remover os empecilhos da equipe de desenvolvimento


###### 3.3.2 _Product Owner Interno_

Representante| Frederico Schmidt
-|-
**Descrição**| É o responsável do LABHacker por gerir e acompanhar toda a parte de negócio
**Tipo**| Servidor da Câmara dos Deputados alocado no LABHacker
**Responsabilidade**|Auxilia a entender as regras de negócio interna, validar o *software* e remove empecilhos negociais.
**Critérios de Sucesso**|Conseguir passar de maneira clara os requisitos e auxiliar o time de desenvolvimento removendo barrerias relacionadas ao negócio.
**Envolvimento**|Alto.
**Problemas/Comentários**| Por negociar com diversas outras áreas pode acabar tendo o planejamento atrasado pelo fluxo de trabalho de outras áreas

###### 3.3.3 Product Owner Externo

Representante| Carolina Lindem
-|-
**Descrição**| É o demandante da solução
**Tipo**| Servidor da Câmara dos Deputados alocado na SEMID
**Responsabilidade**|Estabelecer os requisitos, validar o *software* e resolver demandas internas que sejam de negócio.
**Critérios de Sucesso**|Conseguir passar de maneira clara os requisitos.
**Envolvimento**|Alto.
**Problemas/Comentários**| Por se tratar de uma pessoa de outro setor, pode ser que exita incompatibilidade de horário para reunião


##### 3.4 <a name="3_4">Perfis dos Usuários</a>

###### 3.4.1 Jornalista

Representante|Jornalistas.
-|-
**Descrição**| Pessoa responsável por cobrir a sessão de plenário ou comissão
**Critérios de Sucesso**| Usuário conseguir de maneira simples e rápida realizar uma cobertura em tempo real.
**Envolvimento**|Alto.

###### 3.4.2 Administrador

Representante| Administrador.
-|-
**Descrição**| Pessoa responsável por definir quais serão os materiais que serão publicados relacionado a cobertura
**Critérios de Sucesso**| Usuário conseguir de maneira simples e rápida realizar uma cobertura em tempo real.
**Envolvimento**|Alto.


##### 3.5 <a name="3_5">Principais Necessidades dos Usuários ou dos Envolvidos</a>

Necessidade|Interesse|Solução Atual|Solução Proposta
-|-|-|-
|  |  |  |


### 4. <a name="4">Visão Geral do Produto</a>

<p align = "justify"></p>
___

### 5. <a name="5">Recursos do Produto</a>

O sistema oferece as seguintes funcionalidades aos usuários:

* Facilitar, para o jornalista , o envio de informações relacionadas a cobertura de uma sessão de plenário ou comissão;
* Facilitar, para o administrador, gerenciamento de conteúdo enviado pelos jornalistas;
* Facilitar, para o administrador, a publicação de informações relacionadas a cobertura de uma sessão de plenário ou comissão;
* Otimizar o tempo gasto pelo administrador durante a cobertura de uma sessão de plenário ou comissão;
* Disponibilizar para o administrador uma maneira fácil de acompanhar o Twitter de alguns deputados específicos.


___

### 6. <a name="6">Restrições</a>

##### 6.1 <a name="6_1">Restrições de Design</a>

<p align = "justify"></p>

##### 6.2 <a name="6_2">Restrições de Implementação</a>

<p align = "justify">O sistema será desenvolvido utilizando a linguagem Python e o <i>framework</i> Django e React. Além disso, o sistema será desenvolvido com base no modelo de arquitetura conhecido como <i>MTV</i> onde a parte de View será de responsabilidade do React</p>

##### 6.3 <a name="6_3">Restrições de Segurança</a>

<p align = "justify"></p>

##### 6.4 <a name="6_4">Restrições de Uso</a>

<p align = "justify"></p>

___
