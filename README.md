# Falsos Alarmes Meteorológicos em Lisboa (2010-2025)

Estudo ponta-a-ponta de engenharia de Big Data sobre a qualidade dos alertas meteorológicos em Lisboa: quem avisa, quando se engana, e se um modelo de classificação treinado em dados públicos consegue fazer melhor. Notebook de 26 células, dataset completo e todas as métricas verificadas célula a célula.

## Dataset

**Título no Kaggle:** Avisos Meteorológicos, Chuva, Vento e Falsos Alarmes - ERA5, IPMA e Observações em Lisboa (2010-2025)

> 561 mil registos horários da reanálise ERA5 em Lisboa (4 nós), observações diárias de estações, série de avisos simulados calibrados com avisos reais do IPMA (Wayback Machine) e 26 features prontas para modelação. Base do estudo "Falsos Alarmes Meteorológicos em Lisboa".
Fontes: observações diárias das estações IPMA/OGIMET (4 estações), reanálise ERA5 (4 nós, horária, 2010-2025) e snapshots do Wayback Machine do site do IPMA (avisos reais por dia).

| Ficheiro (data/) | Linhas | Conteúdo |
| --- | --- | --- |
| obs_estacoes_diarias.csv | 21.436 | observações diárias por estação (precipitação, vento, rajada, temperatura, humidade, pressão) |
| era5_lisboa_horario.csv | 561.024 | reanálise ERA5 horária, 4 nós (temperatura, humidade, pressão, precipitação, nuvens, vento, rajada, direção) |
| variavel_alvo.csv | 5.844 | série diária consolidada com os 3 alvos (chuva forte >= 30 mm/24h, vento forte >= 60 km/h, combinado) |
| avisos_lisboa_simulados.csv | 5.844 | série simulada de avisos (amarelo/laranja/vermelho, chuva e vento) calibrada com os thresholds públicos do IPMA |
| avisos_ipma_wayback.csv | 90 | avisos reais do IPMA capturados nos dias com snapshot Wayback (ground truth parcial) |
| features_modelo.csv | 5.837 | 26 features do dia anterior + alvos + dia (pronto para modelação) |
| estacoes_ipma_registo.csv | 13 | registo das estações |
| esquema_dataset.csv | 80 | documentação do esquema das variáveis |

## Pipeline (26 células)

1. STEPs 1-6: ingestão, padronização de unidades, validação de âmbito, agregação diária, join com ERA5, série simulada de avisos.
2. Células 7-11: alvos, esquema documentado, EDA, features do dia anterior, split temporal (treino 2010-2022 / validação 2023 / teste 2024-2025, sem shuffle).
3. Q1-Q8: oito perguntas de negócio respondidas com tabelas e texto.
4. Células 12-16: 5 famílias de modelos (logística, árvore, XGBoost, LightGBM, MLP) com protocolo comum: limiar calibrado na validação por maximização de F1, avaliação cega no teste.
5. CONCLUSÃO: síntese final.

## Principais respostas

* Novembro é o mês com mais avisos simulados de chuva (59 dias/16 anos) e 49% de falsos alarmes; Maio é o pior mês (81%).
* A rajada máxima do dia anterior é o melhor preditor de vento forte no dia seguinte (AUC 0,759 vs 0,744 do vento médio).
* Nos dias de teste amostrados (2024-25, Wayback), o XGBoost atinge 48,5% de precisão / 66,7% de sensibilidade; os avisos IPMA reais ficam-se por 40% / 4,2%.
* O horizonte útil de previsão estatística e de ~3 dias (correlação lag-1 0,33 -> lag-7 0,09).
* Falsos alarmes (503 no treino) acontecem depois de dias com rajada mediana de 56,5 km/h: acima de dias sem aviso (43,2), abaixo dos acertados (66,6).

## Modelos (teste 2024-2025, limiar calibrado na validação)

| Alvo | Melhor modelo | F1 | AUC |
| --- | --- | --- | --- |
| Chuva forte | Logística | 0,145 | 0,835 |
| Vento forte | Logística | 0,479 | 0,798 |
| Combinado | MLP | 0,472 | 0,765 |

Conclusão central: o problema dos alertas em Lisboa não e detetar o tempo severo - e o limiar de disparo. Modelos simples bem calibrados não perdem para gradient boosting com 16 anos de dados e eventos raros (2,6%-11%).

## Como reproduzir

Versão executável no Kaggle: `falsos-alarmes-meteorologicos-lisboa-kaggle.ipynb` (célula de compatibilidade com DuckDB + dataset anexo; validada por simulação completa, reproduz as métricas da versão Databricks). Instruções de importação e anexação do dataset no início do próprio ficheiro.

* Databricks: notebook executado de ponta a ponta (tabelas em workspace.meteo_lisboa).
* Kaggle / Jupyter: ler os CSV de data/ (ex.: pd.read_csv em vez de spark.table('workspace.meteo_lisboa.<tabela>')) e executar por ordem; pandas, numpy, scikit-learn, xgboost e lightgbm chegam pré-instalados no Kaggle.
* Sem credenciais, sem dados pessoais; fontes públicas (IPMA/OGIMET, ERA5/Copernicus, Wayback Machine).

## Limitações

* A série de avisos e simulada (calibrada com thresholds públicos do IPMA), não a série oficial.
* Os avisos IPMA reais existem só nos dias com snapshot Wayback - cobertura parcial do teste.
* Chuva forte tem apenas 18 eventos no teste; intervalos de confiança largos.
* O LightGBM subconvergiu no alvo chuva (resultado mantido e documentado).

## Estrutura

- falsos-alarmes-meteorologicos-lisboa.ipynb - notebook completo (26 células)
- data/ - dataset completo (8 CSV + SHA256SUMS.txt)
- requirements.txt, LICENSE (MIT), kernel-metadata.json (Kaggle)

Licença: MIT. Citação: reutilização livre com atribuição.
