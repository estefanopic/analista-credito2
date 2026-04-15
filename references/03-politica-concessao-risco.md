# Política de Crédito, Concessão e Modelagem de Risco

## O que é Política de Crédito

Conjunto formal de diretrizes, critérios, procedimentos e regras que uma instituição financeira estabelece para orientar **todas** as decisões de concessão de crédito. É o "DNA" da operação de crédito.

### O Equilíbrio Central
A política de crédito busca um equilíbrio permanente entre dois objetivos conflitantes:
- **Crescer**: aumentar carteira, capturar clientes, maximizar lucros → exige política liberal (critérios flexíveis)
- **Proteger**: minimizar inadimplência, preservar capital → exige política conservadora (critérios rígidos)

O analista de dados é quem fornece a evidência quantitativa para calibrar esse equilíbrio.

---

## Os 5Cs do Crédito

Framework clássico de avaliação de risco individual. Cada "C" representa uma dimensão de análise.

### 1. Caráter (Character)
"Ele quer pagar?"
- Avalia intenção/histórico de pagamento do tomador
- **Proxies quantitativas**:
  - Score de bureau (Serasa, SPC)
  - Histórico de pagamentos em dia (Cadastro Positivo)
  - Existência de pendências, protestos, negativações

### 2. Capacidade (Capacity)
"Ele consegue pagar?"
- Avalia fluxo de caixa e habilidade financeira
- **Variáveis**:
  - Renda mensal comprovada
  - Estabilidade do emprego (tempo na empresa, setor)
  - Nível de endividamento atual
  - Relação Parcela/Renda (P/R): quanto da renda está comprometida
  - Comprometimento de renda máximo recomendado: 30%

### 3. Capital
"Quanto patrimônio ele tem?"
- Avalia ativos que podem ser liquidados em caso de dificuldade
- Inclui investimentos, imóveis, outros bens
- Relevante especialmente para empréstimos de maior valor

### 4. Colateral (Collateral) / Garantias
"O que pode ser executado se não pagar?"
- Reduz o LGD (Loss Given Default)
- Tipos:
  - **Real**: imóvel, veículo (alienação fiduciária)
  - **De renda**: desconto em folha (consignado)
  - **Pessoal**: fiança, aval
- Quanto mais robusta a garantia → menor taxa de juros → maior valor de crédito disponível

### 5. Condições (Conditions)
"O contexto econômico e do setor é favorável?"
- Avalia o ambiente externo: ciclo econômico, setor de atuação do tomador, tendências de mercado
- Impacto: alta de desemprego no setor do cliente = maior risco para a operação
- Obriga o analista a monitorar indicadores macroeconômicos (SELIC, IPCA, PIB, desemprego)

---

## Hard Filters vs. Filtros de Política

### Hard Filters (Pré-elegibilidade)
Filtros obrigatórios e inegociáveis. Cliente que não passa é imediatamente excluído.

Exemplos:
- CPF válido e ativo
- Ausência de fraude
- Score mínimo (piso absoluto)
- Sem restrições críticas no bureau
- Faixa etária mínima

### Filtros de Política
Aplicados após os hard filters. Definem as condições da oferta (taxa, prazo, teto de limite).

- **PAP (Pré-Aprovado)**: passou pelos hard filters + filtros de política. Tem oferta estruturada
- **Não-PAP**: não passou pelos filtros de política (mas pode ter passado nos hard filters). Pode receber oferta diferenciada

---

## Estrutura de uma Especificação de Crédito (Padrão PicPay)

Quando um analista propõe uma mudança em política ou uma nova regra, ela deve ser documentada seguindo:

```
1. CONTEXTO
   O que motivou isso? Qual o problema ou oportunidade identificada?
   
2. REGRA GERAL
   Qual é a lógica resumida da proposta?
   Ex: "Clientes com PST ativo nos últimos 3 meses não serão elegíveis ao produto X"
   
3. ESPECIFICAÇÃO PRÁTICA
   - Base fonte: qual tabela/base de dados
   - Variável: qual campo será usado
   - Referência: qual período/condição
   - Marcação: como o cliente será sinalizado no sistema
```

