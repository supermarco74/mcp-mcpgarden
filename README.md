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

Pubblicato il **2026-11-29** come `io.github.supermarco74/mcp-mcpgarden`
(status `active`). Flusso reale (il client `mcp-publisher` citato in
precedenza non esiste più; il registro si alimenta via API):

1. Repository pubblico `supermarco74/mcp-mcpgarden` con `server.json` e
   questo README (il registro verifica che l'utente GitHub controlli lo
   spazio dei nomi `io.github.<utente>/<repo>`).
2. Vincoli dello schema: `description` e `title` **max 100 caratteri**;
   `repository.id` è l'ID numerico del repo GitHub.
3. Pubblicazione:

```bash
# 1) JWT del registry scambiato col token GitHub (scope repo)
JWT=$(curl -sk -X POST -H "Content-Type: application/json" \
  -d "{\"github_token\":\"$GITHUB_TOKEN\"}" \
  "https://registry.modelcontextprotocol.io/v0.1/auth/github-at" \
  | python3 -c "import json,sys;print(json.load(sys.stdin)['registry_token'])")
# 2) publish (valida prima col POST /v0.1/validate, senza auth)
curl -sk -X POST -H "Content-Type: application/json" \
  -H "Authorization: Bearer $JWT" \
  --data-binary @server.json \
  "https://registry.modelcontextprotocol.io/v0.1/publish"
```

Il registro non ospita il codice, solo i metadati: il server resta dove
è, pubblicamente raggiungibile.

## Perché la parte economica è così

Ogni chiamata a pagamento si regola on-chain in USDC, senza account e senza
carta. Il prezzo è in `config.PREZZI` e la sfida 402 che il server
restituisce porta anche i metadati di scoperta (Bazaar), così il servizio
è trovabile dagli agenti che cercano API pagabili.
