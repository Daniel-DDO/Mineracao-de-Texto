# TogetHER · AWD-LSTM consolidada

Abra TogetHER_AWD_LSTM_Colab.ipynb e envie este ZIP para a pasta de trabalho.
O notebook lê os arquivos diretamente do ZIP. Em modo avaliar, carrega os
checkpoints efetivamente usados e reproduz as avaliações. Escolha retomar_v4
para treinar só a etapa final ou treinar_tudo para refazer a trajetória completa.

O ZIP contém as entradas de treino e validação, os testes V4 e os 120 textos
inéditos, o tokenizador, o checkpoint ULMFiT português na direção de leitura
direta, os pesos da AWD-LSTM V4 e os pesos selecionados na rodada 06. Os CSVs em
referencia guardam os históricos, escores, métricas e intervalos publicados.

Os pares da rodada 04 foram reaproveitados como dados na rodada 06. Os 200
textos sintéticos com revisão humana informada serviram a treino e validação
na rodada 06, e o teste inédito de 120 textos permaneceu reservado. Os testes
V4 são retrospectivos. Confira em protocolo.json a procedência e os hashes.

Os caminhos de ajuste direto, controle, réplica e comparação entre famílias
de modelos pertencem aos experimentos anteriores do projeto.
