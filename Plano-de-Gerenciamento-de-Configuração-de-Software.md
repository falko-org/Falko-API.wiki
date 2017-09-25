## Histórico de modificações

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|25/09/2017|0.1| Adicionando Introdução, Item de configuração, Ferramentas, Gerenciamento de repositórios de código e documentação,Monitoramento e Controle e Referências |Álax Alves|

## Sumário

1. [Introdução](#1---introdu%C3%A7%C3%A3o)
1. [Item de configuração](#2---item-de-configura%C3%A7%C3%A3o)
1. [Ferramentas](#3---ferramentas)
    1. [Docker](#31---docker)
    1. [Travis CI](#32---travis-ci)
    1. [Git / GitHub](#33---git--github)
1. [Gerenciamento de repositórios de código](#4---gerenciamento-de-reposit%C3%B3rios-de-c%C3%B3digo)
    1. [Política de Commits](#41---pol%C3%ADtica-de-commits)
    1. [Política de Branches](#42---pol%C3%ADtica-de-branches)
    1. [Utilização das Branches](#43---utiliza%C3%A7%C3%A3o-das-branches)
    1. [Política de Aprovação](#44---pol%C3%ADtica-de-aprova%C3%A7%C3%A3o)
    1. [Uso das Issues](#45---uso-das-issues)
1. [Gerenciamento repositórios de documentação](#5---gerenciamento-reposit%C3%B3rios-de-documenta%C3%A7%C3%A3o)
    1. [Política de Commits](#51---pol%C3%ADtica-de-commits)
    1. [Política de Branches](#52---pol%C3%ADtica-de-branches)
    1. [Versionamento do Documento](#53---versionamento-do-documento)
1. [Monitoramento e Controle](#6---monitoramento-e-controle)
1. [Referências](#7---refer%C3%AAncias)

## 1 - Introdução

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Neste documento, será descrito o planejamento dos principais itens relevantes em relação a Gerência de Configuração do Projeto. Objetiva-se por meio deste, definir as Políticas de Configuração do projeto, que serão utilizadas ao longo do desenvolvimento e manutenção do mesmo.

## 2 - Item de configuração

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Um item de configuração é um artefato produzido no projeto que necessite de gerenciamento (itSMF, 2002). Portanto, para determinar quais ferramentas serão utilizadas e métodos de versionamento, determina-se quais serão os artefatos que se tornarão itens de configuração.
Para o contexto deste projeto, serão considerados dois principais itens de configuração a serem mantidos:

* **Documentos**: Arquivos em texto contendo planejamentos, relatórios de reunião, descrição do produto e projeto e outros semelhantes.
* **Código**: É um dos artefatos resultantes da execução deste projeto, sendo composto por conjunto de arquivos texto, que conterão código de uma ou mais linguagens de programação, HTML ou CSS.

## 3 - Ferramentas

<div align="center" >
  <a href="https://www.docker.com/"><img src="https://i0.wp.com/acrelinux.org/wp-content/u