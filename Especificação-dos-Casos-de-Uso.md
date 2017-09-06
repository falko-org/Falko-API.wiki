## Histórico de Revisões

| Data | Versão | Descrição | Autor |
--------- | ------ | ------- | -------
02/09/2017 | 0.1| Criação do documento | Pedro Kelvin |
04/09/2017 | 0.2| Inserção dos casos de uso integrar Github, exibir métricas e listar integrantes | Daniel Oda |
04/09/2017 | 0.3| Inserção do caso de uso Manter Usuário | Adrianne Alves |
04/09/2017 | 0.4| Inserção do caso de uso Listar Projetos | Adrianne Alves |
05/09/2017 | 0.5| Inserção do caso de uso Ver problemas | Adrianne Alves |
05/09/2017 | 0.6| Inserção do caso de uso Ver Issue | Pedro Kelvin |
05/09/2017 | 0.7| Inserção do caso de uso Revisar Sprint | Matheus Roberto |
06/09/2017 | 0.8| Inserção do caso de uso Avisar Usuário, Planejar e Acompanhar Revisão | Vinícius Cantuária |
06/09/2017 | 0.9| Inserção do caso de uso Retrospectiva da Sprint | Matheus Roberto |
06/09/2017 | 0.10| Inserção do caso de uso Planejar Sprint | Matheus Roberto |


### 1. UC01 - Manter Usuário

#### 1.1 Breve Descrição

A funcionalidade de manter usuário estabelece as operações de CRUD, ou seja, criação, leitura, atualização e exclusão de dados relacionados ao objeto que representa a classe de usuário. Nesse sentido, ela define que o usuário poderá criar uma conta no sistema e, a partir disto, logar , atualizar as suas informações ou excluir os seus registros.

#### 1.2 Ator Principal

Gerente

#### 1.3 Fluxo de Eventos
##### 1.3.1 Fluxo Básico

O fluxo básico inicia quando o gerente de projetos deseja realizar o cadastro no sistema.

1. O gerente opta pelo botão "Nova conta". [FA01] [FA02]
2. A página destinada ao cadastro de usuário requer o preenchimento dos campos : Nome, endereço, telefone, empresa/organização ,sexo, data de nascimento, github,email.[FE01][FE02][FE03][FE04][FE05]
3. O gerente preenche os campos.
4. O sistema valida os campos.
5. O cadastro é finalizado.

##### 1.3.2 Fluxos Alternativos

##### [FA01] Esse Fluxo inicia no momento em que o gerente decide alterar seu cadastro.

1. Gerente seleciona a opção “alterar cadastro”
2. O gerente é direcionado à página de cadastro de usuário, em que estão dispostos todos os campos para edição.
3. O gerente altera as informações desejadas.
4. O sistema realiza a validação das alterações.
5. O cadastro é atualizado com sucesso.

##### [FA02] Esse Fluxo inicia com a decisão do gerente de excluir o seu cadastro.

1. O gerente acessa a botão “ver perfil”.
2. Na página do seu perfil seleciona a opção “excluir conta”.
3. O gerente confirma a exclusão.
4. O cadastro do gerente é excluído com sucesso.

##### 1.3.3 Fluxo de Exceção

##### [FE01]Validação de Nome.

No passo 3  referente ao fluxo básico o gerente informa o nome de forma inválida ou não preenche. O sistema apresenta mensagem informando o erro e insiste o preenchimento exibindo o campo em branco novamente.

##### [FE02]Validação de Endereço.

No passo 3 do fluxo básico o gerente não preenche o campo de endereço. O sistema apresenta uma mensagem informando o erro e exibe o campo em branco novamente para que ele possa preencher novamente.

##### [FE03]Validação de Telefone.

No passo 3 do fluxo básico o gerente informa o telefone de forma inválida ou não preenche. O sistema mostra mensagem de erro e apresenta o campo vazio para que seja preenchido novamente.

##### [FE04]Validação de Empresa/Organização

No passo 3 do fluxo básico o gerente preenche o campo relativo à Empresa/Organização de forma inválida ou não preenche. O sistema apresenta mensagem de erro e retorna o campo vazio para que possa ser informado novamente. sso 3.

