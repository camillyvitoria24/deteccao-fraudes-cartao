\# Detecção de Fraudes em Cartões de Crédito



\## Sobre o projeto



Este projeto foi desenvolvido em Python com o objetivo de identificar possíveis fraudes em transações de cartão de crédito utilizando técnicas de Machine Learning.



A base utilizada possui transações normais e fraudulentas. Como a quantidade de fraudes é muito pequena em comparação às transações normais, a acurácia sozinha não é suficiente para avaliar os modelos.



Por isso, foram utilizadas principalmente as métricas de precisão, recall e F1-score.



\## Base de dados



Os dados foram obtidos diretamente pelo seguinte endereço:



https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv



A base possui 284.807 transações, sendo 492 fraudulentas.



\## Preparação dos dados



Durante a preparação foram realizadas as seguintes etapas:



\- Carregamento dos dados utilizando Pandas.

\- Análise da distribuição das classes.

\- Aplicação de transformação logarítmica no valor das transações.

\- Separação entre treinamento e teste utilizando divisão estratificada.

\- Padronização dos dados com StandardScaler dentro de um Pipeline.



\## Modelos utilizados



Foram treinados e comparados três algoritmos:



\- Regressão Logística.

\- Random Forest com balanceamento de classes.

\- XGBoost com ajuste de peso para a classe minoritária.



\### Resultados obtidos



| Modelo | Precisão | Recall | F1-score |

|---|---:|---:|---:|

| Regressão Logística | 0,0603 | 0,9184 | 0,1131 |

| Random Forest | 0,9610 | 0,7551 | 0,8457 |

| XGBoost | 0,5548 | 0,8776 | 0,6798 |



O modelo de Regressão Logística apresentou o maior recall, enquanto o Random Forest apresentou a maior precisão e o melhor F1-score entre os três modelos.



\## Ajuste do limiar



Também foi testada a alteração do limiar de decisão do XGBoost de 0,50 para 0,30.



Com essa mudança, o recall passou de 0,8776 para 0,8980, enquanto a precisão caiu de 0,5548 para 0,4074.



Isso mostra que o modelo passou a identificar mais fraudes, mas também gerou mais falsos positivos.



\## Busca de hiperparâmetros



Foi utilizado GridSearchCV com validação cruzada estratificada e recall como métrica de seleção.



A melhor configuração encontrada foi:



\- C: 0,1

\- Solver: liblinear

\- Melhor recall médio na validação: aproximadamente 0,8984.



\## Importância das variáveis e SHAP



A importância das variáveis foi analisada com o Random Forest.



No gráfico SHAP, as variáveis V12, V14, V4, V10 e V3 aparecem entre as que mais influenciaram as previsões.



Essa análise ajuda a compreender melhor o comportamento do modelo.



\## Conclusão



O desenvolvimento deste projeto permitiu comparar diferentes algoritmos de classificação em uma base de dados bastante desbalanceada.



Os resultados mostraram que não existe uma única métrica suficiente para avaliar um modelo de detecção de fraudes. A escolha depende do equilíbrio desejado entre encontrar transações fraudulentas e evitar alertas incorretos.



Também foi possível observar como a alteração do limiar influencia as previsões e como técnicas de explicabilidade ajudam a entender as decisões dos modelos.



\## Tecnologias utilizadas



\- Python

\- Pandas

\- NumPy

\- Scikit-learn

\- XGBoost

\- Matplotlib

\- Seaborn

\- SHAP

\- Google Colab

