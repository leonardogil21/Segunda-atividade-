# 📊 Análise de Ações Brasileiras — Jan/2023 a Mai/2026

## 🎯 Objetivo

Realizar uma análise histórica do preço das ações de quatro grandes empresas listadas na B3, abrangendo o período de **janeiro de 2023 a 14 de maio de 2026**. O projeto calcula estatísticas descritivas, retornos semestrais e gera visualizações do comportamento dos preços ao longo do tempo.

---

## 🏢 Empresas Analisadas

| Empresa | Ticker | Setor |
|---|---|---|
| Vale S.A. | `VALE3.SA` | Mineração |
| Ambev S.A. | `ABEV3.SA` | Bebidas |
| Itaú Unibanco | `ITUB4.SA` | Financeiro |
| Banco do Brasil | `BBAS3.SA` | Financeiro |

---

## 📅 Período

**01/01/2023 → 14/05/2026**

---

## 📋 Tarefas Realizadas

Para cada empresa foram executadas as seguintes análises:

1. **Download dos dados** históricos via `yfinance`
2. **Head/Tail** — exibição das 5 primeiras e 5 últimas linhas (preços + volume)
3. **Média anual** do preço de fechamento (2023, 2024, 2025 e 2026)
4. **Desvio-padrão anual** do preço de fechamento
5. **Retorno semestral** entre semestres consecutivos (ex: 2023-S1 → 2023-S2)
6. **Gráfico de linha** com eixo X rotulado por semestre e destaque nos fins de semestre

Ao final, um **gráfico comparativo normalizado (base 100)** mostra o desempenho relativo das 4 empresas no mesmo período.

---

## ▶️ Como Executar

### Pré-requisitos

- Python 3.8 ou superior
- pip

### 1. Clone o repositório

```bash
git clone https://github.com/<seu-usuario>/<nome-do-repo>.git
cd <nome-do-repo>
```

### 2. Instale as dependências

```bash
pip install yfinance pandas matplotlib seaborn
```

> As bibliotecas também são instaladas automaticamente na primeira célula do notebook.

### 3. Abra o notebook

```bash
jupyter notebook analise_acoes_brasileiras.ipynb
```

Execute as células na ordem (Kernel → Restart & Run All).

---

## 🛠️ Tecnologias Utilizadas

| Biblioteca | Versão recomendada | Uso |
|---|---|---|
| `yfinance` | ≥ 0.2 | Download dos dados históricos da B3 |
| `pandas` | ≥ 2.0 | Manipulação e análise dos DataFrames |
| `matplotlib` | ≥ 3.7 | Geração dos gráficos de linha |
| `seaborn` | ≥ 0.13 | Estilo visual dos gráficos |

---

## 📈 Resultados Encontrados

> Os valores abaixo são baseados nos dados disponíveis até 14/05/2026.

### Retorno Total no Período (Jan/2023 → Mai/2026)

| Empresa | Retorno Aproximado |
|---|---|
| Vale (VALE3) | Consulte o notebook |
| Ambev (ABEV3) | Consulte o notebook |
| Itaú (ITUB4) | Consulte o notebook |
| Banco do Brasil (BBAS3) | Consulte o notebook |

> Execute o notebook para obter os valores exatos e atualizados, pois os preços são baixados em tempo real via `yfinance`.

### Destaques das Análises

- **Vale (VALE3):** forte sensibilidade ao preço do minério de ferro e câmbio USD/BRL.
- **Ambev (ABEV3):** comportamento mais defensivo, com menor volatilidade anual.
- **Itaú (ITUB4):** correlação com a política de juros (SELIC) e ciclo de crédito.
- **Banco do Brasil (BBAS3):** influenciado por variáveis macroeconômicas e política governamental.

---

## 📁 Estrutura do Repositório

```
.
├── analise_acoes_brasileiras.ipynb   # Notebook principal com toda a análise
└── README.md                         # Documentação do projeto
```

---

## 👤 Autor

Desenvolvido como atividade avaliativa da disciplina de Análise de Dados.

---

## 📄 Licença

Este projeto é de uso acadêmico. Os dados financeiros são obtidos via Yahoo Finance através da biblioteca `yfinance`.
