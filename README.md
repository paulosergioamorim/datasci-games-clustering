# Agrupamento de jogos da Steam por descrição textual

Trabalho prático da disciplina de Introdução à Ciência de Dados.

**Componentes** (Ciência da Computação): Johann Jakob Schimitz Bastos, Paulo Sérgio Amorim Mônico e Miguel Almeida Carlini.

## Objetivo

Agrupar jogos a partir de suas descrições e responder:

- Há diferença nas distribuições de gêneros entre os grupos?
- Há relação entre as descrições dos jogos e seus gêneros?

Os gêneros não entram no agrupamento; são usados apenas para interpretar os clusters.

## Pipeline

1. **Limpeza:** remoção de duplicatas e de descrições com caracteres chineses (27.073 → 26.681 jogos).
2. **Pré-processamento:** remoção de HTML e URLs, normalização com `unidecode`, tokenização, stop words (inglês e específicas de jogos) e stemming (Porter).
3. **Vetorização:** TF-IDF com `min_df=5` e `max_df=0.3` (14.080 termos).
4. **Redução de dimensionalidade:** LSA (`TruncatedSVD` com 4.000 componentes e normalização), com 85,8% de variância explicada.
5. **Agrupamento:**
   - hierárquico aglomerativo (Ward, distância euclidiana) em uma amostra de 5.000 jogos, com corte em 3, resultando em 22 clusters;
   - K-Means com `k=22` no conjunto completo. O valor de `k` foi escolhido com inércia e silhouette de `MiniBatchKMeans` na amostra.
6. **Análise:** projeção PCA 3D, heatmaps de gêneros e de distâncias, e nuvens de palavras por cluster.

## Resultados

Os gêneros `indie`, `casual`, `action` e `adventure` aparecem na maioria dos clusters e discriminam pouco. Ainda assim, há grupos com temática bem definida, como corrida, tower defense, guerra, ficção científica e zumbis.

A análise conclui que os grupos têm distribuições de gêneros distintas e que há relação entre descrições e gêneros. Na avaliação visual dos autores, o K-Means teve resultados ligeiramente melhores que o agrupamento hierárquico.

## Como executar

O notebook lê o arquivo `steam_games.csv`, que não está no repositório. Coloque-o no mesmo diretório; as colunas `genres` (separadas por `;`) e `description` são obrigatórias.

```bash
git clone https://github.com/paulosergioamorim/datasci-games-clustering.git
cd datasci-games-clustering
pip install notebook pandas numpy scipy scikit-learn matplotlib seaborn plotly nbformat nltk unidecode wordcloud fastcluster
jupyter notebook datasci-trabalho.ipynb
```

Os recursos `stopwords` e `punkt_tab` do NLTK são baixados pelo próprio notebook.

A etapa de LSA levou cerca de 570 s na execução salva. A matriz reduzida é densa (26.681 × 4.000) e ocupa cerca de 850 MB em `float64`, sem contar a memória temporária.

## Referências

- [scikit-learn: Clustering text documents using k-means](https://scikit-learn.org/stable/auto_examples/text/plot_document_clustering.html)
- [scikit-learn: TruncatedSVD](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.TruncatedSVD.html)
- [SciPy: hierarchical clustering](https://docs.scipy.org/doc/scipy/reference/cluster.hierarchy.html)
- [NLTK](https://www.nltk.org/)
