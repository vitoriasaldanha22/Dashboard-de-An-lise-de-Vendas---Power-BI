# Dashboard de Análise de Vendas - Power BI 📊

<img width="1326" height="761" alt="image" src="https://github.com/user-attachments/assets/36fd68ce-6756-468a-95b1-e4c774fbc922" />

> *Visualização do painel interativo finalizado.*

## 📋 Sobre o Projeto
Este projeto consiste em um dashboard de vendas desenvolvido do zero utilizando **Microsoft Power BI**. O objetivo foi transformar uma base de dados bruta em relatórios interativos que permitem a análise de faturamento e volume de vendas por diferentes dimensões (tempo, localidade e marca).

O projeto abrange desde a conexão com os dados até a modelagem e construção visual, focado em responder perguntas estratégicas de negócio.

## 🎯 Perguntas de Negócio Respondidas
O painel foi projetado para fornecer respostas rápidas às seguintes questões:
* **Qual foi o faturamento total** no período analisado?
* **Qual é o produto mais vendido** da empresa?
* **Como está a tendência de vendas** (Faturamento vs. Quantidade) ao longo dos meses e anos?
* **Quais marcas** possuem o maior volume de vendas?
* **Qual a representatividade de faturamento** por continente?

## ⚙️ Processo Técnico (ETL e Tratamento de Dados)
Antes da visualização, os dados brutos (arquivo Excel) passaram por um rigoroso processo de tratamento utilizando o **Power Query** para garantir a qualidade da informação:

* **Limpeza de Dados:** Remoção de colunas vazias e linhas em branco que poderiam distorcer as análises.
* **Padronização de Textos:** Uso da ferramenta "Coluna de Exemplos" para ajustar nomes de clientes do formato "Sobrenome, Nome" para "Nome Sobrenome".
* **Divisão de Colunas (Split):** Separação da coluna "Localidade" em duas novas colunas: "País" e "Continente", utilizando delimitadores personalizados.
* **Criação de Colunas Calculadas:** Geração da coluna "Faturamento" ainda na etapa de Power Query, multiplicando o `Preço Unitário` pela `Qtd. Vendida`.
* **Tipagem de Dados:** Verificação e ajuste dos tipos de dados (texto, número decimal, data) para cada coluna.

## 📊 Visualizações e Funcionalidades
O relatório é 100% interativo, permitindo que filtros aplicados em um gráfico afetem todos os outros. Os principais visuais utilizados foram:
* **Cartões (KPIs):** Para destaque de valores únicos e críticos (Faturamento Total e Produto Principal).
* **Gráfico de Colunas Empilhadas e Linha:** Para análise temporal, combinando Faturamento (colunas) e Quantidade Vendida (linha) no mesmo visual, com drill-down para nível mensal.
* **Gráfico de Barras:** Para ranking de quantidade vendida por marca.
* **Mapa:** Para visualização geoespacial do faturamento por continente.

## 🛠 Tecnologias Utilizadas
* **Microsoft Power BI Desktop**
* **Power Query** (para ETL)
* **Microsoft Excel** (fonte de dados)

## 📂 Como visualizar este projeto

Para interagir com o dashboard:
1. Baixe o arquivo `.pbix` deste repositório.
2. Abra-o com o Microsoft Power BI Desktop.

---
*Desenvolvido por Vitoria Saldanha - linkedin.com/in/vitoria-saldanha-749056212*
