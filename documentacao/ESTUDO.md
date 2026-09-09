# Roteiro de estudo e apresentação

Cada sessão dura aproximadamente 25 minutos. Trabalhe em uma cópia do projeto.

| Sessão | Tarefa | Evidência de conclusão |
| --- | --- | --- |
| 1 | Abrir o PBIP, atualizar e comparar os cartões com benchmarks | Totais conciliados |
| 2 | Ver Titulos e Baixas no Power Query; localizar pagamento parcial | Explicar nominal, baixado e residual |
| 3 | Inspecionar agrupamento e junção no Power Query | Explicar por que não multiplicar títulos por baixas |
| 4 | Examinar relacionamentos na exibição Modelo | Identificar dimensão, fato, cardinalidade e direção |
| 5 | Abrir Recebimentos e Resultado de caixa no DAX | Explicar contexto de filtro e diferença entre caixa e lucro |
| 6 | Filtrar mês/centro/categoria na visão executiva | Conferir um valor no Excel |
| 7 | Localizar maior saldo vencido a receber | Propor ação operacional sem inventar recuperação garantida |
| 8 | Comparar realizado e orçamento de despesas | Identificar desvio desfavorável e seu centro/categoria |
| 9 | Alterar a premissa DiasRecuperacao em uma cópia Excel conectada | Explicar efeito nas datas projetadas |
| 10 | Capturar telas no Desktop e documentar três achados | README com evidências reais do relatório |

## Exercícios comentados

**1. Um título de R$ 1.000 recebeu R$ 600. Qual o saldo?** R$ 400. A tabela Titulos tem uma linha; Baixas pode ter várias. Nunca somar o nominal após uma junção que o repita por baixa.

**2. Despesa paga de R$ 12 mil contra orçamento de R$ 10 mil?** Desvio de R$ 2 mil, ou 20%, desfavorável para despesa. A mesma diferença positiva em entradas seria favorável.

**3. Por que saldo acumulado fica vazio ao selecionar categoria?** O saldo inicial pertence à conta. Atribuí-lo a uma categoria criaria falsa precisão. Resultado do período pode ser analisado por categoria; saldo bancário completo, não.

**4. Filtrar vencimentos em janeiro mostra a dívida como era em janeiro?** Não. Mostra a carteira de títulos de janeiro que permanece aberta no corte de agosto. Uma análise histórica de carteira exigiria recompor baixas até cada data ou usar snapshots históricos.

**5. Caixa positivo significa lucro?** Não. Datas de pagamento/recebimento diferem do reconhecimento contábil. O projeto não produz DRE.

## Checklist antes do LinkedIn

- [ ] Abri e atualizei no Desktop sem erros.
- [ ] Conferi os benchmarks sem filtros.
- [ ] Testei mês, categoria e centro nas cinco páginas.
- [ ] Entendo o cálculo de pelo menos cinco medidas.
- [ ] Consigo explicar um pagamento parcial.
- [ ] Sei distinguir caixa, orçamento e fotografia da carteira.
- [ ] Capturei telas reais do Desktop.
- [ ] Identifiquei dados fictícios e minha participação com apoio de IA.
- [ ] Incluí no repositório todos os arquivos necessários, sem publicar dados reais.
