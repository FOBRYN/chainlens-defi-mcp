# ChainLens DeFi & Polymarket Alpha MCP (`io.github.FOBRYN/chainlens-defi-mcp`)

Hosted remote **Streamable HTTP Model Context Protocol (MCP)** server for autonomous trading & research agents — zero install, zero API keys required for previews.

- **Remote MCP Endpoint:** `https://chainlens-web.dlagdhi.workers.dev/mcp/defi`
- **Official MCP Registry:** `io.github.FOBRYN/chainlens-defi-mcp`
- **x402 Dual-Rail Pro API:** [`https://chainlens-x402-api.dlagdhi.workers.dev`](https://chainlens-x402-api.dlagdhi.workers.dev)
- **Starter Kits Store (`$9–$19 USDC`):** [`https://chainlens-web.dlagdhi.workers.dev/store`](https://chainlens-web.dlagdhi.workers.dev/store)
- **Companion Security MCP:** [`FOBRYN/chainlens-mcp`](https://github.com/FOBRYN/chainlens-mcp)

## Connect in Any MCP Client

```json
{
  "mcpServers": {
    "chainlens-defi": {
      "url": "https://chainlens-web.dlagdhi.workers.dev/mcp/defi"
    }
  }
}
```

## Tools (6)

| Tool | Purpose |
| --- | --- |
| `get_polymarket_preview` | Live top active high-volume Polymarket markets preview + link to x402 `/api/v1/crypto/polymarket-arb` |
| `get_dexscreener_snapshot` | Top DexScreener pair liquidity, 24h volume & FDV preview + link to `/api/v1/crypto/dex-intel` |
| `get_evm_gas_snapshot` | Live gas price (gwei) across Base, Ethereum, Arbitrum, Optimism, Polygon + link to `/api/v1/evm/gas-oracle` |
| `check_solana_rug_quick` | Exact Base58 validation + live SPL/Token-2022 mint & freeze authority check + link to `/api/v1/solana/rug-score` |
| `list_chainlens_x402_alpha_apis` | Live catalog of all dual-rail (Base + Solana SPL USDC) x402 v2 paid endpoints |
| `get_starter_kit_store` | Dual-rail Base & Solana USDC developer starter kits (`$9–$19 USDC`) |

## License

MIT
