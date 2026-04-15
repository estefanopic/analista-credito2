# Fundamentos Macroeconômicos e Sistema Financeiro Nacional

## O SFN (Sistema Financeiro Nacional)

### Estrutura
- **BCB (Banco Central do Brasil)**: regulador e supervisor. Define política monetária, supervisiona bancos, controla inflação via SELIC
- **CMN (Conselho Monetário Nacional)**: órgão máximo de normatização
- **Bancos comerciais**: intermediários financeiros que captam recursos (poupadores) e emprestam (tomadores)

### Função da Intermediação Financeira
Bancos resolvem 3 problemas que impediriam o fluxo eficiente de capital:
1. **Agregação**: juntam pequenos depósitos → grandes volumes de crédito
2. **Descasamento de prazos**: poupadores querem liquidez; tomadores querem longo prazo → banco assume esse risco
3. **Análise de risco centralizada**: em vez de cada poupador avaliar cada tomador, banco desenvolve expertise escalar

A **política de crédito** é o manual de instruções do banco para executar a segunda metade da intermediação (o empréstimo). Define critérios, limites e regras para decidir quem recebe crédito e em que condições.

---

## Os 4 Indicadores Macroeconômicos Essenciais

### 1. SELIC (Taxa Básica de Juros)
- Definida pelo **COPOM** a cada 45 dias
- Objetivo: controle da inflação
- Funciona como "termômetro do custo do dinheiro" no Brasil

**Mecanismo de transmissão:**
- SELIC sobe → CDI sobe → custo de captação dos bancos sobe → juros de crédito sobem → consumo/investimento caem → inflação desacelera
- SELIC cai → crédito fica mais barato → estímulo à economia

**Impacto na política de crédito:**
- SELIC alta: menor demanda por crédito, maior risco de inadimplência (especialmente pós-fixados), modelos precisam refletir maior custo de captação
- SELIC baixa: flexibilização possível das políticas, maior apetite ao risco

### 2. IPCA (Inflação)
- Índice Nacional de Preços ao Consumidor Amplo — medida oficial da inflação brasileira
- Corrói poder de compra → dificulta pagamento de dívidas

**Dupla ameaça:**
- Para o **tomador**: salário compra menos → risco de default
- Para o **credor**: valor real dos pagamentos futuros diminui

**Impacto na política de crédito:**
- Inflação alta → SELIC alta → crédito caro → maior inadimplência
- Modelos de risco devem incorporar projeções de inflação, especialmente em contratos longos

### 3. PIB (Produto Interno Bruto)
- Mede valor de todos bens e serviços produzidos no país
- Relação simbiótica com crédito: PIB alto → mais emprego e renda → mais demanda por crédito E mais capacidade de pagamento; crédito disponível → financia consumo e investimento → impulsiona PIB

**Impacto na política de crédito:**
- PIB em alta: flexibilização das políticas para capturar crescimento
- PIB em contração/recessão: política mais restritiva para mitigar perdas

### 4. Desemprego
- Taxa de desemprego é o indicador mais direto de capacidade de pagamento da população
- Perda de emprego = principal gatilho de inadimplência familiar no Brasil
- Relação positiva e robusta: desemprego alto → inadimplência alta (com defasagem)
- No Brasil, alto custo de vida + volatilidade econômica amplificam a vulnerabilidade

**Impacto na política de crédito:**
- Desemprego em alta: políticas muito mais restritivas, variável indispensável em modelos de risco
- Setores específicos (construção civil, varejo) afetam carteiras específicas

### Tabela de Impactos Cruzados

| Indicador | Direção | Demanda Crédito | Inadimplência | Política |
|---|---|---|---|---|
| SELIC | Alta | Diminui | Aumenta | Restritiva |
| SELIC | Queda | Aumenta | Diminui | Expansionista |
| IPCA | Alta | Diminui | Aumenta | Conservadora |
| IPCA | Queda | Aumenta | Diminui | Expansionista |
| PIB | Crescimento | Aumenta | Diminui | Flexibilização |
| PIB | Contração | Diminui | Aumenta | Endurecimento |
| Desemprego | Aumento | Diminui | Aumenta | Muito restritiva |

---

## Spread Bancário

### Definição
Diferença entre a taxa que o banco cobra dos tomadores e o custo de captação (funding).

### Decomposição do Spread (referência histórica BCB 2017)
| Componente | % aproximado | Explicação |
|---|---|---|
| Custo de Inadimplência | ~38% | Parcela para cobrir perdas esperadas. O maior componente |
| Tributos | ~24% | IRPJ, CSLL, IOF, PIS/COFINS |
| Despesas Administrativas | ~15% | Salários, tecnologia, infraestrutura |
| Custo de Captação + Compulsório | ~14% | Inclui depósito compulsório no BCB |
| Margem Financeira (Lucro) | ~9% | Retorno ao acionista após todos os custos |

**Nota**: percentuais são ilustrativos/históricos. Variam por banco, produto e ciclo econômico.

### Spread como Termômetro de Risco
- Spread se abre (aumenta) em períodos de instabilidade: custo de funding sobe + risco de default sobe → banco aumenta margem
- Analista de dados: evolução do spread médio de mercado = indicador macroeconômico de aversão ao risco

### Implicação para Análise de Safras
O custo de funding do período de concessão é o benchmark correto para avaliar a performance de uma safra. Uma safra concedida em período de SELIC alta precisa ser analisada com esse contexto — o "piso" de rentabilidade era diferente.

---

## Funding (Captação de Recursos)

Fontes principais de captação dos bancos (passivo):
- **Poupança**: tradicional, volumosa, usada especialmente para financiamento imobiliário
- **CDB** (Certificado de Depósito Bancário): título emitido pelo banco, principal instrumento de captação
- **LCI/LCA** (Letras de Crédito Imobiliário/Agronegócio): isentos de IR para pessoa física
- **LF** (Letras Financeiras): para grandes investidores institucionais
- **Depósitos à vista**: recursos em conta corrente

O custo de funding é o **piso** de qualquer taxa de crédito. Uma política sustentável garante que os empréstimos gerem retorno que exceda esse custo.

---

## Ciclo Virtuoso vs. Vicioso do Crédito

**Virtuoso**: banco forte → capta bem → empresta bem → inadimplência baixa → capital se preserva → financia mais crescimento

**Vicioso**: má análise de risco → inadimplência alta → perdas → menor capital → crise de confiança → restrição de crédito → desaceleração econômica

O risco sistêmico (uma instituição contaminando todo o sistema) é o que justifica a regulação do BCB. A análise individual de risco pelo analista de dados só é possível porque existe uma base de estabilidade macroprudencial garantida pelo SFN.
