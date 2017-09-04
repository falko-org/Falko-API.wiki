## Histórico de Revisões

| Data | Versão | Descrição | Autor |
--------- | ------ | ------- | -------
04/09/2017 | 0.1| Criação do documento | Daniel Oda |


### 7. UC07 - Integrar Github

#### TCXX - Github integrado com sucesso.

##### 7.1 Descrição

O sistema realiza a coleta de dados de repositórios de uma conta Github específica.

##### 7.2 Pré-Condições
 
O cliente deve estar logado e deve informar o email e a senha utilizados no cadastro do Github do qual se deseja as informações dos repositórios.

##### 7.3 Pós-Condições

O cliente consiguirá atribuir os repositórios a projetos onde ele sera capaz de acompanhar métricas, fazer a gestão de sprints e atribuir funcionários.

##### 7.4 Dados necessários

Email e senha do cadastro no Github.

#### TCXX - Falha ao integrar com Github

##### 7.5 Descrição

O sistema não consgue realizar a obtenção de dados dos repositórios Github.

##### 7.6 Pré-Condições
 
O cliente deve estar logado e deve informar o email e a senha diferentes das que constam no cadastro do Github do qual se deseja as informações dos repositórios.

##### 7.7 Pós-Condições

O cliente receberá a mensagem lhe informando de que houve um erro no login do Github.

##### 7.8 Dados necessários

Email e senha do cadastro no Github.

### 8. UC08 Listar Integrantes

#### TCXX - Lista de funcionários exibida com sucesso

##### 8.1 Descrição

O cliente consegue visualizar uma lista de todos os funcionários atrelados ao projeto.

##### 8.2 Pré-Condições
 
O cliente deve estar logado e na página do projeto.

##### 8.3 Pós-Condições

O cliente irá visualizar uma lista de todos os funcionários do projeto.

##### 8.4 Dados necessários

Repositório integrado ao Falko.

#### TCXX - Falha ao exibir lista de funcionários.

##### 8.5 Descrição

O sistema falha ao tentar exibir a lista de funcionários.

##### 8.6 Pré-Condições
 
O cliente deve estar logado e na página do projeto.

##### 8.7 Pós-Condições

O cliente receberá a mensagem lhe informando um erro ao se carrragar a lista.

##### 8.8 Dados necessários

Repositório integrado ao Falko.

### 9. UC09 - Exibir métricas

#### TCXX - Métricas exibidas com sucesso.

##### 9.1 Descrição

O cliente consegue visualizar as métricas referentes ao projeto integrado ao Falko.

##### 9.2 Pré-Condições
 
O cliente deve estar logado e na página do projeto.

##### 9.3 Pós-Condições

O cliente irá visualizar todas as métricas referentes ao projeto em um período de tempo.

##### 9.4 Dados necessários

Repositório integrado ao Falko.

#### TCXX -  Falha ao exibir métricas

##### 9.5 Descrição

O cliente não consegue obter métricas referentes ao projeto integrado ao Falko.

##### 9.6 Pré-Condições
 
O cliente deve estar logado e não possuir projeto integrado.

##### 9.7 Pós-Condições

O cliente receberá uma mensagem lhe informando o erro ao obter métricas.

##### 9.8 Dados necessários

Login.