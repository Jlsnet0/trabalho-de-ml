# Resolução do questão 6
## Aluno: José Luiz Segundo Neto

Uma imobiliária deseja prever o valor de imóveis com base em características como localização,
número de quartos, tamanho do terreno, entre outros.
Tarefas:
- Utilize um dataset de preços de imóveis (exemplo: California Housing do Scikit-Learn).
- Aplique técnicas de feature engineering para melhorar o desempenho do modelo.
- Teste diferentes algoritmos de regressão, como Regressão Linear, XGBoost e Redes Neurais
Artificiais (ANNs).
- Avalie os modelos com métricas como RMSE e R2.
---
## Insights obtidos
- O modelo XGBoos foi o que teve melhor desempenho antes e depois da normalização e aplicações da features. Por ser um modelo baseado em árvores, ele consegue capturar relações não lineares e interações entre variáveis automaticamente.
- A ANN se mostrou dependente da normalização dos dados, sem isto, ela não consegue desempenhar em sua plena capacidade.
- O modelo de Regressão Linear, apesar da queda do seu RMSE, ele não obteve melhora em seu R2. O problema de prever preços de imóveis é mais complexo, com isto, o modelo não melhorou muito.
---
## Possíveis Melhorias
- Validação Cruzada: Submeter aos modelos a múltiplos testes
- Escala com novos dados: utilizar outros datasets imobiliários
