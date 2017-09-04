## Histórico de Revisões

| Data | Versão | Descrição | Autor |
--------- | ------ | ------- | -------
02/09/2017 | 0.1| Criação do documento | Pedro Kelvin |
04/09/2017 | 0.1.1| Inserção do caso de uso integrar Github | Daniel Oda |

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

##### 7.2.1 Fluxos de Exceção 
1. O usuário solicita a integração com conta do Github. 
2. O sistema apresenta mensagem de erro notificando o usuário. [FE01] [ME02]
3. O caso de uso é encerrado.

#### 7.4 Condições Prévias

1. O usuário deve estar cadastrado e em sessão ativa.

#### 7.5 Condições Posteriores

1. Os dados dos repositórios desejados foram recebidos e validados.

#### 7.5. Mensagens
1. [ME01] - “Conta integrada com sucesso”.
2. [ME02] - “Falha ao integrar conta com Github”.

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