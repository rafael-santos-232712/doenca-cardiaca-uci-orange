# 🫀 Predição de Doença Cardíaca (UCI Heart Disease) com Orange

Classificação supervisionada de 8 algoritmos no Orange Data Mining com CRISP-DM, com **tratamento rigoroso de qualidade de dados** (a base reúne 4 hospitais e tem muitos ausentes e valores impossíveis) e **prevenção de vazamento de alvo**.

## 🎯 Objetivo

Prever se um paciente tem doença cardíaca (`num > 0` → "sim"). Como é triagem, o **Recall da classe "sim"** é prioritário: perder um doente é o erro mais grave.

## 📊 Dados

UCI Heart Disease: 920 pacientes, 16 colunas, de Cleveland, Hungria, VA Long Beach e Suíça (55,3% com doença).

## 🔬 Decisões de tratamento (destaques)

- Removidas 3 colunas quase vazias (ex.: `ca`, 66% ausentes).
- **Removidas colunas que vazariam a resposta**: `num` (é o próprio diagnóstico) e `id`; `dataset` (hospital) não é característica clínica.
- Corrigidos zeros impossíveis de colesterol e pressão; removidos duplicados e pacientes sem teste de esforço; imputação dos ausentes restantes.
- Base final: **856 pacientes** → treino 600 / validação 128 / teste 128 (semente fixa, resultados reprodutíveis).

## 📈 Resultados

Validação (ordenado por AUC):

| Algoritmo | AUC | Acurácia |
|---|:---:|:---:|
| Naive Bayes | 0,893 | 0,813 |
| **SVM** (escolhido) | 0,893 | 0,844 |
| Regressão Logística | 0,881 | 0,797 |
| Random Forest | 0,878 | 0,789 |
| Rede Neural | 0,856 | 0,773 |
| Gradient Boosting | 0,845 | 0,797 |
| Árvore de Decisão | 0,707 | 0,719 |
| kNN | 0,694 | 0,656 |

**Teste final (128 pacientes, usado uma única vez):** SVM com AUC **0,798**, acurácia **0,742**, Recall "sim" **0,80** (56 de 70 doentes encontrados; 14 falsos negativos e 19 falsos positivos).

> 💡 O desempenho caiu da validação para o teste. Isso é esperado: o modelo foi escolhido por ir bem numa amostra pequena. O resultado do teste é a estimativa mais honesta. Próximo passo: usar validação cruzada para escolher o modelo.

Fatores mais ligados à doença: tipo de dor no peito, sexo, angina no exercício, depressão do ST e frequência cardíaca máxima.

## 🗂️ Estrutura

```
├── projeto-heart-disease-uci.ows
├── dados/      # CSV original, treino/validação/teste, novos pacientes e predições
├── modelos/    # modelo-heart-disease.pkcls
└── docs/       # relatório completo (DOCX)
```

## ▶️ Como abrir

Orange 3 (3.40+). Abra o `.ows` com `dados/` e `modelos/` ao lado (caminhos relativos). O workflow segue 7 etapas numeradas, com anotações no canvas.

## 👥 Autoria

Trabalho em grupo — Aprendizagem Supervisionada. Integrantes: **[Rafael Rodrigues]**, ** Patricia Lima**, **Carlos**.
