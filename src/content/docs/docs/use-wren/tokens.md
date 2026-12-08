---
title: Manage tokens
description: Find tokens, manage custom token details, and check price coverage in Wren.
sidebar:
  label: Tokens
  order: 3
---

Wren checks the selected account's balances on connected networks. Token entries control display. They do not change assets on the network.

Balance scans use Wren's token catalog, custom tokens, tokens known to the account, and Yearn assets used by Earn. Catalog discovery covers verified chains, including Base and Robinhood Chain. Discovered non-zero balances become known to the selected account. Wren does not create zero balances for unknown tokens.

Monitored incoming ERC-20 transfers can also reveal unknown tokens. Wren checks the balance and token details through your configured RPC before adding a discovered non-zero balance.

## Find tokens

1. Open **Control center** → **Tokens** → **Find tokens**.
2. Select a saved **Account** and a connected **Network**.
3. Under **Look in**, select **Recent activity** or **Token catalog**.
4. Select **Find tokens**.
5. Check each contract address and balance.
6. Select **Add** for tokens you want to track.

**Recent activity** checks incoming transfers seen by Wren in the past seven days. **Token catalog** checks catalog tokens through your RPC. This is not a complete account history. Select **Check next page** when available, or **Check again** to repeat the lookup. A partial result means some tokens could not be checked.

### Look up tokens with Alchemy

Alchemy lookup supports Base and Robinhood Chain. It shares your IP address, selected wallet address, network, and API key with Alchemy. Wren checks the results through your configured RPC.

1. Add your own Alchemy API key under [Settings → Advanced](/docs/use-wren/settings/#token-lookup).
2. Open **Find tokens** and select the account and network.
3. Under **Look in**, select **Alchemy**.
4. Select **Look up tokens**.
5. Check each contract address and balance before selecting **Add**.
6. Select **Load more** for another page, or **Start new lookup** to begin again.

## Add a custom token

1. Open **Control center**.
2. Select **Tokens**.
3. Select **Add New Token**.
4. Select a network.
5. Enter the token contract in **Token contract address**.

Wren checks a valid contract address. If the check succeeds, Wren shows **Token details detected.** and opens **Token details**. If the check fails, Wren shows **Token details could not be verified. Enter the details manually.**

Check the contract address and network before you continue. Do not use a name or symbol as proof that the contract is correct.

Complete the token details:

1. Check or enter **Token name**.
2. Check or enter **Symbol**.
3. Enter **Decimals** as a whole number from `0` to `255`.
4. Optionally enter a **Logo URI**.
5. Select **Add token**.

You can also select **Add token** from an account's expanded **Balances** view.

The button shows **Complete token details** until the required fields are valid. Wren saves the token for the current profile. A custom token is not a transaction and does not require a signature.

If no network is enabled, Wren shows **No enabled networks**. Select **Open Networks**, enable the required network, and return to the token form.

## Review or edit a custom token

1. Open **Control center**.
2. Select **Tokens**.
3. Expand the token with **Expand _SYMBOL_ token on chain _CHAIN ID_**.
4. Select **Edit token**.
5. Check the contract address, network, name, symbol, decimals, and logo URI.
6. Select **Save**.

Select **Copy _SYMBOL_ token address** when you need the saved contract address. Wren changes the button to **Address Copied** for a short time.

## Remove a custom token

1. Open **Control center**.
2. Select **Tokens**.
3. Expand the token.
4. Select **Remove token**.
5. Check the message: **This removes the custom token from Wren. On-chain assets are not affected.**
6. Select **Remove token** again.

Select **Cancel** if you do not want to remove the entry. Removal deletes the custom entry. It does not transfer, burn, or hide the asset.

You cannot hide an individual discovered token. Removing custom details does not hide a token known to the account or found by a balance scan.

Curated Yearn assets and share tokens are tracked for Earn. They are not custom tokens. A non-zero balance can appear in the account balances and **Send** without an entry in **Tokens**.

## USD values and missing prices

Wren requests USD quotes from DefiLlama for native currencies and tracked tokens. GeckoTerminal supplies Robinhood Chain token prices and missing quotes on Ethereum, Optimism, Gnosis, Polygon, Base, Arbitrum, and Katana.

GeckoTerminal quotes use the eligible pool with the most USD liquidity. Wren checks up to 200 pools. A pool needs at least $10,000 in liquidity and trading activity in the last 24 hours. Quotes are cached for five minutes. Pool selection lasts up to 30 minutes.

Requests go directly from your desktop. Price services receive your IP address, network IDs, and token IDs, but no wallet address or balance. Wren spaces requests out and resumes queued lookups after provider rate limits.

Prices appear as lookups finish. If a pool page fails, Wren keeps the best eligible quote found and retries after five minutes. Missing quotes keep the last known value, when available. GeckoTerminal quotes do not show a 24-hour percentage change.

Wren does not calculate a USD value from a token name, symbol, balance, or **Logo URI**. A missing price does not mean that an asset is worth zero. USD values are display data, not a valuation or a recommendation.
