# Apresentação do artigo

## Uma Estrutura Quimiométrica Baseada em Aprendizado de Máquina para a Classificação de Óleos Vegetais a partir de Perfis de Ácidos Graxos

**Título em inglês:** *A Machine Learning-Based Chemometric Framework for the Classification of Vegetable Oils Using Fatty Acid Profiles*  
**Autor:** Caio César Ferreira Florindo

## Resumo do estudo

Este estudo investiga o uso de métodos de aprendizado de máquina para classificar óleos vegetais associados a espécies amazônicas e não amazônicas com base em seus perfis de ácidos graxos. A análise parte de uma questão importante para a quimiometria: os percentuais dos ácidos graxos são dados composicionais, pois suas partes estão relacionadas entre si e sujeitas a uma soma constante. Essa característica pode afetar a aplicação de métodos convencionais de análise e classificação.

O banco de dados reúne **102 observações**, correspondentes a **98 espécies** e **49 famílias botânicas**. Dentre os registros, **19 foram classificados como amazônicos** e **83 como não amazônicos**. Foram consideradas **16 variáveis de ácidos graxos**. Os dados foram analisados em duas representações: os percentuais brutos e os dados transformados pela transformação *centered log-ratio* (CLR), após o tratamento dos valores não detectados.

Foram avaliados nove classificadores supervisionados e um classificador Dummy usado como referência. O desempenho foi examinado com três estratégias de validação: validação cruzada aleatória repetida, *Leave-One-Species-Out* (LOSO) e *Leave-One-Family-Out* (LOFO). As métricas incluíram acurácia balanceada, F1 macro, coeficiente de correlação de Matthews (MCC), kappa de Cohen, ROC-AUC e precisão média (AP).

Em termos gerais, os resultados indicam que a transformação CLR esteve associada a maiores médias das métricas de desempenho nos três esquemas de validação. A análise também mostra que o melhor classificador depende da métrica avaliada: a regressão logística, o Random Forest, o Extra Trees e o k-NN apresentaram vantagens em diferentes combinações de métrica e validação.

## Objetivo

Avaliar uma estrutura quimiométrica baseada em aprendizado de máquina para discriminar óleos associados a espécies classificadas como amazônicas ou não amazônicas, utilizando seus perfis de ácidos graxos como variáveis preditoras.

> A classificação adotada refere-se à categoria biogeográfica atribuída à espécie. Ela não identifica, por si só, o local de cultivo, coleta, produção ou comercialização de uma amostra específica.

## Dados e variáveis

| Característica | Descrição |
|---|---|
| Observações | 102 |
| Espécies | 98 |
| Famílias botânicas | 49 |
| Variáveis preditoras | 16 ácidos graxos |
| Classe amazônica | 19 observações (18,6%) |
| Classe não amazônica | 83 observações (81,4%) |
| Representações comparadas | Dados brutos e dados transformados por CLR |

A unidade de análise é uma observação de óleo ou matriz vegetal. Como algumas espécies aparecem associadas a mais de uma parte da planta, o número de observações não corresponde ao número de espécies.

## Fluxo metodológico

1. **Compilação dos dados:** composição de ácidos graxos e metadados botânicos foram reunidos a partir de estudos publicados.
2. **Auditoria:** foram examinados valores ausentes, duplicados, zeros e consistência das somas composicionais; discrepâncias foram comparadas com as fontes originais.
3. **Tratamento dos valores não detectados:** os valores iguais a zero ou abaixo do limite considerado foram tratados por imputação multiplicativa.
4. **Transformação composicional:** os dados imputados e fechados foram transformados por CLR.
5. **Padronização:** o escalonamento foi integrado aos *pipelines* para ser ajustado somente nos dados de treinamento de cada partição.
6. **Treinamento e seleção:** os hiperparâmetros foram selecionados por busca em grade, usando acurácia balanceada como critério.
7. **Validação:** os modelos foram avaliados por validação aleatória repetida, LOSO e LOFO.
8. **Avaliação:** o desempenho foi descrito por seis métricas complementares.

## Modelos avaliados

O estudo comparou os seguintes classificadores:

- Regressão logística (LogReg);
- Análise discriminante linear (LDA);
- SVM com kernel linear;
- SVM com kernel RBF;
- k-vizinhos mais próximos (kNN);
- Random Forest;
- Extra Trees;
- Gradient Boosting;
- Perceptron multicamadas (MLP);
- Dummy, utilizado como referência.

## Estratégias de validação

