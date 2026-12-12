# Resumo

Os perfis de ácidos graxos constituem importantes descritores da composição de óleos vegetais, mas sua natureza composicional e a heterogeneidade entre espécies podem dificultar a classificação baseada em métodos convencionais. Este estudo avaliou o uso de algoritmos de aprendizado de máquina para discriminar óleos vegetais associados a espécies amazônicas e não amazônicas.

Foi construído um banco de dados com **102 observações**, correspondentes a **98 espécies** distribuídas em **49 famílias botânicas**, sendo **19 óleos classificados como amazônicos** e **83 como não amazônicos**. Foram utilizados 16 ácidos graxos como variáveis de referência, com tratamento de valores não detectados por imputação multiplicativa e posterior transformação *centered log-ratio* (CLR).

Foram comparadas as representações brutas e CLR utilizando nove classificadores supervisionados e um classificador Dummy como referência. O desempenho foi avaliado por validação cruzada estratificada repetida, *Leave-One-Species-Out* (LOSO) e *Leave-One-Family-Out* (LOFO), considerando acurácia balanceada, F1 macro, coeficiente de correlação de Matthews (MCC), kappa de Cohen, ROC-AUC e precisão média (AP).

A transformação CLR aumentou as médias de todas as métricas nos três esquemas de validação. Na representação CLR, os melhores resultados dependeram do algoritmo e da métrica considerada. A regressão logística apresentou elevada capacidade discriminante em determinados esquemas, o Random Forest apresentou os maiores valores de precisão média, e o Extra Trees mostrou comportamento relativamente estável nas probabilidades preditas.

Para o classificador Extra Trees, a acurácia balanceada média foi de aproximadamente **83,5% na validação aleatória**, **84,4% no LOSO** e **85,0% no LOFO**. Os resultados indicam que os perfis de ácidos graxos contêm informação discriminante para as categorias biogeográficas investigadas e que a transformação CLR pode melhorar o desempenho médio dos classificadores.

Entretanto, as conclusões são restritas ao conjunto de dados analisado e não demonstram, isoladamente, a capacidade de autenticar a origem geográfica de óleos comerciais. Estudos futuros devem incorporar amostras independentes, maior cobertura de espécies amazônicas, protocolos analíticos padronizados e análises de sensibilidade para o tratamento dos valores não detectados.

**Palavras-chave:** ácidos graxos; óleos vegetais; aprendizado de máquina; transformação CLR; classificação biogeográfica. 
