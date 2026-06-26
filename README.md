# 📊 Dashboard de Não Conformidades — CSI Filtros e Nãotecidos

Projeto de Business Intelligence desenvolvido como projeto final do **Programa Business Intelligence Analyst da Escola DNC (2026)**.

O objetivo é transformar os registros de não conformidades (NCs) do departamento de qualidade da CSI Filtros e Nãotecidos em um painel visual e interativo, capaz de apoiar a tomada de decisões corretivas e o monitoramento contínuo da qualidade.

---

## 🏢 Sobre a empresa

A **CSI Filtros e Nãotecidos** é uma empresa líder no setor de filtragem industrial, com mais de 40 anos de experiência e certificação ISO 9001:2015. Atua nos setores químico, farmacêutico, alimentício, automotivo e metalúrgico, oferecendo filtros de ar, de líquidos, elementos filtrantes e soluções personalizadas.

---

## 🎯 Objetivo do projeto

Desenvolver um dashboard para acompanhar o índice de reclamações no departamento de qualidade, fornecendo:

- Visão consolidada do volume e natureza das NCs registradas
- Monitoramento de tendências por período, origem e produto
- Identificação de áreas críticas com base em dados reais
- Apoio a medidas corretivas e evidência do sistema de qualidade ISO 9001

---

## 📁 Estrutura do repositório

```
dashboard-nc-csi/
│
├── POWER_BI_COMPLETO_PROJETO_DNC_2026__ajustado_.pbix   # Dashboard principal (Power BI)
├── Dashboard_NC_CSI_Filtros_3.html                       # Dashboard complementar (HTML)
│
├── docs/
│   ├── Documentacao_do_projeto.docx    # Documentação completa do projeto
│   └── Apresentacao_dashboard.pptx     # Apresentação em PowerPoint (10 slides)
│
└── README.md
```

> **Nota:** O arquivo `.pbix` é o entregável principal do projeto. O dashboard em HTML é um recurso complementar que pode ser visualizado em qualquer navegador, sem necessidade de instalação de softwares.

---

## 📌 Fonte de dados

Os dados utilizados provêm da planilha interna **F038 rev. 01 — Controle de Não Conformidades / Ação Corretiva**, contendo **39 registros** cobrindo o período de **janeiro de 2021 a março de 2024**.

Cada registro inclui: número sequencial, data da reclamação, origem (cliente, fornecedor ou interno), nome do reclamante, procedência, produto, descrição da não conformidade, quantidade afetada, status, custo em reais e data de conclusão.

---

## 📈 Principais indicadores (KPIs)

| Indicador | Valor |
|-----------|-------|
| Total de NCs registradas | **39** |
| Custo total das NCs | **R$ 46.723,00** |
| Peças não conformes | **3.316 unidades** |
| Tempo médio de resolução | **30 dias** |
| Reclamações procedentes | **100%** |

---

## 🔍 Principais insights

- **Fornecedores são o maior risco financeiro:** com apenas 33% dos registros, concentram 65% do custo total (R$ 30.464). A qualificação e auditoria de fornecedores é a ação de maior retorno potencial.

- **Lateral Rígida 35mm é o produto mais crítico:** 8 ocorrências do mesmo problema (espessura de borda fora do especificado) indicam falha sistêmica, não pontual.

- **Volume anual estável em 12 NCs:** os anos completos (2021, 2022, 2023) apresentaram exatamente 12 registros cada, sem tendência de queda — reforçando a necessidade de monitoramento contínuo.

- **2022 foi o pico de custo:** R$ 19.010 no ano, com custo médio por NC de R$ 1.584, impulsionado por NCs de fornecedor com alto valor unitário.

---

## 🛠️ Ferramentas utilizadas

| Ferramenta | Uso |
|------------|-----|
| Microsoft Power BI Desktop | Dashboard principal |
| Power Query | Tratamento e modelagem dos dados |
| Python (pandas) | Exploração e análise inicial dos dados |
| HTML / CSS / JavaScript (Chart.js) | Dashboard complementar interativo |
| PowerPoint | Apresentação do projeto |

---

## 🚀 Como visualizar

### Dashboard principal (Power BI)
1. Instale o [Power BI Desktop](https://powerbi.microsoft.com/pt-br/desktop/) (gratuito)
2. Abra o arquivo `POWER_BI_COMPLETO_PROJETO_DNC_2026__ajustado_.pbix`
3. Utilize os filtros de origem e ano para explorar os dados

### Dashboard complementar (HTML)
1. Baixe o arquivo `Dashboard_NC_CSI_Filtros_3.html`
2. Abra em qualquer navegador (Chrome, Firefox, Edge)
3. Nenhuma instalação necessária

---

## 👤 Autor

**Arthur Davino Rizzo**  
Estudante de Ciência de Dados — FATEC Baixada Santista  
AI Intern — FlyRank AI  

[![LinkedIn](https://img.shields.io/badge/LinkedIn-arthur--davino--rizzo-blue?logo=linkedin)](https://linkedin.com/in/arthur-davino-rizzo)
[![GitHub](https://img.shields.io/badge/GitHub-davinodv-black?logo=github)](https://github.com/davinodv)

---

## 📄 Licença

Este projeto foi desenvolvido para fins educacionais como parte do Programa Business Intelligence Analyst da Escola DNC. Os dados utilizados são de propriedade da CSI Filtros e Nãotecidos e foram fornecidos exclusivamente para fins deste projeto.
