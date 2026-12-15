# Análise de Vinhos Tintos (Vivino)

Análise exploratória de uma base de **8.666 vinhos tintos** (`data/Red.csv`) feita com pandas, matplotlib e seaborn.
O estudo vai do primeiro contato com os dados até um desafio de negócio: montar um catálogo inicial de 20 vinhos.

Cada análise segue o mesmo roteiro: **pergunta**, **conceitos**, **código**, **resultado** (com a identificação dos gráficos) e **interpretação**.
Todo o código, as saídas e os gráficos vêm do notebook [`analysis.ipynb`](analysis.ipynb).

## Sumário

- [Como executar](#como-executar)
- [Base de dados](#base-de-dados)
- [1. Primeiro contato com a base](#1-primeiro-contato-com-a-base)
  - [1.1 Carregamento e estrutura da base](#11-carregamento-e-estrutura-da-base)
  - [1.2 Resumo do preço](#12-resumo-do-preço)
- [2. Consultas e filtros](#2-consultas-e-filtros)
  - [2.1 Os 10 vinhos mais caros](#21-os-10-vinhos-mais-caros)
  - [2.2 Preço médio por país](#22-preço-médio-por-país)
  - [2.3 Os 10 vinhos mais bem avaliados](#23-os-10-vinhos-mais-bem-avaliados)
  - [2.4 Registros por país (França, Itália, Portugal e Chile)](#24-registros-por-país-frança-itália-portugal-e-chile)
  - [2.5 Vinhos bons e baratos](#25-vinhos-bons-e-baratos)
  - [2.6 Quantidade de vinhos por país](#26-quantidade-de-vinhos-por-país)
- [3. Estatística descritiva](#3-estatística-descritiva)
  - [3.1 Preço mínimo, médio e máximo por país](#31-preço-mínimo-médio-e-máximo-por-país)
  - [3.2 Amplitude, variância e desvio padrão do preço](#32-amplitude-variância-e-desvio-padrão-do-preço)
  - [3.3 Percentis e intervalo interquartil (IQR)](#33-percentis-e-intervalo-interquartil-iqr)
  - [3.4 Faixa de preço acessível](#34-faixa-de-preço-acessível)
  - [3.5 Média, mediana, moda e desvio da nota](#35-média-mediana-moda-e-desvio-da-nota)
  - [3.6 Resumo geral com describe()](#36-resumo-geral-com-describe)
- [4. Parte 6: análise univariada (gráficos)](#4-parte-6-análise-univariada-gráficos)
  - [4.1 Histograma do preço](#41-histograma-do-preço)
  - [4.2 Histograma da nota](#42-histograma-da-nota)
  - [4.3 Boxplot do preço e outliers](#43-boxplot-do-preço-e-outliers)
  - [4.4 Vinhos por país (top 10)](#44-vinhos-por-país-top-10)
  - [4.5 Vinícolas com mais vinhos (top 10)](#45-vinícolas-com-mais-vinhos-top-10)
  - [4.6 Popularidade das vinícolas](#46-popularidade-das-vinícolas)
  - [4.7 Distribuição do número de avaliações](#47-distribuição-do-número-de-avaliações)
- [5. Parte 7: análises bivariadas](#5-parte-7-análises-bivariadas)
  - [5.1 Preço × nota](#51-preço--nota)
  - [5.2 Número de avaliações × nota](#52-número-de-avaliações--nota)
  - [5.3 Preço × número de avaliações](#53-preço--número-de-avaliações)
  - [5.4 Ranking de países: média × mediana do preço](#54-ranking-de-países-média--mediana-do-preço)
  - [5.5 Ranking de países pela nota (mínimo de 30 registros)](#55-ranking-de-países-pela-nota-mínimo-de-30-registros)
  - [5.6 Preço nos 5 países com mais registros](#56-preço-nos-5-países-com-mais-registros)
  - [5.7 Preço por safra](#57-preço-por-safra)
  - [5.8 Vinícolas mais bem avaliadas (mínimo de 10 registros)](#58-vinícolas-mais-bem-avaliadas-mínimo-de-10-registros)
  - [5.9 Preço nos 5 países com mais registros (com quartis e IQR)](#59-preço-nos-5-países-com-mais-registros-com-quartis-e-iqr)
- [6. Parte 8: correlação](#6-parte-8-correlação)
  - [6.1 Matriz de correlação (Pearson)](#61-matriz-de-correlação-pearson)
  - [6.2 Correlação × causalidade](#62-correlação--causalidade)
- [7. Parte 9: desafio final, catálogo de 20 vinhos](#7-parte-9-desafio-final-catálogo-de-20-vinhos)
  - [7.1 Seleção do catálogo](#71-seleção-do-catálogo)
  - [7.2 Tabela final](#72-tabela-final)

## Como executar

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
pip install seaborn
```

Depois, abra o `analysis.ipynb`, reinicie o kernel e rode todas as células (**Restart** + **Run All**).

> O `requirements.txt` não lista o `seaborn`, por isso a instalação separada.
> A reprodução foi verificada executando o notebook do início ao fim em um ambiente novo, criado só com esses comandos: todas as células rodam sem erro.

## Base de dados

| Coluna | Descrição | Unidade |
|---|---|---|
| `Name` | Nome do vinho | texto |
| `Country` | País de origem | texto |
| `Region` | Região de produção | texto |
| `Winery` | Vinícola | texto |
| `Rating` | Nota média no Vivino | pontos (1 a 5) |
| `NumberOfRatings` | Quantidade de avaliações | avaliações |
| `Price` | Preço | euro (€) |
| `Year` | Safra | ano (`N.V.` = sem safra) |

---

## 1. Primeiro contato com a base

### 1.1 Carregamento e estrutura da base

**Pergunta:** Como a base está organizada e qual é o tamanho dela?

**Conceitos:**

- `pd.read_csv`: lê o arquivo CSV e cria um DataFrame (tabela).
- `head`, `tail` e `sample`: mostram as primeiras, as últimas e linhas aleatórias.
- `shape`: devolve (linhas, colunas).

**Código:**

```python
import pandas as pd 
import numpy as np 
import matplotlib.pyplot as plt 
import seaborn as sns
print("deu bom")
```

```python
df = pd.read_csv("data/Red.csv")
df.head()
```

```python
df.tail()
```

```python
df.sample(10)
```

```python
df.shape
```

**Resultado:**

```text
                                 Name  Country     Region  \
0                        Pomerol 2011   France    Pomerol   
1                          Lirac 2017   France      Lirac   
2  Erta e China Rosso di Toscana 2015    Italy    Toscana   
3                      Bardolino 2019    Italy  Bardolino   
4      Ried Scheibner Pinot Noir 2016  Austria  Carnuntum   

                  Winery  Rating  NumberOfRatings  Price  Year  
0  Château La Providence     4.2              100  95.00  2011  
1     Château Mont-Redon     4.3              100  15.50  2017  
2             Renzo Masi     3.9              100   7.45  2015  
3             Cavalchina     3.5              100   8.72  2019  
4            Markowitsch     3.9              100  29.15  2016
```

<details>
<summary>Ver saída (20 linhas)</summary>

```text
                                  Name        Country  \
8661              6th Sense Syrah 2016  United States   
8662   Botrosecco Maremma Toscana 2016          Italy   
8663                   Haut-Médoc 2010         France   
8664                       Shiraz 2019      Australia   
8665  Portillo Cabernet Sauvignon 2016      Argentina   

                       Region                     Winery  Rating  \
8661                     Lodi       Michael David Winery     3.8   
8662          Maremma Toscana                Le Mortelle     4.0   
8663               Haut-Médoc  Château Cambon La Pelouse     3.7   
8664  South Eastern Australia                Yellow Tail     3.5   
8665                  Tunuyán                  Salentein     3.4   

      NumberOfRatings  Price  Year  
8661              994  16.47  2016  
8662              995  20.09  2016  
8663              996  23.95  2010  
8664              998   6.21  2019  
8665              999   7.88  2016
```

</details>

<details>
<summary>Ver saída (23 linhas)</summary>

```text
                                     Name    Country               Region  \
7309    Vineyards Cabernet Sauvignon 2019  Argentina              Mendoza   
6401                         Crianza 2016      Spain                Rioja   
2400                           Tinto 2018      Spain    Costers del Segre   
3628             Tempranillo Reserva 2004      Spain     Ribera del Duero   
339                          Fronsac 2015     France              Fronsac   
7209              Poggiassai Toscana 2010      Italy              Toscana   
3385  Les Cépages Cabernet Sauvignon 2017     France            Pays d'Oc   
4453                           Ferro 2013      Italy              Toscana   
6096             Châteauneuf-du-Pape 2013     France  Châteauneuf-du-Pape   
546                 St. Henri Shiraz 2013  Australia      South Australia   

                            Winery  Rating  NumberOfRatings   Price  Year  
7309                      Trapiche     3.6              695    5.25  2019  
6401                   Cune (CVNE)     3.6             5593    7.10  2016  
2400                    La Boscana     3.6              208    8.32  2018  
3628                Campos Goticos     4.1               29   25.20  2004  
339    Château Moulin Haut-Laroque     4.0              109   22.37  2015  
7209                Poggio Bonelli     3.9               68   21.51  2010  
3385  Baron Philippe de Rothschild     3.3              279    8.78  2017  
4453                      Collazzi     4.1               35   86.33  2013  
6096   Clos des Papes (Paul Avril)     4.3              515   86.76  2013  
546                       Penfolds     4.4             1165  109.13  2013
```

</details>

```text
(8666, 8)
```

**Interpretação:**

- A base tem **8.666 vinhos** (linhas) e **8 colunas**.
- Cada linha é um vinho; há colunas de texto (`Name`, `Country`, `Region`, `Winery`, `Year`) e numéricas (`Rating`, `NumberOfRatings`, `Price`).
- `Year` é texto porque alguns vinhos não têm safra (`N.V.`).

### 1.2 Resumo do preço

**Pergunta:** Qual é a faixa de preços dos vinhos?

**Conceitos:**

- `pd.to_numeric`: garante que a coluna é numérica.
- `describe`: quantidade, média, desvio padrão, mínimo, quartis e máximo.

**Código:**

```python
df["Price"] = pd.to_numeric(df["Price"], errors="coerce")
df["Price"].describe()
```

**Resultado:**

```text
count    8666.000000
mean       39.145065
std        84.936307
min         3.550000
25%        10.680000
50%        18.200000
75%        38.142500
max      3410.790000
Name: Price, dtype: float64
```

**Interpretação:**

- Preços de **3,55 €** a **3.410,79 €**.
- Média (**39,15 €**) bem maior que a mediana (**18,20 €**): poucos vinhos muito caros puxam a média para cima.
- 75% dos vinhos custam até **38,14 €**.

---

## 2. Consultas e filtros

### 2.1 Os 10 vinhos mais caros

**Pergunta:** Quais são os vinhos mais caros da base?

**Conceitos:**

- `sort_values(ascending=False)`: ordena do maior para o menor.
- `head(10)`: pega as 10 primeiras linhas.

**Código:**

```python
mais_caros = df.sort_values("Price", ascending=False)
mais_caros[["Name", "Country", "Winery", "Year", "Rating", "Price"]].head(10)
```

**Resultado:**

<details>
<summary>Ver saída (23 linhas)</summary>

```text
                                                   Name Country  \
2344                                       Pomerol 2012  France   
7466  Saint-Émilion Grand Cru (Premier Grand Cru Cla...  France   
5560           Pauillac (Premier Grand Cru Classé) 2010  France   
4395           Pauillac (Premier Grand Cru Classé) 1992  France   
4124     Pessac-Léognan (Premier Grand Cru Classé) 2010  France   
2703  Saint-Émilion Grand Cru (Premier Grand Cru Cla...  France   
2378           Pauillac (Premier Grand Cru Classé) 1989  France   
951                      Barolo Riserva Monfortino 2013   Italy   
8056           Pauillac (Premier Grand Cru Classé) 1992  France   
1804           Pauillac (Premier Grand Cru Classé) 1993  France   

                         Winery  Year  Rating    Price  
2344                     Pétrus  2012     4.7  3410.79  
7466             Château Ausone  2010     4.5  1599.95  
5560  Château Lafite Rothschild  2010     4.4  1399.00  
4395  Château Lafite Rothschild  1992     4.5  1266.25  
4124         Château Haut-Brion  2010     4.6  1197.90  
2703       Château Cheval Blanc  2010     4.6  1190.00  
2378  Château Mouton Rothschild  1989     4.6  1168.77  
951            Giacomo Conterno  2013     4.8  1115.50  
8056  Château Mouton Rothschild  1992     4.4  1071.29  
1804  Château Mouton Rothschild  1993     4.5  1051.80
```

</details>

**Interpretação:**

- O mais caro é o **Pétrus Pomerol 2012** (3.410,79 €).
- 9 dos 10 são franceses, quase todos de Bordeaux (Premier Grand Cru Classé); o único fora da França é o Barolo Monfortino (Itália).
- São vinhos de luxo, muitos de safras antigas.

### 2.2 Preço médio por país

**Pergunta:** Quais países têm o maior preço médio?

**Conceitos:**

- `groupby`: agrupa as linhas por país.
- `mean`: calcula a média de cada grupo.

**Código:**

```python
df.groupby("Country")["Price"].mean().sort_values(ascending=False).head(10)
```

**Resultado:**

```text
Country
France           63.163732
United States    52.632139
Australia        41.008415
Lebanon          37.208667
Italy            35.533328
China            35.000000
Switzerland      33.904167
New Zealand      29.038254
Moldova          28.855000
Spain            25.696541
Name: Price, dtype: float64
```

**Interpretação:**

- **França** lidera (63,16 €), seguida de Estados Unidos (52,63 €) e Austrália (41,01 €).
- A média é sensível a valores extremos: a análise 5.4 compara com a mediana.

### 2.3 Os 10 vinhos mais bem avaliados

**Pergunta:** Quais vinhos têm as maiores notas?

**Conceitos:**

- `sort_values` pela coluna `Rating`, em ordem decrescente.

**Código:**

```python
mais_avaliados = df.sort_values("Rating", ascending=False)
mais_avaliados[["Name", "Country", "Winery", "Year", "Rating", "Price"]].head(10)
```

**Resultado:**

<details>
<summary>Ver saída (23 linhas)</summary>

```text
                                                   Name        Country  \
8086                        Veneto Alzero Cabernet 2009          Italy   
951                      Barolo Riserva Monfortino 2013          Italy   
8073                                       Toscana 2016          Italy   
4031                L'Ermita Velles Vinyes Priorat 2008          Spain   
3747  Beckstoffer Las Piedras Vineyard Cabernet Sauv...  United States   
3420                                             G 2015   South Africa   
2044                                         Unico 2006          Spain   
2344                                       Pomerol 2012         France   
6352                Unico Reserva Especial Edición 2006          Spain   
6346      Tenuta Guado al Tasso Bolgheri Superiore 2017          Italy   

                    Winery  Year  Rating    Price  
8086  Quintarelli Giuseppe  2009     4.8   324.95  
951       Giacomo Conterno  2013     4.8  1115.50  
8073               Masseto  2016     4.8   960.17  
4031       Álvaro Palacios  2008     4.8   672.60  
3747            Paul Hobbs  2015     4.8   368.47  
3420        4G Wine Estate  2015     4.8   463.03  
2044          Vega Sicilia  2006     4.7   329.00  
2344                Pétrus  2012     4.7  3410.79  
6352          Vega Sicilia  2006     4.7   568.40  
6346              Antinori  2017     4.7   125.00
```

</details>

**Interpretação:**

- A maior nota da base é **4,8**, alcançada por 6 vinhos.
- Todos custam mais de 125 €: nota máxima e preço alto aparecem juntos.
- Itália, Espanha, Estados Unidos, África do Sul e França aparecem na lista.

### 2.4 Registros por país (França, Itália, Portugal e Chile)

**Pergunta:** Quantos vinhos cada um desses países tem na base?

**Conceitos:**

- Filtro booleano: `df[df["Country"] == "France"]`.
- `len` e `shape`: contam as linhas.
- `for`: repete a contagem para cada país.

**Código:**

```python
df_france = df[df["Country"] == "France"]
df_france.shape
```

```python
franca = df[df["Country"] == "France"]
len(franca)
```

```python
for pais in ["France", "Italy", "Portugal", "Chile"]:
    print(pais, len(df[df["Country"] == pais]))
```

**Resultado:**

```text
(2256, 8)
```

```text
2256
```

```text
France 2256
Italy 2650
Portugal 230
Chile 326
```

**Interpretação:**

- Itália **2.650**, França **2.256**, Chile **326** e Portugal **230**.

### 2.5 Vinhos bons e baratos

**Pergunta:** Quais vinhos custam menos de 30 €, têm nota 4 ou mais e pelo menos 100 avaliações?

**Conceitos:**

- Filtro com várias condições ligadas por `&`.
- `loc`: seleciona linhas e colunas.
- Ordenação por duas colunas: nota (maior primeiro) e preço (menor primeiro).

**Código:**

```python
df["Price"] = pd.to_numeric(df["Price"], errors="coerce")
df["NumberOfRatings"] = pd.to_numeric(df["NumberOfRatings"].astype(str).str.strip(), errors="coerce")

filtro = (df["Price"] < 30) & (df["Rating"] >= 4) & (df["NumberOfRatings"] >= 100)\

selecionados = df.loc[filtro, ["Name", "Country", "Winery", "Rating", "NumberOfRatings", "Price"]]

print("Quantidade", len(selecionados))
selecionados.sort_values(["Rating", "Price"], ascending=[False, True]).head(10)
```

**Resultado:**

```text
Quantidade 819
```

<details>
<summary>Ver saída (23 linhas)</summary>

```text
                                                   Name  Country  \
6162  Cosimo Varvaglione Collezione Privata Primitiv...    Italy   
2043                             Cubardi Primitivo 2017    Italy   
6506                                  F Negroamaro 2017    Italy   
1135                                    Shavkapito 2017  Georgia   
102   60 Sessantanni Old Vines Primitivo di Manduria...    Italy   
2613  Vigne Vecchie Leggenda Primitivo di Manduria 2016    Italy   
2222           Vigne Vecchie Primitivo di Manduria 2016    Italy   
6660                              Solone Primitivo 2017    Italy   
8637       Il Bacca Old Vine Primitivo di Manduria 2016    Italy   
3048                  Nauna Primitivo - Negroamaro 2016    Italy   

                   Winery  Rating  NumberOfRatings  Price  
6162          Varvaglione     4.5              526  21.90  
2043      Schola Sarmenti     4.4              185  14.35  
6506          San Marzano     4.4              572  15.95  
1135             Mukhrani     4.4              140  16.90  
102           San Marzano     4.4             1028  17.24  
2613  Vigneti del Salento     4.4             2246  17.50  
2222  Vigneti del Salento     4.4              196  18.40  
6660      Lorusso Michele     4.4              591  20.89  
8637           Luccarelli     4.4              988  20.90  
3048      Schola Sarmenti     4.4              259  20.97
```

</details>

**Interpretação:**

- **819 vinhos** passam no filtro.
- O topo é dominado por **Primitivo/Negroamaro da Puglia (Itália)**.
- O melhor é o Varvaglione Collezione Privata (nota 4,5 por 21,90 €).

### 2.6 Quantidade de vinhos por país

**Pergunta:** Quais países têm mais vinhos na base?

**Conceitos:**

- `value_counts`: conta quantas vezes cada valor aparece, do maior para o menor.

**Código:**

```python
contagem = df["Country"].value_counts()
contagem
```

**Resultado:**

<details>
<summary>Ver saída (32 linhas)</summary>

```text
Country
Italy            2650
France           2256
Spain            1142
South Africa      500
United States     374
Chile             326
Germany           248
Australia         246
Argentina         246
Portugal          230
Austria           220
New Zealand        63
Brazil             40
Romania            23
Lebanon            15
Greece             13
Israel             13
Switzerland        12
Hungary             9
Moldova             8
Slovenia            8
Turkey              6
Georgia             5
Uruguay             4
Croatia             2
Bulgaria            2
Canada              2
Mexico              1
China               1
Slovakia            1
Name: count, dtype: int64
```

</details>

**Interpretação:**

- Itália (2.650), França (2.256) e Espanha (1.142) lideram.
- São 30 países; vários têm menos de 10 vinhos (China, México e Eslováquia têm só 1).

---

## 3. Estatística descritiva

### 3.1 Preço mínimo, médio e máximo por país

**Pergunta:** Quanto custam os vinhos de cada país?

**Conceitos:**

- `groupby(...).agg(...)`: várias medidas de uma vez (agregação nomeada).
- Amplitude = máximo − mínimo.

**Código:**

```python
precos_pais = (
    df.groupby("Country")["Price"]
    .agg(quantidade="size", preco_min="min", preco_medio="mean", preco_max="max")

)

precos_pais["amplitude"] = precos_pais["preco_max"] - precos_pais["preco_min"]

precos_pais.round(2).sort_values("preco_medio", ascending=False)
```

**Resultado:**

<details>
<summary>Ver saída (32 linhas)</summary>

```text
               quantidade  preco_min  preco_medio  preco_max  amplitude
Country                                                                
France               2256       4.50        63.16    3410.79    3406.29
United States         374       5.72        52.63     721.34     715.62
Australia             246       5.79        41.01     730.12     724.33
Lebanon                15      10.84        37.21      53.52      42.68
Italy                2650       3.79        35.53    1115.50    1111.71
China                   1      35.00        35.00      35.00       0.00
Switzerland            12      15.11        33.90      70.19      55.08
New Zealand            63       9.99        29.04     135.00     125.01
Moldova                 8      10.98        28.86      98.98      88.00
Spain                1142       3.55        25.70     672.60     669.05
Argentina             246       4.78        22.37     273.71     268.93
Germany               248       5.38        22.19     129.00     123.62
South Africa          500       4.90        21.64     463.03     458.13
Georgia                 5      14.90        21.53      32.90      18.00
Austria               220       5.65        21.50     149.00     143.35
Chile                 326       4.25        21.49     239.00     234.75
Croatia                 2      18.90        21.40      23.90       5.00
Portugal              230       4.75        20.21     136.47     131.72
Slovakia                1      19.90        19.90      19.90       0.00
Brazil                 40       6.77        18.70      73.06      66.29
Israel                 13       9.95        18.63      34.90      24.95
Turkey                  6      11.50        18.60      35.00      23.50
Greece                 13       9.70        17.99      36.95      27.25
Canada                  2      14.95        14.95      14.95       0.00
Hungary                 9       7.22        14.64      24.50      17.28
Romania                23       6.90        14.50      29.50      22.60
Uruguay                 4      13.09        14.39      15.90       2.81
Slovenia                8       7.65        11.90      19.99      12.34
Bulgaria                2       8.87        10.15      11.43       2.56
Mexico                  1       8.65         8.65       8.65       0.00
```

</details>

**Interpretação:**

- França tem a maior média (63,16 €) e a maior amplitude (3.406,29 €).
- O vinho mais barato da base é espanhol (3,55 €).
- Países com 1 vinho (ex.: China) têm amplitude 0: a medida não diz nada com amostra tão pequena.

### 3.2 Amplitude, variância e desvio padrão do preço

**Pergunta:** Quão espalhados estão os preços?

**Conceitos:**

- **Amplitude**: diferença entre o maior e o menor valor.
- **Variância**: média dos quadrados das distâncias até a média (unidade: €²).
- **Desvio padrão**: raiz da variância, na mesma unidade dos dados (€).

**Código:**

```python
preco = df["Price"]

amplitude = preco.max() - preco.min()
variancia = preco.var()
desvio = preco.std()

print(f"Mínimo:        {preco.min():.2f} €")
print(f"Máximo:        {preco.max():.2f} €")
print(f"Amplitude:     {amplitude:.2f} €")
print(f"Média:         {preco.mean():.2f} €")
print(f"Variancia:     {variancia:.2f} €²")
print(f"Desvio Padrao: {desvio:.2f} €")
```

**Resultado:**

```text
Mínimo:        3.55 €
Máximo:        3410.79 €
Amplitude:     3407.24 €
Média:         39.15 €
Variancia:     7214.18 €²
Desvio Padrao: 84.94 €
```

**Interpretação:**

- Amplitude de **3.407,24 €** e desvio padrão de **84,94 €**.
- O desvio é maior que a própria média (39,15 €): os preços são muito dispersos, por causa dos vinhos de luxo.

### 3.3 Percentis e intervalo interquartil (IQR)

**Pergunta:** Qual é a faixa de preço mais representativa?

**Conceitos:**

- **Percentil**: valor abaixo do qual está uma porcentagem dos dados (P90 = 90% abaixo).
- **Quartis**: Q1 (25%), mediana (50%) e Q3 (75%).
- **IQR** = Q3 − Q1: faixa dos 50% centrais.

**Código:**

```python
preco = df["Price"]

percentis = preco.quantile([0.10, 0.25, 0.50, 0.75, 0.90])
percentis
```

```python
q1 = preco.quantile(0.25)
q3 = preco.quantile(0.75)
iqr = q3 - q1

print(f"Q1 (25%):  {q1:.2f} €")
print(f"Q3 (75%):  {q3:.2f} €")
print(f"IQR:       {iqr:.2f} €")
print(f"50% centrais: de {q1:.2f} € a {q3:.2f} €")
```

**Resultado:**

```text
0.10     7.5900
0.25    10.6800
0.50    18.2000
0.75    38.1425
0.90    77.0050
Name: Price, dtype: float64
```

```text
Q1 (25%):  10.68 €
Q3 (75%):  38.14 €
IQR:       27.46 €
50% centrais: de 10.68 € a 38.14 €
```

**Interpretação:**

> a conclusão é que os 10% mais caros estão praticamente em outro nicho, vinhos de luxo, pois ultrapassam os 77 euros e chegam até 3400 euros, o que é centenas de vezes maior do que a média de valores  

### 3.4 Faixa de preço acessível

**Pergunta:** Quantos vinhos estão entre Q1 e a mediana do preço, com nota 4 ou mais e pelo menos 100 avaliações?

**Conceitos:**

- Filtro combinando os quartis calculados antes com nota e popularidade.

**Código:**

```python
acessivel = df[(preco >= q1) & (preco <= preco.quantile(0.50)) & (df["Rating"] >= 4) & (df["NumberOfRatings"] >= 100)]
len(acessivel)
```

**Resultado:**

```text
291
```

**Interpretação:**

- **291 vinhos** custam entre 10,68 € e 18,20 € e são bem avaliados por muita gente.

### 3.5 Média, mediana, moda e desvio da nota

**Pergunta:** Como se comportam as notas dos vinhos?

**Conceitos:**

- **Média**: soma ÷ quantidade.
- **Mediana**: valor do meio.
- **Moda**: valor mais frequente.
- **Desvio padrão**: dispersão em torno da média.

**Código:**

```python
nota = df["Rating"]

print(f"Média:     {nota.mean():.2f}")
print(f"Mediana:   {nota.median():.2f}")
print(f"Moda:      {nota.mode()[0]:.2f}")
print(f"Desvio Padrão: {nota.std():.2f}")
```

**Resultado:**

```text
Média:     3.89
Mediana:   3.90
Moda:      3.80
Desvio Padrão: 0.31
```

**Interpretação:**

- Média **3,89**, mediana **3,90** e moda **3,80**: valores próximos indicam distribuição quase simétrica.
- Desvio padrão de **0,31**: as notas variam pouco, ao contrário do preço.

### 3.6 Resumo geral com describe()

**Pergunta:** O que o resumo de todas as colunas numéricas mostra?

**Conceitos:**

- `describe`: count, mean, std, min, quartis e max de cada coluna numérica.

**Código:**

```python
df["Year"] = pd.to_numeric(df["Year"], errors="coerce")
df.describe()
```

**Resultado:**

```text
            Rating  NumberOfRatings        Price         Year
count  8666.000000      8666.000000  8666.000000  8658.000000
mean      3.890342       415.287445    39.145065  2014.818434
std       0.308548       899.726373    84.936307     3.281252
min       2.500000        25.000000     3.550000  1988.000000
25%       3.700000        66.000000    10.680000  2014.000000
50%       3.900000       157.000000    18.200000  2016.000000
75%       4.100000       401.000000    38.142500  2017.000000
max       4.800000     20293.000000  3410.790000  2019.000000
```

**Interpretação:**

> aqui temos count sendo a quantidade de avaliacoes de vinhos, mean como a média aritmética quer indica a tendencia geral. O desvio padrao mostra o quanto os valores se afastam da média, ou seja, a dispersão baseado na média. Por esse valores conseguimos ter uma noção de quanto o consumidor médio está disposto a pagar nos vinhos, dado que apenas 10% ultrapassa de 77 euros.  

---

## 4. Parte 6: análise univariada (gráficos)

### 4.1 Histograma do preço

**Pergunta:** Como os preços se distribuem? Qual número de bins mostra melhor a distribuição?

**Conceitos:**

- **Histograma**: divide os valores em intervalos (bins) e conta quantos vinhos caem em cada um.
- **Assimetria à direita**: cauda longa para os valores altos.
- **Escala logarítmica**: espaça 10, 100, 1.000 igualmente, para enxergar dados muito concentrados.

**Código:**

```python
fig, axes = plt.subplots(1, 3, figsize=(16, 4.5), sharey=False)

for ax, bins in zip(axes, [10, 30, 100]):
    sns.histplot(data=df, x="Price", bins=bins, color="#3b6fb6", edgecolor="white", linewidth=0.5, ax=ax)
    ax.set_title(f"{bins} bins")
    ax.set_xlabel("Preço (€)")
    ax.set_ylabel("Quantidade de vinhos")
    ax.grid(axis="y", alpha=0.3)
    sns.despine(ax=ax)

fig.suptitle("Distribuição de preços dos vinhos tintos", fontsize=14)
plt.tight_layout()
plt.show()
```

```python
import seaborn as sns
import matplotlib.pyplot as plt
from matplotlib.ticker import FuncFormatter

mediana = df["Price"].median()

fig, axes = plt.subplots(1, 3, figsize=(16, 4.5))

for ax, bins in zip(axes, [10, 30, 100]):
    sns.histplot(data=df, x="Price", bins=bins, log_scale=True,
                 color="#3b6fb6", edgecolor="white", linewidth=0.5, ax=ax)

    # linha da mediana
    ax.axvline(mediana, color="#333333", linestyle="--", linewidth=1.2)
    ax.text(mediana * 1.08, ax.get_ylim()[1] * 0.92, f"mediana {mediana:.0f} €", fontsize=9)

    # eixo X com valores em euro (em vez de 10^1, 10^2...)
    ax.set_xticks([5, 10, 20, 50, 100, 200, 500, 1000, 3000])
    ax.xaxis.set_major_formatter(FuncFormatter(lambda x, _: f"{x:g} €"))
    ax.tick_params(axis="x", labelrotation=45)

    ax.set_title(f"{bins} bins")
    ax.set_xlabel("Preço (€, escala logarítmica)")
    ax.set_ylabel("Quantidade de vinhos")
    ax.grid(axis="y", alpha=0.3)
    sns.despine(ax=ax)

fig.suptitle("Distribuição de preços dos vinhos tintos", fontsize=14)
plt.tight_layout()
plt.show()
```

**Resultado:**

![Distribuição de preços dos vinhos tintos (painéis com 10, 30 e 100 bins)](imagens/4_1_histograma_do_preco_1.png)

| Elemento | Descrição |
|---|---|
| Título | Distribuição de preços dos vinhos tintos (painéis com 10, 30 e 100 bins) |
| Eixo X | Preço (€) |
| Eixo Y | Quantidade de vinhos |
| Legenda | Não se aplica (uma única série) |

![Distribuição de preços dos vinhos tintos (painéis com 10, 30 e 100 bins)](imagens/4_1_histograma_do_preco_2.png)

| Elemento | Descrição |
|---|---|
| Título | Distribuição de preços dos vinhos tintos (painéis com 10, 30 e 100 bins) |
| Eixo X | Preço (€, escala logarítmica) |
| Eixo Y | Quantidade de vinhos |
| Legenda | Não se aplica (uma série); a linha tracejada marca a mediana (18 €), indicada no texto do gráfico |

**Interpretação:**

> O gráfico deixa claro que a maior parte dos vinhos custa por volta de 20 euros.  
> é possível notar uma assimetria também, cauda da direita é maior, representando uma assimetria de extrimidade.  

### 4.2 Histograma da nota

**Pergunta:** Como as notas se distribuem?

**Conceitos:**

- Histograma com intervalos de 0,1 ponto (`binwidth=0.1`).
- Linha da média para comparar com o formato da distribuição.

**Código:**

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

df = pd.read_csv("data/Red.csv")
nota = df["Rating"]

fig, ax = plt.subplots(figsize=(11, 4.8))
sns.histplot(data=df, x="Rating", binwidth=0.1, binrange=(2.45, 4.85),
             color="#3b6fb6", edgecolor="white", linewidth=0.8, ax=ax)

ax.axvline(nota.mean(), color="#333333", linestyle="--", linewidth=1.2)
ax.text(nota.mean() + 0.03, ax.get_ylim()[1] * 0.93, f"média {nota.mean():.2f}", fontsize=9)

ax.set_xticks([x / 10 for x in range(25, 49)])
ax.tick_params(axis="x", labelrotation=45)
ax.set_title("Distribuição das avaliações dos vinhos tintos", fontsize=13)
ax.set_xlabel("Nota (escala Vivino de 1 a 5)")
ax.set_ylabel("Quantidade de vinhos")
ax.grid(axis="y", alpha=0.3)
sns.despine(ax=ax)
plt.tight_layout()
plt.show()
```

**Resultado:**

![Distribuição das avaliações dos vinhos tintos](imagens/4_2_histograma_da_nota.png)

| Elemento | Descrição |
|---|---|
| Título | Distribuição das avaliações dos vinhos tintos |
| Eixo X | Nota (escala Vivino de 1 a 5) |
| Eixo Y | Quantidade de vinhos |
| Legenda | Não se aplica (uma série); a linha tracejada marca a média (3,89), indicada no texto do gráfico |

**Interpretação:**

> Melhora a vizualição para uma noção melhor da avaliação dos vinhos, no cado a média fica em 3.89, coerente com a distribuicao do grafico, que é simétrico. A maior diferença entre os preços é a simeteteria.  

### 4.3 Boxplot do preço e outliers

**Pergunta:** Existem preços atípicos (outliers)? Quantos? (sem remover registros)

**Conceitos:**

- **Boxplot**: caixa de Q1 a Q3, linha na mediana, bigodes até 1,5 × IQR.
- **Outlier**: valor acima de Q3 + 1,5 × IQR ou abaixo de Q1 − 1,5 × IQR.

**Código:**

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

df = pd.read_csv("data/Red.csv")
preco = df["Price"]

# quartis, IQR e limites
q1 = preco.quantile(0.25)
q3 = preco.quantile(0.75)
iqr = q3 - q1
limite_inferior = q1 - 1.5 * iqr
limite_superior = q3 + 1.5 * iqr

print(f"Q1: {q1:.2f} €")
print(f"Q3: {q3:.2f} €")
print(f"IQR: {iqr:.2f} €")
print(f"Limite inferior: {limite_inferior:.2f} €")
print(f"Limite superior: {limite_superior:.2f} €")

# outliers (só identifica, não remove nada)
outliers = df[(preco < limite_inferior) | (preco > limite_superior)]
print(f"\nOutliers: {len(outliers)} de {len(df)} vinhos ({len(outliers) / len(df):.1%})")

# boxplots
fig, axes = plt.subplots(2, 1, figsize=(12, 6))

sns.boxplot(x=preco, color="#3b6fb6", ax=axes[0], flierprops={"marker": "o", "markersize": 3, "alpha": 0.4})
axes[0].set_title("Boxplot de preços (escala normal)")
axes[0].set_xlabel("Preço (€)")

sns.boxplot(x=preco, color="#3b6fb6", ax=axes[1], flierprops={"marker": "o", "markersize": 3, "alpha": 0.4})
axes[1].axvline(limite_superior, color="#c0392b", linestyle="--", linewidth=1.2)
axes[1].text(limite_superior + 3, -0.35, f"limite superior {limite_superior:.2f} €", color="#c0392b", fontsize=9)
axes[1].set_xlim(0, 300)
axes[1].set_title("Zoom: preços até 300 €")
axes[1].set_xlabel("Preço (€)")

for ax in axes:
    ax.grid(axis="x", alpha=0.3)
    sns.despine(ax=ax, left=True)

plt.tight_layout()
plt.show()

# 10 vinhos mais caros entre os outliers
outliers.sort_values("Price", ascending=False)[["Name", "Country", "Winery", "Year", "Rating", "Price"]].head(10)
```

**Resultado:**

```text
Q1: 10.68 €
Q3: 38.14 €
IQR: 27.46 €
Limite inferior: -30.51 €
Limite superior: 79.34 €

Outliers: 824 de 8666 vinhos (9.5%)
```

<details>
<summary>Ver saída (23 linhas)</summary>

```text
                                                   Name Country  \
2344                                       Pomerol 2012  France   
7466  Saint-Émilion Grand Cru (Premier Grand Cru Cla...  France   
5560           Pauillac (Premier Grand Cru Classé) 2010  France   
4395           Pauillac (Premier Grand Cru Classé) 1992  France   
4124     Pessac-Léognan (Premier Grand Cru Classé) 2010  France   
2703  Saint-Émilion Grand Cru (Premier Grand Cru Cla...  France   
2378           Pauillac (Premier Grand Cru Classé) 1989  France   
951                      Barolo Riserva Monfortino 2013   Italy   
8056           Pauillac (Premier Grand Cru Classé) 1992  France   
1804           Pauillac (Premier Grand Cru Classé) 1993  France   

                         Winery  Year  Rating    Price  
2344                     Pétrus  2012     4.7  3410.79  
7466             Château Ausone  2010     4.5  1599.95  
5560  Château Lafite Rothschild  2010     4.4  1399.00  
4395  Château Lafite Rothschild  1992     4.5  1266.25  
4124         Château Haut-Brion  2010     4.6  1197.90  
2703       Château Cheval Blanc  2010     4.6  1190.00  
2378  Château Mouton Rothschild  1989     4.6  1168.77  
951            Giacomo Conterno  2013     4.8  1115.50  
8056  Château Mouton Rothschild  1992     4.4  1071.29  
1804  Château Mouton Rothschild  1993     4.5  1051.80
```

</details>

![Boxplot de preços (escala normal) e Zoom: preços até 300 €](imagens/4_3_boxplot_do_preco_e_outliers.png)

| Elemento | Descrição |
|---|---|
| Título | Boxplot de preços (escala normal) e Zoom: preços até 300 € |
| Eixo X | Preço (€) |
| Eixo Y | Não se aplica (uma variável) |
| Legenda | Não se aplica (uma série); a linha tracejada vermelha marca o limite superior de outlier (79,34 €) |

**Interpretação:**

> A distribuição de pontos mostra como os vinhos estão distribuidos pelo preço e por sua incidencia. Sim, pode representar videos de luxo. O outlier negativo signifca que existem outliers apenas para os vinhos caros, pois o preço não pode ser negativo.  

### 4.4 Vinhos por país (top 10)

**Pergunta:** Quais países concentram mais vinhos e qual a participação de cada um?

**Conceitos:**

- **Frequência absoluta**: contagem.
- **Frequência relativa**: percentual (`value_counts(normalize=True)`).
- Barras para comparar quantidades; pizza para mostrar a participação no todo.

**Código:**

```python
# frequência absoluta e relativa
contagem = df["Country"].value_counts()
percentual = df["Country"].value_counts(normalize=True) * 100

tabela = pd.DataFrame({"Quantidade": contagem, "Percentual (%)": percentual.round(1)})
top10 = tabela.head(10)

print(f"Os 10 primeiros somam {top10['Percentual (%)'].sum():.1f}% da base")
print(f"Os 3 primeiros somam {tabela['Percentual (%)'].head(3).sum():.1f}% da base")

# gráfico de barras horizontais
fig, ax = plt.subplots(figsize=(10, 5.5))
sns.barplot(x=top10["Quantidade"], y=top10.index, color="#257de0", ax=ax)

for i, (qtd, pct) in enumerate(zip(top10["Quantidade"], top10["Percentual (%)"])):
    ax.text(qtd + 25, i, f"{qtd}  ({pct:.1f}%)", va="center", fontsize=9, color="#333333")


ax.set_title("Os 10 países com mais vinhos na base", fontsize=13)
ax.set_xlabel("Quantidade de vinhos")
ax.set_ylabel("País")
ax.set_xlim(0, top10["Quantidade"].max() * 1.18)
ax.grid(axis="x", alpha=0.3)
sns.despine(ax=ax, left=True)
plt.tight_layout()
plt.show()

# gráfico de pizza: 3 maiores + "Outros"
pizza = contagem.head(3).copy()
pizza["Outros (27 países)"] = contagem.iloc[3:].sum()

fig, ax = plt.subplots(figsize=(7, 7))
ax.pie(pizza, labels=pizza.index, autopct="%1.1f%%", startangle=90, counterclock=False,
       colors=["#257de0", "#f47230", "#00b894", "#b0b0b0"],
       wedgeprops={"edgecolor": "white", "linewidth": 2},
       textprops={"fontsize": 11})
ax.set_title("Participação dos países na base de vinhos", fontsize=13)
plt.tight_layout()
plt.show()

top10
```

**Resultado:**

```text
Os 10 primeiros somam 94.9% da base
Os 3 primeiros somam 69.8% da base
```

```text
               Quantidade  Percentual (%)
Country                                  
Italy                2650            30.6
France               2256            26.0
Spain                1142            13.2
South Africa          500             5.8
United States         374             4.3
Chile                 326             3.8
Germany               248             2.9
Australia             246             2.8
Argentina             246             2.8
Portugal              230             2.7
```

![Os 10 países com mais vinhos na base](imagens/4_4_vinhos_por_pais_top_10_1.png)

| Elemento | Descrição |
|---|---|
| Título | Os 10 países com mais vinhos na base |
| Eixo X | Quantidade de vinhos |
| Eixo Y | País |
| Legenda | Não se aplica (uma série); cada barra mostra a quantidade e o percentual |

![Participação dos países na base de vinhos](imagens/4_4_vinhos_por_pais_top_10_2.png)

| Elemento | Descrição |
|---|---|
| Título | Participação dos países na base de vinhos |
| Eixo X | Não se aplica (gráfico de pizza) |
| Eixo Y | Não se aplica (gráfico de pizza) |
| Legenda | Nome e percentual escritos em cada fatia: Itália, França, Espanha e Outros (27 países) |

**Interpretação:**

> Os vinhos se concentram 70% na europa, isso mostra uma grande concentracao em 3 paises, por fatores como clima e cultura do país. E com certeza é uma participacao real do mercado paRA OS 3 PRIMEIROS PRINCIPALMENTE.  

### 4.5 Vinícolas com mais vinhos (top 10)

**Pergunta:** Quais vinícolas têm mais vinhos na base?

**Conceitos:**

- **Cardinalidade**: quantidade de valores diferentes (`nunique`).

**Código:**

```python
# cardinalidade: quantas vinícolas diferentes existem
print(f"Total de vinícolas diferentes (cardinalidade): {df['Winery'].nunique()}")
print(f"Média de vinhos por vinícola: {len(df) / df['Winery'].nunique():.1f}")

contagem = df["Winery"].value_counts()
top10 = contagem.head(10)
print(f"As 10 maiores somam {top10.sum()} vinhos ({top10.sum() / len(df):.1%} da base)")
print(f"Vinícolas com só 1 vinho: {(contagem == 1).sum()}")

# país de cada vinícola, para mostrar no rótulo
pais = df.groupby("Winery")["Country"].first()

# gráfico de barras
fig, ax = plt.subplots(figsize=(10, 5.5))
sns.barplot(x=top10.values, y=top10.index, color="#257de0", ax=ax)

for i, (vinicola, qtd) in enumerate(top10.items()):
    ax.text(qtd + 0.5, i, f"{qtd}  ({pais[vinicola]})", va="center", fontsize=9, color="#333333")

ax.set_title("As 10 vinícolas com mais vinhos na base", fontsize=13)
ax.set_xlabel("Quantidade de vinhos")
ax.set_ylabel("Vinícola (país)")
ax.set_xlim(0, top10.max() * 1.25)
ax.grid(axis="x", alpha=0.3)
sns.despine(ax=ax, left=True)
plt.tight_layout()
plt.show()

# resumo das 10 vinícolas: nota, popularidade e preço
df[df["Winery"].isin(top10.index)].groupby("Winery").agg(
    vinhos=("Name", "size"),
    pais=("Country", "first"),
    nota_media=("Rating", "mean"),
    avaliacoes_total=("NumberOfRatings", "sum"),
    preco_medio=("Price", "mean"),
).sort_values("vinhos", ascending=False).round(2)
```

**Resultado:**

```text
Total de vinícolas diferentes (cardinalidade): 2714
Média de vinhos por vinícola: 3.2
As 10 maiores somam 297 vinhos (3.4% da base)
Vinícolas com só 1 vinho: 1131
```

<details>
<summary>Ver saída (25 linhas)</summary>

```text
                        vinhos       pais  nota_media  avaliacoes_total  \
Winery                                                                    
Errazuriz                   40      Chile        3.96             25456   
Château de Saint Cosme      32     France        4.07              9471   
Gaja                        32      Italy        4.40             13741   
Torres                      31      Spain        3.90             27681   
M. Chapoutier               31     France        4.05              7278   
Joseph Drouhin              28     France        3.89              6581   
Delas                       27     France        4.01              4388   
Paul Jaboulet Aîné          26     France        3.95              6580   
Antinori                    25      Italy        4.25             31820   
Penfolds                    25  Australia        4.11             23048   

                        preco_medio  
Winery                               
Errazuriz                     45.67  
Château de Saint Cosme        45.96  
Gaja                         231.75  
Torres                        33.04  
M. Chapoutier                 74.67  
Joseph Drouhin                45.27  
Delas                         46.05  
Paul Jaboulet Aîné            74.65  
Antinori                     135.29  
Penfolds                     131.55
```

</details>

![As 10 vinícolas com mais vinhos na base](imagens/4_5_vinicolas_com_mais_vinhos_top_10.png)

| Elemento | Descrição |
|---|---|
| Título | As 10 vinícolas com mais vinhos na base |
| Eixo X | Quantidade de vinhos |
| Eixo Y | Vinícola (país) |
| Legenda | Não se aplica (uma série); cada barra mostra a quantidade e o país |

**Interpretação:**

- São **2.714 vinícolas**, com média de 3,2 vinhos cada; **1.131** têm só 1 vinho.
- As 10 maiores somam só **3,4%** da base: a oferta é muito pulverizada.
- Errazuriz (Chile) lidera com 40 vinhos.

### 4.6 Popularidade das vinícolas

**Pergunta:** Sem dados de vendas, como estimar quais vinícolas vendem mais?

**Conceitos:**

- **Proxy** (medida indireta): soma do número de avaliações de cada vinícola.

**Código:**

```python
popularidade = (
    df.groupby("Winery")
      .agg(avaliacoes_total=("NumberOfRatings", "sum"),
           vinhos=("Name", "size"),
           pais=("Country", "first"),
           preco_medio=("Price", "mean"))
      .sort_values("avaliacoes_total", ascending=False)
      .round(2)
)

popularidade.head(10)
```

**Resultado:**

```text
                   avaliacoes_total  vinhos       pais  preco_medio
Winery                                                             
San Marzano                   54105      19      Italy        11.59
Marqués de Riscal             42191      16      Spain        52.66
Tenuta San Guido              40933      12      Italy       276.10
Ramón Bilbao                  35627      14      Spain        16.05
Château Musar                 33942      15    Lebanon        37.21
Antinori                      31820      25      Italy       135.29
Cune (CVNE)                   28608       6      Spain         8.91
Torres                        27681      31      Spain        33.04
Salentein                     26183      19  Argentina        18.14
Zenato                        25616      14      Italy        24.39
```

**Interpretação:**

> Como nãso achei um parametro para comparar as vinuculas que mais vendem, estou criando esse parametro a seguir:  

> Essa é uma estimativa das vinuculas que mais vendem baseado na quantidade de ratings, assim, não está batrendo com o grafico de vinicula com mais registros. Dessa forma, podemos ter uma intuicao para a conclusao de que não tem relação direta o número de cadastros com as vendas.  

### 4.7 Distribuição do número de avaliações

**Pergunta:** Como se distribui o número de avaliações por vinho?

**Conceitos:**

- Histograma em escala normal e logarítmica.
- Boxplot e limite de outlier (Q3 + 1,5 × IQR).

**Código:**

```python
df = pd.read_csv("data/Red.csv")
aval = df["NumberOfRatings"]

# medidas
q1 = aval.quantile(0.25)
q3 = aval.quantile(0.75)
iqr = q3 - q1
limite_superior = q3 + 1.5 * iqr
outliers = df[aval > limite_superior]

print(f"Média: {aval.mean():.0f}")
print(f"Mediana: {aval.median():.0f}")
print(f"Q1: {q1:.0f}  |  Q3: {q3:.0f}  |  IQR: {iqr:.0f}")
print(f"Limite superior: {limite_superior:.0f}")
print(f"Outliers: {len(outliers)} vinhos")

# histogramas
fig, axes = plt.subplots(1, 2, figsize=(14, 4.8))

sns.histplot(data=df, x="NumberOfRatings", bins=40, ax=axes[0])
axes[0].set_title("Histograma (escala normal)")
axes[0].set_xlabel("Número de avaliações")
axes[0].set_ylabel("Quantidade de vinhos")

sns.histplot(data=df, x="NumberOfRatings", bins=40, log_scale=True, ax=axes[1])
axes[1].set_title("Histograma (escala logarítmica)")
axes[1].set_xlabel("Número de avaliações (escala logarítmica)")
axes[1].set_ylabel("Quantidade de vinhos")

fig.suptitle("Distribuição do número de avaliações por vinho", fontsize=14)
plt.tight_layout()
plt.show()

# boxplots
fig, axes = plt.subplots(2, 1, figsize=(12, 6))

sns.boxplot(x=aval, ax=axes[0])
axes[0].set_title("Boxplot do número de avaliações")
axes[0].set_xlabel("Número de avaliações")

sns.boxplot(x=aval, ax=axes[1])
axes[1].set_xlim(0, 3000)
axes[1].set_title("Zoom: até 3.000 avaliações")
axes[1].set_xlabel("Número de avaliações")

plt.tight_layout()
plt.show()
```

**Resultado:**

```text
Média: 415
Mediana: 157
Q1: 66  |  Q3: 401  |  IQR: 335
Limite superior: 904
Outliers: 909 vinhos
```

![Distribuição do número de avaliações por vinho (painéis em escala normal e logarítmica)](imagens/4_7_distribuicao_do_numero_de_avaliacoes_1.png)

| Elemento | Descrição |
|---|---|
| Título | Distribuição do número de avaliações por vinho (painéis em escala normal e logarítmica) |
| Eixo X | Número de avaliações (normal / escala logarítmica) |
| Eixo Y | Quantidade de vinhos |
| Legenda | Não se aplica (uma única série) |

![Boxplot do número de avaliações e Zoom: até 3.000 avaliações](imagens/4_7_distribuicao_do_numero_de_avaliacoes_2.png)

| Elemento | Descrição |
|---|---|
| Título | Boxplot do número de avaliações e Zoom: até 3.000 avaliações |
| Eixo X | Número de avaliações |
| Eixo Y | Não se aplica (uma variável) |
| Legenda | Não se aplica (uma única série) |

**Interpretação:**

> Isso mostra que no geral os vinhos são pouco avaliados, mostrando que aqueles "mais famosos" possuem uma quantidade muito maior de avaliações. é possivel avaliar isso pela distancia da media e da mediana, a media é o dobro, mostrandono desvio para a maioria dos vinhos que nao sao tao avaliados  

---

## 5. Parte 7: análises bivariadas

### 5.1 Preço × nota

**Pergunta:** Vinhos mais caros têm notas maiores?

**Conceitos:**

- **Gráfico de dispersão**: cada ponto é um vinho, com uma variável em cada eixo.
- Transparência (`alpha`) para ver onde os pontos se acumulam.

**Código:**

```python
# gráficos de dispersão
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

sns.scatterplot(data=df, x="Price", y="Rating", alpha=0.3, ax=axes[0])
axes[0].set_title("Relação entre preço e avaliação")
axes[0].set_xlabel("Preço (€)")
axes[0].set_ylabel("Nota (1 a 5)")

sns.scatterplot(data=df, x="Price", y="Rating", alpha=0.3, ax=axes[1])
axes[1].set_xlim(0, 200)
axes[1].set_title("Zoom: vinhos até 200 €")
axes[1].set_xlabel("Preço (€)")
axes[1].set_ylabel("Nota (1 a 5)")

plt.tight_layout()
plt.show()

# vinhos baratos com nota alta
baratos_bons = df[(df["Price"] <= 20) & (df["Rating"] >= 4.3)]
print(f"Vinhos até 20 € com nota 4.3 ou mais: {len(baratos_bons)}")

# vinhos caros com nota menor
caros_fracos = df[(df["Price"] >= 100) & (df["Rating"] <= 4.0)]
print(f"Vinhos de 100 € ou mais com nota até 4.0: {len(caros_fracos)}")

baratos_bons.sort_values("Rating", ascending=False)[["Name", "Country", "Rating", "Price"]].head(10)
```

```python
caros_fracos.sort_values("Price", ascending=False)[["Name", "Country", "Rating", "Price"]].head(10)
```

**Resultado:**

```text
Vinhos até 20 € com nota 4.3 ou mais: 32
Vinhos de 100 € ou mais com nota até 4.0: 21
```

<details>
<summary>Ver saída (23 linhas)</summary>

```text
                                                   Name       Country  Rating  \
102   60 Sessantanni Old Vines Primitivo di Manduria...         Italy     4.4   
1135                                    Shavkapito 2017       Georgia     4.4   
2222           Vigne Vecchie Primitivo di Manduria 2016         Italy     4.4   
2043                             Cubardi Primitivo 2017         Italy     4.4   
2613  Vigne Vecchie Leggenda Primitivo di Manduria 2016         Italy     4.4   
7287      Nerìo Riserva Negroamaro - Malvasia Nera 2016         Italy     4.4   
5430             Cà d'Oro Garda Cabernet Sauvignon 2015         Italy     4.4   
5795                            Ansela van de Caab 2017  South Africa     4.4   
6506                                  F Negroamaro 2017         Italy     4.4   
1623                          Cinquanta Collezione 2012         Italy     4.3   

      Price  
102   17.24  
1135  16.90  
2222  18.40  
2043  14.35  
2613  17.50  
7287  15.38  
5430  18.50  
5795  17.79  
6506  15.95  
1623  17.57
```

</details>

<details>
<summary>Ver saída (23 linhas)</summary>

```text
                                                   Name Country  Rating  \
1590       Aromes de Pavie Saint-Émilion Grand Cru 2010  France     4.0   
1155                          Barolo Bricco Rocche 2013   Italy     4.0   
7229                   Hermitage La Chapelle Rouge 2014  France     3.9   
3105                        La Landonne Côte-Rôtie 2013  France     4.0   
6208                             Millenium Reserva 2004   Spain     4.0   
3273  Corton Clos des Cortons Faiveley Grand Cru (Mo...  France     3.9   
7519    Saint-Émilion Grand Cru (Grand Cru Classé) 1998  France     3.9   
1706                                       Pomerol 2016  France     4.0   
1055                                Pessac-Léognan 2017  France     4.0   
243   Saint-Émilion Grand Cru (Premier Grand Cru Cla...  France     4.0   

       Price  
1590  398.60  
1155  193.03  
7229  191.50  
3105  165.71  
6208  160.84  
3273  149.00  
7519  149.00  
1706  138.70  
1055  131.60  
243   130.97
```

</details>

![Relação entre preço e avaliação e Zoom: vinhos até 200 €](imagens/5_1_preco_nota.png)

| Elemento | Descrição |
|---|---|
| Título | Relação entre preço e avaliação e Zoom: vinhos até 200 € |
| Eixo X | Preço (€) |
| Eixo Y | Nota (1 a 5) |
| Legenda | Não se aplica (uma única série) |

**Interpretação:**

> Os graficos mostram que no geral os vinhos mais caros sao melhor avaliados, mas não é exclusivo, existem vinhos mais baratos que tambem sao bem avalaiados, o que fica claro é a exclusividade de rating alto com o aumento do preço.  
> O preço ajuda a prever o rating (ter uma noção), mas não é capaz de cravar.  

### 5.2 Número de avaliações × nota

**Pergunta:** Vinhos mais avaliados (populares) têm notas diferentes?

**Conceitos:**

- Dispersão entre popularidade e nota.
- Comparação entre grupos extremos (até 100 e 5.000 ou mais avaliações).

**Código:**

```python
# gráficos de dispersão
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

sns.scatterplot(data=df, x="NumberOfRatings", y="Rating", alpha=0.3, ax=axes[0])
axes[0].set_title("Relação entre popularidade e avaliação")
axes[0].set_xlabel("Número de avaliações")
axes[0].set_ylabel("Nota (1 a 5)")

sns.scatterplot(data=df, x="NumberOfRatings", y="Rating", alpha=0.3, ax=axes[1])
axes[1].set_xlim(0, 3000)
axes[1].set_title("Zoom: até 3.000 avaliações")
axes[1].set_xlabel("Número de avaliações")
axes[1].set_ylabel("Nota (1 a 5)")

plt.tight_layout()
plt.show()

# comparar vinhos pouco e muito avaliados
pouco_avaliados = df[df["NumberOfRatings"] <= 100]
muito_avaliados = df[df["NumberOfRatings"] >= 5000]

print(f"Até 100 avaliações: {len(pouco_avaliados)} vinhos | nota média {pouco_avaliados['Rating'].mean():.2f} | notas de {pouco_avaliados['Rating'].min()} a {pouco_avaliados['Rating'].max()}")
print(f"5.000 ou mais:      {len(muito_avaliados)} vinhos | nota média {muito_avaliados['Rating'].mean():.2f} | notas de {muito_avaliados['Rating'].min()} a {muito_avaliados['Rating'].max()}")
```

**Resultado:**

```text
Até 100 avaliações: 3217 vinhos | nota média 3.86 | notas de 2.5 a 4.8
5.000 ou mais:      58 vinhos | nota média 4.01 | notas de 3.4 a 4.7
```

![Relação entre popularidade e avaliação e Zoom: até 3.000 avaliações](imagens/5_2_numero_de_avaliacoes_nota.png)

| Elemento | Descrição |
|---|---|
| Título | Relação entre popularidade e avaliação e Zoom: até 3.000 avaliações |
| Eixo X | Número de avaliações |
| Eixo Y | Nota (1 a 5) |
| Legenda | Não se aplica (uma única série) |

**Interpretação:**

> Olhando para média de vinhos avaliados pelo numero de avaliacoes, não existe uma diferença tão grande, porem, quando olhamos para o padrão de variação, vemos algo interessante. A variação da média é de 3.86 até 4.01, sempre aumenta com diretamente proporcional com a quantidade de rantings. A dispersão é no sentido que os vinhos muito bem avaliados e muito mal avaliados, são no geral pouco avaliados, ou seja, poucas pessoas construiram aquela opinião, faz sentido ter uma oscilação tão grande. Os mais populares apresentam um bom custo benefício, nao sao tão caros, uma margem de 15 a 31 euros e estão em uma margem de vinhos bem avaliados, de 4.1 a 4.5  

### 5.3 Preço × número de avaliações

**Pergunta:** Vinhos mais caros são mais avaliados?

**Conceitos:**

- Dispersão entre preço e popularidade, com zoom na região de maior concentração.

**Código:**

```python
# gráficos de dispersão
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

sns.scatterplot(data=df, x="Price", y="NumberOfRatings", alpha=0.3, ax=axes[0])
axes[0].set_title("Relação entre preço e número de avaliações")
axes[0].set_xlabel("Preço (€)")
axes[0].set_ylabel("Número de avaliações")

sns.scatterplot(data=df, x="Price", y="NumberOfRatings", alpha=0.3, ax=axes[1])
axes[1].set_xlim(0, 200)
axes[1].set_ylim(0, 5000)
axes[1].set_title("Zoom: até 200 € e 5.000 avaliações")
axes[1].set_xlabel("Preço (€)")
axes[1].set_ylabel("Número de avaliações")

plt.tight_layout()
plt.show()

# produtos acessíveis com muitas avaliações
acessiveis_populares = df[(df["Price"] <= 20) & (df["NumberOfRatings"] >= 1000)]
print(f"Vinhos de até 20 € com 1.000 avaliações ou mais: {len(acessiveis_populares)}")

caros = df[df["Price"] >= 100]
print(f"Vinhos de 100 € ou mais: {len(caros)} | mediana de avaliações: {caros['NumberOfRatings'].median():.0f}")

acessiveis_populares.sort_values("NumberOfRatings", ascending=False)[["Name", "Country", "Rating", "NumberOfRatings", "Price"]].head(10)
```

**Resultado:**

```text
Vinhos de até 20 € com 1.000 avaliações ou mais: 462
Vinhos de 100 € ou mais: 548 | mediana de avaliações: 181
```

<details>
<summary>Ver saída (23 linhas)</summary>

```text
                                             Name    Country  Rating  \
2328                           Rioja Reserva 2014      Spain     4.1   
2201                    Cinquanta Collezione N.V.      Italy     4.3   
1623                    Cinquanta Collezione 2012      Italy     4.3   
843                            Crianza Rioja 2015      Spain     3.8   
652                            Crianza Rioja 2016      Spain     3.9   
622                                   Malbec 2018  Argentina     3.7   
492   Ripassa Valpolicella Ripasso Superiore 2015      Italy     4.2   
412                            Rioja Reserva 2015      Spain     4.1   
240                                   Malbec 2017  Argentina     4.1   
8659                          Bordeaux Rouge 2016     France     3.5   

      NumberOfRatings  Price  
2328            20293  15.39  
2201            19454  16.38  
1623            16262  17.57  
843             12778   8.95  
652             12079   8.60  
622             11920   8.40  
492             11433  19.99  
412             11170  15.50  
240             10676  13.50  
8659             9926   9.25
```

</details>

![Relação entre preço e número de avaliações e Zoom: até 200 € e 5.000 avaliações](imagens/5_3_preco_numero_de_avaliacoes.png)

| Elemento | Descrição |
|---|---|
| Título | Relação entre preço e número de avaliações e Zoom: até 200 € e 5.000 avaliações |
| Eixo X | Preço (€) |
| Eixo Y | Número de avaliações |
| Legenda | Não se aplica (uma única série) |

**Interpretação:**

> Não existe nenhuma relação de que os vinhos mais caros são mais avalidos, a média de avaliação para os vinhos de 10 a 100 euros são de 170 mais ou menos. O que muda são os extremos, pois existem vinhos muito pouco populares que não foram tão avaliados e nesse caso são vinhos baratos.  
> Vale ressaltar que o maior alcance está nos vinhos acessíveis.  

### 5.4 Ranking de países: média × mediana do preço

**Pergunta:** O ranking de preço por país muda se usar a mediana em vez da média?

**Conceitos:**

- **Média**: sensível a valores extremos.
- **Mediana**: resistente a valores extremos.

**Código:**

```python
# rankings
media = df.groupby("Country")["Price"].mean().sort_values(ascending=False).head(10)
mediana = df.groupby("Country")["Price"].median().sort_values(ascending=False).head(10)

print("Top 10 por média:")
print(media.round(2))
print("\nTop 10 por mediana:")
print(mediana.round(2))

# gráficos
fig, axes = plt.subplots(1, 2, figsize=(15, 5.5))

sns.barplot(x=media.values, y=media.index, color="#257de0", ax=axes[0])
axes[0].set_title("Top 10 países por preço MÉDIO")
axes[0].set_xlabel("Preço médio (€)")
axes[0].set_ylabel("País")

sns.barplot(x=mediana.values, y=mediana.index, color="#f47230", ax=axes[1])
axes[1].set_title("Top 10 países por preço MEDIANO")
axes[1].set_xlabel("Preço mediano (€)")
axes[1].set_ylabel("País")

plt.tight_layout()
plt.show()
```

**Resultado:**

<details>
<summary>Ver saída (27 linhas)</summary>

```text
Top 10 por média:
Country
France           63.16
United States    52.63
Australia        41.01
Lebanon          37.21
Italy            35.53
China            35.00
Switzerland      33.90
New Zealand      29.04
Moldova          28.86
Spain            25.70
Name: Price, dtype: float64

Top 10 por mediana:
Country
Lebanon          36.94
China            35.00
France           31.96
Switzerland      28.79
United States    25.54
New Zealand      21.50
Croatia          21.40
Slovakia         19.90
Australia        18.91
Italy            17.45
Name: Price, dtype: float64
```

</details>

![Top 10 países por preço MÉDIO e Top 10 países por preço MEDIANO](imagens/5_4_ranking_de_paises_media_mediana_do_preco.png)

| Elemento | Descrição |
|---|---|
| Título | Top 10 países por preço MÉDIO e Top 10 países por preço MEDIANO |
| Eixo X | Preço médio (€) / Preço mediano (€) |
| Eixo Y | País |
| Legenda | Não se aplica: cada painel tem uma medida (azul = média, laranja = mediana) |

**Interpretação:**

> A principal diferença é pelo fato da média ser sensível a valores extremos enquanto a mediana não. Nesse caso, se sou um consumidor não muito rico de vinhos, aquele que não pode pagar 3400 euros em um vinho, faria MAIS SENTIDO eu apreciar os vinhos do Lebanon pela mediana dos preços, mas claro, não excluiria a frança porque nesse caso existem vinhos com um bom preço.  
> Lembrando que alguns paises como a china, que possuem apenas 1 vinho, tem mediana igual a media  

### 5.5 Ranking de países pela nota (mínimo de 30 registros)

**Pergunta:** Quais países são mais bem avaliados quando só entram países com pelo menos 30 vinhos?

**Conceitos:**

- **Tamanho da amostra**: médias de poucos vinhos são instáveis.
- Filtro de quantidade mínima antes de montar o ranking.

**Código:**

```python
# nota média e quantidade por país
notas_pais = df.groupby("Country").agg(
    nota_media=("Rating", "mean"),
    quantidade=("Rating", "size"),
).round(2)

# ranking original (todos os países)
original = notas_pais.sort_values("nota_media", ascending=False).head(10)

# ranking só com países que têm pelo menos 30 vinhos
filtrado = notas_pais[notas_pais["quantidade"] >= 30].sort_values("nota_media", ascending=False).head(10)

print("Ranking original:")
print(original)
print("\nRanking com pelo menos 30 registros:")
print(filtrado)

# gráficos
fig, axes = plt.subplots(1, 2, figsize=(15, 5.5))

sns.barplot(x=original["nota_media"], y=original.index, color="#257de0", ax=axes[0])
axes[0].set_title("Top 10 por nota média (todos os países)")

sns.barplot(x=filtrado["nota_media"], y=filtrado.index, color="#257de0", ax=axes[1])
axes[1].set_title("Top 10 por nota média (países com 30+ vinhos)")

for ax, tabela in zip(axes, [original, filtrado]):
    for i, (nota, n) in enumerate(zip(tabela["nota_media"], tabela["quantidade"])):
        ax.text(nota + 0.03, i, f"{nota:.2f}  (n={n})", va="center", fontsize=9)
    ax.set_xlim(0, 4.6)
    ax.set_xlabel("Nota média (1 a 5)")
    ax.set_ylabel("País")

plt.tight_layout()
plt.show()
```

**Resultado:**

<details>
<summary>Ver saída (27 linhas)</summary>

```text
Ranking original:
               nota_media  quantidade
Country                              
Moldova              4.16           8
Lebanon              4.16          15
Georgia              4.14           5
Croatia              4.10           2
United States        3.95         374
France               3.94        2256
Italy                3.92        2650
Portugal             3.89         230
South Africa         3.86         500
Spain                3.84        1142

Ranking com pelo menos 30 registros:
               nota_media  quantidade
Country                              
United States        3.95         374
France               3.94        2256
Italy                3.92        2650
Portugal             3.89         230
South Africa         3.86         500
Australia            3.84         246
Spain                3.84        1142
Argentina            3.83         246
Austria              3.80         220
Germany              3.79         248
```

</details>

![Top 10 por nota média (todos os países) e (países com 30+ vinhos)](imagens/5_5_ranking_de_paises_pela_nota_minimo_de_30_registros.png)

| Elemento | Descrição |
|---|---|
| Título | Top 10 por nota média (todos os países) e (países com 30+ vinhos) |
| Eixo X | Nota média (1 a 5) |
| Eixo Y | País |
| Legenda | Não se aplica (uma série); cada barra mostra a nota e o número de vinhos (n) |

**Interpretação:**

> Bom, pelo motivo da diferença ser claro, conseguimos concluir que amostras pequenas podem causar um grande desvio no ranking.  

### 5.6 Preço nos 5 países com mais registros

**Pergunta:** Como o preço varia entre os 5 países com mais vinhos?

**Conceitos:**

- Boxplot por grupo: compara mediana, dispersão e outliers entre países.

**Código:**

```python
top5 = df["Country"].value_counts().head(5).index
df_top5 = df[df["Country"].isin(top5)]

print(df_top5.groupby("Country")["Price"].median().sort_values())

fig, axes = plt.subplots(2, 1, figsize=(12, 8))

sns.boxplot(data=df_top5, x="Price", y="Country", order=top5, ax=axes[0])
axes[0].set_title("Preços por país (todos os valores)")
axes[0].set_xlabel("Preço (€)")
axes[0].set_ylabel("País")

sns.boxplot(data=df_top5, x="Price", y="Country", order=top5, ax=axes[1])
axes[1].set_xlim(0, 200)
axes[1].set_title("Zoom: até 200 €")
axes[1].set_xlabel("Preço (€)")
axes[1].set_ylabel("País")

plt.tight_layout()
plt.show()
```

**Resultado:**

```text
Country
Spain            13.925
South Africa     15.670
Italy            17.450
United States    25.535
France           31.960
Name: Price, dtype: float64
```

![Preços por país (todos os valores) e Zoom: até 200 €](imagens/5_6_preco_nos_5_paises_com_mais_registros.png)

| Elemento | Descrição |
|---|---|
| Título | Preços por país (todos os valores) e Zoom: até 200 € |
| Eixo X | Preço (€) |
| Eixo Y | País |
| Legenda | Não se aplica: os países estão nomeados no eixo Y |

**Interpretação:**

> menor mediana é da espanha com 13,92 e o maior da frança com 31. Podemos observar pela caixa da frança que é mais longa, que ela tem uma variedade de preços maiores. Espanha, africa do sul e italia conentram os precós acessiveis abaixo de 20 dólares.  

### 5.7 Preço por safra

**Pergunta:** Safras mais antigas são mais caras? Como a quantidade de vinhos muda com o ano?

**Conceitos:**

- **Gráfico de linhas**: mostra a evolução ao longo do tempo.
- Tratamento de `N.V.` (sem safra): fica na tabela, mas sai do gráfico.

**Código:**

```python
# tabela completa por safra (inclui "N.V.")
safras = df.groupby("Year")["Price"].agg(preco_medio="mean", quantidade="size").round(2)
print(safras)

# só para o gráfico: anos numéricos válidos, em ordem
anos_validos = df[df["Year"] != "N.V."].copy()
anos_validos["Year"] = anos_validos["Year"].astype(int)

safras_validas = (
    anos_validos.groupby("Year")["Price"]
    .agg(preco_medio="mean", quantidade="size")
    .sort_values("Year")
)

print(f"\nRegistros com 'N.V.' fora do gráfico: {len(df) - len(anos_validos)}")
print(f"Safras até 2005: {safras_validas.loc[:2005, 'quantidade'].sum()} vinhos")
print(f"Safras de 2010 em diante: {safras_validas.loc[2010:, 'quantidade'].sum()} vinhos")

# gráficos de linhas: preço médio e quantidade por safra
fig, axes = plt.subplots(2, 1, figsize=(12, 8), sharex=True)


sns.lineplot(data=safras_validas, x="Year", y="preco_medio", marker="o", ax=axes[0])
axes[0].set_title("Preço médio por safra")
axes[0].set_ylabel("Preço médio (€)")


sns.lineplot(data=safras_validas, x="Year", y="quantidade", marker="o", ax=axes[1])
axes[1].set_title("Quantidade de vinhos por safra")
axes[1].set_ylabel("Quantidade de vinhos")
axes[1].set_xlabel("Safra (ano)")

plt.tight_layout()
plt.show()
```

**Resultado:**

<details>
<summary>Ver saída (38 linhas)</summary>

```text
      preco_medio  quantidade
Year                         
1988       209.60           1
1989      1046.92           2
1990       623.74           2
1991       866.59           1
1992       810.94           3
1993      1051.80           1
1995       186.48           4
1996       144.13           5
1997       232.99           7
1998       105.95           6
1999       166.77          15
2000       153.25          19
2001        75.91          12
2002       112.97           7
2003       108.18          11
2004       117.44          27
2005       106.15         154
2006       146.04          44
2007        66.50          43
2008        92.52          80
2009       109.56          84
2010       116.30         174
2011        61.52         278
2012        56.58         371
2013        57.39         564
2014        41.22         798
2015        35.87        1396
2016        31.32        1776
2017        20.60        1558
2018        10.27        1099
2019         8.04         116
N.V.        34.03           8

Registros com 'N.V.' fora do gráfico: 8
Safras até 2005: 277 vinhos
Safras de 2010 em diante: 8130 vinhos
```

</details>

![Preço médio por safra e Quantidade de vinhos por safra](imagens/5_7_preco_por_safra.png)

| Elemento | Descrição |
|---|---|
| Título | Preço médio por safra e Quantidade de vinhos por safra |
| Eixo X | Safra (ano) |
| Eixo Y | Preço médio (€) / Quantidade de vinhos |
| Legenda | Não se aplica (uma única série) |

**Interpretação:**

> Podemos obeservar que sim, sefras mais antigas concentram uma agregação de valor muito maior, pela curva do primeiro gráfico, observamos que as safras de 1995 possuem menos dados, portanto tem uma pertubação muito maior, porem, a partir de 95 é possível obeservar um evento no qual o os preços caem ao decorrer dos anos, faz sentido pelo fato de o vinho envelhecer bem, tornando-se mais valioso. Existe também o fator de raridade por ser mais antigo.  
>
> No segundo gráfico é possível ver que a produção de vinhos aumentou quase 7x no pico próximo de 2015 comparado aos anos anteriores de 2010. A queda proxima de 2020 pode ter sido causada por um problema de coleta de dados mesmo, pois os vinhos demorar até serem coletados e produzidos, provavelmente nao deu tempo de entrar os novos preços.  

### 5.8 Vinícolas mais bem avaliadas (mínimo de 10 registros)

**Pergunta:** Quais vinícolas com pelo menos 10 vinhos têm a maior nota média?

**Conceitos:**

- Agregação por vinícola com filtro de quantidade mínima.

**Código:**

```python
# nota média, quantidade, país e preço por vinícola
vinicolas = df.groupby("Winery").agg(
    nota_media=("Rating", "mean"),
    quantidade=("Rating", "size"),
    pais=("Country", "first"),
    preco_mediano=("Price", "median"),
    avaliacoes_total=("NumberOfRatings", "sum"),
)

# só vinícolas com pelo menos 10 vinhos
com_10 = vinicolas[vinicolas["quantidade"] >= 10]
print(f"Vinícolas com 10 ou mais vinhos: {len(com_10)} de {len(vinicolas)}")

top10 = com_10.sort_values("nota_media", ascending=False).head(10).round(2)

# gráfico de barras
fig, ax = plt.subplots(figsize=(10, 5.5))
sns.barplot(x=top10["nota_media"], y=top10.index, color="#257de0", ax=ax)

for i, (nota, n) in enumerate(zip(top10["nota_media"], top10["quantidade"])):
    ax.text(nota + 0.03, i, f"{nota:.2f}  (n={n})", va="center", fontsize=9)


ax.set_xlim(0, 5)
ax.set_title("Top 10 vinícolas por nota média (com 10+ vinhos)")
ax.set_xlabel("Nota média (1 a 5)")
ax.set_ylabel("Vinícola")
plt.tight_layout()
plt.show()

top10
```

**Resultado:**

```text
Vinícolas com 10 ou mais vinhos: 143 de 2714
```

<details>
<summary>Ver saída (25 linhas)</summary>

```text
                              nota_media  quantidade    pais  preco_mediano  \
Winery                                                                        
Château Ducru-Beaucaillou           4.41          15  France         173.31   
Gaja                                4.40          32   Italy         187.00   
Tenuta San Guido                    4.40          12   Italy         264.00   
Château de Beaucastel               4.39          11  France          95.53   
Château Léoville Las Cases          4.32          19  France         174.49   
Álvaro Palacios                     4.30          13   Spain          64.33   
Ciacci Piccolomini d'Aragona        4.29          11   Italy          42.40   
Cos d'Estournel                     4.28          12  France         165.00   
Antinori                            4.25          25   Italy          39.90   
Schola Sarmenti                     4.25          11   Italy          15.47   

                              avaliacoes_total  
Winery                                          
Château Ducru-Beaucaillou                 8298  
Gaja                                     13741  
Tenuta San Guido                         40933  
Château de Beaucastel                     7909  
Château Léoville Las Cases                7500  
Álvaro Palacios                           7404  
Ciacci Piccolomini d'Aragona              4831  
Cos d'Estournel                           9564  
Antinori                                 31820  
Schola Sarmenti                           3270
```

</details>

![Top 10 vinícolas por nota média (com 10+ vinhos)](imagens/5_8_vinicolas_mais_bem_avaliadas_minimo_de_10_registros.png)

| Elemento | Descrição |
|---|---|
| Título | Top 10 vinícolas por nota média (com 10+ vinhos) |
| Eixo X | Nota média (1 a 5) |
| Eixo Y | Vinícola |
| Legenda | Não se aplica (uma série); cada barra mostra a nota e o número de vinhos (n) |

**Interpretação:**

> é possível observar que o preco médio da maior parte dessas viniculas é alto, ou seja, viniculas de luxo, está condizente com o fato de ser as viniculas mais bem pontuadas. O melhor custop beneficio fica com a Schola Sarmenti com rating 4.25 e preco medio 15.47. é um indicador que faz muito sentindo pensando em comprar um vinho bem avaliado, com média de preço baixo, seria possível otimizar o custo-benefício  

### 5.9 Preço nos 5 países com mais registros (com quartis e IQR)

**Pergunta:** Qual país tem o menor preço mediano e qual tem a maior variedade de preços?

**Conceitos:**

- Resumo por país: mínimo, mediana, máximo, desvio padrão, Q1, Q3 e IQR.
- Boxplot por país.

**Código:**

```python
# 5 países com mais registros
top5 = df["Country"].value_counts().head(5).index
df_top5 = df[df["Country"].isin(top5)]

# resumo dos preços por país
resumo = df_top5.groupby("Country")["Price"].agg(
    quantidade="size", minimo="min", mediana="median", maximo="max", desvio="std"
)
resumo["q1"] = df_top5.groupby("Country")["Price"].quantile(0.25)
resumo["q3"] = df_top5.groupby("Country")["Price"].quantile(0.75)
resumo["iqr"] = resumo["q3"] - resumo["q1"]
print(resumo.round(2).sort_values("mediana"))

# boxplots
fig, axes = plt.subplots(2, 1, figsize=(12, 8))

for ax in axes:
    sns.boxplot(data=df_top5, x="Price", y="Country", order=top5, color="#257de0", ax=ax,
                flierprops={"marker": "o", "markersize": 3, "alpha": 0.4})
    ax.set_xlabel("Preço (€)")
    ax.set_ylabel("País")

axes[0].set_title("Preços por país (todos os valores)")
axes[1].set_xlim(0, 200)
axes[1].set_title("Zoom: até 200 €")

plt.tight_layout()
plt.show()
```

**Resultado:**

```text
               quantidade  minimo  mediana   maximo  desvio     q1     q3  \
Country                                                                     
Spain                1142    3.55    13.92   672.60   46.53   8.68  25.99   
South Africa          500    4.90    15.67   463.03   27.26   9.95  23.90   
Italy                2650    3.79    17.45  1115.50   69.75  10.42  35.00   
United States         374    5.72    25.54   721.34   79.39  13.84  59.00   
France               2256    4.50    31.96  3410.79  132.75  15.53  64.95   

                 iqr  
Country               
Spain          17.31  
South Africa   13.95  
Italy          24.58  
United States  45.16  
France         49.42
```

![Preços por país (todos os valores) e Zoom: até 200 €](imagens/5_9_preco_nos_5_paises_com_mais_registros_com_quartis_e_iqr.png)

| Elemento | Descrição |
|---|---|
| Título | Preços por país (todos os valores) e Zoom: até 200 € |
| Eixo X | Preço (€) |
| Eixo Y | País |
| Legenda | Não se aplica: os países estão nomeados no eixo Y |

**Interpretação:**

> Vale ressaltar que o próximo já apareceu putras vezes aqui  

> Menor preço mediano é o da espanha com 13.92 euros. E como já vimos antes a que apresenta a amior variedade de preços é a frança.  
> Na qual a França possui:  
> Caixa mais larga  
> maior desvio padrao  
> maior amplitude  
> maior quantidade de outlier (vinhos de luxo)  
>
>
> Percebi que eu só variei e fiz a mesma pergunta dnv  

---

## 6. Parte 8: correlação

### 6.1 Matriz de correlação (Pearson)

**Pergunta:** Quão forte é a relação entre preço, nota e número de avaliações?

**Conceitos:**

- **Correlação de Pearson (r)**: de −1 a 1; mede relação em linha reta.
- **Heatmap**: cores representam o valor de r.

**Código:**

```python
matriz = df[["Price", "Rating", "NumberOfRatings"]].corr(method="pearson")
print(matriz.round(2))

# cores do Vasco: preto (negativo) -> cinza claro (zero) -> vermelho (positivo)
cores_vasco = sns.blend_palette(["#000000", "#e6e6e6", "#c8102e"], as_cmap=True)

fig, ax = plt.subplots(figsize=(6.5, 5))
sns.heatmap(matriz, annot=True, fmt=".2f", cmap=cores_vasco, vmin=-1, vmax=1,
            linewidths=2, linecolor="white", square=True, ax=ax,
            cbar_kws={"label": "Coeficiente de correlação r (-1 a 1)"})
ax.set_title("Correlação de Pearson: preço, nota e nº de avaliações")
plt.tight_layout()
plt.show()
```

**Resultado:**

```text
                 Price  Rating  NumberOfRatings
Price             1.00    0.45             0.01
Rating            0.45    1.00             0.08
NumberOfRatings   0.01    0.08             1.00
```

![Correlação de Pearson: preço, nota e nº de avaliações](imagens/6_1_matriz_de_correlacao_pearson.png)

| Elemento | Descrição |
|---|---|
| Título | Correlação de Pearson: preço, nota e nº de avaliações |
| Eixo X | Variáveis (Price, Rating, NumberOfRatings) |
| Eixo Y | Variáveis (Price, Rating, NumberOfRatings) |
| Legenda | Barra de cores "Coeficiente de correlação r (-1 a 1)": preto = negativa, cinza = zero, vermelho = positiva |

**Interpretação:**

> Esse foi um que eu tive mais dúvida, principalmente na interpretação, mas pelo que eu entendi aqueles com numero mais alto positivo possuem indicadores melhores, só é necessario desconsiderar a diagonal prinicpal, pois sempre será `1.00. Ou seja,o diagrama de Pearson mostra se uma variável aumenta diretamente proporcional a outra e os numeros de -1 a 1 mostram isso com mais clareza. é importante ressaltar que o pearson só relaciona em linha reta, se uma das variaveis apresenta uma curva o r pode acabar fugindo do esperado. Além disso, olhando separadamente para os indices, conseguimos relacionar com o que vimos antes, por exemplo a relação preçoXnota.  

### 6.2 Correlação × causalidade

**Pergunta:** Aumentar o preço fará a avaliação aumentar?

**Conceitos:**

- **Correlação**: duas variáveis variam juntas.
- **Causalidade**: mudar uma provoca a mudança na outra.
- Só um experimento controlado (ex.: teste A/B) mostra causa.

**Interpretação:**

> Preço e nota andam juntos?  
> 1- Correlacao é associação, ou seja, quando duas coisas aparecem juntas, já causalidade é quando alterar um fator provoca a mudança em outro. São muito próximos, mas existe uma diferença.  
>
> Alguns fatos que podem ajudar nesse raciocínio:  
>     A França tem boas notas e vinhos caros  
>     No geral, viniculas bem avaliadas são famosas e possuem um alto valor médio para os seus vinhos (listamos as 10 viniculas mais bem avaliadas anteriormente)  
>
> O que guia, a nota faz o preço subir ou ao contrário?  
>         existem 32 vinhos de até 20 euros com (ranting 4.3)  
>         21 vinhos de 100 euros com (ranting 4.0)  
>         E acima de 100, a nota praticamente para de subir  
> Ou seja, se o preço garantisse a nota, essas excessoes dos vinhos de 100 euros não existiriam e a nota iria subir apenas (vimos isso no grafico scatterplot de preco a ranting)  
>
> Não é possívewel concluir a casualidade pelo fato de que:  
>     Não existe nenhum experimento aumentando e preço e medindo a nota depois  
>     A base está comparando vinhos diferentes.  
>     Existem variaveis que seriam extremamente relevantes faltando, como: Uva, metodod de producao, markenting, como funcioan a procura por avaliacao, quais os criterios de uma avaliacao.  

---

## 7. Parte 9: desafio final, catálogo de 20 vinhos

### 7.1 Seleção do catálogo

**Pergunta:** Quais 20 vinhos escolher para um catálogo inicial, com 2 países da Europa e 2 de fora, até 60 €?

**Conceitos:**

- Ranking por país (nota média, mínimo de 30 vinhos) só com vinhos até 60 €.
- Filtros de qualidade e confiança: nota ≥ 4,0, ≥ 500 avaliações, safra de 2012 em diante.
- Regras de diversidade com `groupby(...).head(n)`: 1 vinho por vinícola e até 2 por região.
- Faixas de preço: Entrada (até 15 €), Intermediário (15–40 €) e Superior (40–60 €).

**Código:**

```python
VERMELHO = "#c8102e"
PRETO = "#000000"
CINZA = "#bdbdbd"

PRECO_MAXIMO = 60  #pensei nesse valor para deixar minimamente acessivel, pensando que existem apreciadores que pagariam mais caro por alguns vinhos melhor avaliados


ranking = df[df["Price"] <= PRECO_MAXIMO].groupby("Country").agg(
    nota_media=("Rating", "mean"),
    quantidade=("Rating", "size"),
)
ranking = ranking[ranking["quantidade"] >= 30].sort_values("nota_media", ascending=False).round(2)
ranking.head(8)

#escolha dos paises baseado no ranking dos vinhos 

EUROPA = ["Italy", "Portugal"]
FORA_EUROPA = ["United States", "South Africa"]
PAISES = EUROPA + FORA_EUROPA

df.loc[df["Country"].isin(EUROPA), "Continente"] = "Europa"
df.loc[df["Country"].isin(FORA_EUROPA), "Continente"] = "Fora da Europa"

origem = df[df["Country"].isin(PAISES)].copy()
print(f"Vinhos dos 4 países: {len(origem)} ({len(origem) / len(df):.1%} da base)")

#escolhi 2 paises da europa (por serem melhores avaliados e possuirem uma historia, dando uma confiança maior para o consumidor e dois paises fora pensando em possiveis problemas na rota maritima, para não atrapalhar 100% os meus negócios)

origem.loc[origem["Price"] <= 15, "Faixa"] = "Entrada (até 15 €)"
origem.loc[(origem["Price"] > 15) & (origem["Price"] <= 40), "Faixa"] = "Intermediário (15–40 €)"
origem.loc[(origem["Price"] > 40) & (origem["Price"] <= PRECO_MAXIMO), "Faixa"] = "Superior (40–60 €)"

FAIXAS = ["Entrada (até 15 €)", "Intermediário (15–40 €)", "Superior (40–60 €)"]

print(f"Vinhos dos 4 países que custam até {PRECO_MAXIMO} €: {(origem['Price'] <= PRECO_MAXIMO).mean():.1%}")

#limitando a faixa de preço dos vinhos em até 60 dolarews, priorizei o valor e nao o rating


candidatos = origem[
    (origem["Price"] <= PRECO_MAXIMO)
    & (origem["Rating"] >= 4.0)
    & (origem["NumberOfRatings"] >= 500)
    & (origem["Year"] != "N.V.")
].copy()

candidatos["Year"] = candidatos["Year"].astype(int)   # texto → número
candidatos = candidatos[candidatos["Year"] >= 2012]

print(f"Candidatos após os filtros: {len(candidatos)}")

#filtro de qualidade aplicado, com notas superiores a 4.0

candidatos = candidatos.sort_values(["Rating", "Price"], ascending=[False, True])
candidatos = candidatos.groupby("Winery").head(1)
candidatos = candidatos.groupby("Region").head(2)

print(f"Candidatos após as regras de diversidade: {len(candidatos)}")


candidatos.groupby(["Country", "Faixa"]).size().unstack(fill_value=0)

#assim como no topico 7, onde exploramos os vinhos baratos com uima boa avaliacao, aqui estamos procurando algo parecido, incluindo bons vinhos do custo benefico no catalogo


entrada = candidatos[candidatos["Faixa"] == "Entrada (até 15 €)"].groupby("Country").head(2)
intermediario = candidatos[candidatos["Faixa"] == "Intermediário (15–40 €)"].groupby("Country").head(2)
superior = candidatos[candidatos["Faixa"] == "Superior (40–60 €)"].groupby("Country").head(1)

catalogo = pd.concat([entrada, intermediario, superior])
catalogo = catalogo.sort_values(["Continente", "Country", "Price"])

print(f"Total de vinhos no catálogo: {len(catalogo)}")
catalogo[["Continente", "Country", "Faixa", "Name", "Region", "Winery", "Year", "Rating", "NumberOfRatings", "Price"]]

#essa foi a selecao dos 20 vinhos. 


acessivel = origem[origem["Price"] <= PRECO_MAXIMO]

resumo = pd.DataFrame({
    "Mercado (base toda)": [len(df), df["Price"].median(), df["Rating"].mean(), df["NumberOfRatings"].median()],
    "4 países até 60 €": [len(acessivel), acessivel["Price"].median(), acessivel["Rating"].mean(), acessivel["NumberOfRatings"].median()],
    "Catálogo": [len(catalogo), catalogo["Price"].median(), catalogo["Rating"].mean(), catalogo["NumberOfRatings"].median()],
}, index=["Vinhos", "Preço mediano (€)", "Nota média", "Avaliações (mediana)"]).round(2)

print(f"Regiões diferentes no catálogo: {catalogo['Region'].nunique()}")
resumo

#assim como no exemplo de dispersao, olhar para as distribuicoes assimetricas


fig, ax = plt.subplots(figsize=(11, 6))

sns.scatterplot(data=acessivel, x="Price", y="Rating", color=CINZA, alpha=0.3, s=20,
                label="4 países até 60 € (todos)", ax=ax)
sns.scatterplot(data=catalogo, x="Price", y="Rating", hue="Continente",
                palette={"Europa": VERMELHO, "Fora da Europa": PRETO}, s=90, edgecolor="white", ax=ax)

ax.axvline(15, color=PRETO, linestyle="--", linewidth=1)
ax.axvline(40, color=PRETO, linestyle="--", linewidth=1)
ax.set_xlim(0, PRECO_MAXIMO)
ax.legend(title="Grupo")
ax.set_title("Gráfico 1 – Catálogo x vinhos dos 4 países até 60 €")
ax.set_xlabel("Preço (€)")
ax.set_ylabel("Nota (1 a 5)")
plt.tight_layout()
plt.show()


nota_origem = acessivel.groupby("Faixa")["Rating"].mean().reset_index()
nota_origem["Grupo"] = "4 países até 60 € (todos)"

nota_catalogo = catalogo.groupby("Faixa")["Rating"].mean().reset_index()
nota_catalogo["Grupo"] = "Catálogo"

comparacao = pd.concat([nota_origem, nota_catalogo])

fig, ax = plt.subplots(figsize=(10, 5))
sns.barplot(data=comparacao, x="Faixa", y="Rating", hue="Grupo", order=FAIXAS,
            palette={"4 países até 60 € (todos)": PRETO, "Catálogo": VERMELHO}, ax=ax)
for barras in ax.containers:
    ax.bar_label(barras, fmt="%.2f", fontsize=9)
ax.set_ylim(0, 5)
ax.legend(title="Grupo", loc="upper left", bbox_to_anchor=(1, 1))
ax.set_title("Gráfico 2 – Nota média por faixa: catálogo x 4 países até 60 €")
ax.set_xlabel("Faixa de preço")
ax.set_ylabel("Nota média (1 a 5)")
plt.tight_layout()
plt.show()


fig, ax = plt.subplots(figsize=(10, 5))
sns.countplot(data=catalogo, x="Country", hue="Faixa", order=PAISES, hue_order=FAIXAS,
              palette={FAIXAS[0]: CINZA, FAIXAS[1]: VERMELHO, FAIXAS[2]: PRETO}, ax=ax)
ax.set_ylim(0, 3)            # espaço para a legenda
ax.set_yticks([0, 1, 2])
ax.legend(title="Faixa", loc="upper right")
ax.set_title("Gráfico 3 – Vinhos do catálogo por país e faixa")
ax.set_xlabel("País")
ax.set_ylabel("Quantidade de vinhos")
plt.tight_layout()
plt.show()


todos = acessivel.copy()
todos["Grupo"] = "4 países até 60 € (todos)"
selecionados = catalogo.copy()
selecionados["Grupo"] = "Catálogo"
popularidade = pd.concat([todos, selecionados])

fig, ax = plt.subplots(figsize=(10, 4))
sns.boxplot(data=popularidade, x="NumberOfRatings", y="Grupo", hue="Grupo",
            palette={"4 países até 60 € (todos)": CINZA, "Catálogo": VERMELHO}, log_scale=True, ax=ax)
ax.set_title("Gráfico 4 – Popularidade: catálogo x 4 países até 60 €")
ax.set_xlabel("Número de avaliações (escala logarítmica)")
ax.set_ylabel("")
plt.tight_layout()
plt.show()
```

**Resultado:**

```text
Vinhos dos 4 países: 3754 (43.3% da base)
Vinhos dos 4 países que custam até 60 €: 88.7%
Candidatos após os filtros: 285
Candidatos após as regras de diversidade: 90
Total de vinhos no catálogo: 20
Regiões diferentes no catálogo: 17
```

![Gráfico 1 – Catálogo x vinhos dos 4 países até 60 €](imagens/7_1_selecao_do_catalogo_1.png)

| Elemento | Descrição |
|---|---|
| Título | Gráfico 1 – Catálogo x vinhos dos 4 países até 60 € |
| Eixo X | Preço (€) |
| Eixo Y | Nota (1 a 5) |
| Legenda | Grupo: cinza = 4 países até 60 € (todos), vermelho = catálogo Europa, preto = catálogo fora da Europa; linhas tracejadas em 15 € e 40 € = limites das faixas |

![Gráfico 2 – Nota média por faixa: catálogo x 4 países até 60 €](imagens/7_1_selecao_do_catalogo_2.png)

| Elemento | Descrição |
|---|---|
| Título | Gráfico 2 – Nota média por faixa: catálogo x 4 países até 60 € |
| Eixo X | Faixa de preço |
| Eixo Y | Nota média (1 a 5) |
| Legenda | Grupo: preto = 4 países até 60 € (todos), vermelho = catálogo |

![Gráfico 3 – Vinhos do catálogo por país e faixa](imagens/7_1_selecao_do_catalogo_3.png)

| Elemento | Descrição |
|---|---|
| Título | Gráfico 3 – Vinhos do catálogo por país e faixa |
| Eixo X | País |
| Eixo Y | Quantidade de vinhos |
| Legenda | Faixa: cinza = Entrada, vermelho = Intermediário, preto = Superior |

![Gráfico 4 – Popularidade: catálogo x 4 países até 60 €](imagens/7_1_selecao_do_catalogo_4.png)

| Elemento | Descrição |
|---|---|
| Título | Gráfico 4 – Popularidade: catálogo x 4 países até 60 € |
| Eixo X | Número de avaliações (escala logarítmica) |
| Eixo Y | Grupo |
| Legenda | Não se aplica: os grupos estão nomeados no eixo Y (cinza = 4 países, vermelho = catálogo) |

**Interpretação:**

- Países: **Itália e Portugal** (Europa), **Estados Unidos e África do Sul** (fora da Europa).
- Funil: 285 candidatos após os filtros → 90 após as regras de diversidade → **20 vinhos**.
- 5 vinhos por país (2 de entrada, 2 intermediários e 1 superior), de **17 regiões** diferentes.
- O catálogo tem nota média maior que a dos 4 países em todas as faixas: 4,09 × 3,71 (entrada), 4,33 × 3,97 (intermediário) e 4,38 × 4,17 (superior).
- Os comentários no código explicam as escolhas (limite de 60 €, países, filtros).
- Limitações: número de avaliações não é venda; só vinhos tintos; preços de varejo da época da coleta; safras podem não estar mais disponíveis.

### 7.2 Tabela final

**Pergunta:** Como apresentar os 20 vinhos escolhidos?

**Conceitos:**

- Formatação dos valores (preço em €, milhar com ponto).
- Tabela desenhada com `ax.table`.

**Código:**

```python
tabela = catalogo[["Country", "Faixa", "Name", "Winery", "Rating", "NumberOfRatings", "Price"]].copy()
tabela["Faixa"] = tabela["Faixa"].str.split(" ").str[0]          # "Entrada (até 15 €)" → "Entrada"
tabela["NumberOfRatings"] = tabela["NumberOfRatings"].map(lambda x: f"{x:,}".replace(",", "."))   # 14148 → 14.148
tabela["Price"] = tabela["Price"].map(lambda x: f"{x:.2f} €".replace(".", ","))                  # 9.66 → 9,66 €
tabela["Rating"] = tabela["Rating"].map(lambda x: f"{x:.1f}")
tabela.columns = ["País", "Faixa", "Vinho", "Vinícola", "Nota", "Avaliações", "Preço"]

# 2) desenhar a tabela
fig, ax = plt.subplots(figsize=(15, 7.5))
ax.axis("off")   # esconde os eixos, só a tabela aparece

t = ax.table(cellText=tabela.values, colLabels=tabela.columns, cellLoc="left", loc="center",
             colWidths=[0.09, 0.09, 0.42, 0.15, 0.05, 0.08, 0.08])
t.auto_set_font_size(False)
t.set_fontsize(9)
t.scale(1, 1.5)   # deixa as linhas mais altas

# 3) cores: cabeçalho preto, Europa em vermelho-claro, fora da Europa em cinza
for (linha, coluna), celula in t.get_celld().items():
    celula.set_edgecolor("white")
    if linha == 0:
        celula.set_facecolor(PRETO)
        celula.set_text_props(color="white", weight="bold")
    elif tabela.iloc[linha - 1]["País"] in ["Italy", "Portugal"]:
        celula.set_facecolor("#f7e1e4" if linha % 2 else "#fbeff1")
    else:
        celula.set_facecolor("#e6e6e6" if linha % 2 else "#f2f2f2")
    if coluna in [4, 5, 6]:                       # Nota, Avaliações e Preço
        celula.set_text_props(ha="right")         # números alinhados à direita

ax.set_title("Catálogo inicial – 20 vinhos (Europa em vermelho claro, fora da Europa em cinza)",
             fontsize=12, weight="bold", pad=10)
plt.tight_layout()
plt.show()
```

**Resultado:**

![Catálogo inicial – 20 vinhos (Europa em vermelho claro, fora da Europa em cinza)](imagens/7_2_tabela_final.png)

| Elemento | Descrição |
|---|---|
| Título | Catálogo inicial – 20 vinhos (Europa em vermelho claro, fora da Europa em cinza) |
| Colunas | País, Faixa, Vinho, Vinícola, Nota, Avaliações, Preço (€) |
| Legenda | Cor da linha: vermelho claro = Europa, cinza = fora da Europa |

**Interpretação:**

- Os 20 vinhos aparecem ordenados por continente, país e preço.
