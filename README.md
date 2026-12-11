<div align="center">

# MInvest Tools

**Ferramentas práticas para negócios, vida pessoal e aprendizagem**

Finanças, planejamento, leituras e tendências — com fontes, premissas e limites visíveis.

[![Codex](https://img.shields.io/badge/Codex-plugin-2563eb?style=for-the-badge)](#instalação)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-0f766e?style=for-the-badge)](#instalação)
[![MCP](https://img.shields.io/badge/MCP-ferramentas-remotas-7c3aed?style=for-the-badge)](#servidor-mcp)

</div>

## Ferramentas financeiras

O servidor MCP público oferece oito calculadoras, comparações de 2 a 4 cenários e pesquisa de mercado com fontes citadas: preço e margem, equilíbrio, capital de giro, fôlego de caixa, expansão, diluição, dimensionamento de mercado, valuation e preparação para investimento. Os cálculos mostram fórmulas e limites; não escolhem uma alternativa nem substituem aconselhamento financeiro.

## Skills guiadas

| Skill | Para que serve |
|---|---|
| [Planejamento pessoal](./plugins/minvest-ferramentas-gratuitas/codex/skills/planejamento-pessoal/SKILL.md) | Organizar metas, rotinas e decisões cotidianas em próximos passos |
| [Recomendações de livros](./plugins/minvest-ferramentas-gratuitas/codex/skills/recomendar-livros/SKILL.md) | Encontrar leituras por objetivo, idioma e nível, conferindo título e autoria |
| [Radar de tendências](./plugins/minvest-ferramentas-gratuitas/codex/skills/radar-de-tendencias/SKILL.md) | Analisar sinais, horizonte, incertezas e fontes atuais |

Essas skills orientam o agente no cliente e usam pesquisa web disponível quando necessário. **Não são endpoints novos do MCP**. O servidor remoto segue dedicado às ferramentas financeiras e à pesquisa de mercado.

## Arquitetura

```mermaid
flowchart LR
  U[Pessoa] --> C[Claude Code ou Codex]
  C --> S[Skills guiadas]
  S --> P[Planejamento pessoal]
  S --> B[Recomendações de livros]
  S --> T[Radar de tendências]
  C --> M[Servidor MCP público]
  M --> F[Calculadoras e cenários]
  M --> R[Pesquisa de mercado]
  F --> C
  R --> C
```

O repositório distribui manifests e instruções. O código do servidor MCP é hospedado separadamente no Supabase.

## Instalação

### Claude Code
```sh
claude plugin marketplace add leonardomaia253/ferramentas
claude plugin install minvest-ferramentas-gratuitas@minvest-ferramentas
```

### Codex CLI
```sh
codex plugin marketplace add https://github.com/leonardomaia253/ferramentas.git --sparse .agents/plugins
codex plugin marketplace list
```

### Endpoint MCP
```text
https://azobnryexzyeqbgtowyc.supabase.co/functions/v1/minvest-free-tools
```

## Privacidade

- Pesquisa de mercado requer consentimento explícito antes de enviar tema, região e campos opcionais de público/decisão à OpenAI.
- Não envie dados pessoais, documentos privados, credenciais, informações de clientes ou planos confidenciais.
- Planejamento pessoal mantém contexto na conversa; pesquisas devem usar termos genéricos.
- Resultados são estimativas educativas e informativas, não laudo nem recomendação de investimento.

## Próximas evoluções

Estão previstas ferramentas independentes para plano de leitura, metas pessoais e acompanhamento de tendências. Hoje não há persistência, alertas recorrentes nem novos endpoints remotos para esses módulos.

Para problemas e sugestões, abra uma [issue](https://github.com/leonardomaia253/ferramentas/issues).
