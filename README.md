# Análise Exploratória de Rentabilidade de Corridas na Uber (Grande Rio)

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-An%C3%A1lise%20de%20Dados-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualiza%C3%A7%C3%A3o-11557C)
![PUC-Rio](https://img.shields.io/badge/PUC--Rio-P%C3%B3s--gradua%C3%A7%C3%A3o%20Data%20Analytics-800000)

Projeto desenvolvido como **Minimum Viable Product (MVP)** da disciplina de **Análise de Dados e Boas Práticas** da Pós-graduação em Data Analytics da **PUC-Rio**.

---

## 📌 Contexto e Objetivo

Este projeto analisa o histórico real de corridas como motorista parceiro na plataforma **Uber**, atuando principalmente no **Grande Rio** (com viagens eventuais até **Petrópolis**, na Região Serrana), entre **01/12/2023 e 05/12/2026** (rotina concentrada das **06h às 21h**).

O objetivo é identificar em quais faixas de distância, horários, categorias de serviço e dias da semana há maior rentabilidade por **quilômetro rodado (`R$/km`)** e por **hora em viagem com passageiro (`R$/h`)** para orientar decisões operacionais no dia a dia. Por se tratar de uma análise exploratória descritiva, não são utilizados modelos preditivos ou de aprendizado de máquina nesta etapa.

---

## 🎯 Perguntas e Hipóteses Investigadas

* **H1 (`R$/km` — Distância no UberX):** Corridas curtas no UberX (até 3 km) pagam mais por quilômetro rodado (`R$/km`) do que corridas longas (acima de 10 km)?
* **H2 (`R$/h` — Horários de pico):** Corridas no UberX nos horários de pico (06h às 10h e 17h às 20h) durante os dias de semana (segunda a sexta-feira) geram um ganho maior por hora em viagem com passageiro (`R$/h`) do que no meio do dia (10h às 17h)?
* **H3 (`R$/km` — Categorias de serviço):** As categorias **Prioridade** e **Uber Green** pagam mais por quilômetro rodado (`R$/km`) do que o **UberX** normal?
* **H4 (`R$/h` — Fins de semana):** Nos fins de semana (sábado e domingo), as corridas rendem mais por hora em viagem com passageiro (`R$/h`) do que nos dias de semana?

---

## 📊 Informações sobre o Dataset

* **Arquivo disponibilizado:** `uber_corridas_anonimizado.csv`
* **Proveniência:** Extração oficial do Portal de Privacidade da Uber (`driver_lifetime_trips-0.csv`), onde cada linha representa uma solicitação recebida no aplicativo (concluída, cancelada ou expirada).
* **Anonimização e recorte:** A extração original possuía **75 colunas** com metadados internos da plataforma e registros pessoais. Para garantir privacidade e foco analítico, foram mantidas apenas **12 variáveis** essenciais (identificador da corrida, categoria, status, indicadores booleanos, data/horário da solicitação, distância, duração e valores financeiros).
* **Volume de dados:**
  * **Base carregada (`df`):** 7.956 solicitações e 12 colunas.
  * **Base tratada (`df_limpo`):** 6.488 corridas concluídas válidas e 18 colunas (após remoção de 467 duplicidades, filtragem de viagens não concluídas, sem valor ou zeradas e criação das 6 variáveis derivadas de tempo, distância e rentabilidade `R$/km` e `R$/h`).
* **Escopo e limitações:** O cálculo de `R$/h` considera exclusivamente o tempo com passageiro dentro do veículo (do embarque ao desembarque), não contemplando tempo ocioso aguardando chamadas, deslocamento até o embarque, gastos com combustível/manutenção ou variáveis climáticas. Os resultados refletem a rotina individual do motorista na região analisada.

---

## 🗂️ Organização do Repositório

    mvp-analise-uber/
    ├── README.md                        # Documentação geral do projeto e guia de reprodução
    ├── mvp_analise_uber.ipynb           # Notebook completo com análises, pré-processamento e gráficos (Figuras 1 a 6)
    └── uber_corridas_anonimizado.csv    # Base de dados anonimizada (7.956 linhas x 12 colunas)

> **Notebook da análise:** O código completo, os diagnósticos de limpeza e as visualizações podem ser consultados diretamente no arquivo [`mvp_analise_uber.ipynb`](./mvp_analise_uber.ipynb) neste repositório ou executados no Google Colab: [Acesse o notebook no Google Colab](https://colab.research.google.com/drive/1kfvuU9Q-BdypxspKo7tdqfAYrRC9sSC7?usp=sharing).

---

## ⚙️ Como Reproduzir a Análise

O notebook foi estruturado para execução reprodutível sem dependência de arquivos locais:

1. Abra o notebook pelo link do **Google Colab** (conectado a uma conta Google) ou baixe o arquivo `mvp_analise_uber.ipynb` deste repositório.
2. No menu superior do Colab, clique em **Ambiente de execução → Reiniciar sessão e executar tudo**.
3. O código carregará automaticamente o arquivo `uber_corridas_anonimizado.csv` diretamente deste repositório via `pd.read_csv()`, executando todas as etapas de limpeza, cálculo das métricas e geração dos gráficos em `pandas` e `matplotlib`.
