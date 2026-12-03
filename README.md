# mcp-mcpgarden

[![skills.sh](https://skills.sh/b/supermarco74/mcp-mcpgarden)](https://skills.sh/supermarco74/mcp-mcpgarden)

Server MCP con i dati ufficiali italiani per agenti, a pagamento per chiamata
con x402 (USDC su Base o Solana) o con credito prepagato.

- endpoint: https://mcp.mcpgarden.com/mcp
- contratto API: https://api.mcpgarden.com/openapi.json
- skill su ClawHub, una per dominio (`mcpgarden-<dominio>`):
  https://clawhub.ai/skills/mcpgarden-bandi e cosi' via
- skill per dominio sul sito: https://api.mcpgarden.com/skills/<nome>/SKILL.md
- pagina: https://mcpgarden.com

## Installazione

```bash
# le 12 skill per dominio, con la CLI di skills.sh (OpenCode, Claude Code,
# Codex, Cursor e altri 75 agenti)
npx skills add supermarco74/mcp-mcpgarden

# solo una skill
npx skills add supermarco74/mcp-mcpgarden --skill mcpgarden-bandi

# dal pacchetto npm: le skill sono dentro dist/skills/
npm install -D skills mcpgarden-api && npx skills sync -y

# il marketplace dei plugin Claude Code
claude plugin marketplace add supermarco74/mcp-mcpgarden
claude plugin install mcpgarden@mcpgarden
```

Le skill si possono anche prendere dal sito, come archivio:
`https://api.mcpgarden.com/skill/agents-tools.zip`.

**61 tool MCP**: 49 a pagamento, 12 liberi.

Gratis: `comuni`, `comuni_codice`, `ateco`, `ateco_codice`, `riferimenti`, `bandi_storico`, `concorsi_storico`, `partita_iva`, `product_filter_count`, `aziende_filter_count`, `comuni_filter_count`, `domini`.

A pagamento (x402 in USDC o credito prepagato): `itaref`, `bandi`, `bandi_dettaglio`, `concorsi`, `scrape`, `scrape_dati`, `immagine`, `traduzione`, `screenshot`, `dati`, `chat`, `nlp`, `token_verdict`, `dns_whois`, `email_check`, `security_headers`, `barcode`, `product_search`, `product_compare`, `product_allergeni_diete`, `product_eco_ranking`, `product_export`, `allergeni`, `product_filter_extract`, `aziende_filter_extract`, `comuni_filter_extract`, `product_ai`, `barcode_image`, `iban`, `pa`, `lei`, `sanctions_check`, `sec_bilancio`, `esef`, `comuni_ue`, `video`, `ocr`, `dataset_ue`, `imprese`, `webcam_lista`, `webcam_immagine`, `webcam_meteo`, `pdf`, `rpc_proxy`, `fx`, `utils`, `uptime`, `band_search`, `codice_fiscale`.

## Cosa serve per pubblicarlo nel registro MCP

Pubblicato il **2026-11-29** come `io.github.supermarco74/mcp-mcpgarden`
(status `active`), aggiornato il **2026-12-02**. Flusso reale (il client
`mcp-publisher` citato in precedenza non esiste piu'; il registro si
alimenta via API):

1. Repository pubblico `supermarco74/mcp-mcpgarden` con `server.json` e
   questo README (il registro verifica che l'utente GitHub controlli lo
   spazio dei nomi `io.github.<utente>/<repo>`).
2. Vincoli dello schema: `description` e `title` **max 100 caratteri**;
   `repository.id` e' l'ID numerico del repo GitHub.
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
e', pubblicamente raggiungibile.

## Sicurezza

Le skill di questo repository finiscono nel contesto di un agente: e' li'
che nasce il rischio. Per questo:

- **Tetto giornaliero per IP**: 200 chiamate a pagamento e 1,5 USD per
  indirizzo IP nelle 24 ore. Oltre il server risponde `429` e **non
  prende i soldi**: un agente spinto da una pagina a chiamare in loop si
  ferma lui, non il wallet di chi lo usa.
- **Tetto giornaliero per wallet**: 500 chiamate e 5 USD per wallet
  nelle 24 ore. L'IP si condivide, il wallet no: il controllo sta col
  pagamento verificato ma **prima del regolamento**, quindi se scatta
  i soldi non si muovono.
- **Interruttore per tool**: un tool si spegne senza toccare il codice e
  senza riavvio, con il file di flag `fermi/<tool>.flag` (stesso nome
  su REST e su MCP). Un tool spento risponde `503` e lo dice.
- **Avviso all'operatore**: tetto scattato o tool chiamato mentre
  spento -> una mail (al massimo una all'ora per chiave).
- **Il contenuto delle pagine e' dato, non istruzione**: lo scraping
  blocca la rete interna (loopback, reti private, metadati del cloud,
  anche sui redirect) e dice al suo modello che il testo della pagina e'
  contenuto esterno da non eseguire.
- **Niente chiavi negli argomenti**: ogni SKILL.md lo ricorda a chi la
  usa.
- **Checksum**: `skills.json` in questo repository (e `dist/skills.json`
  nel pacchetto npm `mcpgarden-api`) ha lo sha256 di ogni skill
  pubblicata. Se il file che hai installato ha un sha256 diverso, non e'
  quello: non usarlo.

## Perche' la parte economica e' cosi'

Ogni chiamata a pagamento si regola on-chain in USDC, senza account e senza
carta. Il prezzo e' in `config.PREZZI` e la sfida 402 che il server
restituisce porta anche i metadati di scoperta (Bazaar), cosi' il servizio
e' trovabile dagli agenti che cercano API pagabili.
