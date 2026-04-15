# Glossário Operacional PicPay — Crédito

## Produtos de Crédito PicPay

### CP (Crédito Pessoal)
- Crédito sem garantia real
- Unidade de análise: **contrato** (um cliente pode ter múltiplos contratos)
- Segmentações específicas: faixa de renda, R, FPAG, flag CLT, política, cluster, level

### Cards (Cartão de Crédito PicPay)
- Unidade de análise: **CPF** (um cliente tem um cartão — diferente do CP)
- Segmentações específicas: nível N1-N4, flag alto valor, faixa de saldo, dias de vencimento da fatura, flag PST, multiplicador K

---

## Estrutura de Dados e Painéis

### Cubo
Agrupamento de dados que remove CPFs individuais e cria combinações por segmentação.

```sql
-- Exemplo: cubo de CP
SELECT 
  mes_ref,
  segmentacao,
  COUNT(DISTINCT cpf) AS count_cpf,
  SUM(parcela) AS soma_parcela
FROM base_cp
GROUP BY mes_ref, segmentacao
```

- Troca: CPF individual → count_cpf + métricas agregadas
- Finalidade: análise por público, não por pessoa
- Mais segmentações = mais linhas no cubo (combinatório)
- Prática de otimização: selecionar todas as colunas (não até linha específica) na dinâmica → ao colar novo cubo, só atualizar sem reconfigurar

### Dinâmica (Tabela Dinâmica)
- Consome o cubo para análise interativa
- Intermediário entre o cubo e o DRE
- Permite combinar múltiplos filtros: mês, produto, segmentação, MOB, faixa de atraso, etc.
- Atualização mensal: colar novo cubo por cima + atualizar a dinâmica

### INFODADOS
- Função tipo PROCV usada na tabela dinâmica
- Busca valores específicos de uma célula da dinâmica
- Uso: popular o DRE a partir dos dados da dinâmica

### DRE (Demonstrativo de Resultado Econômico)
- Visualização final do P&L por produto/período
- Estrutura: receitas - despesas = MFL/LAIR
- Alimentado pelos dados da dinâmica via INFODADOS
- Permite visualização por produto (Cards, CP), segmentação, período

### P&L Analítico
- Foto detalhada do mês
- Separado do P&L consolidado (Cards e CP)

---

## Indicadores Financeiros

### MFL (Margem Financeira Líquida)
- Receita - Despesas
- Resultado financeiro da carteira antes de impostos e provisões
- Componentes de receita CP: margem financeira + transfer pricing + seguros + tarifas + MFPDD (calculada como 1% da PDD)
- MFPDD: receita estimada que o banco recebe por provisionar (não está direto na base — é calculada)

### LAIR (Lucro Antes do Imposto de Renda)
- MFL após provisões (PDD) e despesas operacionais

### LA (Perda sobre Receita / Loss Ratio)
- Fórmula: Perdas ÷ Receita
- Indica o quanto das receitas está sendo consumido por perdas
- **Meta atual**: ≤ 50%
- Quanto menor, melhor

### YTD (Year To Date)
- Acumulado desde o início do ano até o mês de referência
- Dinâmica "To Date Total": usa filtro manual (ex: célula B4) para selecionar o período acumulado
- PDD no YTD: o saldo deve ser do **mês mais recente** (não acumulado); PDD anterior = filtro até mês M-1

### Interchange
- Receita proveniente da taxa de operação entre os players do cartão: banco emissor, bandeira, adquirente/dono da maquininha
- Componente de receita específico do produto Cards

---

## Segmentações de Clientes

### R (Risco)
- Tabuleiro de classificação do crédito sem garantia (CP/Cards)
- Segmenta por principalidade + renda
- Quanto maior o R → maior o risco
- Usado para definir ofertas no tabuleiro de políticas

### Níveis de Cartão (N1–N4)
| Nível | Descrição |
|---|---|
| N1 | Limite garantido — cliente deposita no cofrinho, recebe 100% como limite (K=1) |
| N2 | Limite garantido com multiplicador — deposita no cofrinho, recebe 120%+ (K>1, ex: K=2 = 200%) |
| N3 | Tem opção de limite garantido OU clean (sem cofrinho) |
| N4 | Mais consolidado/alto valor. Pode incluir N4 Upgrade (migrou de Small para Bal) |

- **Clean**: marcação antiga para cartões sem cofrinho. Representa parcela pequena da carteira
- **Small vs. Bal**: estratégias de limite. Bal = limite mais alto

