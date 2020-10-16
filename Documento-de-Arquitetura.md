## Controle de Versão
| Data        | Versão           | Descrição  |  Autor
| ------------- |:-------------:| :-------------:| -----:|
| 10/07         | 1.0           | Estrutura básica do Documento | Teo |
| 16/10         | 1.1           | Diagrama de classes | Erivânio |

## Sumário

**Introdução**

1. [Introdução](https://github.com/labhackercd/linguagem-simples/wiki/Documento-de-Arquitetura#1-introducao)
    * 1.1 [Finalidade](https://github.com/labhackercd/linguagem-simples/wiki/Documento-de-Arquitetura#1_1)
    * 1.2 [Escopo](https://github.com/labhackercd/linguagem-simples/wiki/Documento-de-Arquitetura#1_2)
    * 1.3 [Visão Geral](https://github.com/labhackercd/linguagem-simples/wiki/Documento-de-Arquitetura#1_3)
    * 1.4 [Definições, Acrônimos e Abreviações](https://github.com/labhackercd/linguagem-simples/wiki/Documento-de-Arquitetura#1_4)
    * 1.5 [Referências](https://github.com/labhackercd/linguagem-simples/wiki/Documento-de-Arquitetura#1_5)

2. [Visão Geral](https://github.com/labhackercd/linguagem-simples/wiki/Documento-de-Arquitetura#2)

3. [Representação de Arquitetura](https://github.com/labhackercd/linguagem-simples/wiki/Documento-de-Arquitetura#3)
    
* 3.1 [Metas](https://github.com/labhackercd/linguagem-simples/wiki/Documento-de-Arquitetura#3_1)  
    
* 3.2 [Restrições](https://github.com/labhackercd/linguagem-simples/wiki/Documento-de-Arquitetura#3_2)  
   
4. [Visão de Caso de Uso](https://github.com/labhackercd/linguagem-simples/wiki/Documento-de-Arquitetura#4)

* 4.1 [Atores](https://github.com/labhackercd/linguagem-simples/wiki/Documento-de-Arquitetura#4_1)
* 4.2 [Diagrama de Casos de Usos](https://github.com/labhackercd/linguagem-simples/wiki/Documento-de-Arquitetura#4_2)
* 4.3 [Descrições de Casos de usos](https://github.com/labhackercd/linguagem-simples/wiki/Documento-de-Arquitetura#4_3)

5. [Visão Lógica](https://github.com/labhackercd/linguagem-simples/wiki/Documento-de-Arquitetura#5)

* 5.1 [Visão Geral](https://github.com/labhackercd/linguagem-simples/wiki/Documento-de-Arquitetura#5_1)
* 5.2 [Visão de Implantação](https://github.com/labhackercd/linguagem-simples/wiki/Documento-de-Arquitetura#5_2)
* 5.3 [Pacotes de Design Significativos do Ponto de Vista da Arquitetura](https://github.com/labhackercd/linguagem-simples/wiki/Documento-de-Arquitetura#5_3)

6. [Desempenho](https://github.com/labhackercd/linguagem-simples/wiki/Documento-de-Arquitetura#6)

7. [Qualidade](https://github.com/labhackercd/linguagem-simples/wiki/Documento-de-Arquitetura#7)

## 1. Introdução

### 1.1 Finalidade

Este documento apresenta e explica as principais decisões de arquitetura tomadas para o projeto Linguagem Simples, do Laboratório Hacker da Câmara dos Deputados. Abordamos a escolha de utilizar o Django REST Framework em conjunto com o ReactJS, e explicamos o porque se trata de uma arquitetura que permite o baixo acoplamento dos módulos e a fácil reutilização de código, além da possibilidade de oferecer código mais fácil de ser dado manutenção por outros agentes que não os próprios desenvolvedores.

### 1.2 Escopo

O escopo deste documento é apresentar a arquitetura utilizada para o projeto Linguagem Simples da Câmara dos Deputados, incluindo frameworks de desenvolvimento e testes utilizadas, assim como interfaces de comunicação (APIs, por exemplo) entre as partes integrantes do projeto.

### 1.3 Visão Geral

Este documento é dividido nas seguintes secções:

Introdução: Apresentação da finalidade e organização do documento.

Representação de Arquitetura: Demonstra a arquitetura que usaremos no sistema.

Restrições e Metas de Arquitetura: Mostra os requisitos de usabilidade do software o os objetivos que impactam significativamente a aplicação.

Visão de Casos de Uso: Mostra todos casos de uso da aplicação.

Visão de Implementação: Apresenta como será implementado a arquitetura no sistema.

Visão Lógica: Apresenta partes importantes do projeto do ponto de vista da arquitetura e da modelagem do design.

Tamanho e Desempenho: Descreve as características da aplicação que impactam no desempenho.

Qualidade: Descreve como a escolha da arquitetura do software contribui para os recursos da aplicação.

### 1.4 Definições, Acrônimos e Abreviações

MTV - Model-Template-View.
MVC - Model-View-Controller.

### 1.5 Referências

Fundação Universidade Federal do Paraná - Documento de Arquitetura: A estrutura de tópicos do documento de Arquitetura. Disponível em: http://www.funpar.ufpr.br:8080/rup/webtmpl/templates/a_and_d/rup_sad.htm. Acesso em: 22 ago. 2017;

FREIRE, Thiago; OLIVEIRA, Rodrigo; MORENO, Augusto; NASCIMENTO, Josué; AUGUSTO, Marcelo. Projeto WikiLegis: Documento de Visão. Disponível em: https://github.com/fga-gpp-mds/2016.2-WikiLegis/wiki. Acesso em 22 ago. 2017;

BATISTA, Matheus; ARAÚJO, Igor; WILLER, Guilherme; OLIVEIRA, Vinícius; BARCELOS, Filipe; SOUSA, André. Projeto Escola X: Documento de Visão. Disponível em: https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Documento-de-Arquitetura. Acesso em 22 ago. 2017;

## 2. Representação de Arquitetura

Para o projeto Linguagem Simples, a arquitetura definida pelas equipes de frontend e backend consiste na utilização da Django REST Framework como API para definição de regras de negócios e interação com banco de dados e o ReactJS para a camada de apresentação. A autenticação será feita por meio de JSON web tokens, que serão guardados no cliente e validados pelo servidor quando uma requisição for feita pelo usuário.

O Django utiliza o padrão MVC(Model-View-Controller), adaptado como MVT (Model-View-Template), conforme documentado neste link (https://docs.djangoproject.com/en/)

## 3. Restrições e Metas de Arquitetura

### 3.1 Metas

A arquitetura colocada acima tem como intenção o baixo acoplamento das diferentes partes do sistema, de modo a garantir a resiliência de cada uma em caso de falhas. Além disso, a velocidade com a qual o software é executado para o usuário final também é uma preocupação, de modo que a escolha do ReactJS como biblioteca de frontend tem por objetivo reduzir a quantidade de dados em cada requisição, pois após a primeira cada requisição é meramente uma chamada a API de backend, sem o envolvimento de páginas HTML em cada resposta do servidor como em arquiteturas como a LAMP.

### 3.2 Restrições

O sistema vai ser suportado nos navegadores Google Chrome 60, Safari, Mozilla Firefox 55, Opera 47 e Microsoft Edge. O desenvolvimento do mesmo será feito na linguagem de programação Python, versão 3.6, com a framework de desenvolvimento web Django, com modelo MTV (adaptação da implementação do modelo MVC no framework Django). Além disso, utilizaremos a linguagem Javascript e a biblioteca ReactJS. A aplicação está sendo pensada para uso primário no Desktop. 

## 4. Visão de Caso de Uso

Os Casos de Uso estão documentados como histórias do usuário nas issues do projeto.

### 4.1 Atores

Repórteres - São os jornalistas que estarão acompanhando o dia a dia das discussões da casa e enviarão materiais para serem postados no dashboard. Utilizarão primariamente o celular para enviar conteúdo.

Editores - Membros da equipe com acesso de edição ao dashboard, o que significa que terão o poder de fazer a curadoria dos materiais que serão disponibilizados aos usuários, o que engloba tanto os fornecidos pelos repórteres quanto as fontes externas de informação (por exemplo, o Twitter). 

## 5. Visão Lógica

### 5.1 Visão Geral
As principais classes do ponto de vista da arquitetura do software e as implementações das funcionalidades são divididas pacotes que representam as camadas do modelo MTV. A divisão em pacotes está representada no diagrama abaixo.

### 5.2 Visão de Implantação
Visão geral da aplicação do ponto de vista de pacotes e aplicativos dentro da arquitetura do sistema.

### 5.3 Design Significativo do Ponto de Vista da Arquitetura
O sistema possui basicamente uma camada, que chamamos de Sessão Plenária. Nela temos três classes que herdaram do _TimestampedMixin_ os campos com a hora da criação e modificação.

A _SavedContent_ são os conteúdos salvos para serem utilizados na sessão, estes conteúdos possuem basicamente um link, título e id.

A _Publication_ será qualquer publicação que entre na _timeline_ do que está acontecendo na sessão.

A _PlenarySession_ é a principal classe que irá conter todos os metadados da sessão planária, os conteúdos salvos e as publicações. 

Diagrama de Classes

![](https://raw.githubusercontent.com/wiki/labhackercd/linguagem-simples/images/diagrama_classe.png)

## 6. Desempenho

O desempenho do sistema será afetado por fatores como a velocidade da conexão do usuário com a internet, a quantidade de requisições sendo realizadas e a quantidade de filtros utilizados durante as buscas. Além disso, também afetarão o desempenho do programa o tempo de resposta de APIs externas e a quantidade de informação colocada no sistema pelos repórteres.

## 7. Qualidade

O baixo acoplamento proporcionado pelas várias partes da ferramenta provem um código de fácil manutenabilidade e refatoração, caso preciso. O modelo MVT aplicado pelo backend permite a separação de responsabilidades entre as camadas de interação com banco de dados e de regras de negócios, enquanto a parte visual implementada pelo React faz requisições específicas para cada parte da aplicação, de modo a reduzir chamadas que requisitam dados a mais do que o necessário ou a menos. 