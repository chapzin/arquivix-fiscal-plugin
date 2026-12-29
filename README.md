# Arquivix Fiscal (Oráculo Contábil)

Contabilidade brasileira dentro do seu assistente de IA: 67 skills verificadas em fonte oficial (Simples, Presumido, Real, ICMS, IPI, ISS, PIS/Cofins, SPED, folha, eSocial, IRPF, reforma tributária), calculadoras determinísticas e conferência de XML de NF-e/CT-e e de EFD.

O servidor MCP fica em `https://fiscal.arquivix.com/mcp`. O login é pela conta Arquivix (OAuth); não há chave para copiar.

Site: [Oráculo Contábil: IA para contadores](https://fiscal.arquivix.com) · [Como conectar](https://fiscal.arquivix.com/conectar) · [Documentação](https://fiscal.arquivix.com/docs) · [IA na contabilidade](https://fiscal.arquivix.com/inteligencia-artificial-na-contabilidade)

## Claude Code

```
/plugin marketplace add chapzin/arquivix-fiscal-plugin
/plugin install arquivix-fiscal@arquivix
```

Depois rode `/mcp`, escolha `arquivix-fiscal` e entre com a conta Arquivix. O plugin traz também o agente `oraculo-contabil`.

Sem plugin: `claude mcp add --transport http arquivix-fiscal https://fiscal.arquivix.com/mcp`.

## Outros assistentes

| Onde | Como |
|---|---|
| Claude (claude.ai e app) | Configurações → Conectores → Adicionar conector personalizado → `https://fiscal.arquivix.com/mcp` |
| ChatGPT | Configurações → Apps e conectores → Criar → URL `https://fiscal.arquivix.com/mcp`, autenticação OAuth |
| Grok | grok.com/connectors → conector personalizado → `https://fiscal.arquivix.com/mcp` |
| Qualquer cliente MCP | Streamable HTTP em `https://fiscal.arquivix.com/mcp`, OAuth 2.1 com PKCE |

Registro oficial do MCP: `com.arquivix.fiscal/oraculo-contabil`.

## Aviso

As respostas são apoio ao trabalho do contador. Achado de conferência é indício, não autuação; a decisão e a entrega das obrigações continuam com o profissional responsável.
