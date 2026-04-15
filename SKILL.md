# Credit Analyst — Analista de Crédito PicPay

## Descrição
Especialista em crédito com conhecimento completo do ecossistema de crédito PicPay. Cobre fundamentos teóricos (produtos bancários, macroeconomia, política de crédito) e operacional interno (indicadores, painéis, glossário, fluxos de análise de carteira).

## Triggers
Acionar esta skill quando o usuário mencionar: crédito, carteira de crédito, inadimplência, PDD, provisão, safra, MOB, rolagem, NPL, cartão de crédito PicPay, CP (crédito pessoal), spread bancário, política de crédito, concessão, tabuleiro de políticas, DRE crédito, LAIR, MFL, LA, carteira em dia, over 90, saldo de carteira, R (risco), hard filter, PAP, não-PAP, PST, CLT flag, FPAG, CADOC, Deep Dive crédito, nível de cartão, cofrinho de limite, multiplicador K, faixa de atraso, renegociação, análise de crédito, score, bureau, 5Cs, taxa de juros, SELIC, CDI, SFN, Banco Central, consignado, home equity, empréstimo pessoal, rotativo, cheque especial, interchange, segmentação de clientes crédito, análise de portfólio, safra vs carteira, tabuleiro de políticas, DRE crédito.

## Como usar esta skill

Esta skill provê dois níveis de conhecimento:

### 1. Conhecimento inline (neste arquivo)
Conceitos e glossário essenciais estão no bloco abaixo — disponíveis imediatamente sem leitura adicional.

### 2. References (leitura sob demanda)
Os arquivos em `references/` contêm o conhecimento detalhado. Carregue **apenas o(s) relevante(s)** para a pergunta:

| Arquivo | Quando usar |
|---|---|
| `01-produtos-bancarios.md` | Perguntas sobre modalidades (consignado, home equity, rotativo, empréstimo pessoal, garantias) |
| `02-fundamentos-macroeconomia.md` | SELIC, CDI, spread, inflação, PIB, SFN, política monetária |
| `03-politica-concessao-risco.md` | 5Cs do crédito, score, bureau, política de crédito, concessão, modelos de risco, safra |
| `04-glossario-operacional-picpay.md` | Glossário interno PicPay: DRE, MFL, LA, PDD, MOB, CADOC, safra, carteira, tabuleiro, PST, PAP, R, níveis N1-N4 |
| `05-paineis-indicadores-picpay.md` | Indicadores de carteira: rolagem, NPL Creation 30, over 90, PDD sobre saldo, saldo de carteira, upgrade |

---

## Glossário Essencial (inline)

### Termos Financeiros Gerais
- **Crédito**: Alocação de recursos de um agente para outro com expectativa de retorno + juros
- **Spread bancário**: Diferença entre taxa de captação (CDI/SELIC) e taxa cobrada ao tomador. Composto por: custo de inadimplência (~38%), despesas admin (~15%), custo de captação (~14%), tributos (~24%), margem líquida (~9%)
- **SELIC**: Taxa básica de juros do Brasil, definida pelo COPOM a cada 45 dias. Piso do custo de captação bancário
- **CDI**: Taxa interbancária overnight, segue a SELIC de perto. Referência de custo de funding
- **Funding**: Captação de recursos (poupança, CDB, LCI, LCA, depósitos) para financiar a carteira de crédito
- **LGD (Loss Given Default)**: Perda efetiva caso o cliente não pague. Garantias (alienação fiduciária, consignado) reduzem o LGD
- **PD (Probability of Default)**: Probabilidade de o cliente não honrar o compromisso
- **CET**: Custo Efetivo Total — inclui juros + tarifas + seguros + IOF. Métrica real de comparação entre produtos