### Cofrinho de Limite (Limite Garantido)
- Cliente deposita valor no cofrinho → recebe limite de crédito proporcional
- **Multiplicador K**: fator que determina quanto o cliente recebe por real depositado
  - K=1: depósito de R$1.000 → limite de R$1.000
  - K=2: depósito de R$1.000 → limite de R$2.000
- N2 tem bônus de 20% (multiplicador > 1)

### PAP e Não-PAP
- **PAP (Pré-Aprovado)**: passou pelos **hard filters** AND pelos **filtros de política**. Recebe oferta estruturada (taxa, prazo, teto definidos)
- **Não-PAP**: não passou pelos filtros de política (pode ter passado nos hard filters). Recebe condições diferenciadas ou sem oferta padrão

### FPAG (Folha de Pagamento)
- Classificação se o cliente tem vínculo com empresas do grupo JF (folha de pagamento)
- Influencia as políticas de oferta (clientes JF tendem a ter menor risco)

### Flag CLT
- Indica trabalhador com carteira assinada
- Flag intuitiva — cliente com maior estabilidade de renda

### PST (Parcelamento de Saldo Total)
- Quando o cliente parcela o saldo total da fatura do cartão
- **Red flag de inadimplência**: estudo interno identificou forte correlação com default futuro
- Usado como sinal nas políticas de elegibilidade
- PST Adit: visão que inclui contratos com aditamento de PST (diferente da visão CADOC base pura)

### Flag Alto Valor
- Saldo CPF > R$ 20.000
- Segmentação para análise de concentração em cartões

### MOB (Mês On Book)
- Quantos meses se passaram desde a concessão do crédito
- MOB 0 = mês da concessão
- MOB 1 = 1 mês após a concessão
- Cria relação diagonal na análise: ao ver MOB 1 em março → safra de referência é fevereiro
- Essencial para análise de vintage/safra

### MAT (Monthly Activity Transaction)
- Indicador de atividade transacional mensal
- Usado nas segmentações de CP

---

## Estrutura de Painéis (Arquivos)

### Pienel Analítico
- Visão P&L completa por produto
- Combina base de receita (CP) + base de débito via UNION (não LEFT JOIN — bases têm colunas diferentes)
- Débito: poucas colunas de informação → colunas faltantes zeradas ou marcadas como NA
- Organização em notebooks com caixas de texto e hashtags (hierarquia: `#`, `##`, `###`) para sumário navegável

### Pienel de Safra
- Mesma estrutura do analítico, mas agrupado por safra + MOB
- Permite ver evolução temporal de uma coorte específica

### Tabuleiro de Políticas
- Ferramenta de validação de política de crédito
- Estrutura: linhas = segmentação (alta renda, principalidade, R), colunas = período (safra, mês)
- Cada "casela" = combinação de segmentação × período
- 4 indicadores por casela: PDD, Receita, LA, Saldo de Carteira
- Objetivo: validar se as decisões de política estão gerando o resultado esperado por segmento
- Inclui filtros por safra e mês, visão acumulada (YTD) e mensal

### Deep Dive
- Análise mais granular, usando fonte CADOC (dados regulatórios do BCB)
- Complementa o Pienel com visão baseada em dados de maior fidelidade regulatória
- Arquivo separado — passou por último no onboarding com a Laura

---

## CADOC
- Fonte regulatória de dados financeiros do Banco Central do Brasil
- Padrão mais fidedigno de informação de carteira
- Visão CADOC = base pura (sem aditamentos)
- Contraposição: PST Adit ou visões com aditamento que incluem mais tipos de contratos

---

## Nomenclatura de Bases (Convenção PicPay — Laura Battesini)
- Bases temporárias salvas em schema `validation` (duram 30 dias)
- Nomenclatura: `{iniciais_autor}_{assunto}_{tipo}_{descricao}`
  - Ex: `lb_pienel_cubo_cp` (lb = Laura Battesini, pienel, cubo, crédito pessoal)
- Prática: salvar base intermediária em validation para não reprocessar se cluster reiniciar

---

## Amarração de Contratos
- Processo de vincular contratos de diferentes bases para análise correta de renegociação
- Falha na amarração → contratos aparecem como "NA" na segmentação de Renegociação
- Problema identificado: marcação "NA" significativa na segmentação de Reneg por falha no processo de amarração