##### [FE05]Validação data de Nascimento.

No passo 3 do fluxo básico o gerente fornece uma data de nascimento inválida ou não fornece. O sistema informa o erro e limpa o campo para que seja preenchido mais uma vez.

#### 1.4 Condições Prévias

##### 1.4.1 Logar no Sistema

Estar logado no sistema como gerente de projetos.

#### 1.5 Condições Posteriores

Ao final do caso de uso:
Um gerente será cadastrado no sistema.
Dados de um gerente existente serão alterados.
Um gerente já cadastrado será deletado.

#### 1.6 Regras de negócio

#### 1.6.1 Criar Gerente

| Campo | Formato | Obrigatoriedade | Valor |
| --- | --- | --- | --- |
| Nome do gerente | String de 5 a 55 caracteres | Sim |    |
| Endereço | String 8 a 55  caracteres | Sim |    |
| Telefone |  String de 10 ou 11 caracteres | Sim |    |
|  empresa/organização | String de 5 à 64 caracteres | Sim |    |
| sexo | String de 8 ou 9 caracteres | Sim |  Feminino ou masculino  |
| Data de Nascimento | Tipo data de 10 caracteres | Sim | dd/mm/yyyy |
| github | String de 10 a 20 caracteres | Sim |     |
| email | String de 10 a 20 caracteres | Sim |     |

### 2. UC02 - Listar projetos

#### 2.1 Breve Descrição

Esta funcionalidade compreende a listagem de todos  os projetos relacionados à um gerente, de maneira a representar uma visão geral da situação destes diante do processo de análise da produtividade das equipes. Além disso, essa funcionalidade proporcionará ao gerente a oportunidade de pesquisar um projeto específico.  

#### 2.2 Ator Principal

Gerente

#### 2.3 Fluxo de Eventos

##### 2.3.1 Fluxo Básico

O fluxo básico inicia quando o gerente de projetos realiza o login na plataforma.

1. O gerente abre a aplicação e preenche os campos de login e senha.
2. O sistema valida os campos preenchidos.
3. O gerente seleciona a opção “Entrar”.
4. O sistema abre a página de visão geral de projetos, listando todos os relacionados ao usuário logado. [FA01] [FA02]

##### 2.3.2 Fluxos Alternativos

##### [FA01] Este Fluxo inicia no momento em que o gerente decide visualizar um dos projetos listados

1. O gerente seleciona a o nome correspondente ao bloco de dados do projeto escolhido.
2. O gerente é direcionado à página com informações detalhadas do projeto escolhido e visualiza : Membros do projeto, informações sobre commits feitos por cada um, issues resolvidas, métricas de desempenho do projeto - Burndown, velocity, Earned Value Management (EVM).
3. Usuário visualiza as informações desejadas com sucesso.

##### [FA02] Esse Fluxo inicia com a decisão do gerente de realizar a pesquisa por um projeto dentre os listados .

1. O gerente acessa  o campo “pesquisar projeto”.
2. O gerente preenche o campo com o nome do projeto desejado.
3. O projeto pesquisado aparece na página de pesquisa, se existir, senão aparecem os projetos relacionados.
4. O gerente visualiza o projeto procurado.

##### 2.3.3 Fluxo de Exceção

##### [FE01] Validação de login.

No passo 1  referente ao fluxo básico o gerente informa o login de maneira inválida ou não preenche. O sistema apresenta uma mensagem de erro e limpa o campo a fim de que o usuário repita o preenchimento.  

##### [FE02] Validação de senha.

No passo 1 do fluxo básico o gerente não preenche o campo de senha ou informa uma senha inválida. O sistema apresenta uma mensagem informando o erro e exibe o campo em branco novamente para que ele possa preencher novamente.

#### 2.4 Condições Prévias

O gerente deve estar logado no sistema.

#### 2.5 Condições Posteriores

Ao final do caso de uso:

1. O gerente terá acesso às informações gerais sobre os projetos.
2. O gerente terá acesso à um projeto específico.

#### 2.6 Regras de negócio

#### 2.6.1 Logar no Sistema