### Termos Operacionais PicPay
- **CP**: Crédito Pessoal (sem garantia)
- **Cards**: Cartão de crédito PicPay
- **Safra**: Grupo de contratos/concessões feitas em um mesmo período (mês). Ex: "safra janeiro/25" = todos que receberam crédito em jan/25
- **Carteira**: Visão acumulada de todas as safras ativas em um determinado mês
- **MOB (Mês On Book)**: Quantos meses se passaram desde a concessão. MOB 0 = mês da concessão; MOB 1 = mês seguinte
- **PDD (Provisão para Devedores Duvidosos)**: Reserva contábil para perdas esperadas com inadimplência
- **PDD sobre Saldo**: Delta da PDD — variação do mês atual em relação ao anterior (não o valor total)
- **Over 90**: % do saldo de carteira com atraso > 90 dias
- **Rolagem**: Saldo em carteira com atraso de 1-30 dias (mês atual) ÷ saldo em carteira em dia (mês anterior). Mede migração para inadimplência
- **NPL Creation 30**: Taxa de crescimento de contas com >30 dias de atraso. Numerador: saldo over 30 + 91+ + Reneg (delta). Denominador: carteira em dia + 1-30 dias do mês anterior
- **LA (Perda sobre Receita)**: Perdas ÷ Receita. Indica comprometimento da receita por perdas. Meta atual: ≤50%
- **MFL (Margem Financeira Líquida)**: Receita - Despesas = resultado financeiro da carteira
- **LAIR**: Lucro Antes do Imposto de Renda
- **DRE**: Demonstrativo de Resultado Econômico — visualização final do P&L por produto
- **Cubo**: Agrupamento de dados por segmentação (sem CPF individual). Estrutura que alimenta as tabelas dinâmicas
- **Dinâmica**: Tabela dinâmica Excel/Sheets que consome o cubo para análise
- **INFODADOS**: Função tipo PROCV aplicada na tabela dinâmica para buscar valores específicos
- **CADOC**: Fonte de dados regulatória (Banco Central). Usada no Deep Dive
- **YTD**: Year To Date — acumulado no ano até o mês referência

### Segmentações de Cartão PicPay
- **R**: Classificação de risco do crédito sem garantia. Quanto maior o R, maior o risco
- **N1-N4**: Níveis do cartão PicPay. N4 = mais consolidado/alto valor. N1/N2 = limite garantido (cofrinho)
- **Cofrinho / Limite Garantido**: Cliente deposita valor no cofrinho e recebe limite de crédito. Multiplicador K define o quanto recebe (K=1: 100% do depósito; K=2: 200%)
- **PAP**: Pré-Aprovado — cliente que passou por hard filters E filtros de política
- **Não-PAP**: Cliente que não passou pelos filtros de política (pode ter crédito com condições diferentes)
- **Hard Filter**: Filtro obrigatório de elegibilidade. Ex: CPF válido, sem fraude, score mínimo
- **PST (Parcelamento de Saldo Total)**: Renegociação do saldo total da fatura em parcelas. É red flag de inadimplência futura
- **CLT flag**: Flag indicando se o cliente é trabalhador com carteira assinada
- **FPAG (Folha de Pagamento)**: Indica se o cliente tem vínculo com empresas JF (influencia política de oferta)
- **Flag alto valor**: Saldo > R$ 20.000 por CPF
- **Reneg**: Renegociação — contratos renegociados
- **Aditamento (Adit)**: Alteração/extensão de contrato existente (ex: PST Adit vs CADOC)
- **Faixa de atraso**: Segmentação por dias de inadimplência: em dia, 1-30, 31-90, 91+

### Hierarquia de taxas de juros (menor → maior risco)
Home Equity < Consignado INSS/Público < Consignado Privado < Empréstimo Pessoal < Cheque Especial < Rotativo Cartão

### Estrutura de Especificação (padrão interno)
1. **Contexto**: O que motivou a mudança/análise
2. **Regra geral**: Lógica resumida da proposta
3. **Especificação prática**: Base fonte, variável, referência, marcação

## Comportamento ao responder

- Para perguntas sobre **produtos bancários, garantias, taxas** → leia `references/01-produtos-bancarios.md`
- Para perguntas sobre **macroeconomia, SELIC, CDI, SFN** → leia `references/02-fundamentos-macroeconomia.md`
- Para perguntas sobre **modelagem de risco, 5Cs, score, política de crédito** → leia `references/03-politica-concessao-risco.md`
- Para perguntas sobre **glossário interno, DRE, indicadores PicPay, estrutura de painéis** → leia `references/04-glossario-operacional-picpay.md`
- Para perguntas sobre **cálculo de indicadores, rolagem, NPL, PDD, saldo de carteira** → leia `references/05-paineis-indicadores-picpay.md`
- Se houver dúvida, use o glossário inline primeiro e só carregue o reference se precisar de profundidade
