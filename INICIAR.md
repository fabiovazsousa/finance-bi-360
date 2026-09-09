# Comece aqui — Finance BI 360

Fabio, este pacote contém o projeto nativo editável do Power BI, sua base Excel e documentação. A empresa Horizonte Serviços Empresariais e todas as operações são fictícias.

## Abrir o relatório

1. Extraia **todo o ZIP** para uma pasta no computador. Preserve as pastas e nomes.
2. Use o Power BI Desktop atualizado no Windows. Se necessário, em **Arquivo → Opções e configurações → Opções → Recursos de visualização**, habilite projetos Power BI (.pbip) e armazenamento de relatórios no formato aprimorado (PBIR). Reinicie o programa. Os nomes podem variar conforme idioma/versão.
3. Abra `FinanceBI360.pbip`. Alternativamente, abra `FinanceBI360.Report/definition.pbir`.
4. Clique em **Atualizar** para carregar os dados. O projeto contém dados fictícios embutidos no Power Query: na primeira abertura você não precisa configurar caminhos nem contas.
5. Navegue pelas cinco páginas nas abas inferiores. Experimente selecionar `2026-08` em mês de caixa. Nas páginas Receber/Pagar, o mês filtra **vencimentos**, não a data de pagamento.
6. Em **Exibição → Temas → Procurar temas**, importe `tema/FinanceBI360.json` para aplicar a paleta fornecida. Os visuais também têm cores básicas próprias.
7. Confira os números do teste abaixo, sem filtros. Salve o trabalho. Se desejar uma cópia PBIX, use Salvar como e o formato disponível na sua versão do Desktop.

Não tente abrir diretamente de dentro do ZIP. Os arquivos PBIP, Report e SemanticModel precisam permanecer juntos.

## O que já está construído

- Cinco páginas, 55 objetos visuais incluindo títulos e segmentadores.
- 34 medidas DAX no grupo Medidas.
- Modelo com 11 tabelas, relacionamentos unidirecionais e Power Query.
- Pagamentos parciais, saldos residuais, faixas de atraso, orçamento e cenário futuro da carteira.
- Dados embutidos para portabilidade, com opção de conexão ao Excel.

## Teste da primeira abertura

Sem filtros, confirme:

| Indicador | Esperado |
| --- | ---: |
| Recebimentos históricos | R$ 3.881.201,69 |
| Pagamentos históricos | R$ 2.567.571,56 |
| Resultado de caixa | R$ 1.313.630,13 |
| Saldo inicial cadastrado | R$ 80.000,00 |
| Saldo final no corte | R$ 1.393.630,13 |
| Títulos | 2.076 |
| Baixas | 2.037 |

Outros resultados estão em `validacao/benchmarks.json`. Valores na planilha Checks são referências da versão original.

## Editar dados pelo Excel

O PBIP usa inicialmente uma cópia embutida: editar o XLSX sozinho não altera o relatório.

1. Abra `Finance_BI_360_Base.xlsx` e preserve os nomes das tabelas/colunas.
2. No Power BI, abra **Transformar dados → Gerenciar parâmetros**.
3. Defina `pArquivoBase` com o caminho completo da planilha no seu computador, incluindo `.xlsx`.
4. Mude `pUsarExcel` de `false` para `true`.
5. Clique em **Fechar e aplicar** e depois **Atualizar**.
6. Mantenha baixas até a data de corte de Parametros; ao ampliar o período, amplie também Calendario e Vencimentos. Novas entidades/categorias precisam de cadastro nas dimensões.

Para retornar à demonstração original, defina `pUsarExcel=false`.

## Limites de validação desta entrega

Os dados, totais, fórmulas Excel, chaves, referências dos visuais e estrutura dos arquivos foram verificados localmente. **Não foi possível executar o Power BI Desktop neste ambiente. A abertura do PBIP, a execução de DAX/M e a aparência final no Desktop precisam do teste acima.** Não há PBIX compilado neste pacote.

Se surgir erro de abertura, guarde a mensagem exata e a versão do Desktop. Não renomeie arquivos para PBIX: são formatos diferentes. O pacote mantém fontes CSV/XLSX, consultas M e medidas DAX para recuperação e estudo.

## Próximos 30 minutos

1. Abra, atualize e confira os três cartões principais (10 min).
2. Selecione um mês e compare Recebimentos com as baixas desse mês no Excel (10 min).
3. Encontre um título parcialmente pago e explique seu saldo residual (10 min).

Depois da validação no Desktop, capture imagens reais do relatório para o LinkedIn. Não descreva a prévia de referência como captura do Power BI.

Referências: [Projetos PBIP](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview), [Formato PBIR](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-report), [Modelo semântico](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-dataset).
