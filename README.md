# Apêndice — Resultados quimiométricos do modelo de classificação de óleos

## Tabela S1. Desempenho geral de classificação sob a representação bruta (original)

| Representação | Modelo | Esquema | Bal. Accuracy | MCC | AUC-ROC | AUC-PR | F1-Macro | Kappa |
|---|---|---|---:|---:|---:|---:|---:|---:|
| bruto | Extra Trees | Random (Repeated CV) | 0.8190 | 0.6036 | 0.9140 | 0.7228 | 0.7996 | 0.6000 |
| bruto | Random Forest | Random (Repeated CV) | 0.8188 | 0.6864 | 0.9404 | 0.7889 | 0.8404 | 0.6815 |
| bruto | Gradient Boosting | Random (Repeated CV) | 0.7900 | 0.6379 | 0.8781 | 0.7287 | 0.8140 | 0.6293 |
| bruto | LogReg | Random (Repeated CV) | 0.7856 | 0.5150 | 0.8635 | 0.6581 | 0.7510 | 0.5055 |
| bruto | LDA | Random (Repeated CV) | 0.7792 | 0.5847 | 0.8779 | 0.6782 | 0.7910 | 0.5825 |
| bruto | MLP (comparador) | Random (Repeated CV) | 0.7399 | 0.5137 | 0.8219 | 0.5953 | 0.7547 | 0.5103 |
| bruto | kNN | Random (Repeated CV) | 0.6759 | 0.4318 | 0.7483 | 0.4595 | 0.7032 | 0.4129 |
| bruto | SVM RBF | Random (Repeated CV) | 0.6634 | 0.3858 | 0.8399 | 0.6073 | 0.6822 | 0.3712 |
| bruto | SVM linear | Random (Repeated CV) | 0.5908 | 0.2942 | 0.8011 | 0.5349 | 0.6081 | 0.2435 |
| bruto | Dummy (maioria) | Random (Repeated CV) | 0.5000 | 0.0000 | 0.4715 | 0.1768 | 0.4486 | 0.0000 |
| bruto | Extra Trees | LOSO | 0.8383 | 0.6766 | 0.9410 | 0.7382 | 0.8383 | 0.6766 |
| bruto | Gradient Boosting | LOSO | 0.8361 | 0.7605 | 0.9036 | 0.7819 | 0.8735 | 0.7481 |
| bruto | Random Forest | LOSO | 0.8037 | 0.6873 | 0.9417 | 0.7741 | 0.8373 | 0.6761 |
| bruto | LDA | LOSO | 0.7594 | 0.5553 | 0.8605 | 0.6445 | 0.7758 | 0.5523 |
| bruto | LogReg | LOSO | 0.7578 | 0.4549 | 0.8434 | 0.5512 | 0.7193 | 0.4435 |
| bruto | SVM RBF | LOSO | 0.7188 | 0.5287 | 0.8307 | 0.5874 | 0.7528 | 0.5100 |
| bruto | MLP (comparador) | LOSO | 0.6925 | 0.4831 | 0.8675 | 0.6104 | 0.7264 | 0.4595 |
| bruto | kNN | LOSO | 0.6804 | 0.4212 | 0.7819 | 0.4663 | 0.7035 | 0.4108 |
| bruto | SVM linear | LOSO | 0.5992 | 0.3579 | 0.8523 | 0.5700 | 0.6222 | 0.2772 |
| bruto | Dummy (maioria) | LOSO | 0.5000 | 0.0000 | 0.0000 | 0.1515 | 0.4486 | 0.0000 |
| bruto | Random Forest | LOFO | 0.8240 | 0.6938 | 0.9423 | 0.8316 | 0.8448 | 0.6901 |
| bruto | Gradient Boosting | LOFO | 0.7917 | 0.6245 | 0.9287 | 0.7664 | 0.8103 | 0.6212 |
| bruto | LogReg | LOFO | 0.7781 | 0.4800 | 0.8507 | 0.5967 | 0.7276 | 0.4623 |
| bruto | Extra Trees | LOFO | 0.7533 | 0.5293 | 0.8706 | 0.6779 | 0.7639 | 0.5281 |
| bruto | MLP (comparador) | LOFO | 0.7391 | 0.5409 | 0.8431 | 0.6066 | 0.7650 | 0.5321 |
| bruto | LDA | LOFO | 0.7330 | 0.5123 | 0.8329 | 0.5983 | 0.7529 | 0.5072 |
| bruto | SVM linear | LOFO | 0.6722 | 0.4726 | 0.7372 | 0.4850 | 0.7102 | 0.4320 |
| bruto | kNN | LOFO | 0.6195 | 0.3681 | 0.7070 | 0.4204 | 0.6474 | 0.3160 |
| bruto | SVM RBF | LOFO | 0.5346 | 0.1246 | 0.7920 | 0.4620 | 0.5278 | 0.0965 |
| bruto | Dummy (maioria) | LOFO | 0.5000 | 0.0000 | 0.0523 | 0.1251 | 0.4486 | 0.0000 |

## Tabela S2. Desempenho geral de classificação sob a representação composicional CLR

