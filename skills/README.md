# Skills do FinanAI Agent

## O que é uma skill

Uma **skill** é um guia passo a passo que ensina o agente a executar uma tarefa específica bem feita. Em vez de deixar o agente improvisar, a skill dá um processo claro a seguir.

Cada skill fica em uma pasta com um arquivo `SKILL.md`. Este formato segue padrões estabelecidos para definição de habilidades de agentes de IA.

## Como o agente usa as skills

O usuário não precisa "chamar" a skill explicitamente. Basta conversar de forma natural sobre suas necessidades financeiras. O agente identifica automaticamente qual skill é mais relevante e a aplica por trás dos panos.

Por exemplo:
- Se o usuário diz "quero entender meus gastos", o agente usa a skill de monitoramento de gastos.
- Se o usuário pergunta "vale a pena investir em ações agora?", o agente usa análise de mercado e consultoria de investimentos.
- Se o usuário diz "tenho medo de perder dinheiro", o agente usa avaliação de riscos.

## Skills disponíveis

| Skill | Para que serve | Exemplo de uso |
|-------|----------------|----------------|
| [market-analysis](market-analysis/SKILL.md) | Analisar condições de mercado, tendências setoriais e desempenho de ativos | "Como está o mercado de tecnologia hoje?" |
| [spending-tracking](spending-tracking/SKILL.md) | Monitorar, categorizar e otimizar gastos pessoais ou empresariais | "Quero saber para onde meu dinheiro está indo" |
| [investment-advisor](investment-advisor/SKILL.md) | Fornecer recomendações de investimentos e alocação de carteira | "Onde devo investir minha reserva?" |
| [risk-assessment](risk-assessment/SKILL.md) | Avaliar riscos de investimentos, operações ou decisões financeiras | "Quais são os riscos desse investimento?" |

## Princípios de Design das Skills

### 1. Segurança Incorporada

Cada skill inclui verificações de segurança e alertas de risco como parte integral do processo, não como adição posterior.

### 2. Adaptabilidade ao Contexto

As skills são flexíveis o suficiente para se adaptar a diferentes perfis de usuário, situações financeiras e níveis de conhecimento.

### 3. Transparência Processual

Cada skill documenta claramente seu processo, permitindo que o agente explique ao usuário como chegou às conclusões.

### 4. Integração entre Skills

As skills são projetadas para trabalhar em conjunto. Uma análise completa pode envolver múltiplas skills sequencialmente.

### 5. Base em Melhores Práticas

Cada skill incorpora princípios reconhecidos de planejamento financeiro, análise de investimentos e gestão de riscos.

## Como usar cada skill

### market-analysis

Use quando precisar de:
- Análise de setores específicos da economia.
- Avaliação de desempenho de ações, fundos ou outros ativos.
- Compreensão de tendências de mercado e fatores macroeconômicos.
- Comparação entre diferentes oportunidades de investimento.

A skill seguirá um processo de coleta de dados verificados, análise multifatorial e apresentação equilibrada de oportunidades e riscos.

### spending-tracking

Use quando precisar de:
- Entender padrões de gastos pessoais ou empresariais.
- Identificar oportunidades de economia.
- Criar orçamentos realistas e sustentáveis.
- Estabelecer metas de poupança e acompanhamento.

A skill ajudará a categorizar gastos, identificar desperdícios e criar planos de ação para melhoria financeira.

### investment-advisor

Use quando precisar de:
- Recomendações de investimentos adequadas ao perfil.
- Montagem ou rebalanceamento de carteira.
- Compreensão de diferentes classes de ativos.
- Orientação sobre alocação estratégica de recursos.

A skill primeiro avaliará o perfil do investidor, então recomendará alocações específicas com explicação de riscos e expectativas.

### risk-assessment

Use quando precisar de:
- Avaliação detalhada de riscos de um investimento.
- Análise de exposição geral a riscos financeiros.
- Compreensão de cenários adversos e impactos potenciais.
- Estratégias de mitigação e proteção de patrimônio.

A skill analisará múltiplas dimensões de risco, quantificará exposições e recomendará ações de mitigação.

## Combinação de Skills

Para análises completas, o agente frequentemente combina múltiplas skills:

**Exemplo 1: Avaliação de Investimento**
1. `market-analysis` - Analisa o ativo e contexto de mercado.
2. `risk-assessment` - Avalia riscos específicos do investimento.
3. `investment-advisor` - Recomenda alocação baseada no perfil.

**Exemplo 2: Planejamento Financeiro Pessoal**
1. `spending-tracking` - Analisa gastos e capacidade de poupança.
2. `risk-assessment` - Avalia tolerância e necessidade de riscos.
3. `investment-advisor` - Recomenda alocação da poupança.

**Exemplo 3: Rebalanceamento de Carteira**
1. `market-analysis` - Analisa desempenho atual dos ativos.
2. `risk-assessment` - Avalia riscos atuais da carteira.
3. `investment-advisor` - Recomenda ajustes de alocação.

## Criação de Novas Skills

Para expandir as capacidades do FinanAI Agent, novas skills podem ser criadas seguindo este modelo:

1. **Identifique a Necessidade:** Qual gap de capacidade a skill preenche?
2. **Defina o Gatilho:** Quando esta skill deve ser ativada?
3. **Estabeleça o Processo:** Quais passos o agente deve seguir?
4. **Incorpore Segurança:** Quais verificações e alertas são necessários?
5. **Defina o Formato de Saída:** Como os resultados devem ser apresentados?
6. **Documente em SKILL.md:** Crie arquivo na pasta `skills/nome-da-skill/`.

## Manutenção e Atualização

As skills devem ser revisadas periodicamente para:
- Incorporar mudanças regulatórias no mercado financeiro.
- Atualizar referências a produtos e serviços financeiros.
- Refinar processos baseado em feedback e resultados.
- Adicionar novas classes de ativos ou instrumentos financeiros.

---

*Para detalhes completos sobre comportamento e ética do agente, consulte `AGENTS.md`. Para a personalidade e tom de voz, consulte `agent/persona.md`.*
