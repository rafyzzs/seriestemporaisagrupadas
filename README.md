# Séries Temporais Agrupadas — Previsão de Tráfego Rodoviário

Pesquisa de **Iniciação Científica** desenvolvida na **Universidade Federal de São João del-Rei (UFSJ)**, com foco na **previsão de tráfego em rodovias brasileiras utilizando séries temporais hierárquicas (agrupadas)**.

## Sobre o projeto

O estudo aplica métodos de séries temporais hierárquicas para prever o fluxo de veículos em rodovias federais brasileiras, reconciliando previsões em diferentes níveis de agregação (por exemplo, agregações diárias e horárias). As análises são feitas em **R**, com documentos reproduzíveis em **Quarto** (`.qmd`).

Rodovias estudadas até o momento:

- **BR-040** (`BR040.qmd`)
- **BR-381** (`BR381.qmd`)

## Estrutura do repositório

- `BR040.qmd`, `BR381.qmd` — análises e modelagem por rodovia
- `graficos.qmd` — geração dos gráficos do estudo
- `dados/` — dados utilizados nas análises
- `Resultados_CV_Diario/`, `Resultados_CV_Horario/` — resultados de validação cruzada (agregações diária e horária)
- `resultados/` — demais resultados gerados
- `Artigos/` — referências bibliográficas do projeto
- `Imagens/` — imagens utilizadas nos documentos

## Tecnologias

- R e RStudio
- Quarto

## Autor

**Rafael Rodrigues da Costa Carvalho** — Ciência da Computação, UFSJ
[LinkedIn](https://www.linkedin.com/in/rafael-rodrigues-03b951332)
