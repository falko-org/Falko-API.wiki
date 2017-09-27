Histórico de Revisão

| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
| 27/09/2017 | 0.1 | Elaboração da Matriz de Rastreabilidade | Lucas Martins |  

***

## Sumário

1. [Problema](#1---problema)
1. [Necessidades](#2---necessidades)
1. [Características](#3---características)
1. [Requisitos do sistema](#4---requisitos-do-sistema)
1. [Casos de uso](#5---casos-de-uso)
1. [Matriz de rastreabilidade](#6---matriz-de-rastreabilidade)
    1. [Problema X Necessidade](#61---problema-x-necessidade)
    1. [Necessidade X Característica](#62---necessidade-x-característica)
    1. [Característica x RF e RNF](#63---caracter%C3%ADstica-x-rf-e-rnf)
    1. [RF X Caso de uso](#64---rf-x-caso-de-uso)
## 1 - Problema

| ID    | Nome | O Problema é | Afeta | Cujo Impacto é |
|-------|------|--------------|-------|----------------|
| PB 01 |      |              |       |                |
| PB 02 |      |              |       |                |

## 2 - Necessidades

| ID | Nome | Necessidade | Solução atual |
|----|------|-------------|---------------|
| NE 01 |   |             |               |
| NE 02 |   |             |               |
| NE 03 |   |             |               |

## 3 - Características

| ID       | Nome | Característica |
|----------|------|----------------|
| CA 01    |      |                |
| CA 02    |      |                |
| CA 03    |      |                |

## 4 - Requisitos do sistema

## 4.1 - Requisitos Funcionais

| ID    | Requisito Funcional |Observação|
|-------|---------------------|----------|
| RF 01 |                     |          |
| RF 02 |                     |          |
| RF 03 |                     |          |

## 4.2 - Requisitos Não-Funcionais
| ID    | Requisito Não-Funcional |
|-------|-------------------------|
| RNF 01 |                        |
| RNF 02 |                        |
| RNF 03 |                        |

## 5 - Casos de Uso

|Identificador|Nome|Descrição|
|-------------|----|---------|
|UC01         |    |         |
|UC02         |    |         |
|UC03         |    |         |

## 6 - Matriz de rastreabilidade

### 6.1 - Problema X Necessidade 

| | PB01 | PB02 |
|-|------|------|
|**NE01**| X |   |
|**NE02**| X |   |
|**NE03**| X |   |
|**NE04**| X |   |
|**NE05**| X |   |
|**NE06**| X |   |
|**NE07**| X |   |
|**NE08**|   | X |


### 6.2 - Necessidade X Característica

|        | NE01 | NE02 | NE03 | NE04 | NE05 | NE06 | NE07 | NE08 |
|--------|------|------|------|------|------|------|------|------|
|**CA01**|  X   |      |      |      |      |      |      |      |
|**CA02**|  X   |      |      |      |      |      |      |      |
|**CA03**|      |      |   X  |      |      |      |      |      |
|**CA04**|      |   X  |      |  X   |      |      |      |      |
|**CA05**|      |      |      |  X   |      |      |      |      |
|**CA06**|      |      |      |      |   X  |      |      |      |
|**CA07**|      |      |      |      |      |  X   |      |      |
|**CA08**|      |      |   X  |      |      |      |      |      |
|**CA09**|      |      |      |      |      |      |  X   |      |

### 6.3 - Característica X RF e RNF

|        | CA01 | CA02 | CA03 | CA04 | CA05 | CA06 | CA07 | CA08 | CA09 |
|--------|------|------|------|------|------|------|------|------|------|
|**RF01**|      |      |      |  X   |      |      |      |      |      |
|**RF02**|      |      |      |  X   |      |      |      |      |      |
|**RF03**|      |      |      |  X   |      |      |      |      |      |
|**RF04**|      |      |      |  X   |      |      |      |      |      |
|**RF05**|      |      |      |  X   |      |      |      |      |      |
|**RNF01**|     |      |      |  X   |      |      |      |      |      |
|**RNF01**|     |      |      |  X   |      |      |      |      |      |
|**RNF01**|     |      |      |  X   |      |      |      |      |      |
|**RNF01**|     |      |      |  X   |      |      |      |      |      |

### 6.4 - RF X Caso de uso

| |RF01|RF02|RF03|RF04|RF05|RF06|RF07|RF08|RF09|RF10|RF11|RF12|RF13|RF14|RF15|RF16|
|-|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|-----|
|**UC01**| | | | | | | | | | | | | | | |X|
|**UC02**| | | | |X| | | | | | | | | | | |
|**UC03**| | | | |X| | | | | | | | | | |X|
|**UC04**| | | | | | |X| | |X| | | | | | |
|**UC05**|X| | | | | | | | | |X| |X| | | |
|**UC06**| | |X| | | | | | | | | | | | | |
|**UC07**| | | |X| | | | | | | | | | | | |
|**UC08**| | | | | | | | |X| | | | | | | |
|**UC09**| |X| | | | | | | | | |X| | |X| |
|**UC10**| | | | | |X| |X| | | | | | | | |
|**UC11**| | | | | |X| |X| | | | | | | | |
|**UC12**| |X| | | | | | | | | | | | | | |
|**UC13**| | | | | | | | | | | |X| | | | |
