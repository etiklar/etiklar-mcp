# Etiklar MCP connector

Check food supplement copy against EU health-claim rules from Claude, Cursor or any other MCP client.

The Etiklar MCP server is public and read-only. It needs no account and no API key.

Endpoint (Streamable HTTP): `https://etiklar.com/api/etiklar/mcp`

## Tools

| Tool | What it does |
| --- | --- |
| `check_eu_health_claims` | Checks pasted product copy, labels, ads or social posts in French, Italian or German. Returns each problem sentence with its legal basis and a compliant rewrite. |
| `lookup_eu_register_432` | Returns the exact authorised claims of Regulation (EU) 432/2012 for a nutrient or substance, with the conditions of use and the 15% NRV threshold. |
| `scan_supplement_product_page` | Audits a live product page of a supplement shop in France, Italy or Germany. |
| `check_eu_compliance_readiness` | Lists what a launch needs in each market: DGCCRF and Compl'Alim in France, Ministero della Salute in Italy, BVL in Germany. |

## Add the connector

Claude Code:

```
claude mcp add --transport http etiklar https://etiklar.com/api/etiklar/mcp
```

Cursor (`.cursor/mcp.json`) and other clients that read an `mcpServers` file:

```json
{ "mcpServers": { "etiklar": { "url": "https://etiklar.com/api/etiklar/mcp" } } }
```

Test from a terminal:

```
curl -s -X POST https://etiklar.com/api/etiklar/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## En français

Le connecteur MCP d'Etiklar vérifie vos textes de compléments alimentaires (fiches produits, étiquettes, publicités) au regard du règlement (CE) 1924/2006 et du registre de l'UE des allégations de santé (règlement 432/2012), directement depuis Claude ou Cursor. Pour faire vérifier chaque semaine toutes les pages de votre boutique : [etiklar.com/fr](https://etiklar.com/fr/).

## Links

- [Etiklar](https://etiklar.com/fr/)
- [Registre des allégations de santé autorisées](https://etiklar.com/fr/allegations/)
- Contact: matt@etiklar.com