| Esquema | Como funciona | Aspecto avaliado |
|---|---|---|
| Random (Repeated CV) | Validação cruzada estratificada com cinco partições e cinco repetições | Desempenho sob divisões aleatórias estratificadas |
| LOSO | Uma espécie é reservada para teste em cada iteração | Generalização para espécies não incluídas no treinamento daquela iteração |
| LOFO | Uma família botânica é reservada para teste em cada iteração | Generalização para famílias não incluídas no treinamento daquela iteração |

LOSO e LOFO impõem uma separação taxonômica mais explícita entre treinamento e teste do que uma divisão aleatória. Ainda assim, não eliminam necessariamente outras fontes de dependência, como diferenças entre artigos de origem, protocolos laboratoriais ou condições experimentais.

## Métricas de desempenho

| Métrica | Interpretação geral |
|---|---|
| Acurácia balanceada | Média entre sensibilidade e especificidade; útil diante de classes desbalanceadas |
| F1 macro | Média não ponderada do F1 calculado para cada classe |
| MCC | Medida de associação entre as classes observadas e previstas |
| Kappa de Cohen | Concordância entre as previsões e os rótulos observados, descontada a concordância esperada ao acaso |
| ROC-AUC | Capacidade de ordenar as classes corretamente ao longo de diferentes limiares |
| AP | Síntese da relação entre precisão e revocação, com foco na classe positiva |

Como apenas 18,6% das observações pertencem à classe amazônica, a acurácia balanceada, o MCC e a AP ajudam a complementar a acurácia global e a evitar uma interpretação baseada apenas na classe majoritária.

## Principais resultados

### Efeito da transformação CLR

As médias dos nove classificadores não-Dummy aumentaram após a transformação CLR em todas as métricas e nos três esquemas de validação apresentados na Tabela 2.

| Métrica | Representação | Random | LOSO | LOFO |
|---|---|---:|---:|---:|
| Acurácia balanceada | Bruta | 0.7403 | 0.7429 | 0.7162 |
|  | CLR | 0.8136 | 0.8115 | 0.8189 |
| MCC | Bruta | 0.5170 | 0.5473 | 0.4829 |
|  | CLR | 0.6673 | 0.6533 | 0.6602 |
| ROC-AUC | Bruta | 0.8539 | 0.8692 | 0.8338 |
|  | CLR | 0.9181 | 0.9195 | 0.8991 |
| AP | Bruta | 0.6415 | 0.6360 | 0.6050 |
|  | CLR | 0.7700 | 0.7571 | 0.7505 |
| F1 macro | Bruta | 0.7494 | 0.7610 | 0.7278 |
|  | CLR | 0.8301 | 0.8244 | 0.8288 |
| Kappa de Cohen | Bruta | 0.5041 | 0.5282 | 0.4651 |
|  | CLR | 0.6612 | 0.6495 | 0.6579 |

**Nota:** são médias aritméticas dos nove classificadores, excluindo o Dummy. Esses valores descrevem o conjunto de modelos e não correspondem ao desempenho de um classificador individual.

Os resultados são compatíveis com a utilidade da transformação CLR para a representação dos perfis composicionais neste conjunto de dados. Entretanto, as médias não substituem a comparação dos classificadores individuais nem demonstram, por si só, que as diferenças sejam estatisticamente significativas.

### Desempenho dos classificadores na representação CLR

Os destaques variaram conforme a métrica e o esquema de validação:

- **Random:** a regressão logística obteve a maior acurácia balanceada entre os cinco modelos apresentados (**0.8420**); o Random Forest apresentou a maior AP (**0.8506**); o Extra Trees apresentou a maior ROC-AUC (**0.9504**).
- **LOSO:** a regressão logística obteve a maior acurácia balanceada (**0.8586**) e ROC-AUC (**0.9613**); o Random Forest apresentou a maior AP (**0.8666**).
- **LOFO:** o kNN apresentou a maior acurácia balanceada (**0.8646**); o Random Forest teve a maior AP (**0.8807**); a regressão logística obteve a maior ROC-AUC (**0.9575**).

Esses resultados indicam que não há um único classificador que seja superior em todas as métricas e esquemas. A escolha do modelo depende do objetivo da aplicação e do tipo de erro que se deseja reduzir.

### Resultado do Extra Trees

Na Tabela 3, a acurácia balanceada média do Extra Trees na validação aleatória repetida foi **0.8350 (83,50%)**. No LOSO, foi **0.8443 (84,43%)**; no LOFO, **0.8503 (85,03%)**.

Para a análise das matrizes de confusão, as probabilidades do Extra Trees nas cinco repetições da validação aleatória foram primeiro promediadas por observação e, em seguida, convertidas em classes usando o limiar de 0,5. Essa matriz resultou em uma acurácia balanceada de **0.8241 (82,41%)**.

