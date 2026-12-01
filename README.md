# Mineração de Texto 2026.2

## Classificação de Toxicidade em Relatos em Português

Projeto desenvolvido para a disciplina de **Mineração de Texto**, com o objetivo de aplicar técnicas de processamento de linguagem natural e aprendizado de máquina na classificação de relatos em português.

A proposta está relacionada ao aplicativo **TogetHER**, voltado à segurança urbana de mulheres, e busca identificar conteúdos tóxicos antes de sua publicação no mapa de relatos.

## Integrantes

- Álvaro Ribeiro Bezerra da Silva
- Daniel Dionísio de Oliveira
- Gabriel Felipe Pontes da Silva Farias

## Objetivo

Desenvolver e comparar modelos de classificação de texto capazes de identificar relatos tóxicos e não tóxicos.

A classificação é realizada em duas categorias:

- **Classe 0 — Não tóxico:** denúncias de violência, avisos de suspeita, críticas à infraestrutura e citações de ofensas.
- **Classe 1 — Tóxico:** ameaças feitas pela autora, ataques direcionados e relatos contendo apenas xingamentos.

A detecção de textos sem sentido não faz parte do escopo do projeto.

## Dataset

O conjunto de dados utilizado contém **12.394 relatos**, distribuídos entre:

| Classe | Quantidade |
|---|---:|
| Relatos legítimos | 6.237 |
| Relatos tóxicos | 6.157 |

O dataset foi utilizado em diferentes conjuntos para treinamento, validação, teste reservado e avaliações adicionais de generalização.

## Modelos avaliados

Foram estudadas e comparadas quatro abordagens de classificação:

| Modelo | Abordagem |
|---|---|
| BERTimbau | Transformer pré-treinado em português |
| Naive Bayes | Modelo estatístico utilizando TF-IDF |
| LightGBM | Ensemble de árvores com Gradient Boosting |
| AWD-LSTM | Rede neural recorrente unidirecional baseada em ULMFiT |

## Avaliação

A avaliação considera diferentes conjuntos de dados, incluindo teste reservado, desafio 90/10 e Focal V4.

As principais métricas utilizadas são:

- **Macro-F1:** média do F1-score entre as duas classes.
- **FPR:** proporção de relatos legítimos classificados incorretamente como tóxicos.
- **Recall tóxico:** proporção de relatos tóxicos identificados corretamente.

O projeto também analisa falsos positivos e falsos negativos, considerando que a classificação incorreta de uma denúncia legítima pode comprometer a finalidade do aplicativo.

## Estrutura do repositório

O repositório contém os notebooks utilizados nos experimentos, arquivos relacionados ao modelo LightGBM e materiais de comparação entre as abordagens.

| Arquivo | Descrição |
|---|---|
| `TogetHER_AWD_LSTM.ipynb` | Notebook de experimentação com o modelo AWD-LSTM |
| `TogetHER_Comparacao_Quatro_Modelos.ipynb` | Comparação entre os quatro modelos avaliados |
| `TogetHER_Naive_Bayes.ipynb` | Notebook de implementação e experimentação com Naive Bayes |
| `TogetHER_LightGBM.ipynb` | Notebook de experimentação com LightGBM |
| `TogetHER_BERTimbau_fine_tuning.ipynb` | Treina o modelo com os dados do TogetHER |
| `TogetHER_BERTimbau_avaliacao.ipynb` | Avalia o modelo e gera as métricas |
| `TogetHER_Previsoes_Comparacao.zip` | Arquivos relacionados às previsões e comparações dos modelos |
| `Arquivos para o LightGBM.zip` | Arquivos utilizados nos experimentos com LightGBM |
| `Arquivos para o Naive Bayes.zip` | Arquivos utilizados nos experimentos com Naives Bayes |
| `Arquivos para o BERTimbau.zip` | Arquivos utilizados nos experimentos com BERTimbau |
|`TogetHER_AWD_LSTM_Treino_e_Avaliacao` | Arquivos utilizados nos experimentos com AWD-LSTM |

## Resultados e conclusões

Os experimentos demonstraram que um desempenho elevado no conjunto de teste reservado não garante boa generalização para dados diferentes dos utilizados no treinamento.

O LightGBM apresentou macro-F1 de **99,5%** no teste reservado, mas obteve resultados inferiores nos conjuntos de desafio, indicando dificuldades de generalização.

O estudo destaca a importância de avaliar não apenas o desempenho geral dos modelos, mas também a taxa de falsos positivos e a capacidade de identificar relatos tóxicos.

Em aplicações de segurança, é fundamental evitar que denúncias legítimas sejam bloqueadas indevidamente.

---

**Disciplina:** Mineração de Texto — 2026.2  
**Projeto:** Classificação de Toxicidade em Relatos em Português  
**Aplicação:** TogetHER
