# Regras financeiras e modelo

## Caso de negócio

A Horizonte Serviços Empresariais (fictícia) deseja acompanhar disponibilidade de caixa, carteira pendente e execução de orçamento. O histórico vai de setembro de 2024 a agosto de 2026. Corte: 31/08/2026. A carteira contém títulos já emitidos com vencimento até novembro de 2026.

A base foi gerada de forma determinística, seed 360. Não representa amostra de mercado, empresa real ou recomendação financeira. O valor inicial de R$ 80 mil é premissa fictícia dividida entre duas contas. Não existem títulos anteriores ao início do histórico.

## Grãos e relacionamentos

| Tabela | Uma linha representa | Filtro de data |
| --- | --- | --- |
| Titulos | Uma obrigação ou direito de recebimento | Vencimentos → Vencimento |
| Baixas | Uma liquidação, total ou parcial | Calendario → Data |
| Orcamento | Mês + categoria + centro | Calendario → Data (primeiro dia do mês) |
| Categorias | Uma categoria e sua natureza | Dimensão compartilhada |
| Centros | Um centro de custo | Dimensão compartilhada |
| Entidades | Um cliente ou fornecedor fictício | Não filtra orçamento |
| Contas | Uma conta e saldo inicial | Não filtra orçamento |
| Parametros | Corte, início e dias de recuperação | Sem relacionamento |

Calendario e Vencimentos são tabelas de datas contínuas, com identificador ano-mês ordenado numericamente. Medidas é uma tabela organizadora. São 11 tabelas ao todo. As dimensões filtram os fatos em uma direção. **Não existe relacionamento fato a fato**, evitando caminhos ambíguos. TituloID liga registros no Power Query para calcular saldos, mas não transmite filtro entre fatos no modelo.

## Regras

- Recebimentos e pagamentos usam a data efetiva da baixa. Valores são positivos; natureza vem de Categorias. Resultado = recebimentos - pagamentos.
- Saldo aberto = valor nominal - soma das baixas do título até o corte. A base inclui pagamentos parciais e não contém juros, descontos, cancelamentos ou pagamentos superiores ao nominal.
- A base não inclui baixas depois do corte. Ao atualizar com novas baixas, avance o corte e amplie os calendários de forma consistente.
- Vencido: saldo residual positivo com vencimento **anterior** ao corte. Vencimento no próprio corte fica em “A vencer”.
- Faixas: a vencer, 01–30, 31–60, 61–90 e 91+ dias; títulos liquidados têm faixa própria.
- Percentual vencido da carteira = saldo vencido a receber / saldo total aberto a receber. Não é inadimplência sobre faturamento.
- Prazo recebimento ponderado: soma de valor da baixa × dias entre emissão e baixa / valor recebido. Inclui pagamentos parciais. Não é DSO contábil.
- Receber/Pagar são **fotografias em 31/08/2026**. Filtrar mês de vencimento seleciona títulos dessa carteira; não reconstrói a carteira como existia no passado.
- Resultado e margem de caixa não representam lucro, margem líquida ou DRE. Não há regime de competência nem apuração tributária.
- Saldo acumulado parte do saldo inicial e inclui todos os movimentos anteriores ao fim do período, mesmo se o filtro começar depois de setembro/2024. Pode ser filtrado por conta; retorna vazio por categoria, centro ou entidade, pois saldo bancário não pertence a essas subdivisões.

## Orçamento

Orçamento **de caixa** mensal, independente dos valores realizados, distribuído por 12 categorias e cinco centros. Não há orçamento por cliente ou conta; medidas de orçamento ficam vazias se esses filtros forem aplicados.

Desvio = realizado - orçamento. Para receita, positivo é favorável. Para despesa, positivo é desfavorável. Desvio favorável do resultado compara resultado real com entradas orçadas menos saídas orçadas. Percentuais sem denominador retornam vazio.

Compare meses completos. O orçamento está registrado no primeiro dia do mês; seleções arbitrárias de dias não rateiam o orçamento. O relatório usa segmentação ano-mês por esse motivo. MoM de um mês compara com o mês anterior; em seleções maiores, compara janelas deslocadas, então interprete preferencialmente por linha mensal.

## Projeção contratual

Somente saldos residuais dos títulos existentes. Vencimentos futuros são mantidos; vencidos e vencimentos no corte são deslocados para corte + DiasRecuperacao (premissa: 30 dias). Isso supõe recuperação integral e quitação das pendências nessa data. Não inclui novas vendas, despesas ainda não contratadas, juros ou perdas. Não é previsão estatística nem cenário completo de continuidade da empresa.

Saldo projetado = saldo no corte + entradas futuras da carteira - saídas futuras da carteira. O cálculo não soma novamente valores já baixados.

## O que a versão entrega e o que pode evoluir

Inclui cartões, gráficos, tabelas de detalhe e segmentadores por mês, centro e categoria. A navegação usa abas de página. Drill-through específico, tooltips de página e snapshots históricos da carteira são extensões futuras, não recursos já validados nesta versão.

As definições nativas foram geradas com apoio de IA. A etapa final de execução e inspeção no Power BI Desktop é necessária antes de afirmar domínio ou conclusão operacional do projeto no portfólio.
