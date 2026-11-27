<div align="center">

# 🎵 Festival de Música — Análise de Canais e Pagamentos

**Exploratory Data Analysis (EDA) sobre comportamento de compra e meios de pagamento em vendas de ingressos**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Project-In%20Progress-E67E22?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-7F8C8D?style=for-the-badge)

</div>

---

<details open>
<summary><b>🇧🇷 Português</b></summary>

## Visão Geral

Este projeto de análise de dados, em desenvolvimento contínuo, explora registros transacionais de vendas de ingressos de um festival de música fictício. O objetivo é transformar dados brutos em evidências estatísticas que orientem decisões comerciais sobre meios de pagamento, experiência de checkout por canal e políticas de parcelamento.

A análise investiga a relação entre o **valor do ingresso**, o **canal de venda** (`site`, `app`, `bilheteria_fisica`, `revenda_parceira`) e a **forma de pagamento** (`cartao_credito`, `pix`, `cartao_debito`, `boleto`), testando a existência de faixas de preço que alterem o comportamento de pagamento do consumidor.

> **Aviso sobre os dados:** As bases utilizadas são fictícias e têm finalidade educacional, de experimentação e demonstração de portfólio. Os resultados não devem ser interpretados como dados reais de mercado.

## Pergunta de Negócio

**De que maneira o valor do ingresso determina a escolha do canal de venda (`app`, `site`, `bilheteria_fisica`) e da forma de pagamento (`pix`, `cartao_credito`), identificando o ponto de corte onde o público passa a preferir o crédito em vez do Pix?**

A análise busca apoiar decisões como:

* Validar se existe um limiar de preço (*ponto de corte*) em que o público abandona o pagamento à vista (Pix) e migra para o parcelamento (Cartão de Crédito).
* Identificar se tickets de maior valor (VIP e Camarote) concentram-se em canais de venda específicos.
* Direcionar incentivos comerciais e melhorias de jornada de checkout por canal de aquisição.

## Fluxo do Projeto

1. **Ingestão de dados** — carregar as bases e transferi-las para o Google Sheets para armazenamento e validação.
2. **Inspeção dos dados** — verificar estrutura, tipos de dados, valores ausentes, duplicatas e consistência entre a tabela fato (`ingressos_vendidos`) e a dimensão (`atracoes`).
3. **Análise exploratória** — calcular estatísticas descritivas (média, mediana, moda, desvio padrão e amplitude) e comparar o comportamento de preço por `canal_venda` e `forma_pagamento`.
4. **Análise de distribuição** — avaliar assimetria (*skewness*), quartis, faixas de valor e outliers pela regra do IQR.
5. **Visualização e interpretação** — utilizar gráficos para comprovar a estabilidade ou variação das proporções entre faixas de preço.
6. **Recomendações de negócio** — transformar os achados estatísticos em recomendações práticas e documentar limitações metodológicas.

## Notebooks

| Notebook | Descrição |
| :--- | :--- |
| `desafio_01/Desafio1_API_Python.ipynb` | Conecta ao Google Sheets, prepara registros fictícios de atrações e vendas, envia bases CSV em lotes e valida volumetria e cabeçalhos. |
| `desafio_02/Desafio2_Estatistica_Python.ipynb` | Inspeciona as bases, avalia assimetria e outliers (IQR), compara medianas de preço por canal e meio de pagamento e formula recomendações de negócio. |

## Tópicos de Análise

* Tipos de dados, valores ausentes, registros duplicados e integridade de chaves estrangeiras (`atracao_id`).
* Estatística descritiva: contagem, média (`R$ 469,54`), mediana (`R$ 290,00`), moda (`R$ 202,98`), desvio padrão (`R$ 455,12`) e amplitude.
* Distribuição assimétrica (`skew = 2,36`), faixas de preço e avaliação contextual de outliers pela regra do IQR (`limite superior = R$ 1.104,52`).
* Comparação agrupada (`groupby`) de ticket e volume por `canal_venda` e `forma_pagamento`.
* Diagnóstico sobre a ausência de ponto de corte entre Pix e Cartão de Crédito.
* Interpretação orientada ao negócio e recomendações acionáveis.

## Principais Achados

* **Forte assimetria à direita (`skew = 2,36`):** 79,6% das vendas (43.778 de 55.000 registros) concentram-se na faixa inicial de preço (`R$ 77,66` a `R$ 659,50`), fazendo da **mediana (`R$ 290,00`)** uma métrica muito mais representativa que a média (`R$ 469,54`).
* **Ausência de ponto de corte entre Pix e Crédito:** As medianas permanecem praticamente idênticas em todas as formas de pagamento — `R$ 291,73` no cartão de crédito, `R$ 291,55` no débito e `R$ 287,72` no Pix. O cartão de crédito já lidera (~50,5% das vendas) independentemente do valor do ingresso.
* **Independência entre preço e canal:** A mediana por canal varia minimamente (entre `R$ 289,26` no site e `R$ 291,08` na revenda parceira), mostrando que o preço não determina onde o cliente compra.
* **Recomendação:** Em vez de criar regras de parcelamento ou incentivos de Pix atrelados ao valor do ingresso, o foco comercial deve estar na otimização da conversão e UX por **canal de venda** (priorizando `site` e `app`, que concentram ~75% do volume).

## Tecnologias

* **Python** — análise e preparação de dados
* **Pandas** — manipulação, agrupamento e estatística descritiva
* **NumPy** — operações numéricas e cálculo de quantis
* **Matplotlib & Seaborn** — visualização de dados
* **Jupyter Notebook / Google Colab** — análise interativa

## Como Executar

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
cd seu-repositorio
```

### 2. Configure um ambiente Python

```bash
python -m venv .venv
```

Ative o ambiente:

```bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

### 3. Instale as dependências

Instale as bibliotecas utilizadas nos notebooks:

```bash
pip install pandas numpy matplotlib seaborn jupyter gspread faker
```

### 4. Execute os notebooks

Inicie o Jupyter:

```bash
jupyter notebook
```

Também é possível abrir os notebooks no Google Colab pelos links **Open in Colab** incluídos em cada arquivo.

> Algumas etapas de ingestão utilizam Secrets do Google Colab e credenciais do Google Sheets. Configure suas próprias credenciais e o ID da planilha antes de executar essas células. Não envie credenciais de service account, tokens ou arquivos secretos para o repositório.

## Status do Projeto

🚧 **Em desenvolvimento**

O projeto está sendo construído de forma iterativa. Os notebooks, cruzamentos bivariados (`canal_venda` × `forma_pagamento`), visualizações e recomendações podem evoluir à medida que a análise avança.

## Limitações

* Os dados são fictícios e não representam transações reais nem o comportamento real de públicos de festivais.
* A análise atual avalia os agrupamentos de canal e pagamento de forma independente; o cruzamento combinado entre canal, forma de pagamento e antecedência da compra (`data_hora_venda`) será incorporado na próxima etapa.
* Os **4.653 registros acima de R$ 1.104,52** sinalizados pela regra do IQR foram tratados como sinais de investigação e **mantidos na base** por representarem vendas legítimas de setores VIP e Camarote, evitando distorção na análise da cauda alta.
