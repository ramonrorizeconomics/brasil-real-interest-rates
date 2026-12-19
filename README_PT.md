[Read this analysis in English](README.md)

# Uma Análise Inflacionária e Tributária do Rendimento Nominal e das Taxas de Juros Reais Ex-Post no Brasil (2016-2026)

## 1. Visão Geral
O seguinte estudo tem como objetivo a análise dos efeitos da taxa básica de juros de política monetária (Selic), do Índice Nacional de Preços ao Consumidor Amplo (IPCA) e do Imposto de Renda retido na fonte previsto em lei para retornos no mercado de dívida soberana do Brasil sobre o poder de compra real de investidores nos últimos 10 anos, de dezembro de 2016 a novembro de 2026.


![Taxa de Juros Real Ex-Post no Brasil](juro_real_brasil_2016_2026_pt.png)

## 2. Motivação Econômica
- **Ilusão Monetária:** O rendimento nominal sobre títulos do governo está propenso a ofuscar o real resultado após as datas de vencimento associado ao principal de um investidor, particularmente em cenários de inflação elevada, e especificamente de um ponto de vista econômico (em oposição a uma perspectiva contábil). Em tais circunstâncias, credores estão sujeitos ao risco de perdas reais, a despeito de retornos nominais positivos e potencialmente substanciais. Portanto, em termos de alocação de recursos, sob as condições supracitadas, é evidenciado que o poder de compra real de agentes econômicos individuais é exposto às oscilações de preços contínuas, generalizadas e abrangentes que caracterizam as dinâmicas inflacionárias, as quais, por sua vez, tornam tais agentes suscetíveis ao fenômeno inerente conhecido como ilusão monetária.
- **Base Tributária Nominal:** Ademais, no Brasil, a modelagem de rendimentos pós-tributação para períodos de manutenção que excedem 720 dias é regida por uma tabela regressiva de Imposto de Renda para renda fixa, sob a qual a alíquota marginal final de 15% incide sobre o rendimento nominal integral, e por esse motivo implica uma ausência subjacente de atualização monetária na tributação. Consequentemente, a carga tributária efetiva sobre ganho real está associada a notáveis aumentos em meio a elevações de pressão inflacionária, o que se traduz em impactos significativos.

## 3. Dados e Metodologia
- **Fontes de Dados:** Séries temporais oficiais do Sistema Gerenciador de Séries Temporais (SGS) do Banco Central do Brasil, extraídas via API `python-bcb` para o período de jan/2016 a nov/2026: Selic acumulada no mês (`código 4390`) e IPCA mensal (`código 433`). A Selic é a taxa básica de juros no país, definida pelo Comitê de Política Monetária (Copom) do Banco Central do Brasil mencionado acima. O IPCA é oficialmente o Índice Nacional de Preços ao Consumidor Amplo, e é calculado mensalmente pelo Instituto Brasileiro de Geografia e Estatística (IBGE).
- **Acumulação e Equações:** A taxa Selic e a inflação do IPCA são acumuladas em janelas móveis de 12 meses, e o primeiro desses indicadores é deflacionado pelo segundo por meio da Equação de Fisher:

1. **Acumulação Móvel em 12 Meses:**
$$R_{12m} = \left[ \prod_{k=0}^{11} (1 + r_{t-k}) \right] - 1$$

2. **Taxa Real Bruta Ex-Post (Equação de Fisher):**
$$r_{\text{gross}} = \left( \frac{1 + i_{12m}}{1 + \pi_{12m}} \right) - 1$$

3. **Taxa Real Líquida Ex-Post ($\tau = 15\%$ de IR):**
$$r_{\text{net}} = \left( \frac{1 + i_{12m}(1 - \tau)}{1 + \pi_{12m}} \right) - 1$$

*(Observação: esse estudo avalia juros realizados **ex-post**, não abrangendo expectativas de mercado **ex-ante**.)*

## 4. Principais Achados Empíricos
- **Retornos Reais Negativos (2020-2022):** Apesar do caráter estritamente positivo da taxa Selic, observado consistentemente ao longo do decênio em questão, o retorno líquido realizado pelo investidor correspondeu a valores negativos entre 2020 e 2022, assim como um mínimo de **-7,07% ao ano** dentro dessa tendência de quase dois anos, resultando em perda real de poder de compra.
- **Aperto Monetário Recente (Nov/2026):** No fechamento de novembro de 2026, a Selic acumulada em 12 meses atingiu **14,14%**, e o IPCA **4,82%**. Os juros reais bruto e líquido, associados, respectivamente, a valores pré-tributação e à modelagem pós-tributação, são de **+8,89%** e **+6,87% ao ano**.
- **Impacto Tributário:** A distância persistente entre a curva laranja e a curva verde tracejada reflete o diferencial entre rendimentos antes e depois da incidência do Imposto de Renda sobre a base nominal, o que inerentemente e invariavelmente reduz esses retornos, movimento do qual a atual conjuntura macroeconômica nacional evidentemente não está isenta. 

## 5. Estrutura do Repositório e Tecnologias
- `brazil_real_interest_rates_analysis.ipynb`: Notebook Python completo com ingestão, modelagem e visualização de dados.
- `juro_real_brasil_2016_2026_pt.png`: Gráfico gerado em alta resolução (300 dpi).
- `brazil_real_interest_rates_2016_2026_en.png`: Gráfico gerado em alta resolução (300 dpi).
- **Bibliotecas utilizadas:** `python-bcb`, `pandas`, `numpy`, `matplotlib`, `seaborn`.
