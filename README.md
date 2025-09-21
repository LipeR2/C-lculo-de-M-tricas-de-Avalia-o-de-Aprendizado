# **_BaresDev: Machine Learning Training_** - DIO

## Desafio de Projeto: Cálculo de Métricas de Avaliação de Aprendizado

### 🧑🏻‍💻 Projeto de Cálculo de Métricas de Avaliação de Aprendizado com Acurácia, Sensibilidade (recall), Especificidade, Precisão e F-Score
O projeto consiste em aplicar métricas para avaliar o aprenizado na rede neural de Deep Learning na linguagem Python no ambiente COLAB.

Essas métricas têm uma meta fundamental de avaliar o aprendizado do modelo dentro de um sistema, baseados em uma Matriz de Confusão.

Matriz de Confusão: Em síntese, ela é uma tabela (table; columns and rows) que representam as classes do modelo (previsão e realidade). 

- [VP] = Verdadeiros Positivos: O modelo previu corretamente a classe positiva.
- [VN] = Verdadeiros Negativos: O modelo previu corretamente a classe negativa.
- [FN] = Falsos Negativos: O modelo previu incorretamente a classe negativa, quando era positiva.
- [FP] = Falsos Positivos: O modelo previu incorretamente a classe positiva, quando era negativa.

|                  |Positivo real |Negativo real |
|------------------|--------------|--------------|
|Positivo previsto |VP            |FP            |
|Negativo previsto |FN            |VN            |

O uso da avaliação de aprendizaddo destaca-se em 4 métricas:
1. Acurácia;
2. Recall;
3. Especificidade;
4. Precisão;
5. F-Score.

### 💻 Tecnologias
Esse projeto foi desenvolvido com as tecnologias:

- COLAB; (Plataforma em Cloud para desenvolvimento da GOOGLE)
- Python. (Com seus Frameworks e suas Bibliotecas. Como exemplo: KERAS, TensorFlow, Pytorch)

### 🗂️ Descrição do Projeto:
Neste projeto, vamos calcular as principais métricas para avaliação de modelos de classificação de dados, como acurácia, sensibilidade (recall), especificidade, precisão e F-score. Para que seja possível implementar estas funções, você deve utilizar os métodos e suas fórmulas correspondentes (Tabela 1).  

Para a leitura dos valores de VP, VN, FP e FN, será necessário escolher uma matriz de confusão para a base dos cálculos. Essa matriz você pode escolher de forma arbitraria, pois nosso objetivo é entender como funciona cada métrica.
Por meio da imagem é possível visualizar os dois casos esperados:

![image.png](attachment:image.png)

Tabela 1: Visão geral das métricas usadas para avaliar métodos de classificação. VP: verdadeiros positivos; FN: falsos negativos; FP: falsos positivos; VN: verdadeiros negativos; P: precisão; S: sensibilidade; N: total de elementos.