| Campo | Formato | Obrigatoriedade | Valor |
| --- | --- | --- | --- |
| Login | String de 5 a 10 caracteres | Sim |    |
| Senha | String 5 a 8 caracteres | Sim |    |

### 3. UC03 - Ver Problemas

#### 3.1 Breve Descrição

Essa funcionalidade proporcionará a apresentação de problemas existentes nos projetos acompanhados pelo gerente de projeto por meio da apresentação de métricas em estado alarmante, de maneira que culminará na filtragem dos problemas a serem apresentados primeiramente na Dashboard.

#### 3.2 Ator Principal

Gerente

#### 3.3 Fluxo de Eventos

##### 3.3.1 Fluxo Básico

O fluxo básico inicia quando o gerente de projetos realiza o login na plataforma.

1. O gerente abre a aplicação e preenche os campos de login e senha.
2. O sistema valida os campos preenchidos.
3. O gerente seleciona a opção “Entrar”.
4. O sistema abre a página de visão geral de projetos ou Dashboard, listando todos os relacionados ao usuário logado. [FA01] [FA02]
5. O projetos com problemas compõem os primeiros projetos listados.

##### 3.3.2 Fluxos Alternativos

##### [FA01] Este Fluxo inicia no momento em que o gerente decide configurar a ordem de visualização

1. O gerente seleciona a opção “configurações”.
2. O gerente é direcionado à página de configurações com a opção de ordenar os projetos da dashboard por : problema, data de criação, sprint perto do fim.
3. O usuário seleciona uma das opções no combo box.
4. A página da dashboard é aberta com a ordem escolhida.

##### 3.3.3 Fluxo de Exceção

##### [FE02] Validação de login.

No passo 1  referente ao fluxo básico o gerente informa o login de maneira inválida ou não preenche. O sistema apresenta uma mensagem de erro e limpa o campo a fim de que o usuário repita o preenchimento.  

##### [FE02] Validação de senha.

No passo 1 do fluxo básico o gerente não preenche o campo de senha ou informa uma senha inválida. O sistema apresenta uma mensagem informando o erro e exibe o campo em branco novamente para que ele possa preencher novamente.

#### 3.4 Condições Prévias

O gerente deve estar logado no sistema.

#### 3.5 Condições Posteriores

Ao final do caso de uso:

1. O gerente terá acesso às informações da Dashboard de acordo à opção de ordenação escolhida.

#### 3.6 Regras de negócio

| Campo | Formato | Obrigatoriedade | Valor |
| --- | --- | --- | --- |
| Login | String de 5 a 10 caracteres | Sim |    |
| Senha | String 5 a 8 caracteres | Sim |    |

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
### 16. UC16 - Revisar

#### 16.1 Breve Descrição

O usuário terá à sua disposição a possibilidade de revisar uma sprint, avaliando quais issues foram realizadas e quais estão pendentes.

#### 16.2 Ator Principal

1. Gerente

#### 16.3 Fluxo de Eventos

##### 16.3.1 Fluxo Básico

1. O usuário acessa a página do projeto.
2. Seleciona a opção de sprints.
3. Acessa a sprint desejada.
4. Seleciona a opção de revisar sprint.
5. Avalia quais issues foram concluídas e quais ainda estão pendentes.
6. Seleciona a opção enviar alterações.

##### 16.3.2 Fluxo Alternativo

##### [FA01] Excluir issue

1. O usuário acessa a página do projeto.
2. Seleciona a opção de sprints.
3. Acessa a sprint desejada.
4. Seleciona a opção de revisar sprint.
5. Seleciona a opção excluir issue.

##### 16.3.3 Fluxo de Exceção

##### [FE01] Inexistência de sprints

1. O usuário acessa a página do projeto.
2. Seleciona a opção de sprints.
3. O sistema irá informar que não existe sprint ("Não há sprints registradas").

##### [FE02] Validação dos campos

1. O usuário acessa a página do projeto.
2. Seleciona a opção de sprints.
3. Acessa a sprint desejada.
4. Seleciona a opção de revisar sprint.
5. Não seleciona nenhuma issue.
6. Seleciona a opção enviar alterações.
7. O sistema irá acusar que não existem alterações.

