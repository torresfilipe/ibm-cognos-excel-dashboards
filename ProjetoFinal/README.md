# 🚗 Projeto Final: Análise de Vendas e Serviços — SwiftAuto Traders

> 📌 **Projeto de Curso (IBM):** Projeto prático final desenvolvido como avaliação do curso oficial **Data Visualization and Dashboards with Excel and Cognos** da **IBM** (trilha *IBM Data Analyst*), baseado no estudo de caso guiado proposto pelo curso.
>
> ⬅️ [Voltar ao resumo do curso](../README.md)

## 📋 Cenário do Projeto
Neste projeto final, atuei como **Data Scientist** para a **SwiftAuto Traders**, uma grande rede de concessionárias de veículos. O objetivo principal foi analisar o histórico de vendas, lucros e métricas do departamento de serviços/pós-venda para fornecer relatórios e dashboards interativos ao gerente regional, suportando a tomada de decisão estratégica.

O projeto foi dividido em duas partes fundamentais:
1. **Visualização e Formatação no Microsoft Excel** (Análise via Tabelas Dinâmicas).
2. **Dashboard de Business Intelligence no IBM Cognos Analytics** (Painéis Executivos de Vendas e Serviços).

---

## 🛠️ Parte 1: Análise e Visualizações no Excel

A partir do conjunto de dados de vendas de veículos, criei visões analíticas com foco em formatação rigorosa e comunicação visual clara:

* **Task 1 — Quantidade Vendida por Concessionária (`Dealer ID`):**
  * Gráfico de barras ordenado para identificar rapidamente os concessionários de maior e menor volume de vendas.
* **Task 2 — Lucro por Data e Modelo (`Profit by Date and Model`):**
  * Gráfico de linhas temporal para acompanhar a evolução do lucro ao longo do tempo por modelo de veículo.
* **Task 3 — Lucro por Ano e Concessionária (`Profit by Year and Dealer ID`):**
  * Gráfico de colunas customizado com destaque visual na série de dados (preenchimento em **vermelho**).
* **Task 4 — Lucro dos Modelos Hudson por Concessionária (`Profit of Hudson Models by Dealer ID`):**
  * Gráfico de linhas focado em um modelo específico, com remoção de linhas de grade horizontais, legenda posicionada à direita e contorno da série em **verde**.

### 📊 Galeria de Visualizações no Excel

| Lucro por Data e Modelo (Task 2) | Lucro por Ano e Concessionária (Task 3) |
| :---: | :---: |
| ![Profit by Date and Model](./img/excel_profit_date_model.png) | ![Profit by Year and Dealer ID](./img/excel_profit_year_dealer.png) |

---

## 📈 Parte 2: Dashboards Interativos no IBM Cognos Analytics

Utilizando o módulo de dados disponibilizado, estruturei dois painéis estratégicos utilizando layouts responsivos e visões interativas.

### 🎯 1. Dashboard de Vendas (Aba `Sales`)
Layout configurado com 4 KPIs superiores para visão executiva rápida e uma visão detalhada na área principal:

* **Panel 1 (KPI):** Lucro Total (**Profit**), formatado em milhões com 1 casa decimal (\$78.4M).
* **Panel 2 (KPI):** Quantidade Total Vendida (**Quantity Sold** - 58.118 unidades).
* **Panel 3 (Visão Compacta):** Quantidade Vendida por Modelo (**Quantity Sold by Model**) em gráfico de barras.
* **Panel 4 (KPI):** Média de Veículos Vendidos (**Average Quantity Sold** - 19,373).
* **Panel 5 (Área Principal):** Gráfico de Colunas exibindo o **Lucro por Concessionária (`Profit by Dealer ID`)**, ordenado de forma crescente para destacar a performance relativa entre as lojas.

![Dashboard de Vendas - Cognos Analytics](./img/cognos_sales.png)

---

### 🛠️ 2. Dashboard de Serviços e Pós-Venda (Aba `Service`)
Layout em grade 2 × 2 focado no monitoramento de qualidade, satisfação do cliente e recalls:

* **Painel Superior Esquerdo:** Gráfico de Colunas com o total de recalls por modelo de veículo (**Number of recalls per model of car**).
* **Painel Superior Direito:** *Treemap* mapeando a percepção e o sentimento dos clientes (**Customer Sentiment**), categorizando avaliações positivas, neutras e negativas.
* **Painel Inferior Esquerdo:** Gráfico Combinado (Linhas e Colunas) comparando a quantidade de carros vendidos por mês e o lucro gerado (**Profit and Quantity Sold by Month**), revelando padrões de sazonalidade.
* **Painel Inferior Direito:** *Heatmap* analítico mostrando o volume de recalls por modelo e por sistema afetado (**# of Recalls by Affected System and Model**), facilitando a identificação imediata de gargalos técnicos e componentes críticos.

![Dashboard de Serviços - Cognos Analytics](./img/cognos_service.png)

---

## 🔍 Principais Insights Extraídos

1. **Desempenho Financeiro:** A rede alcançou um lucro expressivo de **\$78,4M**, com variabilidade considerável entre concessionárias (loja `1288` liderando o ranking de lucros).
2. **Sazonalidade:** As vendas e os lucros apresentam picos entre **Março e Junho**, com uma queda temporária (mas expressiva) nos meses de Agosto/Setembro.
3. **Qualidade e Satisfação:** A maioria das avaliações de clientes é **positiva**, mas o *Heatmap* de recalls aponta atenção necessária em sistemas específicos de modelos como o *Beaufort*.

---

## ✅ Critérios de Sucesso (IBM Grading Checklist)

* [x] **Gráficos Corretos:** Seleção adequada de gráficos para cada tipo de dado (Colunas, Barras, Linhas, Treemap, Heatmap).
* [x] **Padronização de Títulos:** Todos os gráficos e abas nomeados exatamente conforme as diretrizes do projeto.
* [x] **Formatação e Estilização:** Aplicação das cores solicitadas no Excel (vermelho/verde), remoção de linhas de grade e ajuste de legendas.
* [x] **KPIs Formatados:** Lucro formatado em milhões e com casas decimais apropriadas.
* [x] **Entregas Documentadas:** Visualizações do Excel e dashboards no IBM Cognos Analytics validados e documentados no repositório.
