## Histórico de Revisões

| Data | Versão | Descrição | Autor |
--------- | ------ | ------- | -------
27/09/2017 | 0.1| Criação do documento | Daniel Oda |
------------------------------------

## 1. UC01 - Realizar Login

| Casos de Teste | Entrada | Resultado Esperado | Resultado Obtido | Status |
| :-------------:|:-------:|:-------------------|:-----------------|:------:|
| TC 01 - Usuário Válido | Tentativa de login com campos válidos | Login realizado com sucesso | Login realizado com sucesso | OK | 
 | TC 02 - Usuário Inválido | Tentativa de login com campos inválidos | Falha ao realizar login | Falha ao realizar login | OK | 

## 2. UC02 - Manter Usuário

| Casos de Teste | Entrada | Resultado Esperado | Resultado Obtido | Status |
| :-------------:|:-------:|:-------------------|:-----------------|:------:|
| TC 03 - Usuário Cadastrado com Sucesso | Os campos para cadastro foram preenchidos de forma válida | Usuário cadastrado com sucesso | Usuário cadastrado com sucesso | OK | 
| TC 04 - Falha ao Cadastrar Usuário | Os campos para cadastro foram preenchidos de forma inválida | Falha ao cadastrar usuário | Falha ao cadastrar usuário | OK | 
| TC 05 - Edição de Usuário feita com sucesso | Os campos para edição foram preenchidos de forma válida | Informações de usuário editadas com sucesso | Informações de usuário editadas com sucesso | OK | 
| TC 05 - Falha na Edição de Usuário | Os campos para edição foram preenchidos de forma inválida | Falha ao alterar informações de usuário | Falha ao alterar informações de usuário | OK | 

