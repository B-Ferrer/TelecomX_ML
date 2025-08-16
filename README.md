# 📡 **Predição de Churn – Telecom X**  
*Comparação de Modelos de Machine Learning para Retenção de Clientes*

Este projeto é a continuação de um trabalho anterior de ETL e análise de churn da empresa fictícia Telecom X. O objetivo foi desenvolver e comparar modelos de machine learning para prever clientes com alto risco de cancelamento, apoiando estratégias de retenção.  
> O modelo de Regressão Logística com threshold ajustado identificou clientes de alto risco, permitindo propor estratégias direcionadas de retenção.

---

## 📊 **Pré-processamento e Análise Exploratória**

- **Remoção de colunas irrelevantes**: `CustomerID` (evitar ruído).  
- **Correlação**:
  - Mais tempo de contrato → menor churn.  
  - Maior gasto mensal → maior churn.  
  - Multicolinearidade detectada entre `account_Charges.Total` e `tenure`.  
- **Desbalanceamento da variável alvo**: 73,5% ativos vs. 26,5% churn.  
- **Tratamento aplicado**:
  - `Label Encoding` na variável alvo.  
  - `One-Hot Encoding` nas variáveis categóricas.  

---

## ⚙️ **Modelagem**

- **Modelo Base (Dummy Classifier):** alta acurácia (73%), mas *recall* zero — não detecta churns reais.

### Árvore de Decisão
- **Dados originais**: Accuracy ~75%, Recall 59%, F1-score 0,56, ROC-AUC 0,70.  
  - Melhora sobre o baseline, mas ainda perde 41% dos churns.  
  - **Validação Cruzada:** `StratifiedKFold` mostrou métricas mais estáveis que `KFold`.  
- **Dados balanceados (SMOTE):** Recall 58%, ROC-AUC 0,74; menor viés para a classe majoritária.

### Regressão Logística
- Com SMOTE e padronização: Recall 76%, ROC-AUC 0,828; bom para estratégias que priorizam *recall*.  
- Ajustando threshold para 0.40: Recall 81%, ROC-AUC 0,828, mas precisão cai para 46%.

### Random Forest
- Accuracy 78%, Precision 57,9%, Recall 62,6%, ROC-AUC 0,823; equilíbrio entre precisão e recall.

### XGBoost
- Accuracy 79,6%, Precision 63,1%, Recall 55,3%, ROC-AUC 0,820; maior acurácia e precisão, mas recall menor.

---

## 📌 **Conclusões e Trade-offs**

- **Recall alto:** melhor para reter clientes, mas gera mais falsos positivos.  
- **Precisão alta:** reduz falsos positivos, mas perde churns reais.  
- **Escolha do modelo:** depende da estratégia de negócio (*retenção* vs. eficiência de recursos).  
- **Melhor equilíbrio geral:** Random Forest.  
- **Maior recall:** Regressão Logística com threshold ajustado.  
- **Maior precisão:** XGBoost.

---

## 📈 **Comparativo de Métricas**

| Modelo               | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|----------------------|----------|-----------|--------|----------|---------|
| Árvore de Decisão    | 0.732    | 0.495     | 0.583  | 0.536    | 0.742   |
| Regressão Logística  | 0.738    | 0.504     | 0.762  | 0.607    | 0.828   |
| Random Forest        | 0.780    | 0.579     | 0.626  | 0.602    | 0.823   |
| XGBoost              | 0.796    | 0.631     | 0.553  | 0.590    | 0.820   |

![Comparativo de Métricas](images/comparativo_metricas.png)

---

## **Insights do Modelo de Churn**

A Regressão Logística apresentou o melhor desempenho para identificar clientes de alto risco de churn. As **variáveis mais importantes** foram:

| Variável | Coeficiente | Efeito no Churn | Estratégia de Retenção |
|----------|------------|----------------|----------------------|
| `remainder__customer_tenure` | -0.693 | Diminui churn | Focar em fidelização desde o início, programas de recompensas ou bônus de tempo de contrato |
| `onehotencoder__account_Contract_Month-to-month` | 0.296 | Aumenta churn | Incentivar contratos anuais com descontos ou benefícios adicionais |
| `onehotencoder__internet_InternetService_No` | -0.296 | Diminui churn | N/A (não é foco de retenção, mas cuidado com upsell) |
| `onehotencoder__internet_OnlineSecurity_Yes` | -0.276 | Diminui churn | Oferecer pacotes de segurança online e comunicar benefícios |
| `onehotencoder__account_Contract_Two year` | -0.271 | Diminui churn | Promover planos de 2 anos com incentivos exclusivos |
| `onehotencoder__internet_InternetService_Fiber optic` | 0.260 | Aumenta churn | Monitorar satisfação, oferecer upgrades ou suporte prioritário |
| `remainder__account_Charges.Monthly` | 0.209 | Aumenta churn | Oferecer planos personalizados ou descontos progressivos |
| `onehotencoder__account_PaymentMethod_Electronic check` | 0.197 | Aumenta churn | Incentivar métodos automáticos (cartão, débito) com benefícios |
| `onehotencoder__phone_MultipleLines_Yes` | 0.161 | Aumenta churn | Oferecer pacotes combinados ou planos familiares com desconto |
| `onehotencoder__account_PaymentMethod_Bank transfer` | -0.161 | Diminui churn | Incentivar métodos de pagamento automáticos e estáveis |

**Resumo dos insights:**  
- Clientes com **contratos curtos** e **mensalidades altas** apresentam maior risco de churn.  
- **Serviços adicionais** (como Online Security) ajudam a reduzir churn.  
- Incentivar **formas de pagamento automáticas** e **contratos mais longos** são estratégias eficientes para retenção.

> Esses insights podem orientar ações de fidelização e otimização de planos, aumentando a retenção de clientes.
