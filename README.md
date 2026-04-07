# Previsão de Consumo de Energia Elétrica

Projeto de séries temporais com dados horários de consumo de energia da **AEP (American Electric Power)**, cobrindo o período de 2004 a 2018 com aproximadamente 130 mil registros.

O objetivo foi comparar três abordagens de modelagem preditiva - XGBoost, Prophet e LSTM, identificando qual algoritmo performa melhor em dados de alta frequência horária.

---

## Dataset

Os dados são provenientes do dataset [PJM Hourly Energy Consumption](https://www.kaggle.com/datasets/robikscube/hourly-energy-consumption/data), disponível no Kaggle.

A [PJM Interconnection LLC](https://www.pjm.com/) é uma organização regional de transmissão nos Estados Unidos, responsável por operar o sistema de energia elétrica de 13 estados e o Distrito de Columbia. Os valores estão expressos em Megawatts (MW).

---

## Pipeline

- Análise exploratória dos dados
- Identificação de padrões sazonais (hora do dia, dia da semana, mês do ano)
- Split temporal: treino até 2015, teste de 2016 em diante
- Feature engineering para o XGBoost (extração de variáveis temporais do índice datetime)
- Treinamento e avaliação de três modelos
- Comparação por MAE e RMSE

---

## Resultados

| Modelo | MAE | RMSE |
|---|---|---|
| XGBoost | 1343 MW | 1782 MW |
| XGBoost (Early Stopping) | 1348 MW | 1723 MW |
| Prophet | 1473 MW | 1954 MW |
| Prophet (Multiplicative) | 1471 MW | 1972 MW |
| **LSTM** | **156 MW** | **209 MW** |

O LSTM superou todos os modelos com folga, errando em média apenas **1.05%** do valor real de consumo (MAPE). A memória temporal foi determinante para capturar as dependências horárias que o XGBoost e o Prophet não conseguiram modelar com a mesma precisão.


---

## Tecnologias

- Python 3.11
- Pandas, NumPy
- Matplotlib, Seaborn
- XGBoost
- Prophet
- TensorFlow / Keras (LSTM)
- Scikit-learn