**Exemplo real (PST)**:
- **Contexto**: Estudo de comprometimento de renda identificou PST como red flag de inadimplência futura
- **Regra**: Clientes com Parcelamento de Saldo Total ativo são classificados como maior risco
- **Spec**: Base = base de contratos ativos; Variável = flag_pst; Referência = últimos N meses; Marcação = exclusão do PAP ou elevação do R

---

## Score de Crédito e Bureaus

### O que é Score
Pontuação que resume o historial de pagamento e indica **probabilidade estatística** de o cliente honrar compromissos futuros.

### Principais Bureaus no Brasil
- **Serasa Experian**: mais utilizado pelas instituições financeiras
- **SPC Brasil**: forte no varejo
- **Boa Vista (SCPC)**
- **Quod**: criado pelos 5 maiores bancos

### Cadastro Positivo
Registra histórico de pagamentos *em dia* — não apenas negativações. Permite avaliar bons pagadores que não aparecem negativados.
Reduz assimetria de informação: banco tem visão mais completa do comportamento real do cliente.

---

## Modelos de Risco: Conceitos Fundamentais

### PD (Probability of Default)
Probabilidade de o cliente entrar em default em um horizonte de tempo definido (geralmente 12 meses).

### LGD (Loss Given Default)
Percentual do saldo que o banco efetivamente perde caso o cliente entre em default.
- Com garantia robusta (home equity): LGD baixo (pode recuperar pela venda do bem)
- Sem garantia (empréstimo pessoal): LGD alto (banco perde a maior parte)

### EL (Expected Loss)
**EL = PD × LGD × EAD** (Exposure At Default)
- É o componente principal do spread (custo de inadimplência ~38%)
- Modelos de ML/estatísticos buscam estimar PD com precisão para cada cliente

### Variáveis Mais Importantes em Modelos
1. Score de bureau (proxy de caráter)
2. Relação Parcela/Renda (P/R) — capacidade
3. Tempo de relacionamento com o banco
4. Setor de atuação e estabilidade do emprego
5. Número de operações de crédito ativas
6. Taxa de desemprego do setor/região (condições)
7. PST (flag de risco elevado no contexto PicPay)
8. MOB da safra (comportamento temporal)

---

## Safra vs. Carteira — Conceito Central

### Safra (Vintage)
- Grupo de contratos concedidos no **mesmo período** (ex: mês)
- Permite análise do comportamento de crédito de um cohort específico ao longo do tempo
- **MOB (Mês On Book)**: conta quantos meses se passaram desde a concessão
  - MOB 0 = mês da concessão
  - MOB 1 = 1 mês após a concessão
  - MOB 12 = 1 ano após

### Carteira
- Visão do **conjunto acumulado** de todas as safras ativas em um determinado mês
- Em fevereiro, a carteira inclui: safra de fevereiro (MOB 0) + safra de janeiro (MOB 1) + todas as anteriores ainda ativas

### Por que a distinção importa
- **Análise de safra**: "A safra de jan/25 está com NPL de 3% no MOB 6. Está dentro do esperado?"
- **Análise de carteira**: "O total de crédito em aberto em março é R$ 5,4B. Cresceu 3,8% MoM"
- A análise de safra permite isolar o efeito da **política de concessão** de um período específico

---

## Ciclo de Manutenção vs. Concessão

### Concessão
- Evento **único**: momento em que o crédito é aprovado e disponibilizado ao cliente
- Define: limite inicial, taxa, prazo, produto

### Manutenção
- Evento **recorrente**: revisões periódicas dos limites da carteira ativa
- Pode aumentar ou reduzir limites com base no comportamento do cliente
- Áreas responsáveis: time de Manutenção (diferente do time de Concessão)
- Exemplo: flags de aumento de limite nos últimos 6 meses vêm da área de Manutenção

---

## Renegociação (Reneg)

Quando um cliente em dificuldade tem sua dívida reestruturada com novas condições (prazo, taxa, valor).

- **Impacto na carteira**: saldo renegociado aparece separado nas análises
- **Sinal**: alta taxa de renegociação pode indicar deterioração da carteira
- **PST (Parcelamento de Saldo Total)**: modalidade de renegociação onde o saldo total da fatura do cartão é parcelado — identificado como red flag de inadimplência futura
- **Aditamento**: modificação de contrato existente. Visões CADOC (base pura) vs. PST Adit (incluindo aditamento) podem ter comportamentos diferentes nas faixas de atraso