##### [FE03] Sprint finalizada

1. O usuário acessa a página do projeto.
2. Seleciona a opção de sprints.
3. Acessa a sprint desejada.
4. Seleciona a opção de revisar sprint.
5. O sistema irá acusar que está sprint já foi finalizada.

#### 16.4 Condições Prévias

Selecionar um determinado projeto e uma determinada sprint para acessar.

#### 16.5 Condições Posteriores

Ter uma revisão da sprint.

#### 16.6 Regras de negócio

Não se aplica.

### 17. UC17 - Apresentar Retrospectiva

#### 17.1 Breve Descrição

O usuário poderá avaliar as sprints finalizadas, colocando os pontos negativos, positivos e melhorias.

#### 17.2 Ator Principal

1. Gerente

#### 17.3 Fluxo de Eventos

##### 17.3.1 Fluxo Básico

1. O usuário acessa a página do projeto.
2. Seleciona a opção de sprints.
3. Acessa a sprint desejada.
4. Seleciona a opção de retrospectiva.
5. Avalia a sprint preenchendo os campos de pontos positivos, negativos e melhorias.
6. Seleciona o opção de adicionar avaliações.
7. Validação da retrospectiva.

##### 17.3.2 Fluxo Alternativo

##### [FA01] Deletar uma avaliação

1. O usuário acessa a página do projeto.
2. Seleciona a opção de sprints.
3. Acessa a sprint desejada.
4. Seleciona a opção de retrospectiva.
5. Seleciona a opção apagar, ao lado de cada tópico.

##### 17.3.3 Fluxo de Exceção

##### [FE01] Inexistência de sprints

1. O usuário acessa a página do projeto.
2. Seleciona a opção de sprints.
3. O sistema irá informar que não existe sprint ("Não há sprints registradas").

##### [FE02] Validação dos campos

1. O usuário acessa a página do projeto.
2. Seleciona a opção de sprints.
3. Acessa a sprint desejada.
4. Seleciona a opção de retrospectiva.
5. Não altera nenhum dos campos.
6. Seleciona a opção adicionar revisão.
7. O sistema irá constar que os campos de avaliações estão vazios.

##### [FE03] Sprint em andamento

1. O usuário acessa a página do projeto.
2. Seleciona a opção de sprints.
3. Acessa a sprint desejada.
4. Seleciona a opção de retrospectiva.
5. O sistema acusará a impossibilidade de criar uma retrospectiva para esta sprint.

#### 17.4 Condições Prévias

Selecionar um determinado projeto e uma sprint finalizada para acessar.

#### 17.5 Condições Posteriores

Visualização da retrospectiva de todas as sprints.

#### 17.6 Regras de negócio

#### 17.6.1 Criar ponto positivo ou negativo

| Campo | Formato | Obrigatoriedade | Valor |
| --- | --- | --- | --- |
| Ponto positivo | String de 5 a 1000 caracteres | Não |    |
| Ponto negativo | String 5 a 1000  caracteres | Não |    |
| Melhoria | String 5 a 1000  caracteres | Não |    | |

### 18. UC18 - Planejar

#### 18.1 Breve Descrição

O aplicativo realiza um planejamento com base nas sprints passadas do projeto, sugerindo os pontos que a equipe deve pegar e as issues que ficaram pendentes.

#### 18.2 Ator Principal

1. Gerente

#### 18.3 Fluxo de Eventos

##### 18.3.1 Fluxo Básico

1. O usuário acessa a página do projeto.
2. Seleciona a opção de sprints.
3. Acessa a opção planejar.
4. Selecionar issues desejadas para a sprint.
5. O sistema irá sugerir quais issues são mais adequadas para uma sprint, de acordo com a pontuação feita em sprints anteriores e com as issues pendentes.

##### 18.3.2 Fluxo Alternativo

Não se aplica.

##### 18.3.3 Fluxo de Exceção

Não se aplica.

#### 18.4 Condições Prévias

Ter um usuário cadastrado.

#### 18.5 Condições Posteriores

Criação de uma sprint.

#### 18.6 Regras de modelo

