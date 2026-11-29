# mcp-mcpgarden

Server MCP con i dati ufficiali italiani per agenti, a pagamento per chiamata
con x402 (USDC su Base o Solana) o con credito prepagato.

- endpoint: https://mcp.mcpgarden.com/mcp
- contratto API: https://api.mcpgarden.com/openapi.json
- skill per ClawHub: https://api.mcpgarden.com/skill/SKILL.md
- pagina: https://api.mcpgarden.com

**Tool** (12): `itaref`, `bandi` e `chat` a pagamento; `comuni`,
`comuni_codice`, `ateco`, `ateco_codice`, `riferimenti`, `giudizio`,
`bandi_storico`, `mercato`, `partita_iva` liberi.

## Cosa serve per pubblicarlo nel registro MCP

1. Creare un repository pubblico con questi file (`server.json` e questo
   README).
2. Sostituire `supermarco74` in `server.json` con l'utente GitHub e
   `mcp-mcpgarden` con il nome del repository: il nome deve essere
   `io.github.<utente>/<repo>` e il registro verifica che ne controlliamo
   lo spazio dei nomi.
3. Pubblicare con il client ufficiale:

```bash
npx @modelcontextprotocol/mcp-publisher@latest publish
```

Il registro non ospita il codice, solo i metadati: il server resta dove
è, pubblicamente raggiungibile.

## Perché la parte economica è così

Ogni chiamata a pagamento si regola on-chain in USDC, senza account e senza
carta. Il prezzo è in `config.PREZZI` e la sfida 402 che il server
restituisce porta anche i metadati di scoperta (Bazaar), così il servizio
è trovabile dagli agenti che cercano API pagabili.
