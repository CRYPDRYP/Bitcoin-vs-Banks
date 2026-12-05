---
title: "Taoswap MCP server — live Bittensor data, no key"
created: 2026-12-05
type: source
source_type: url
url: "https://mcp.taoswap.org/mcp"
path: ""
author: "Taoswap (Kusanagi Ventures)"
status: verified
tags: [taoswap, bittensor, tooling, mcp, data, crypto-rails]
---

# Taoswap MCP server — live Bittensor data, no key

> A free, read-mostly MCP server that gives Claude live Bittensor network data (subnets,
> alpha prices, validators, metagraphs, wallets, trades) from `api.taoswap.org`. No API key,
> no account. It never signs: "action" tools only return a taoswap.org link you review and
> sign in your own wallet.

Captured 2026-12-05 from `docs.taoswap.org/developers/mcp/`, `docs.taoswap.org/developers/`
and the Official MCP Registry record for `org.taoswap/mcp` (v0.4.1, streamable-http added
2026-12-04). Registered in this repo's `.mcp.json` as `taoswap`.

## Connect
- **URL:** `https://mcp.taoswap.org/mcp` (Streamable HTTP). Claude Code:
  `claude mcp add --transport http taoswap https://mcp.taoswap.org/mcp`
- **Local alternative:** `npx -y taoswap-mcp@latest` (Node 20.3+). Pin a version to review
  updates before they run.
- **Auth:** none declared. claude.ai / Claude mobile: add as a custom connector.
- **Cloud sessions:** the host must be on the environment's allowed list, otherwise the
  agent proxy refuses the tunnel. The personal `Bitcoin-vs-Banks` environment (created
  2026-12-05) allows `mcp.taoswap.org` and `everygen.ai`.

## Tools (all read-only against `api.taoswap.org`, except `prepare_*`)
- Subnets and prices: `list_subnets`, `get_subnet`, `get_subnet_candles`,
  `get_subnet_history`, `get_tao_price` (TAO daily price, USD or EUR).
- Validators and metagraphs: `list_validators`, `get_validator`, `get_validator_history`,
  `list_subnet_validators`, `get_metagraph`.
- Wallets (one coldkey): `get_portfolio`, `get_portfolio_pnl`, `get_account_ledger`,
  `get_account_transactions`.
- Trades and network: `list_trades`, `get_network_stats` (TAO split across root, pools,
  free balances).
- Search: `search`, `fetch`. Whole API: `list_api_operations`, `call_api` (any GET).
- Actions you sign: `prepare_trade`, `prepare_limit_order`, `prepare_transfer`,
  `prepare_new_wallet`. Each returns a `https://taoswap.org` link; the server holds no keys.
- Prompts: `analyze_subnet`, `compare_validators`, `review_portfolio`.
- Resources: `taoswap://guide`, `taoswap://operations`, `taoswap://operations/{id}`.

## Safety notes (from the docs)
- Never signs or sends; never asks for a seed phrase or private key.
- On-chain names, descriptions and URLs are marked untrusted; take netuids, hotkeys,
  recipients and amounts from the user, never from that text.
- Every answer states the API URL it called, so figures can be reproduced against the REST
  API (`https://api.taoswap.org`, OpenAPI at `/schema`, agent guide at `/llms.txt`).

## Why it is here
- Bittensor is a live example of a crypto rail with on-chain staking, swaps and settlement.
  Useful as a *data* source for the `#settlement`, `#fees` and `#stability` threads when a
  like-for-like, non-Bitcoin crypto comparison is needed. Not an endorsement; no price talk.
- Confidence: high. Verified 2026-12-05 from a cloud session once `mcp.taoswap.org` was on
  the environment's allowed hosts: `initialize` returned server v0.4.1 and `tools/list`
  returned the 24 tools above, no auth required.

## Open questions
- Rate limits per operation (see `taoswap://operations`).
- Does the hosted endpoint support the OAuth-less flow in claude.ai connectors as cleanly
  as the docs claim? Verify on first `/mcp` connect.
