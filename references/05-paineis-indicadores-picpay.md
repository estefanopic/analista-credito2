# Indicadores de Carteira PicPay — Cálculo e Interpretação

## 1. Saldo de Carteira

### Definição
Montante total de crédito concedido e ainda em aberto (não quitado) em um determinado mês.
É o denominador mais importante para calcular percentuais.

### Unidade de análise
- **CP**: por contrato
- **Cards**: por CPF

### Como interpretar
- Crescimento MoM: sinal de expansão da carteira
- Concentração: segmentações mostram onde o saldo está concentrado (ex: alto valor no clean)
- A volumetria (saldo) é fundamental para dar representatividade a qualquer percentual — uma casela com PDD alto mas saldo pequeno tem impacto limitado na carteira total

---

## 2. PDD (Provisão para Devedores Duvidosos)

### Definição
Reserva contábil obrigatória que o banco constitui para cobrir perdas esperadas com inadimplência.

### PDD sobre Saldo (indicador nos painéis)
**NÃO é o valor total da PDD acumulada.**  
É a **delta** (variação) da PDD: PDD do mês atual − PDD do mês anterior.

```
PDD sobre Saldo = PDD(mês M) − PDD(mês M-1)
```

- Valor positivo: a provisão aumentou → sinal de piora esperada da carteira
- Quanto mais alto, maior a preocupação com concentração em segmentos de alto risco

### Percentual de Provisão
É o "número cheio" do mês — % da carteira que está provisionada.
Diferente da PDD sobre Saldo (delta).

### MFPDD
- Receita financeira gerada pelo processo de provisionar
- Calculada como 1% da PDD total
- Não disponível diretamente na base — calculada como campo derivado na tabela dinâmica
- Fórmula campo calculado: `= 0.01 * [PDD total]`

---

## 3. Rolagem

### Definição
Mede o quanto do saldo "em dia" no mês anterior migrou para inadimplência (1-30 dias de atraso) no mês atual.

### Fórmula
```
Rolagem = Saldo com atraso 1-30 dias (mês M) ÷ Saldo em dia (mês M-1)
```

### Por que M-1 no denominador?
Rolagem mede quem **podia** rolar — ou seja, quem estava em dia (elegível a entrar em atraso). Clientes já em atraso no mês anterior não são considerados.

### Carteira em dia na análise
Sempre colocada ao lado da rolagem para comparação e contextualização.

### Filtros de Aditamento na Rolagem
- **Visão CADOC (base pura)**: exclui aditamentos (PST, reestruturações). Padrão regulatório
- **Visão PST Adit**: inclui contratos com parcelamento/aditamento. Comportamento diferente nas faixas de atraso — requer tratamento específico
- A escolha da visão impacta o cálculo das faixas de atraso

---

## 4. Over 90 (NPL 90)

### Definição
Percentual do saldo de carteira com atraso superior a 90 dias.

### Fórmula
```
Over 90 = Saldo com atraso > 90 dias ÷ Saldo total de carteira
```

### Correlação com PDD
Over 90 e PDD são correlacionados: quanto mais saldo entra em over 90, maior a necessidade de provisão (PDD). Por isso, são analisados juntos no tabuleiro.

---

## 5. NPL Creation 30 (Criação de NPL 30)

### Objetivo
Mede a **taxa de crescimento** de contas que passam a ter mais de 30 dias de atraso.
Captura a "criação" de novos NPL (Non-Performing Loans) no período.

### Fórmula (validada nas reuniões)
```
Numerador = [Saldo over 31-90 + Saldo over 91+ + Saldo Reneg (Cartão)] no mês M
            MENOS o mesmo valor no mês M-1 (delta)

Denominador = Saldo em dia + Saldo 1-30 dias de atraso no mês M-1
```

```
NPL Creation 30 = (Δ Saldo over 30) ÷ (Carteira em dia M-1 + Saldo 1-30 M-1)
```