Não se aplica


### 19. UC19 - Ver Issues
#### 19.1 Breve Descrição
É responsável pela visualização de Issues atribuídas ao projeto que se está visualizando.

#### 19.2 Ator Principal

Gerente do projeto.

#### 19.3 Fluxo de Eventos

##### 19.3.1 Fluxo Básico
Esse caso se inicia quando o Gerente ou o Desenvolvedor deseja visualizar uma Issue.

1- O Gerente seleciona o projeto que ele deseja avaliar.<br />
2- Após o primeiro passo ele seleciona a opção “Issues”.<br />
3- Seleciona a opção “Ver Issues”.<br />
4- O sistema lista as Issues do projeto.<br />

##### 19.3.2 Fluxos Alternativos
[FA01] Esse fluxo se inicia quando o usuário quer visualizar uma Issue vazia.

1- O Gerente seleciona o projeto que ele deseja avaliar.<br />
2- Após o primeiro passo ele seleciona a opção “Issues”.<br />
3- Seleciona a opção “Ver Issues”.<br />
4- O sistema retorna uma página uma página vazia informando “Não há Issues”.<br />

##### 19.3.3 Fluxo de Exceção
Não se aplica.
##### 19.4 Condições Prévias
Selecionar um determinado projeto para acessar.
##### 19.5 Condições Posteriores
Visualização de uma Issue.
##### 19.6 Regras de negócio
Não se aplica.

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

### 22. UC22 - Avisar Usuário
#### 22.1 Breve Descrição
Avisa o gerente caso a história de um determinado projeto esteja sem alterações por um determinado período de tempo.

#### 22.2 Ator Principal
Gerente.

#### 22.3 Fluxo de Eventos
##### 22.3.1 Fluxo Básico
Esse fluxo se inicia quando os desenvolvedores ficam sem alterar a história de um projeto.
1. O sistema identifica que o projeto está sem alterações.
2. Lança um alerta para o gerente.

##### 22.3.2 Fluxos Alternativos
Não se aplica.

##### 22.3.3 Fluxo de Exceção
Não se aplica.

#### 22.4 Condições Prévias
1. Período de tempo configurado.
2. Projeto não ser modificado por um período de tempo.

#### 22.5 Condições Posteriores
Gerente fica com uma alerta sobre o projeto.

#### 22.6 Regras de negócio
Não se aplica.

### 23. UC23 - Planejar
#### 23.1 Breve Descrição
Sugere ao gerente um planejamento para a sprint seguinte com base nas sprints anteriores.

#### 23.2 Ator Principal
Gerente.

#### 23.3 Fluxo de Eventos
##### 23.3.1 Fluxo Básico
Esse fluxo se inicia quando há uma transição de sprints.
1. O sistema identifica a transição de sprints.
2. Sugere ao gerente um planejamento para a sprint seguinte.

##### 23.3.2 Fluxos Alternativos
Não se aplica.

##### 23.3.3 Fluxo de Exceção
Não se aplica.

#### 23.4 Condições Prévias
Data Science configurado.

#### 23.5 Condições Posteriores
Gerente fica com uma sugestão de planejamento para a sprint seguinte.

#### 23.6 Regras de negócio
Não se aplica.


### 24. UC24 - Acompanhar Revisão
#### 24.1 Breve Descrição
Dará ao gerente um feedback das issues requisitadas, mostrando as em andamento e as finalizadas.

#### 24.2 Ator Principal
Gerente.

#### 24.3 Fluxo de Eventos
##### 24.3.1 Fluxo Básico
Esse fluxo se inicia quando o gerente requisitar issues.
1. O gerente selecionará as issues desejadas.
2. O sistema avaliará as situações da issues.
3. Mostrará ao gerente quais estão em andamento e quais estão fechadas.

##### 24.3.2 Fluxos Alternativos
Não se aplica.

##### 24.3.3 Fluxo de Exceção
Não se aplica.

#### 24.4 Condições Prévias
Possuir issues.

#### 24.5 Condições Posteriores
Gerente fica com um feedback das issues requisitadas.

#### 24.6 Regras de negócio
Não se aplica.
