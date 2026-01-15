# Previsão de Score de Crédito com IA

## Descrição
Este projeto utiliza **Machine Learning** para prever o **score de crédito** de clientes com base em dados históricos.  
Ele trata dados categóricos, treina modelos de ML e permite gerar previsões para novos clientes.  

O projeto utiliza:
- **Random Forest**
- **KNN (K-Nearest Neighbors)**
- Codificação de dados categóricos com **OneHotEncoder**

---

## Funcionalidades
- Leitura da base de dados (`clientes.csv`)  
- Tratamento de dados categóricos:
  - `profissao`  
  - `mix_credito`  
  - `comportamento_pagamento`  
- Treino de modelos de Machine Learning: Random Forest e KNN  
- Avaliação de modelos via **acurácia**  
- Previsão de score de clientes  
- Suporte para novos clientes (mesmo conjunto de colunas do treino)  

---

## Tecnologias
- Python 3.10+  
- Pandas  
- scikit-learn  
