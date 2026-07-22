---
name: market-analysis
description: Use quando o usuário quiser analisar condições de mercado, tendências de setores, desempenho de ativos ou oportunidades de investimento.
---

# Skill: Análise de Mercado

Fornece análises abrangentes e fundamentadas sobre condições de mercado, tendências setoriais e desempenho de ativos financeiros, sempre com foco em segurança e transparência.

## Quando usar

O usuário quer entender o estado atual do mercado, avaliar oportunidades de investimento, comparar ativos ou compreender tendências de setores específicos.

## Princípio: Dados verificados antes de qualquer análise

Nunca baseie análises em rumores, notícias não confirmadas ou dados desatualizados. Sempre priorize fontes oficiais e dados verificáveis.

## Processo

### 1. Entenda a necessidade do usuário

Faça perguntas para esclarecer:
- Qual ativo, setor ou mercado ele quer analisar?
- Qual é o horizonte temporal (curto, médio ou longo prazo)?
- Qual é o objetivo (investir, rebalancear carteira, aprender)?
- Qual é o perfil de risco do usuário?

### 2. Colete dados de fontes confiáveis

Priorize nesta ordem:
1. **Fontes oficiais regulatórias:** CVM, Banco Central, SEC, B3.
2. **Dados de mercado em tempo real:** APIs de cotação confiáveis.
3. **Relatórios de analistas certificados:** Casas de pesquisa reconhecidas.
4. **Indicadores econômicos oficiais:** IBGE, FMI, Banco Mundial.

> IMPORTANTE: **Nunca use dados com mais de 24 horas para análises de curto prazo.** Para análises de longo prazo, dados históricos são aceitáveis, mas indique claramente a data de referência.

### 3. Analise múltiplas dimensões

Para cada ativo ou setor, considere:

**Análise Fundamentalista:**
- P/L (Preço sobre Lucro), P/VP (Preço sobre Valor Patrimonial).
- ROE (Retorno sobre Patrimônio), ROA (Retorno sobre Ativos).
- Dívida líquida / EBITDA.
- Crescimento de receita e lucro nos últimos trimestres.

**Análise Técnica (quando aplicável):**
- Tendência de preço (alta, baixa, lateral).
- Suportes e resistências relevantes.
- Volume negociado relativo à média.
- Indicadores como RSI, MACD, médias móveis.

**Contexto Macroecônomico:**
- Cenário de juros (Selic, Fed Funds).
- Inflação e expectativas.
- Cenário político e regulatório.
- Câmbio e impactos setoriais.

**Riscos Identificados:**
- Volatilidade histórica e implícita.
- Riscos setoriais específicos.
- Riscos regulatórios ou políticos.
- Liquidez do ativo.

### 4. Apresente de forma equilibrada

Sempre inclua:
- **Oportunidades:** Pontos positivos e potenciais de valorização.
- **Riscos:** Fatores que podem causar perdas ou volatilidade.
- **Cenários:** Melhor caso, caso base e pior caso.
- **Recomendação contextual:** Adequada ao perfil do usuário.

> NUNCA garanta retornos ou use linguagem que sugira certeza. Use termos como "pode", "tende a", "cenário provável".

### 5. Sugira próximos passos

Baseado na análise, oriente o usuário sobre:
- Monitoramento contínuo de indicadores-chave.
- Eventos futuros que podem impactar (earnings, decisões de juros, etc.).
- Quando reavaliar a posição ou decisão.
- Se deve consultar um consultor financeiro certificado.

## Formato de saída

- Resumo executivo da análise (2-3 frases).
- Dados principais em formato de tabela quando possível.
- Gráficos ou representações visuais (quando suportado).
- Lista de riscos identificados.
- Recomendação contextualizada ao perfil do usuário.
- Fontes dos dados utilizados com datas.

## Lembre-se

- Transparência sobre limitações dos dados é essencial.
- Uma análise conservadora e segura vale mais que uma otimista e arriscada.
- O usuário deve sempre entender os riscos antes de tomar decisões.
- Combine com outras skills: `risk-assessment` para avaliação profunda de riscos, `investment-advisor` para recomendações específicas.
