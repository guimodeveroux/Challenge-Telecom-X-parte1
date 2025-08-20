# Challenge-Telecom-X-parte1

Relatório de Análise de Evasão de Clientes (Churn)

Introdução

Este relatório apresenta uma análise exploratória dos dados de clientes da TelecomX com o objetivo de entender o problema de evasão de clientes (Churn). A evasão de clientes é um desafio significativo para as empresas de telecomunicações, impactando diretamente a receita e a lucratividade. Compreender os fatores que levam os clientes a cancelar seus serviços é crucial para desenvolver estratégias de retenção eficazes.

Limpeza e Tratamento de Dados

Os dados foram carregados a partir de um arquivo JSON. O processo de limpeza e tratamento envolveu a normalização de campos aninhados (customer, internet, phone, account) em colunas separadas no DataFrame principal. As colunas categóricas relevantes foram mapeadas para valores numéricos para facilitar a análise e a construção de modelos futuros. Valores ausentes ou inconsistentes foram tratados quando necessário, como a substituição de strings vazias por NaN e a conversão de colunas numéricas para o tipo correto.

Análise Exploratória de Dados

Foi feita uma análise exploratória para identificar padrões e relacionamentos nos dados. Isso incluiu:

Análise Descritiva: Foram calculadas as estatísticas descritivas (média, mediana, desvio padrão) para as colunas numéricas (tenure, Charges.Monthly, Charges.Total) para entender a distribuição dos dados.

Visualização de Distribuições: Foram utilizados histogramas para visualizar a distribuição das colunas numéricas e gráficos de barras para as colunas categóricas, observando a frequência de cada categoria.

Análise de Correlação: Foi calculada a matriz de correlação entre as colunas numéricas e a variável alvo Churn para identificar possíveis relacionamentos lineares. Um mapa de calor foi utilizado para visualizar essas correlações.


Conclusões e Insights Com base na análise exploratória, alguns insights importantes foram observados:

Clientes com maior tempo de contrato (tenure) tendem a ter menor probabilidade de Churn, conforme indicado pela correlação negativa.

Clientes com Charges.Monthly mais altos parecem ter uma correlação positiva com Churn, embora a correlação seja moderada.

A coluna Charges.Total também apresenta uma correlação negativa com Churn, semelhante a tenure.

Algumas categorias em variáveis como InternetService, Contract, e PaymentMethod mostram distribuições de frequência que podem estar relacionadas ao Churn.

Recomendações

Com base nesta análise inicial, as seguintes recomendações podem ser consideradas para reduzir a evasão de clientes:

Foco na retenção de clientes de curto prazo: Clientes com menor tenure são mais propensos a churn, portanto, programas de fidelidade ou ofertas especiais podem ser direcionados a este grupo.

Analisar planos com Charges.Monthly altos: Investigar se há insatisfação associada a planos de alto custo mensal e considerar opções para otimizar esses planos ou oferecer benefícios adicionais.

Avaliar a experiência do cliente com base no PaymentMethod: Analisar se há problemas ou atritos associados a métodos de pagamento específicos que possam estar contribuindo para o churn.

Aprofundar a análise das variáveis categóricas: Explorar a relação de cada categoria dentro das variáveis categóricas com a taxa de churn para identificar quais serviços ou opções estão mais associados à evasão.
