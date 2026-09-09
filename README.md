# Finance BI 360

**Análise financeira e orçamentária em Power BI — projeto de portfólio de Fabio Vaz Sousa, construído com apoio de IA.**

Empresa e dados totalmente fictícios. O projeto explora 24 meses de caixa, pagamentos parciais, carteira de títulos e orçamento mensal de uma prestadora de serviços.

## Abrir

Leia [INICIAR.md](INICIAR.md). Extraia tudo, abra `FinanceBI360.pbip` no Power BI Desktop atualizado e clique em Atualizar. A demonstração contém fontes embutidas para facilitar a primeira abertura. Há também uma base Excel editável e parâmetro para conectá-la.

## Relatório

1. Visão executiva: recebimentos, pagamentos, resultado de caixa e evolução mensal.
2. Contas a receber: saldos residuais, vencidos, faixas de atraso e títulos.
3. Contas a pagar: compromissos pendentes e próximos vencimentos.
4. Orçado x realizado: orçamento de caixa, desvios monetários e percentuais.
5. Fluxo de caixa: saldo histórico e cenário futuro da carteira contratada.

São 11 tabelas, 34 medidas DAX e 55 objetos visuais, incluindo títulos e segmentadores. Há 2.076 títulos, 2.037 baixas, 40 clientes, 25 fornecedores, 12 categorias e cinco centros.

## Competências exercitadas

Power Query: tipos, agrupamento e junção de baixas a títulos. Modelagem: dimensões compartilhadas, granularidade e direção de filtro. DAX: CALCULATE, KEEPFILTERS, DIVIDE, SUMX, DATEADD e TREATAS. Finanças: caixa, carteira, atrasos e orçamento.

## Arquivos

- `FinanceBI360.pbip`: ponto de entrada do projeto.
- `FinanceBI360.Report/`: relatório PBIR com cinco páginas.
- `FinanceBI360.SemanticModel/`: modelo semântico, consultas e medidas.
- `Finance_BI_360_Base.xlsx`: base editável e controles.
- `dados/`: fontes CSV/JSON fictícias.
- `documentacao/`: metodologia, dicionário, medidas, mapa de visuais e roteiro de estudo.
- `powerquery/`: consultas M de referência.
- `tema/`: tema para importar pelo Desktop.
- `validacao/`: testes locais e resultados esperados para conferir no Desktop.

## Validação e limites

Dados, totais Excel, chaves, cardinalidades e referências foram verificados localmente. A execução DAX/M, abertura e aparência final **ainda precisam ser verificadas no Power BI Desktop**. Não há PBIX compilado. Consulte `validacao/controles.json` para o escopo dos testes.

Resultado de caixa não é lucro contábil. O orçamento é de caixa. A carteira é uma fotografia no corte de 31/08/2026. A projeção cobre apenas títulos existentes, com hipótese explícita de recuperação dos vencidos em 30 dias. [Metodologia completa](documentacao/METODOLOGIA.md).

## Autor

[Fabio Vaz Sousa — LinkedIn](https://www.linkedin.com/in/fabio-vaz-sousa-154100246/) · [GitHub](https://github.com/fabiovazsousa)

Projeto de estudo em Contabilidade, Finanças e Dados. Funcionalidades e conclusões devem ser demonstradas e explicadas pelo autor na apresentação do portfólio.
