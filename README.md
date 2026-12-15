# Análise Exploratória: Casos Confirmados de COVID-19 (CSSEGISandData)

## Visão Geral
Este projecto apresenta uma análise exploratória inicial e estudos de visualização de dados sobre a série temporal de casos confirmados de COVID-19 (`time_series_19-covid-Confirmed.csv`, repositório **CSSEGISandData/COVID-19**), abrangendo o intervalo de `1/22/20` a `3/2/20` no caderno original.

Para além da consulta de valores, o trabalho destaca boas práticas de **Ciência de Dados** e **Visualização de Dados**, evidenciando como a estrutura tabular, a agregação por país, as dimensões da figura e a escala dos eixos influenciam a leitura dos resultados.

---

## Estrutura dos Dados e Escopo
* **Dimensão do conjunto de dados:** `141` linhas por `45` colunas (`Province/State`, `Country/Region`, `Lat`, `Long` e `41` colunas de datas de `1/22/20` a `3/2/20`).
* **Cobertura:** `75` valores distintos em `Country/Region` (incluindo `Mainland China`, `US`, `Australia`, `Canada`, `Brazil`, `Portugal`, entre outros), com registos em `Province/State` por vezes em falta (`NaN`) ou associados a embarcações/alocações específicas (`Diamond Princess cruise ship`, `From Diamond Princess`, etc.).
* **Agregação por país:** agrupamento por `Country/Region` através de `.sum()` na variável `confirmed_by_country`.

---

## Principais Observações e Decisões de Visualização
* **Contagem de linhas vs. casos:** utilizar `confirmed["Country/Region"].value_counts()` não reflecte adequadamente os casos ou a dimensão de um país, uma vez que alguns países estão divididos por províncias/linhas múltiplas e outros surgem numa única linha.
* **Evolução em `Mainland China`:** os casos acumulados passam de `547.0` em `1/22/20` para `80026.0` em `3/2/20`, sendo os novos casos diários obtidos por `.diff().dropna()`.
* **Proporções e escala do eixo Y:** um gráfico estreito (`figsize=(2, 5)`) comprime o eixo temporal em comparação com `figsize=(10, 5)`, e fixar `plt.ylim(0, 1386000000)` (população total da China em 2017) achata a curva acumulada sem representar incidência ou taxa de ataque.
* **Gráficos de barras vs. gráficos circulares (`pie`):** a comparação entre países na data final (`last_date = "3/2/20"`) é feita com gráfico de barras (`kind='bar'`), evitando-se gráficos circulares pela dificuldade de comparar ângulos/áreas e pela perda de legibilidade com muitas categorias.

---

## Como Reproduzir
1. Abra o caderno no **Google Colab** ou **Jupyter** com **Python 3**.
2. Instale ou garanta a disponibilidade das bibliotecas `pandas` e `matplotlib`.
3. Execute as células sequencialmente para carregar o ficheiro CSV remoto, inspeccionar `confirmed`, calcular `confirmed_by_country` e gerar os gráficos.

```python
import matplotlib.pyplot as plt
import pandas as pd

url = (
    "[https://raw.githubusercontent.com/CSSEGISandData/COVID-19/](https://raw.githubusercontent.com/CSSEGISandData/COVID-19/)"
    "master/csse_covid_19_data/csse_covid_19_time_series/"
    "time_series_19-covid-Confirmed.csv"
)

confirmed = pd.read_csv(url)
print(confirmed.shape)
print(confirmed["Country/Region"].nunique())


