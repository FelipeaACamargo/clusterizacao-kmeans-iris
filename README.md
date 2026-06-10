# Clusterização com K-Means: Aplicação ao Dataset Iris

## Contexto do Projeto

A clusterização é uma das principais técnicas de Aprendizado de Máquina Não Supervisionado (*Unsupervised Learning*), sendo utilizada para identificar agrupamentos naturais em conjuntos de dados sem a necessidade de rótulos previamente conhecidos.

Entre os algoritmos mais populares para essa tarefa destaca-se o **K-Means**, amplamente utilizado em aplicações como segmentação de clientes, agrupamento de documentos, análise de imagens e descoberta de padrões em bases de dados.

Neste estudo foi utilizada a base de dados **Iris**, um dos conjuntos de dados mais clássicos da literatura de Ciência de Dados e Aprendizado de Máquina, permitindo explorar os conceitos fundamentais da clusterização e avaliar diferentes métricas para escolha do número ideal de grupos.

O foco do projeto não está apenas na execução do algoritmo, mas também na interpretação dos resultados e na comparação entre diferentes métodos de avaliação dos agrupamentos gerados.

---

## Objetivo do Projeto

Aplicar o algoritmo **K-Means** ao conjunto de dados Iris, investigando sua capacidade de identificar agrupamentos naturais e avaliando a qualidade dos clusters por meio de diferentes métricas quantitativas.

Os objetivos específicos incluem:

* Compreender o funcionamento do algoritmo K-Means;
* Visualizar os agrupamentos formados;
* Avaliar diferentes valores para K;
* Aplicar o Método do Cotovelo (*Elbow Method*);
* Calcular métricas de validação dos clusters;
* Comparar os agrupamentos obtidos com as espécies reais do dataset;
* Discutir vantagens e limitações dos critérios utilizados.

---

## Base de Dados

Foi utilizado o clássico conjunto de dados **Iris**, originalmente introduzido por Ronald Fisher em 1936.

O dataset contém medições de flores pertencentes a três espécies distintas:

* Iris Setosa
* Iris Versicolor
* Iris Virginica

### Características da Base

| Característica      | Valor         |
| ------------------- | ------------- |
| Observações         | 150           |
| Variáveis Originais | 4             |
| Espécies            | 3             |
| Tipo de Problema    | Clusterização |

### Variáveis Originais

| Variável     | Descrição             |
| ------------ | --------------------- |
| Sepal Length | Comprimento da sépala |
| Sepal Width  | Largura da sépala     |
| Petal Length | Comprimento da pétala |
| Petal Width  | Largura da pétala     |

### Variáveis Utilizadas

Neste estudo foram utilizadas apenas as variáveis relacionadas às pétalas:

* Petal Length (cm)
* Petal Width (cm)

Essas variáveis apresentam maior capacidade discriminatória entre as espécies, facilitando a visualização e interpretação dos agrupamentos.

---

## Metodologia

O desenvolvimento do projeto seguiu as seguintes etapas.

### 1. Carregamento dos Dados

* Importação do dataset Iris;
* Seleção das variáveis de interesse;
* Verificação da estrutura dos dados.

### 2. Visualização Inicial

Foram construídos gráficos de dispersão para compreender a distribuição das observações e verificar a existência de possíveis agrupamentos naturais.

### 3. Aplicação do K-Means

O algoritmo K-Means foi aplicado utilizando diferentes valores para o número de clusters.

Foram avaliados cenários variando o parâmetro:

```text
K = 2, 3, 4, 5 e 6
```

### 4. Método do Cotovelo

Foi utilizada a soma dos erros quadráticos internos (*Within Cluster Sum of Squares - WCSS*) para identificar possíveis pontos de inflexão e auxiliar na escolha do número ideal de clusters.

### 5. Índice Rand

O Índice Rand foi utilizado para comparar os agrupamentos gerados pelo algoritmo com os rótulos reais das espécies.

### 6. Índice Rand Ajustado (ARI)

O Índice Rand Ajustado corrige o efeito do acaso, fornecendo uma avaliação mais robusta da qualidade dos agrupamentos.

### 7. Coeficiente de Silhueta

O Coeficiente de Silhueta foi utilizado para avaliar simultaneamente:

* Coesão interna dos clusters;
* Separação entre grupos distintos.

---

## Resultados Principais

As análises realizadas permitiram observar que:

* O conjunto Iris apresenta estrutura naturalmente agrupável;
* As variáveis relacionadas às pétalas possuem elevado poder de separação entre as espécies;
* O Método do Cotovelo sugere um valor próximo de três clusters;
* O Índice Rand Ajustado apresenta melhor desempenho para valores próximos do número real de espécies;
* O Coeficiente de Silhueta pode indicar soluções diferentes das observadas por outras métricas;
* A escolha do número ideal de clusters depende tanto dos resultados quantitativos quanto do conhecimento sobre o problema estudado.

Um dos principais aprendizados obtidos neste estudo é que diferentes métricas podem sugerir valores distintos para K. Dessa forma, a interpretação dos resultados deve considerar não apenas indicadores numéricos, mas também o contexto do problema e o conhecimento prévio sobre os dados.

---

## Linguagem de Programação

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge\&logo=python\&logoColor=white)](https://www.python.org/)

---

## Bibliotecas Utilizadas

### Manipulação e Tratamento de Dados

[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge\&logo=pandas\&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge\&logo=numpy\&logoColor=white)](https://numpy.org/)

### Visualização de Dados

[![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)](https://seaborn.pydata.org/)

### Machine Learning

[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge\&logo=scikitlearn\&logoColor=white)](https://scikit-learn.org/)

---

## Ambiente de Desenvolvimento

[![Visual Studio Code](https://img.shields.io/badge/Visual_Studio_Code-007ACC?style=for-the-badge\&logo=visualstudiocode\&logoColor=white)](https://code.visualstudio.com/)

[![Jupyter Notebook](https://img.shields.io/badge/Jupyter_Notebook-F37626?style=for-the-badge\&logo=jupyter\&logoColor=white)](https://jupyter.org/)

---

## Estrutura do Projeto

```text
Clusterizacao_Kmeans_Banco_Iris
│
├── Agrupamento_KMeans_Iris.ipynb
│
└── README.md
```

---

## Fluxo do Projeto

```text
Dataset Iris
      │
      ▼
Seleção das Variáveis
      │
      ▼
Visualização Inicial
      │
      ▼
Aplicação do K-Means
      │
      ▼
Método do Cotovelo
      │
      ▼
Índice Rand
      │
      ▼
Índice Rand Ajustado
      │
      ▼
Coeficiente de Silhueta
      │
      ▼
Discussão dos Resultados
```

---

## Considerações Finais

Este projeto demonstra a aplicação prática de técnicas de Aprendizado de Máquina Não Supervisionado para identificação de padrões em conjuntos de dados.

Além da implementação do algoritmo K-Means, foram exploradas diferentes métricas de avaliação e métodos de validação, evidenciando que a escolha do número ideal de clusters não deve depender exclusivamente de um único critério.

Os resultados mostram a importância de combinar análise visual, métricas quantitativas e conhecimento do domínio para interpretar corretamente os agrupamentos produzidos pelos algoritmos de clusterização.

---

## Autor

**Felipe A. Camargo**

GitHub:
https://github.com/FelipeaACamargo

LinkedIn:
https://www.linkedin.com/in/felipeacamargo
