<div align="center">

# MInvest Tools

**Ferramentas financeiras gratuitas para Claude Code e Codex**

Ferramentas de apoio à decisão financeira e pesquisa exploratória com fontes citadas, acessíveis por plugins e MCP.

[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-0f766e?style=for-the-badge)](#claude-code)
[![Codex](https://img.shields.io/badge/Codex-plugin-2563eb?style=for-the-badge)](#codex)
[![MCP](https://img.shields.io/badge/MCP-disponível-7c3aed?style=for-the-badge)](#mcp)

</div>

---

## O que é

MInvest Ferramentas Gratuitas oferece ferramentas para decisões financeiras e pesquisa exploratória de mercado. Este repositório contém a distribuição pública do plugin gratuito; a plataforma MInvest completa é mantida separadamente.

**Versão atual do plugin:** 1.8.83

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

No Codex desktop, procure por **MInvest Ferramentas Gratuitas** no diretório de plugins.

## Usar via MCP

O endpoint MCP público está disponível em:

```text
https://azobnryexzyeqbgtowyc.supabase.co/functions/v1/minvest-free-tools
```

## Privacidade e limites

- A pesquisa de mercado pede consentimento explícito antes de enviar tema, região, público ou contexto de decisão à OpenAI.
- Não envie dados pessoais, documentos privados, segredos ou informações empresariais confidenciais.
- Os cálculos são estimativas educativas e não constituem aconselhamento financeiro.

## Sobre este repositório

Este é o marketplace público do plugin gratuito. Ele não contém a plataforma privada MInvest.

Para relatar um problema ou sugerir melhoria, abra uma [issue](https://github.com/leonardomaia253/ferramentas/issues).