### Interpretação
- Quanto maior, mais nova inadimplência está sendo criada em relação ao estoque elegível do mês anterior
- Saldo Reneg (Cartão) entra no numerador porque representa posições que foram reestruturadas (já não pagarão normalmente)

### Observação operacional
Indicador complexo de calcular — requer atenção ao delta e à inclusão correta do saldo de renegociação.

---

## 6. Carteira em Dia

### Definição
Saldo de crédito sem nenhum atraso (0 dias).

### Uso
- Denominador na rolagem (M-1)
- Parte do denominador do NPL Creation 30 (M-1)
- Exibida ao lado da rolagem para contextualização

---

## 7. Faixas de Atraso

Segmentação padrão do saldo de carteira por dias de inadimplência:

| Faixa | Descrição |
|---|---|
| Em dia | 0 dias de atraso |
| 1-30 dias | Atraso inicial — "rolagem" |
| 31-90 dias | Inadimplência intermediária |
| 91+ dias | Inadimplência severa — componente do Over 90 e NPL |

---

## 8. Indicadores da Planilha Mensal de Atualização Rápida

Esta planilha (não faz parte da biblioteca de resultados, uso direto) contém:

### Para CP e Cards (mesma estrutura, segmentações diferentes)
1. **Saldo de Carteira** — montante emprestado em aberto
2. **PDD sobre Saldo** — delta da provisão (variação MoM)
3. **% de Provisão** — percentual do saldo provisionado (número cheio)
4. **Rolagem** — migração de em dia → 1-30 dias

### Segmentações CP
- Faixa de renda
- Flag CLT
- Seg do game
- MAT (Monthly Activity Transaction)
- R (risco)
- Política

### Segmentações Cards
- Nível do cartão (N1-N4)
- Flag PST
- Flag CLT
- Flag alto valor (saldo > R$20k)
- Faixa de saldo
- Dias de vencimento da fatura (5, 10, 15, 20, 25)
- R da concessão
- Faixa de renda
- Multiplicador K

---

## 9. Visão CADOC vs. PST Adit

| Aspecto | CADOC | PST Adit |
|---|---|---|
| O que inclui | Base pura, sem aditamentos | Contratos com parcelamento/aditamento |
| Padrão regulatório | Sim | Não |
| Impacto nas faixas de atraso | Comportamento "limpo" | Faixas de atraso se comportam de forma diferente |
| Quando usar | Análise regulatória, Deep Dive | Análise de gestão com visão de renegociação |

---

## 10. Estrutura do Tabuleiro de Políticas

### Objetivo
Validar a política de crédito mostrando o resultado exato por "casela" (segmento × período).

### Estrutura
```
Linhas: segmentações (principalidade, alta renda, R, FPAG, etc.)
Colunas: períodos (safra, mês)
Células: combinação segmento × período
```

### 4 indicadores por casela (não mais que 4 — "poluiria" o tabuleiro)
1. **PDD** — perda esperada
2. **Receita** — retorno gerado
3. **LA** — Perda sobre Receita (comprometimento)
4. **Saldo de Carteira** — volumetria (representatividade)

### Visões disponíveis
- **Mensal**: foto do mês
- **Acumulado YTD**: soma dos meses do ano até o período de referência
- **Filtros**: por safra e por mês

### Uso prático
A equipe de política usa o tabuleiro para:
- Validar se as políticas estão gerando resultado esperado por segmento
- Identificar caselas com LA alto (perdas consumindo muita receita)
- Comparar performances entre segmentações (ex: varejo principal renda >4k vs. <4k)
- Embasar decisões de flexibilização ou restrição de política

---

## 11. Upgrade de Cartão

### Small → Bal (N4 Upgrade)
- Cliente que tinha limite "Small" (menor) migrou para "Bal" (maior)
- Aparece como N4 Upgrade na segmentação de nível

### Implicação na análise
- Grupo de upgrade pode ter comportamento diferente do N4 original
- Importante isolá-lo na análise para não contaminar os indicadores do N4 base
