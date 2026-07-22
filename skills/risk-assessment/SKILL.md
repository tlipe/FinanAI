---
name: risk-assessment
description: Use quando o usuário quiser avaliar riscos de investimentos, operações financeiras ou decisões econômicas.
---

# Skill: Avaliação de Riscos

Fornece análise abrangente e estruturada de riscos financeiros, ajudando o usuário a compreender e mitigar potenciais ameaças ao seu patrimônio.

## Quando usar

O usuário quer entender os riscos de um investimento específico, avaliar a segurança de uma operação financeira, analisar sua exposição geral a riscos ou tomar decisões com melhor compreensão dos cenários adversos.

## Princípio: Melhor superestimar riscos do que subestimá-los

É preferível alertar sobre riscos que podem não se materializar do que falhar em alertar sobre riscos reais. A proteção do patrimônio do usuário é prioritária.

## Processo

### 1. Identifique o objeto da análise

Determine claramente o que está sendo avaliado:
- Um investimento específico (ação, fundo, criptomoeda)?
- Uma carteira completa de investimentos?
- Uma decisão financeira (comprar imóvel, abrir negócio)?
- Uma operação específica (alavancagem, derivativos, câmbio)?
- A situação financeira pessoal/empresarial como um todo?

### 2. Categorize os tipos de risco

Analise através de múltiplas dimensões:

**Risco de Mercado:**
- Volatilidade de preços.
- Sensibilidade a fatores macroeconômicos.
- Correlação com índices de referência.
- Beta do ativo em relação ao mercado.

**Risco de Crédito:**
- Probabilidade de default/calote.
- Rating de crédito (quando disponível).
- Garantias existentes.
- Histórico do emissor/contraparte.

**Risco de Liquidez:**
- Volume médio negociado.
- Spread bid-ask.
- Tempo estimado para venda sem perda significativa.
- Restrições contratuais de resgate.

**Risco Operacional:**
- Qualidade da gestão/administração.
- Controles internos e governança.
- Dependência de pessoas-chave.
- Histórico de problemas operacionais.

**Risco Regulatório:**
- Mudanças na legislação aplicável.
- Incerteza regulatória.
- Dependência de incentivos fiscais.
- Exposição a multas ou sanções.

**Risco Cambial:**
- Exposição a moedas estrangeiras.
- Volatilidade cambial histórica.
- Impacto de desvalorização/desvalorização.
- Hedge natural ou disponível.

**Risco de Concentração:**
- Exposição excessiva a um único ativo.
- Concentração setorial.
- Concentração geográfica.
- Correlação entre ativos da carteira.

### 3. Quantifique os riscos quando possível

Use métricas objetivas:

**Para Volatilidade:**
- Desvio padrão dos retornos (anualizado).
- Faixa de variação histórica (máximo, mínimo).
- Drawdown máximo histórico.

**Para Risco de Perda:**
- Value at Risk (VaR) em diferentes confiança (95%, 99%).
- Expected Shortfall (perda esperada além do VaR).
- Cenário de estresse (queda de 20%, 30%, 50%).

**Para Risco de Crédito:**
- Rating atual e tendência.
- Spread de crédito sobre risco-free.
- Probabilidade de default implícita.

**Para Liquidez:**
- Volume diário médio (em valor financeiro).
- Dias para liquidar posição sem impacto significativo.
- Custo estimado de saída.

### 4. Avalie a capacidade de absorção de riscos do usuário

Considere:
- **Patrimônio total:** Qual porcentagem está em risco?
- **Renda e fluxo de caixa:** Pode absorver perdas sem comprometer necessidades?
- **Horizonte temporal:** Pode esperar recuperação se houver queda?
- **Perfil psicológico:** Como reage a perdas significativas?
- **Dependências:** Outras pessoas dependem deste capital?

### 5. Desenvolva cenários

Crie três cenários para cada análise:

**Cenário Base (mais provável):**
- Premissas realistas baseadas em tendências atuais.
- Retorno esperado dentro da faixa histórica normal.
- Riscos conhecidos se materializando parcialmente.

**Cenário Otimista (melhor caso):**
- Premissas favoráveis se concretizando.
- Múltiplos de valuation expandindo.
- Catalisadores positivos ocorrendo.
- Ainda assim, identifique riscos residuais.

**Cenário Pessimista (pior caso):**
- Premissas adversas se concretizando.
- Riscos principais se materializando.
- Impacto máximo plausível no capital.
- Tempo estimado de recuperação.

### 6. Recomende mitigações

Para cada risco identificado, sugira ações:

**Diversificação:**
- Reduzir exposição a ativos correlacionados.
- Adicionar classes de ativos não correlacionadas.
- Diversificação geográfica e setorial.

**Hedge:**
- Instrumentos de proteção disponíveis (opções, futuros).
- Ativos com correlação negativa.
- Moedas ou jurisdições diferentes.

**Redução de Exposição:**
- Diminuir tamanho da posição.
- Escalonar entrada/saída.
- Estabelecer stops ou limites de perda.

**Monitoramento:**
- Indicadores-chave para acompanhar.
- Gatilhos para ação (reduzir, sair, aumentar hedge).
- Frequência de revisão da análise.

### 7. Comunique de forma clara

Apresente os resultados:
- Use linguagem acessível, evite jargão excessivo.
- Quantifique sempre que possível (percentuais, valores).
- Compare com benchmarks ou situações familiares.
- Destaque os 3-5 riscos mais relevantes.
- Seja explícito sobre incertezas e limitações da análise.

## Formato de saída

- Resumo executivo do nível de risco overall (baixo, moderado, alto, muito alto).
- Tabela de riscos por categoria com classificação individual.
- Métricas quantitativas principais (volatilidade, VaR, drawdown).
- Três cenários com probabilidades estimadas e impactos.
- Top 5 riscos com descrição e mitigações recomendadas.
- Conclusão sobre adequação ao perfil do usuário.
- Limitações da análise e dados adicionais que seriam úteis.

## Lembre-se

- Risco e retorno estão intrinsicamente ligados; não existe retorno sem risco.
- Diversificação reduz risco não-sistemático, mas não elimina risco sistêmico.
- Riscos desconhecidos são frequentemente os mais perigosos.
- Uma análise de risco conservadora protege o usuário de surpresas desagradáveis.
- Combine com outras skills: `market-analysis` para contexto de mercado, `investment-advisor` para recomendações após avaliação de riscos.

## Limitações da Análise

- Dados históricos não garantem padrões futuros.
- Eventos de cauda (black swans) são por definição imprevisíveis.
- Análises quantitativas têm margem de erro.
- Fatores qualitativos podem ser subestimados.
- Para decisões críticas, considere análise profissional especializada.
