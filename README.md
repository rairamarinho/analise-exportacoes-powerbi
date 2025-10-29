# 📊 Análise de Exportações do Brasil - Power BI & Google Colab

Este projeto tem como objetivo analisar e visualizar os dados de exportações do Brasil utilizando **Power BI** para criação do dashboard e **Google Colab (Python/Pandas)** para o tratamento e exploração inicial dos dados.

---

## 🔗 Notebook do Google Colab
Você pode acessar o notebook completo pelo link abaixo:

👉 [Abrir no Google Colab](https://colab.research.google.com/drive/17vkIkEiB7BG3p2oUwhqxFI6-6hMC9ZGU?usp=sharing)

---

## 🧱 Modelo de Dados

O modelo de dados foi estruturado seguindo o conceito de **modelo estrela**, com a tabela fato central (`FATO_EXPORTACAO`) e três dimensões relacionadas:

- **DIM_PRODUTO** → informações sobre o produto (categoria, nome, código)  
- **DIM_UF** → informações sobre os estados exportadores  
- **DIM_CALENDARIO** → calendário completo para análise temporal  

![Modelo de Dados](modelo_dados.png)

---

## 📈 Dashboard - Comparativo de Exportações por Ano

O dashboard foi desenvolvido no Power BI para analisar a evolução das exportações brasileiras, permitindo comparações entre os anos de 2024 e 2025.

Principais indicadores:
- 💰 **Valor USD Total Exportado**  
- ⚖️ **Peso Total Exportado (kg)**  
- 📉 **Preço Médio por KG**  
- 🌎 **Top 10 Estados Exportadores**  
- 🏭 **Top 5 Produtos Exportados**  
- 📅 **Evolução Mensal do Valor Exportado**

![Dashboard](dashboard_exportacoes.png)

---

## 🛠️ Ferramentas Utilizadas
- **Power BI** → Criação do dashboard e modelo de dados  
- **Google Colab (Python/Pandas)** → Limpeza e análise inicial dos dados  
- **Dataset:** [ComexStat - Ministério da Economia](https://balanca.economia.gov.br/balanca/)

---

## 📌 Sobre o Projeto
Este projeto foi desenvolvido com o intuito de demonstrar habilidades em **engenharia e visualização de dados**, unindo tratamento de dados em Python e criação de relatórios interativos em Power BI.

---
✉️ *Desenvolvido por [Raíra Marinho](https://github.com/rairamarinho)*
