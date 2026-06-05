# Exercício Prático — Row Level Security (RLS) no Power BI

## 1. Objetivo

Este projeto foi desenvolvido como trabalho em sala de aula de Business Intelligence II com foco na implementação de Row Level Security (RLS). O objetivo é permitir o acompanhamento dos repasses do Programa Bolsa Família, garantindo que diferentes perfis de usuários visualizem apenas os dados autorizados.

## 2. Fonte de Dados

Foi utilizada a base de dados de pagamentos do Programa Bolsa Família disponibilizada pelo professor para a atividade.

## 3. Relacionamentos

### Relacionamento 1

amostra_bolsa[UF] → dim_regioes[UF]

Cardinalidade: Muitos para Um (*:1)

Direção de filtro: Única

### Relacionamento 2

dim_regioes[Regiao] → dim_usuarios_rls[regiao_permitida]

Cardinalidade: Muitos para Um (*:1)

Direção de filtro: Única

## 4. Medidas DAX

### Total Repasses

Total Repasses =

SUM(amostra_bolsa[VALOR PARCELA])

### Total Beneficiários

Total Beneficiarios =

DISTINCTCOUNT(amostra_bolsa[NIS FAVORECIDO])

### Total Municípios

Total Municipios =

DISTINCTCOUNT(amostra_bolsa[NOME MUNICÍPIO])

### Ticket Média

Ticket Media =

AVERAGE(amostra_bolsa[VALOR PARCELA])

## 5. Dashboard

### Página 1 — Visão Geral Nacional

Indicadores apresentados:

* Total de Repasses
* Total de Beneficiários
* Total de Municípios Atendidos
* Ticket Média

Visualizações:

* Gráfico de barras de repasses por região
* Filtro por ANO
* Filtro por MÊS

### Página 2 — Detalhamento Regional

Visualizações:

* Matriz por UF
    * Total de Municípios
    * Total de Beneficiários
    * Ticket Média
    * Total de Repasses
* Top 10 municípios por valor de repasse
* Segmentação por região

## 6. Implementação do RLS

### RLS Estático

Foram criadas as seguintes funções:

* Admin
* Gestor_Norte
* Gestor_Nordeste
* Gestor_CentroOeste
* Gestor_Sudeste
* Gestor_Sul

Exemplo de filtro aplicado:

```DAX
[Regiao] = "Sudeste"
```

### RLS Dinâmico

Foi criada a função:

* Gestor_Regional_Dinamico

Filtro aplicado:

```DAX
[email_usuario] = USERPRINCIPALNAME()
```

O acesso é definido automaticamente de acordo com o e-mail do usuário autenticado.

## 7. Testes Realizados

Foram realizados testes utilizando:

* Funções estáticas por região.
* Função dinâmica com usuários simulados.
* Verificação dos filtros aplicados nas páginas do relatório.

Os resultados confirmaram que cada gestor visualiza apenas os dados da região permitida.
