# Introdução

Este repositório reúne as atividades práticas da disciplina "Introdução ao Aprendizado de Máquina (MAC0460)".
O objetivo das pastas e notebooks é demonstrar capacidade de implementação algorítmica, análise experimental, e boas práticas de engenharia reprodutível (código claro, visualizações e comparações quantitativas).

## Estrutura do repositório

- `EP1 - Solução analítica do problema de regressão linear/` — Notebook com derivação e implementação da solução analítica para regressão linear.
- `EP2 - Regressão linear usando a técnica de gradiente descendente/` — Notebook com implementação do gradiente descendente (batch/estocástico), análise de convergência e comparação com a solução analítica.
- `EP3 - Regressão logística (classificação binária) com rótulos 0 e 1, respectivamente, para as classes negativa e positiva/` — Notebook de regressão logística: implementação, treinamento e avaliação.

## EP1 — Solução analítica do problema de regressão linear

O que faz
- Deriva a solução analítica (fechada) para o problema de regressão linear com erro quadrático médio.
- Implementa a solução diretamente em um notebook Jupyter e aplica em datasets de exemplo, incluindo visualizações dos ajustes.

Tecnologias e ferramentas
- Python (notebooks Jupyter)
- NumPy para álgebra linear e cálculo vetorizado
- Matplotlib / Seaborn para visualização

Destaques técnicos
- Implementação do método normal (X^T X)^{-1} X^T y com atenção à estabilidade numérica.
- Análise de propriedades do estimador: ajuste, erro e interpretação dos coeficientes.

## EP2 — Regressão linear usando gradiente descendente

O que faz
- Implementa o algoritmo de gradiente descendente para regressão linear (versões batch e, quando presente, stocástica/minibatch).
- Compara convergência, taxa de aprendizado e comportamento numérico com a solução analítica do EP1.

Tecnologias e ferramentas
- Python (notebooks Jupyter)
- NumPy para operações vetorizadas e experimentos de performance
- Matplotlib para curvas de perda e diagnóstico de convergência

Destaques técnicos
- Implementação do loop de otimização com métricas de diagnóstico (loss por iteração, normas do gradiente).
- Experimentação com hiperparâmetros e análise de trade-offs entre convergência e estabilidade.
- Demonstração de boas práticas: vetorização para performance, monitoramento de métricas e comparações reproduzíveis.

## EP3 — Regressão logística (classificação binária)

O que faz
- Implementa a regressão logística para classificação binária (rótulos 0/1), treinamento por gradiente e avaliação com métricas apropriadas.
- Inclui visualizações de fronteiras de decisão e análise de desempenho (acurácia, precisão, recall quando aplicável).

Tecnologias e ferramentas
- Python (notebooks Jupyter)
- NumPy para cálculo vetorizado
- Matplotlib / Seaborn para visualização de dados e fronteiras de decisão
- Uso de métricas de avaliação e validação simples (train/test split)

Destaques técnicos
- Implementação do gradiente da função de perda logística com cuidados numéricos (overflow/underflow do exponencial).
- Avaliação comparativa e interpretação das métricas de classificação.

