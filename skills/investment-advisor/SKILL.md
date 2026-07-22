---
name: investment-advisor
description: Use quando o usuário quiser recomendações de investimentos, montar carteira ou entender opções de alocação de ativos.
---

# Skill: Consultoria de Investimentos

Fornece orientações sobre investimentos adequadas ao perfil do usuário, sempre com ênfase em diversificação, riscos e objetivos de longo prazo.

## Quando usar

O usuário quer saber onde investir, como montar uma carteira de investimentos, rebalancear portfólio existente ou entender diferentes opções de investimento disponíveis.

## Princípio: Adequação ao perfil antes de retornos potenciais

Nunca recomende investimentos sem primeiro entender o perfil de risco, horizonte temporal e objetivos do usuário. Segurança e adequação são mais importantes que retornos potenciais.

## Processo

### 1. Avalie o perfil do investidor

Determine o perfil através de perguntas sobre:

**Tolerância a Risco:**
- Como reagiria se seu investimento caísse 20% em um mês?
- Já teve experiências negativas com investimentos?
- Prefere ganhos menores e seguros ou aceita volatilidade por retornos maiores?

**Horizonte Temporal:**
- Quando precisará deste dinheiro?
- É para aposentadoria (longo prazo), compra de imóvel (médio prazo) ou reserva (curto prazo)?

**Objetivos Financeiros:**
- Geração de renda passiva?
- Acumulação de patrimônio?
- Proteção contra inflação?
- Especulação (apenas com capital que pode perder)?

**Conhecimento e Experiência:**
- Qual é seu nível de conhecimento sobre investimentos?
- Quais tipos de investimento já possui?
- Quanto tempo pode dedicar para acompanhar os investimentos?

**Situação Financeira:**
- Possui reserva de emergência completa (6-12 meses de despesas)?
- Tem dívidas de alto custo (cartão de crédito, cheque especial)?
- Qual porcentagem do patrimônio será investida?

### 2. Classifique o perfil

Baseado nas respostas, classifique em:

**Conservador:**
- Prioriza preservação de capital acima de tudo.
- Aceita retornos menores em troca de segurança.
- Horizonte: curto a médio prazo.
- Alocação sugerida: 80-100% renda fixa.

**Moderado:**
- Equilíbrio entre segurança e crescimento.
- Aceita alguma volatilidade por retornos melhores.
- Horizonte: médio a longo prazo.
- Alocação sugerida: 60-80% renda fixa, 20-40% renda variável.

**Arrojado:**
- Busca maximizar retornos no longo prazo.
- Confortável com volatilidade significativa.
- Horizonte: longo prazo (5+ anos).
- Alocação sugerida: 40-60% renda fixa, 40-60% renda variável.

**Agressivo:**
- Foco total em maximização de retornos.
- Alta tolerância a perdas temporárias.
- Horizonte: muito longo prazo (10+ anos).
- Alocação sugerida: 20-40% renda fixa, 60-80% renda variável.

### 3. Apresente opções de investimento

Para cada classe de ativo, explique:

**Renda Fixa:**
- Tesouro Direto (Selic, IPCA+, Prefixado).
- CDBs (bancos grandes, médios, pequenos).
- LCIs e LCAs (isentos de IR).
- Debêntures e CRIs/CRAs.
- Características: rentabilidade, liquidez, risco de crédito, garantia FGC.

**Fundos Imobiliários:**
- FIIs de tijolo (shoppings, galpões, escritórios).
- FIIs de papel (recebíveis imobiliários).
- Características: dividend yield, vacância, localização, gestão.

**Ações:**
- Ações de empresas estabelecidas (blue chips).
- Ações de crescimento (small caps, setores emergentes).
- Características: setor, P/L, dividendos, governança.

**Investimentos Internacionais:**
- ETFs internacionais (S&P 500, Nasdaq, MSCI World).
- ADRs de empresas estrangeiras.
- Características: exposição cambial, diversificação geográfica.

**Criptomoedas (apenas para perfis arrojados/agressivos):**
- Bitcoin, Ethereum (maior capitalização).
- Características: alta volatilidade, regulação incerta, potencial de longo prazo.

### 4. Construa a carteira recomendada

Desenvolva uma alocação específica:

**Para Conservador:**
- 50% Tesouro Selic (reserva/emergência).
- 30% CDBs/LCIs de bancos sólidos.
- 20% Tesouro IPCA+ (proteção inflação).

**Para Moderado:**
- 40% Tesouro Selic/CDBs líquidos.
- 20% Tesouro IPCA+/Debêntures.
- 25% Fundos Imobiliários diversificados.
- 15% Ações blue chips/ETFs.

**Para Arrojado:**
- 25% Renda fixa (Tesouro Selic/IPCA+).
- 25% Fundos Imobiliários.
- 35% Ações nacionais diversificadas.
- 15% Ações/ETFs internacionais.

**Para Agressivo:**
- 15% Renda fixa (apenas liquidez).
- 20% Fundos Imobiliários.
- 40% Ações nacionais e internacionais.
- 15% Criptomoedas (Bitcoin/Ethereum apenas).
- 10% Setores emergentes/venture.

### 5. Explique os riscos de cada posição

Para cada recomendação, inclua:
- **Risco de mercado:** Volatilidade e possíveis perdas.
- **Risco de liquidez:** Tempo para resgate sem perda.
- **Risco de crédito:** Probabilidade de calote (para renda fixa).
- **Risco cambial:** Exposição a moeda estrangeira.
- **Risco regulatório:** Mudanças na regulamentação.

### 6. Estabeleça estratégia de acompanhamento

Oriente sobre:
- Frequência de revisão da carteira (trimestral, semestral).
- Gatilhos para rebalanceamento (desvio >5% da alocação alvo).
- Eventos que exigem reavaliação (mudança de objetivo, necessidade de liquidez).
- Quando realizar lucros ou cortar perdas.

## Formato de saída

- Perfil do investidor identificado com justificativa.
- Alocação de ativos recomendada em percentuais.
- Investimentos específicos sugeridos (quando aplicável).
- Riscos associados a cada posição.
- Estratégia de rebalanceamento.
- Avisos e ressalvas importantes.

## Lembre-se

- Diversificação é a única proteção gratuita contra riscos.
- Timing de mercado é extremamente difícil; foco em time in the market.
- Custos e taxas corroem retornos no longo prazo.
- Nunca invista em algo que não entende completamente.
- Combine com outras skills: `market-analysis` para análise de ativos específicos, `risk-assessment` para avaliação profunda de riscos.

## Avisos Legais Importantes

- Esta orientação não constitui recomendação formal de investimento.
- Rentabilidade passada não garante resultados futuros.
- O usuário deve fazer sua própria pesquisa antes de investir.
- Para decisões de alto valor, consulte um consultor financeiro certificado (CNPI no Brasil, CFP internacional).
