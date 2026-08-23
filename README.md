# Análise de Gastos com Passagens de Servidores Públicos

> Uma exploração dos registros de emissão e compra de passagens, com foco em destinos, meios de transporte e valores.

## Visão geral

| Registros analisados | Valor total das passagens | Valor médio por passagem | Período de emissão |
| ---: | ---: | ---: | --- |
| **223.827** | **R$ 469,34 mi** | **R$ 2.096,89** | **12/09/2025 a 14/08/2026** |

O conjunto reúne despesas de viagens de servidores públicos. A análise foi desenvolvida em Python, com `pandas`, `matplotlib` e `seaborn`, e está disponível no notebook do projeto.

## Principais insights

- **Brasília** é o destino mais frequente: 70.464 viagens, ou **31,48%** de todos os registros.
- O transporte **aéreo** concentra **98,26%** das viagens (219.922 registros).
- Entre os destinos internacionais, os **Estados Unidos da América** lideram, com 1.186 viagens.
- A mediana do valor das passagens é **R$ 1.579,08**, abaixo da média — um indicativo de que passagens de maior valor elevam o gasto médio.

## Destinos mais frequentes

![Gráfico com as dez cidades de destino mais frequentes](assets/top10cidades.png)

## Como as viagens foram realizadas

![Gráfico da distribuição dos meios de transporte](assets/distri-meios-transportes.png)

## Estrutura dos dados

O arquivo [`despesas.csv`](despesas.csv) usa `;` como separador e contém 19 colunas, incluindo:

- identificação do processo e número da proposta (PCDP);
- meio de transporte;
- país, UF e cidade de origem e destino, na ida e na volta;
- valor da passagem e taxa de serviço;
- data e hora de emissão/compra.

## Como reproduzir a análise

1. Clone o repositório.
2. Crie e ative um ambiente virtual.
3. Instale as dependências:

   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```

4. Abra e execute o notebook [`gov_transparencia.ipynb`](gov_transparencia.ipynb):

   ```bash
   jupyter notebook
   ```

## Observações metodológicas

- Os valores são convertidos de vírgula decimal para número antes dos cálculos.
- As métricas de destino consideram a coluna **Cidade - Destino ida**.
- A análise internacional desconsidera viagens cujo país de destino de ida é Brasil.
- Os gráficos deste README foram produzidos a partir da versão atual de `despesas.csv`.

---

Feito para explorar dados públicos de despesas de viagem de forma clara e reproduzível.