| Representação | Modelo | Esquema | Bal. Accuracy | MCC | AUC-ROC | AUC-PR | F1-Macro | Kappa |
|---|---|---|---:|---:|---:|---:|---:|---:|
| CLR | LogReg | Random (Repeated CV) | 0.8420 | 0.6521 | 0.9192 | 0.7891 | 0.8247 | 0.6498 |
| CLR | MLP (comparador) | Random (Repeated CV) | 0.8410 | 0.7242 | 0.9484 | 0.8193 | 0.8602 | 0.7207 |
| CLR | Extra Trees | Random (Repeated CV) | 0.8350 | 0.6939 | 0.9504 | 0.8439 | 0.8462 | 0.6926 |
| CLR | Random Forest | Random (Repeated CV) | 0.8240 | 0.6943 | 0.9342 | 0.8506 | 0.8449 | 0.6903 |
| CLR | LDA | Random (Repeated CV) | 0.8200 | 0.6928 | 0.9365 | 0.7466 | 0.8435 | 0.6876 |
| CLR | kNN | Random (Repeated CV) | 0.8168 | 0.6614 | 0.8559 | 0.6226 | 0.8286 | 0.6578 |
| CLR | SVM RBF | Random (Repeated CV) | 0.8013 | 0.6782 | 0.9313 | 0.8049 | 0.8314 | 0.6645 |
| CLR | Gradient Boosting | Random (Repeated CV) | 0.7881 | 0.6078 | 0.8920 | 0.7499 | 0.8024 | 0.6053 |
| CLR | SVM linear | Random (Repeated CV) | 0.7540 | 0.6006 | 0.8946 | 0.7029 | 0.7893 | 0.5821 |
| CLR | Dummy (maioria) | Random (Repeated CV) | 0.5000 | 0.0000 | 0.4715 | 0.1768 | 0.4486 | 0.0000 |
| CLR | LogReg | LOSO | 0.8586 | 0.6905 | 0.9613 | 0.8546 | 0.8445 | 0.6892 |
| CLR | Extra Trees | LOSO | 0.8443 | 0.7033 | 0.9347 | 0.8386 | 0.8514 | 0.7029 |
| CLR | LDA | LOSO | 0.8240 | 0.6938 | 0.9353 | 0.7278 | 0.8448 | 0.6901 |
| CLR | Random Forest | LOSO | 0.8240 | 0.6938 | 0.9382 | 0.8666 | 0.8448 | 0.6901 |
| CLR | MLP (comparador) | LOSO | 0.8240 | 0.6938 | 0.9360 | 0.7891 | 0.8448 | 0.6901 |
| CLR | SVM RBF | LOSO | 0.8180 | 0.6644 | 0.9223 | 0.7191 | 0.8313 | 0.6629 |
| CLR | kNN | LOSO | 0.8180 | 0.6644 | 0.8662 | 0.6637 | 0.8313 | 0.6629 |
| CLR | Gradient Boosting | LOSO | 0.7736 | 0.5472 | 0.9004 | 0.6887 | 0.7736 | 0.5472 |
| CLR | SVM linear | LOSO | 0.7188 | 0.5287 | 0.8808 | 0.6661 | 0.7528 | 0.5100 |
| CLR | Dummy (maioria) | LOSO | 0.5000 | 0.0000 | 0.0000 | 0.1515 | 0.4486 | 0.0000 |
| CLR | kNN | LOFO | 0.8646 | 0.7151 | 0.8662 | 0.6518 | 0.8573 | 0.7147 |
| CLR | LogReg | LOFO | 0.8586 | 0.6905 | 0.9575 | 0.8266 | 0.8445 | 0.6892 |
| CLR | Extra Trees | LOFO | 0.8503 | 0.7320 | 0.9486 | 0.8558 | 0.8651 | 0.7303 |
| CLR | LDA | LOFO | 0.8240 | 0.6938 | 0.8694 | 0.6674 | 0.8448 | 0.6901 |
| CLR | Random Forest | LOFO | 0.8240 | 0.6938 | 0.9379 | 0.8807 | 0.8448 | 0.6901 |
| CLR | MLP (comparador) | LOFO | 0.8120 | 0.6372 | 0.9321 | 0.7243 | 0.8184 | 0.6369 |
| CLR | SVM RBF | LOFO | 0.7917 | 0.6245 | 0.9353 | 0.7953 | 0.8103 | 0.6212 |
| CLR | Gradient Boosting | LOFO | 0.7796 | 0.5712 | 0.7571 | 0.6545 | 0.7854 | 0.5709 |
| CLR | SVM linear | LOFO | 0.7654 | 0.5835 | 0.8878 | 0.6977 | 0.7882 | 0.5776 |
| CLR | Dummy (maioria) | LOFO | 0.5000 | 0.0000 | 0.0523 | 0.1251 | 0.4486 | 0.0000 |

## Abreviações

- **Bal. Accuracy:** acurácia balanceada.
- **MCC:** coeficiente de correlação de Matthews.
- **AUC-ROC:** área sob a curva ROC.
- **AUC-PR:** área sob a curva precisão–revocação.
- **F1-Macro:** média macro da medida F1.
- **Random (Repeated CV):** validação cruzada aleatória repetida.
- **LOSO:** *Leave-One-Species-Out*.
- **LOFO:** *Leave-One-Family-Out*.
- **CLR:** transformação *centered log-ratio*.
