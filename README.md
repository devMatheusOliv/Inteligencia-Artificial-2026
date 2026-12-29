# Inteligência Artificial

Repositório com as atividades desenvolvidas na disciplina de Inteligência
Artificial, do curso de Engenharia de Software.

Matheus Luiz
6B - Noturno

## Como avaliar

Comece por [SVM](exercicios_svm.ipynb) e compare o objetivo de classificação com o de agrupamento no [exercício de K-Means](KMeans_Iris_MatheusLuiz_6ºB_Noturno.ipynb).

## Conteúdo

- Exercícios_Python_MatheusLuiz_6ºB_Noturno.ipynb: lista de 50 exercícios de
Python cobrindo variáveis, estruturas de repetição, funções, listas,
dicionários, módulos e tratamento de exceções.

- Exercicios_DataScience_MatheusLuiz_6ºB_Noturno.ipynb: lista de 80 exercícios
de Data Science cobrindo NumPy (arrays e álgebra linear), SciPy (otimização,
integração, interpolação e transformadas de Fourier), Pandas (manipulação de
DataFrames) e Matplotlib (visualização de dados).

- vendas.xlsx: base de dados de apoio utilizada nos exercícios de Pandas.

- SVM_Regressao_MatheusLuiz_6ºB_Noturno.ipynb: atividade de previsão de preços
de imóveis com SVR usando o dataset Housing. Inclui análise dos dados,
tratamento de valores ausentes e outliers, padronização, comparação de
kernels e GridSearchCV. O modelo é avaliado com R², MAE, RMSE e gráfico de
valores reais e previstos.

- Modelos_IRIS_MatheusEJoao_6ºB_Noturno.ipynb: atividade com SVM, Árvore de
Decisão, Floresta Aleatória e XGBoost usando o dataset Iris. Os modelos são
executados com e sem GridSearchCV e comparados pela acurácia e sensibilidade.
Inclui matrizes de confusão e visualização das árvores.

- FishMorphDB_MatheusLuiz_6ºB_Noturno.ipynb: atividade de classificação das
famílias de peixes com SVM usando o dataset FishMorphDB. Inclui análise dos
dados, distribuição das famílias, divisão de treino e teste, padronização,
validação cruzada, GridSearchCV, acurácia e matriz de confusão. O gráfico da
matriz apresenta um recorte das 10 famílias mais frequentes no treino.

- Regressao_ScikitLearn_Diabetes_MatheusLuiz_6ºB_Noturno.ipynb: atividade de
regressão com o dataset Diabetes do scikit-learn. Cobre regressão linear
simples e múltipla, mínimos quadrados, divisão treino/teste, validação
cruzada e comparação entre modelos linear, polinomial, Ridge e Lasso. As
métricas MAE, MSE, RMSE e R² são calculadas e interpretadas, com análise de
resíduos e mini-relatório crítico sobre overfitting e limitações do modelo.

- KMeans_Iris_MatheusLuiz_6ºB_Noturno.ipynb: atividade de clustering com
K-Means no dataset Iris. Inclui padronização dos atributos, projeção 2D com
PCA, método do cotovelo, Silhouette Score e comparação dos agrupamentos com e
sem padronização. O número de clusters é justificado antes do uso das
espécies reais, seguido de avaliação com ARI e matriz de confusão.

- AutoML_MatheusLuiz_6ºB_Noturno.json: respostas da atividade de AutoML, com
as 15 questões interpretadas a partir dos experimentos e as acurácias do
modelo convencional e do modelo automático (`extra_tree`).

- EdgeImpulse_MatheusEJoao_6ºB_Noturno.pdf: relatório da atividade prática de
reconhecimento de movimentos com acelerômetro de smartphone no Edge Impulse.
Contém procedimentos, matrizes de confusão, testes de classificação, detecção
de anomalias e capturas de tela. O link do projeto compartilhado está no próprio
relatório.

## Observações

As atividades foram desenvolvidas no Google Colab e no Kaggle.
Os notebooks de Housing e Iris usam caminhos do Kaggle. Para executá-los em
outro ambiente, ajuste o caminho do CSV. No notebook FishMorphDB, envie o
arquivo FISHMORPH_Family_Dataset.csv para os arquivos do Colab.
As atividades de Regressão, K-Means e AutoML usam datasets embutidos do
scikit-learn e não exigem arquivos externos.