Os valores **83,50%** e **82,41%** são obtidos por procedimentos distintos:

- **83,50%:** média das acurácias balanceadas calculadas separadamente nas cinco repetições;
- **82,41%:** acurácia balanceada calculada após a média das probabilidades e a classificação final de cada observação.

Portanto, eles não devem ser apresentados como se fossem a mesma estimativa.

## Análise das matrizes de confusão do Extra Trees

As matrizes mostram desempenho global elevado, mas com diferença entre a capacidade de reconhecer cada classe.

| Esquema | Amazônicos corretamente classificados | Não amazônicos corretamente classificados | Sensibilidade amazônica | Especificidade não amazônica | Acurácia balanceada da matriz |
|---|---:|---:|---:|---:|---:|
| Validação aleatória | 13/19 | 80/83 | 68,42% | 96,39% | 82,41% |
| LOSO | 14/19 | 79/83 | 73,68% | 95,18% | 84,43% |
| LOFO | 14/19 | 80/83 | 73,68% | 96,39% | 85,04% |

O Extra Trees reconheceu melhor os óleos não amazônicos do que os amazônicos. Na validação aleatória, por exemplo, foram classificados corretamente 80 dos 83 registros não amazônicos, mas apenas 13 dos 19 registros amazônicos. Isso evidencia que a acurácia global deve ser interpretada em conjunto com métricas por classe, sobretudo diante do desbalanceamento dos dados.

## Interpretação geral

Os resultados sugerem que:

1. **Os perfis de ácidos graxos contêm informação discriminante** para as categorias biogeográficas definidas no conjunto.
2. **A representação CLR esteve associada a melhores médias** das métricas nos três esquemas de validação.
3. **O desempenho depende do algoritmo e da métrica:** regressão logística, Random Forest, Extra Trees e kNN destacaram-se em diferentes aspectos.
4. **A classe amazônica permanece mais difícil de identificar**, apesar da elevada especificidade para a classe não amazônica.
5. **LOSO e LOFO oferecem avaliações mais exigentes de generalização taxonômica**, mas não substituem uma validação externa com amostras independentes.

## Limitações e pontos de atenção

- **Desbalanceamento entre classes:** há 19 observações amazônicas frente a 83 não amazônicas. Isso limita a quantidade de exemplos disponíveis para aprender a classe minoritária.
- **Cobertura de espécies:** os resultados dependem das espécies, famílias e matrizes incluídas na compilação.
- **Heterogeneidade das fontes:** estudos distintos podem utilizar condições analíticas, extração e reporte diferentes.
- **Valores não detectados:** a imputação de valores abaixo do limite de detecção pode influenciar as razões entre componentes e, consequentemente, a transformação CLR. Análises de sensibilidade a diferentes métodos de tratamento são recomendáveis.
- **Validação interna:** LOSO e LOFO testam a generalização entre grupos taxonômicos no conjunto disponível, mas não constituem validação externa com dados independentes.
- **Interpretação da origem:** a classe representa uma categoria biogeográfica atribuída à espécie, não a procedência geográfica de um lote comercial.
- **Incerteza estatística:** os resultados são apresentados principalmente de forma descritiva. Sem estimativas de incerteza e testes pareados apropriados, não se deve afirmar que as diferenças entre modelos ou representações são estatisticamente significativas.

## Conclusão

O estudo propõe uma estrutura quimiométrica para classificar óleos vegetais a partir de perfis de ácidos graxos, comparando dados brutos e dados transformados por CLR e avaliando diferentes classificadores em três esquemas de validação. Os resultados indicam que a CLR pode favorecer o desempenho médio dos modelos e que os perfis analisados contêm informação útil para discriminar as categorias biogeográficas investigadas.

O Extra Trees apresentou resultados competitivos nos três esquemas, mas sua análise por classe revelou maior capacidade de reconhecimento dos óleos não amazônicos do que dos amazônicos. Assim, os achados apoiam o potencial da abordagem para estudos de classificação, mas não demonstram, isoladamente, autenticação da origem geográfica de óleos comerciais. A ampliação da base, a padronização analítica e a validação com amostras independentes são passos necessários para avaliar aplicações futuras.


## Referência relacionada

Pedroza, W. O., Lima, E. S., Costa, D. S., Conrado, E. C. A., & Florindo, C. C. F. (2026). *Aprendizado de Máquina Aplicado à Análise Composicional e à Previsão de Propriedades Físico-Químicas de Óleos e Gorduras Vegetais*. **Revista Tópicos, 4**(40), 1–23. [https://doi.org/10.70773/revistatopicos/795956386](https://doi.org/10.70773/revistatopicos/795956386)
