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
O experimento mostrou que o BERTimbau apresentou o melhor desempenho entre os modelos avaliados na classificação de relatos tóxicos do TogetHER. No teste reservado, os quatro modelos alcançaram Macro-F1 acima de 98%. As diferenças se tornaram mais evidentes nos conjuntos de desafio. No desafio 90/10, o BERTimbau obteve Macro-F1 de 100%, enquanto o LightGBM, o Naive Bayes e a AWD-LSTM alcançaram, respectivamente, 44,2%, 21,5% e 7,4%. No teste focal, o BERTimbau atingiu 96,9%, seguido pelo LightGBM com 60,0%, pelo Naive Bayes com 55,9% e pela AWD-LSTM com 37,7%.

Os resultados também evidenciaram dificuldades distintas entre os modelos. No desafio 90/10, a AWD-LSTM e o Naive Bayes apresentaram taxas de falsos positivos de 100% e 83,3%, respectivamente, classificando muitos relatos legítimos como tóxicos. No teste focal, o LightGBM teve uma taxa menor de falsos positivos, de 12,5%, mas identificou apenas 37,5% dos relatos tóxicos. Portanto, o BERTimbau apresentou maior equilíbrio nesses cenários, com recall tóxico de 100% nos dois conjuntos e apenas um falso positivo no teste focal.

Para verificar as diferenças de desempenho, foi aplicado um teste de permutação por grupos, com correção de Holm para as comparações múltiplas. No teste reservado, as diferenças entre o BERTimbau e cada um dos demais modelos não foram estatisticamente significativas ao nível de 5%. No desafio 90/10 e no teste focal, os resultados foram significativos a favor do BERTimbau nas três comparações. A versão da AWD-LSTM usada nessa comparação foi a obtida após a adaptação ao domínio, anterior ao ajuste final por pares divergentes.

Um aprendizado do projeto foi a dificuldade de traduzir a política de rotulagem do TogetHER em exemplos de treinamento e em decisões automáticas. O modelo precisa identificar conteúdo ofensivo considerando a finalidade do relato. Uma descrição de assédio, ameaça ou violência pode ser legítima, enquanto uma mensagem composta por xingamentos direcionados a outra pessoa pode ser tóxica. A tarefa, portanto, exige avaliar o contexto e a função das palavras no relato.

Os resultados favorecem o BERTimbau entre as alternativas testadas para o TogetHER. Os conjuntos de desafio são pequenos e sintéticos, e o teste reservado compartilha alguns grupos de localização com o treino. Assim, a avaliação com relatos reais e diversificados será necessária para verificar como a política de rotulagem se comporta no uso do aplicativo.

---

**Disciplina:** Mineração de Texto — 2026.2  
**Projeto:** Classificação de Toxicidade em Relatos em Português  
**Aplicação:** TogetHER
