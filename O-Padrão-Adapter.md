Um _adapter_ ou _wrapper_ fornece uma interface para diferentes classes para trabalhar em conjunto. No padrão _object adapter_, o módulo contém uma instância da classe que ele "engloba". Nessa situação, o _wrapper_ faz as chamadas para a instância do objeto "englobado".

# GitHub Adapter

No _Rails_, o padrão _adapter_ geralmente é implementado para "englobar" os clientes da API, fornecendo uma interface reutilizável para se comunicar com APIs externas. No nosso caso, usamos este padrão para refatorar o código que escrevemos que se comunica com a API do GitHub(OctoKit Client).

Percebemos que estávamos violando alguns princípios, como "Separation of concerns" e "Single responsibility", por isso houve um esforço de refatoração, o que ajudou a modularizar mais o código, e facilitou a construção dos testes.

# Nosso código antes do Adapter

![https://i.imgur.com/o8W78SU.png](https://i.imgur.com/o8W78SU.png)

# Nosso código depois do Adapter

![https://imgur.com/q3GMQK7](https://i.imgur.com/q3GMQK7.png)

