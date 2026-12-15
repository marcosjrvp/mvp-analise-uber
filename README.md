# mvp-analise-uber
Base anonimizada e análise exploratória de dados (EDA) de corridas da Uber (R$/km e R$/h) — MVP de Data Analytics (PUC-Rio).
# Análise Exploratória da Rentabilidade de Corridas da Uber (R$/km e R$/h)

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-An%C3%A1lise%20de%20Dados-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualiza%C3%A7%C3%A3o-11557C)
![PUC-Rio](https://img.shields.io/badge/PUC--Rio-P%C3%B3s--gradua%C3%A7%C3%A3o%20Data%20Analytics-800000)

Projeto desenvolvido como **Minimum Viable Product (MVP)** da disciplina de **Análise de Dados e Boas Práticas** da Pós-graduação em Data Analytics da **PUC-Rio**.

---

## 📌 Descrição e Objetivo

O objetivo deste projeto é investigar quais fatores operacionais mais impactam a rentabilidade real de um motorista parceiro da Uber, comparando duas métricas complementares: **ganho por quilômetro (`R$/km`)** e **ganho por hora (`R$/h`)**.

A análise busca responder como distância percorrida, faixa horária, dia da semana e modalidade de serviço influenciam o retorno financeiro líquido por corrida.

---

## 🎯 Hipóteses Investigadas

O estudo exploratório avalia quatro hipóteses principais:

* **H1 (Distância da corrida):** Corridas mais curtas apresentam maior retorno proporcional por quilômetro (`R$/km`), enquanto corridas mais longas oferecem maior ganho bruto, mas menor eficiência por distância.
* **H2 (Horários de pico):** Os períodos de maior demanda urbana elevam o ganho por quilômetro (`R$/km`), mas o trânsito intenso pode limitar o ganho por hora (`R$/h`).
* **H3 (Fins de semana vs. dias úteis):** As corridas realizadas nos fins de semana apresentam comportamento distinto de rentabilidade (`R$/km` e `R$/h`) em comparação aos dias úteis.
* **H4 (Categorias de serviço):** Modalidades diferenciadas (`Prioridade` e `Uber Green`) geram retorno superior ao `uberX` tradicional.

---

## 📊 Informações sobre o Dataset

* **Arquivo disponibilizado:** `uber_corridas_anonimizado.csv`
* **Proveniência:** Extração oficial do Portal de Privacidade da Uber (`driver_lifetime_trips-0.csv`).
* **Anonimização e recorte:** A base original possuía **75 colunas** com metadados internos e registros pessoais. Para garantir privacidade e foco analítico, foram mantidas apenas **12 variáveis** essenciais (identificador da viagem, categoria, status, datas/horários de início e fim, distância, duração e valores financeiros).
* **Volume de dados:**
  * **Base carregada (`df`):** 7.956 registros e 12 colunas.
  * **Base tratada (`df_limpo`):** 6.488 corridas válidas e 18 colunas (após remoção de 467 duplicidades, viagens canceladas/não concluídas, registros com valores ausentes ou inconsistentes e criação das métricas derivadas `R$/km` e `R$/h`).

---

## 🗂️ Organização do Repositório

```text
mvp-analise-uber/
├── README.md                        # Documentação geral do projeto e guia de reprodução
└── uber_corridas_anonimizado.csv    # Base de dados anonimizada (7.956 linhas x 12 colunas)
