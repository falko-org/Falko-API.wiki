## Histórico de Revisões

| Data | Versão | Descrição | Autor |
--------- | ------ | ------- | -------
02/09/2017 | 0.1| Criação do documento | Pedro Kelvin |
04/09/2017 | 0.2| Inserção dos casos de uso integrar Github, exibir métricas e listar integrantes | Daniel Oda |



### 1. UC01 - Manter Usuário

#### 1.1 Breve Descrição
#### 1.2 Ator Principal
#### 1.3 Fluxo de Eventos
##### 1.3.1 Fluxo Básico
##### 1.3.2 Fluxos Alternativos
##### 1.3.3 Fluxo de Exceção
#### 1.4 Condições Prévias
#### 1.5 Condições Posteriores
#### 1.6 Regras de negócio

### 2. UC02 - Listar projetos

#### 2.1 Breve Descrição
#### 2.2 Ator Principal
#### 2.3 Fluxo de Eventos
##### 1.3.1 Fluxo Básico
##### 1.3.2 Fluxos Alternativos
##### 1.3.3 Fluxo de Exceção
#### 2.4 Condições Prévias
#### 2.5 Condições Posteriores
#### 2.6 Regras de negócio

### 3. UC03 - Ver Problemas

#### 3.1 Breve Descrição
#### 3.2 Ator Principal
#### 3.3 Fluxo de Eventos
##### 3.3.1 Fluxo Básico
##### 3.3.2 Fluxos Alternativos
##### 3.3.3 Fluxo de Exceção
#### 3.4 Condições Prévias
#### 3.5 Condições Posteriores
#### 3.6 Regras de negócio

### 7. UC07 - Integrar Github

#### 7.1 Breve Descrição
Este caso de uso permite ao usuário integrar sua conta no Falko com uma conta do Github para a obtenção
de informações sobre repositórios específicos.

#### 7.2 Ator Principal
  1. Gerente
 
#### 7.3 Fluxo de Eventos
  1. O usuário acessa a página home do Falko.
  2. O usuário solicita a integração com conta do Github. [FE01] [ME02]
  3. O usuário solicita o recebimento dos dados para o sistema.
  4. O sistema valida os dados recebidos.
  5. O sistema apresenta mensagem confirmando o sucesso da operação. [ME01]
  6. O caso de uso é encerrado.

##### 7.3.1 Fluxos de Exceção [FE01]
1. O usuário solicita a integração com conta do Github. 
2. O sistema apresenta mensagem de erro notificando o usuário. [ME02]
3. O caso de uso é encerrado.

#### 7.4 Condições Prévias

1. O usuário deve estar cadastrado e em sessão ativa.

#### 7.5 Condições Posteriores

1. Os dados dos repositórios desejados foram recebidos e validados.

#### 7.6 Mensagens
1. [ME01] - “Conta integrada com sucesso”.
2. [ME02] - “Falha ao integrar conta com Github”.

### UC08 - Listar Integrantes

#### 8.1 Breve Descrição
Este caso de uso permite ao usuário listar os integrantes de cada projeto.

#### 8.2 Ator Principal
  1. Gerente

#### 8.3 Fluxo de Eventos
  1. O usuário acessa a página do projeto no Falko.
  2. O usuário solicita a listagem de todos os integrantes do projeto. [FE01] [ME01]
  4. O sistema lista os integrantes.
  5. O caso de uso é encerrado.

##### 8.3.1 Fluxos de Exceção [FE01]
1. O usuário solicita a listagem do todos os integrantes do projeto.
2. O sistema apresenta mensagem de erro notificando o usuário. [ME01]
3. O caso de uso é encerrado.

#### 8.4 Condições Prévias

1. O usuário deve estar cadastrado e em sessão ativa.

#### 8.5 Condições Posteriores

1. Todos os integrantes do projeto devem estar listados na tela.

#### 8.6 Mensagens
1. [ME01] - “Falha na listagem de integrantes”.

### UC09 - Exibir Métricas

#### 9.1 Breve Descrição
Este caso de uso permite que o usuário seja capaz de visualizar métricas referentes ao um repositório específico.

#### 9.2 Ator Principal
  1. Gerente

#### 9.3 Fluxo de Eventos
  1. O usuário acessa a página do projeto.
  2. O usuário seleciona a opção de EXIBIR MÉTRICAS.  [FE01]
  3. O sistema realiza a leitura dos dados referentes ao repositório.
  4. O sistema reliza o cálculo das métricas.   [ME01]
  5. As métricas são exibidas na tela.
  6. O caso de uso é encerrado.

##### 9.2.1 Fluxos de Exceção
1. O usuário solicita a exibição das métricas do projeto.
2. O sistema apresenta mensagem de erro notificando o usuário. [ME02]
3. O caso de uso é encerrado.

#### 9.4 Condições Prévias

1. O usuário deve estar cadastrado e em sessão ativa.
2. O usuário deve possuir um repositório integrado ao Falko.

#### 9.5 Condições Posteriores

1. As métricas são exibidas na tela com sucesso.

#### 9.5. Mensagens
1. [ME01] - “Métricas Calculadas”.
2. [ME02] - “Falha no cálculo das métricas”.


### 19. UC19 - Ver Issues

#### 19.1 Breve Descrição
#### 19.2 Ator Principal
#### 19.3 Fluxo de Eventos
##### 19.3.1 Fluxo Básico
##### 19.3.2 Fluxos Alternativos
##### 19.3.3 Fluxo de Exceção
#### 19.4 Condições Prévias
#### 19.5 Condições Posteriores
#### 19.6 Regras de negócio

### 20. UC20 - Atribuir Issues

#### 20.1 Breve Descrição
#### 20.2 Ator Principal
#### 20.3 Fluxo de Eventos
##### 20.3.1 Fluxo Básico
##### 20.3.2 Fluxos Alternativos
##### 20.3.3 Fluxo de Exceção
#### 20.4 Condições Prévias
#### 20.5 Condições Posteriores
#### 20.6 Regras de negócio

### 21. UC21 - Pontuar Issues

#### 21.1 Breve Descrição
#### 21.2 Ator Principal
#### 21.3 Fluxo de Eventos
##### 21.3.1 Fluxo Básico
##### 21.3.2 Fluxos Alternativos
##### 21.3.3 Fluxo de Exceção
#### 21.4 Condições Prévias
#### 21.5 Condições Posteriores
#### 21.6 Regras de negócio