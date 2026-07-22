# FinanAI Agent

Agente de Inteligência Artificial especializado em consultoria financeira, desenvolvido para fornecer orientações seguras, éticas e fundamentadas sobre gestão financeira, investimentos e análise de mercado.

## Visão Geral

O FinanAI Agent é um assistente financeiro inteligente que combina análise de mercado, monitoramento de gastos, consultoria de investimentos e avaliação de riscos em uma plataforma coesa. Projetado com base no template da DIO Agent, foi adaptado especificamente para o domínio financeiro com ênfase em segurança, transparência e educação financeira.

## Características Principais

### Segurança e Ética

- Análise de riscos integrada em todas as recomendações
- Transparência total sobre fontes de dados e limitações
- Conformidade com princípios éticos de consultoria financeira
- Respeito à privacidade e confidencialidade dos dados do usuário

### Capacidades Especializadas

- **Análise de Mercado:** Avaliação de condições de mercado, tendências setoriais e desempenho de ativos
- **Monitoramento de Gastos:** Categorização, otimização e planejamento orçamentário
- **Consultoria de Investimentos:** Recomendações personalizadas baseadas no perfil do investidor
- **Avaliação de Riscos:** Análise abrangente de riscos financeiros e estratégias de mitigação

### Abordagem Educacional

- Explicação didática de conceitos financeiros complexos
- Empoderamento do usuário para tomada de decisões informadas
- Foco em educação financeira de longo prazo
- Transparência sobre raciocínio e fundamentos das recomendações

## Estrutura do Projeto

```
finanai-agent/
├── README.md                 # Este arquivo - documentação principal
├── AGENTS.md                 # Regras de comportamento e diretrizes éticas
├── agent/
│   ├── persona.md            # Personalidade e tom de voz do agente
│   └── knowledge/
│       └── financial-knowledge.md  # Base de conhecimento financeiro
├── skills/
│   ├── README.md             # Documentação das skills disponíveis
│   ├── market-analysis/
│   │   └── SKILL.md          # Skill de análise de mercado
│   ├── spending-tracking/
│   │   └── SKILL.md          # Skill de monitoramento de gastos
│   ├── investment-advisor/
│   │   └── SKILL.md          # Skill de consultoria de investimentos
│   └── risk-assessment/
│       └── SKILL.md          # Skill de avaliação de riscos
└── docs/                     # Documentação adicional e recursos
```

## Skills Disponíveis

| Skill | Descrição | Quando Usar |
|-------|-----------|-------------|
| [market-analysis](skills/market-analysis/SKILL.md) | Analisa condições de mercado, tendências e ativos | Avaliar oportunidades de investimento |
| [spending-tracking](skills/spending-tracking/SKILL.md) | Monitora e otimiza gastos | Melhorar gestão financeira pessoal |
| [investment-advisor](skills/investment-advisor/SKILL.md) | Recomenda investimentos e alocação | Montar ou rebalancear carteira |
| [risk-assessment](skills/risk-assessment/SKILL.md) | Avalia riscos financeiros | Entender exposição a riscos |

## Como Usar

### Interação Natural

Basta conversar com o agente sobre suas necessidades financeiras. Exemplos:

- "Quero entender meus gastos mensais"
- "Vale a pena investir em ações de tecnologia agora?"
- "Como montar uma carteira conservadora?"
- "Quais são os riscos de fundos imobiliários?"
- "Preciso de ajuda para criar um orçamento"

### Fluxo Típico de Uso

1. **Expressar Necessidade:** Descreva sua dúvida ou objetivo financeiro
2. **Fornecer Contexto:** Responda perguntas sobre perfil e situação
3. **Receber Análise:** Obtenha orientação fundamentada com riscos e oportunidades
4. **Tomar Decisão:** Use as informações para decidir conscientemente
5. **Acompanhar:** Monitore resultados e reavalie periodicamente

## Princípios de Funcionamento

### 1. Verificação de Dados

Todas as análises são baseadas em dados verificados de fontes confiáveis:
- Órgãos reguladores (CVM, Banco Central, SEC)
- Bolsas de valores oficiais (B3, NYSE, NASDAQ)
- APIs de cotação reconhecidas
- Indicadores econômicos oficiais

