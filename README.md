# Detecção de Ocupação IoT para Eficiência Energética

Este projeto desenvolve e compara modelos de Machine Learning (Árvore de Decisão e K-Nearest Neighbors) para prever em tempo real a ocupação de salas técnicas e escritórios industriais baseando-se em sensores ambientais IoT. O objetivo final é automatizar o desligamento inteligente de sistemas de ar-condicionado (HVAC) e iluminação na Indústria 4.0.

## Visão Geral do Dataset
O projeto utiliza o Occupancy Detection Dataset (UCI Machine Learning Repository) que contém dados dos seguintes sensores:
- Temperature: Temperatura ambiente em °C.
- Humidity: Umidade relativa do ar (%).
- Light: Nível de luminosidade do ambiente em Lux.
- CO2: Concentração de dióxido de carbono em ppm.
- HumidityRatio: Taxa derivada de umidade e temperatura.
- Occupancy (Target): 0 para desocupado e 1 para ocupado.

## Engenharia de Recursos (Feature Engineering)
Para maximizar a precisão, foi criada a variável customizada razão entre CO2 e Luz:

razao_co2_luz = CO2 / (Light + 1)

O acréscimo de +1 evita divisões matemáticas por zero quando as luzes estão completamente apagadas (0 Lux).

## Pipeline de Desenvolvimento
1. Análise Exploratória (EDA): Identificação de padrões fortes de correlação (ex: Luminosidade com Ocupação ~0.93).
2. Data Prep: Limpeza de dados duplicados e análise minuciosa de outliers.
3. Splitting: Divisão em 80% Treino e 20% Teste utilizando estratificação (stratify=y) para manter a proporção das classes.
4. Prevenção de Data Leakage: O escalonamento (StandardScaler) foi ajustado (fit) estritamente nos dados de treino e apenas aplicado (transform) nos dados de teste.
5. Ajuste de Hiperparâmetros: Regularização contra overfitting limitando o max_depth da Árvore de Decisão.

## Resultados Finais (Acurácia no Teste)
- KNN (K=5): 98.84% de acurácia.
- Árvore de Decisão (max_depth=5): 99.23% de acurácia.

## Veredito Técnico de Implantação
A Árvore de Decisão foi eleita como a solução ideal para produção pelas seguintes razões:
1. Edge Computing: Execução ultra rápida na borda baseada em regras condicionais simples (if/else), ideal para microcontroladores ou CLPs industriais.
2. Sem Pré-processamento: Dispensa o pipeline de escalonamento em tempo real exigido pelo KNN.
3. Alta Explicabilidade: Fácil compreensão das regras lógicas do modelo por engenheiros de automação.

---
Desenvolvido como projeto prático de Integração de IA com Dados.
