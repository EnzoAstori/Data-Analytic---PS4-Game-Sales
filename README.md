# 📊 Relatório de Business Intelligence – Análise de Vendas de Jogos para console PS (Power BI)

## 🎯 Objetivo do Projeto
Desenvolver um dashboard interativo em Power BI para análise do desempenho de vendas de jogos eletrônicos, com foco em **comparação regional**, **ranking dinâmico (Top 10)** e **exploração hierárquica dos dados** por meio de drill up e drill down.

O projeto tem como objetivo transformar dados brutos em **insights estratégicos**, simulando um cenário real de análise de mercado.

---

## 🗂️ Base de Dados
A base de dados contempla vendas de jogos da plataforma **PlayStation**, contendo:

- Game (Nome do Jogo)
- Year (Ano de lançamento)
- Gender (Gênero)
- Publisher (empresa)
- Vendas regionais:
  - América do Norte
  - Europa
  - Japão
  - Resto do Mundo
- Vendas globais

### 🔧 Tratamento de Dados
O tratamento foi realizado no **Power Query**, incluindo:
- Padronização de nomes
- Ajuste de tipos de dados
- Remoção de inconsistências
- Preparação para modelagem analítica

---

## 🧱 Modelagem
O modelo segue boas práticas de BI:
- Tabela fato central (`PS4_GamesSales`)
- Medidas criadas exclusivamente em DAX
- Evita duplicação de dados
- Uso de contexto de filtro para análises dinâmicas

---

## 📈 Análises Desenvolvidas

### 🌍 Análise Regional de Vendas
As vendas foram analisadas separadamente por região, evidenciando diferenças claras de comportamento de consumo entre mercados ocidentais e orientais.

---

### 🏆 Ranking Dinâmico – Top 10 Jogos por Região
Foi implementado um **gráfico de barras agrupadas com drill up / drill down**, permitindo:
- Visualização inicial por região
- Navegação para o **Top 10 jogos mais vendidos** da região selecionada
- Retorno ao nível superior sem perda de contexto

Essa abordagem evita redundância visual e melhora a experiência do usuário.

---

### 🎮 Análise por Gênero
A análise revelou que:
- O gênero **Action** lidera globalmente
- **Sports** e **Shooter** apresentam alta participação
- O mercado japonês possui forte preferência por gêneros específicos

---

### 🏢 Participação das Empresas
A análise por publisher evidenciou:
- Alta concentração de vendas em grandes empresas
- Forte dependência de franquias consolidadas
- Diferença entre empresas com muitos lançamentos e empresas com poucos títulos de alto impacto

---

## 🧠 Medidas DAX Utilizadas

### 🔹 Medida de Vendas por Região (Dinâmica)
Responsável por calcular as vendas conforme a região analisada no contexto do visual.

```DAX
Vendas por Região =
SWITCH(
    SELECTEDVALUE(Dim_Regiao[Regiao]),
    "EUA", SUM(PS4_GamesSales[North America]),
    "Europa", SUM(PS4_GamesSales[Europe]),
    "Japão", SUM(PS4_GamesSales[Japan]),
    "Resto do Mundo", SUM(PS4_GamesSales[Rest of World]),
    BLANK()
)