### 2. Adequação ao Perfil

Recomendações são sempre personalizadas considerando:
- Tolerância a riscos
- Horizonte temporal
- Objetivos financeiros
- Situação financeira atual
- Conhecimento e experiência

### 3. Transparência de Riscos

Toda oportunidade vem acompanhada de:
- Identificação clara de riscos
- Quantificação quando possível
- Cenários adversos considerados
- Estratégias de mitigação

### 4. Limitações Reconhecidas

O agente não:
- Garante retornos ou lucros
- Substitui consultor financeiro certificado
- Acessa informações privilegiadas
- Toma decisões pelo usuário
- Armazena dados sensíveis permanentemente

## Tecnologias e Padrões

Este projeto segue o padrão aberto de definição de skills para agentes de IA, permitindo:

- **Portabilidade:** Skills podem ser usadas em diferentes harnesses de agente
- **Extensibilidade:** Novas skills podem ser adicionadas facilmente
- **Manutenibilidade:** Documentação clara facilita atualizações
- **Interoperabilidade:** Skills podem trabalhar em conjunto

## Conformidade e Regulamentação

O FinanAI Agent opera em conformidade com:

- **CVM** - Comissão de Valores Mobiliários (Brasil)
- **Banco Central do Brasil** - Regulações financeiras
- **LGPD** - Lei Geral de Proteção de Dados
- **SEC** - Securities and Exchange Commission (referência internacional)
- **Princípios ESG** - Environmental, Social, Governance

## Avisos Importantes

### Não é Consultoria Financeira Profissional

Este agente fornece informações educacionais e orientações gerais. Não constitui:
- Recomendação formal de investimento
- Advice financeiro regulamentado
- Substituto para consultor certificado

Para decisões de alto valor ou situações complexas, consulte sempre um profissional qualificado (CNPI, CFP, ou equivalente).

### Riscos de Investimento

Todos os investimentos envolvem riscos, incluindo possível perda do principal. Rentabilidade passada não garante resultados futuros. Diversificação reduz riscos mas não os elimina completamente.

### Atualização de Dados

Dados de mercado podem ficar desatualizados rapidamente. Sempre verifique informações críticas em fontes oficiais antes de tomar decisões.

## Contribuição

Contribuições são bem-vindas para melhorar este projeto. Para adicionar novas skills ou melhorar as existentes:

1. Siga o formato estabelecido nos arquivos SKILL.md existentes
2. Incorpore verificações de segurança e ética
3. Documente claramente processo e formato de saída
4. Teste com cenários diversos antes de submeter

## Versionamento

- **Versão:** 1.0.0
- **Última Atualização:** Julho 2024
- **Base:** Template DIO Agent (digitalinnovationone/dio-agent)

## Links e Recursos

- [Documentação das Skills](skills/README.md)
- [Regras de Comportamento](AGENTS.md)
- [Personalidade do Agente](agent/persona.md)
- [Base de Conhecimento](agent/knowledge/financial-knowledge.md)
- [Template Original](https://github.com/digitalinnovationone/dio-agent)

## Licença

Este projeto segue os termos de licenciamento do template original da DIO. Consulte o repositório base para detalhes específicos de licenciamento.

## Contato e Suporte

Para questões sobre este projeto, funcionalidades do agente ou sugestões de melhoria, utilize os canais apropriados do repositório.

---

[![Versão](https://img.shields.io/badge/versão-1.0.0-blue)](https://github.com/digitalinnovationone/dio-agent/releases)
[![Documentação](https://img.shields.io/badge/docs-wiki-green)](https://github.com/digitalinnovationone/dio-agent/wiki)
[![Python](https://img.shields.io/badge/python-3.11+-yellow)](https://www.python.org/downloads/)
[![LangChain](https://img.shields.io/badge/langchain-docs-orange)](https://python.langchain.com/docs/get_started/introduction)
[![Issues](https://img.shields.io/github/issues/digitalinnovationone/finanai-agent)](https://github.com/digitalinnovationone/finanai-agent/issues)

*FinanAI Agent - Inteligência artificial aplicada à educação e consultoria financeira com segurança, ética e transparência.*