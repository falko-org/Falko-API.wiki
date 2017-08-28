## Histórico de Revisões

| Data | Versão | Descrição | Autor |
--------- | ------ | ------- | -------
25/08/2017 | 0.1| Criação do documento | Leonardo Dos Santos |
26/08/2017 | 0.2| Descrição de casos de uso : Manter Usuário | Adrianne Alves, Leonardo Dos Santos , Matheus Roberto, Pedro Kelvin, Daniel Oda, Vinícius Cantuária, Mateus de Oliveira | 
26/08/2017 | 0.3| Descrição de casos de uso : Listar Projetos | Adrianne Alves, Leonardo Dos Santos , Matheus Roberto, Pedro Kelvin, Daniel Oda, Vinícius Cantuária, Mateus de Oliveira | 
26/08/2017 | 0.4| Descrição de casos de uso : Ver Problemas | Adrianne Alves, Leonardo Dos Santos , Matheus Roberto, Pedro Kelvin, Daniel Oda, Vinícius Cantuária, Mateus de Oliveira | 
27/08/2017 | 0.5| Introdução : Finalidade | Adrianne Alves |
28/08/2017 | 0.6| Introdução : Escopo | Adrianne Alves |
28/08/2017 | 0.7| Visão de casos de uso: Atores | Mateus de Oliveira |

### 1. Introdução
  #### 1.1. Finalidade

Objetiva-se por meio deste documento exibir, de maneira detalhada, a arquitetura  a ser empregada na plataforma Falko. Isso porque, procura-se alcançar uma compreensão recíproca a todos os membros da equipe de desenvolvedores do projeto, a fim de que haja o entendimento da estrutura da aplicação, em termos de tecnologias utilizadas. Além disso, espera-se que os desenvolvedores sejam capazes de visualizar as consequências advindas da arquitetura escolhida.

  #### 1.2. Escopo

Falko é uma plataforma desenvolvida para facilitar o processo de acompanhamento e gerência de projetos de desenvolvimento de software, que utilizam a metodologia ágil. Em termos técnicos, este documento abordará a arquitetura que será utilizada para a produção da aplicação, para que seja possível potencializar a assertividade do processo de desenvolvimento.
Dessa forma, será exposta aqui toda a lógica de construção da plataforma, abordando os casos de uso, diagramas de classe, de pacote, informações técnicas a respeito do banco de dados, desempenho e qualidade.

### 2. Representação da Arquitetura
### 3. Restrições e Metas Arquiteturais
### 4. Visão de Casos de Uso
  #### 4.1. Atores
#### 4.1.1 Gerente de Projeto 

Esse ator tem acesso a todas funcionalidades do sistema, sem restrições de dados.

  #### 4.2. Descrição dos Casos de Uso
  #### 4.2.1 Manter Usuário

Essa funcionalidade será responsável pela realização do cadastro do usuário, assim como a edição do seu perfil na plataforma, permitindo que ele visualize ou exclua os dados salvos no banco de dados. Dessa maneira, o mesmo poderá manter informações sobre os projetos com os quais está ou esteve envolvido e informações pessoais como nome, formação, telefone para contato e empresa a qual pertence.

  #### 4.2.2 Listar projetos

O usuário irá, por meio desta, visualizar todos os projetos que estão em andamento ou já foram concluídos. Entretanto, as informações e métricas expostas serão compactas, a fim de que demonstre uma visão geral do estado das suas aplicações.

  #### 4.2.3 Ver problemas

Tem como objetivo fornecer ao usuário dados relativos aos problemas que estão ocorrendo em cada projeto específico, destacando as métricas mais agravantes, a fim de tornar o processo de acompanhamento mais eficiente. Assim, por meio de apelos visuais chamativos para as métricas em mau estado o gerente poderá decidir mais facilmente qual projeto analisar no momento.

#### 4.3. Diagrama de Casos de Uso
### 5. Visão Lógica
  #### 5.1. Visão Geral
  #### 5.2. Diagrama de Classes
  #### 5.3. Diagrama de Pacotes
  #### 5.4. Banco de Dados
### 6. Desempenho
### 7. Qualidade