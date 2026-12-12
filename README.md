# DeSpell Stocks on Base

DeSpell is a chat-based onchain AI service. With it, you can buy a basket of Coinbase tokenized stocks on Base from one chat line or one tap, and sign once.

- Live app: https://app.despell.io/stocks
- X: [@DeSpellApp](https://x.com/DeSpellApp)
- Built for [Base Stocks Maxxing](https://www.base.org/stocksmaxxing), track: Programmable Stock Markets

This repository has technical documentation only. It holds no application source code.

## Demo

A short demo video is attached to our submission post on X: https://x.com/DeSpellApp/status/2131741391562961264

The demo shows two flows:

1. **[Stocks] tab**: open the Pre-IPO Giants theme bucket (ANTc 50% / SPCXc 50%), choose $10, check the card, and sign once.
2. **One chat line**: type "buy $3 each of Micron, AMD, Palantir on base" and get one card for three stocks. You sign once.

You can also call a theme bucket by name in chat ("buy Pre-IPO Giants $10"). Buckets can be tracked, shared and sold later.

## The problem

On Base, every tokenized stock is its own token with its own liquidity. To buy four of them, you normally find each token, approve it and swap it. That is about twelve steps and a wallet pop-up for almost every one. Most people stop after one stock.

## How it works

```mermaid
flowchart LR
  U["Chat line or [Stocks] tab"] --> P["Bucket plan<br/>stocks and weights"]
  P --> Q["1. Quote each stock<br/>pool / aggregator route<br/>or market-maker RFQ"]
  Q --> C["Bucket card<br/>min. received per stock<br/>not-a-US-person check"]
  C -->|Buy| S["2. Simulate the whole batch<br/>against current chain state"]
  S -->|passed| B["3. One EIP-5792 batch<br/>exact-amount approvals + swaps<br/>Builder Code suffix"]
  S -->|failed| X["Stop: nothing is sent"]
  B --> W["Wallet: 1 signature"]
  W --> R["Receipt check<br/>stocks received<br/>approvals back to zero"]
  Q -. "a quote moved" .-> RQ["4. Requote only that stock<br/>worse than the card? ask again"]
  RQ --> C
```

1. **Quote each stock on its own route.** Each stock in the bucket is quoted on its own. Stocks with a pool on Base use the best pool or aggregator route. Stocks with no pool use a market-maker quote (RFQ) through an aggregator. The card shows each stock's weight, its expected amount and the minimum you will receive.
2. **Simulate before you sign.** When you press Buy, the whole batch is simulated once against the current chain state. If any call would fail, the card stops and nothing is sent.
3. **One batch, one signature.** The approvals and all the swaps go to your wallet as one atomic EIP-5792 batch (`wallet_sendCalls`). Each approval is for the exact amount needed, never unlimited. The calls carry our Base Builder Code as a data suffix (ERC-8021), so the activity is attributed onchain. If a wallet cannot take a batch, it usually signs one summed approval and then one swap per stock.
4. **Requote only what moved.** Sometimes a route provider requotes one stock while the batch is being prepared. When that happens, only that stock is quoted again. If the new quote is more than 0.5% worse than what the card showed, DeSpell stops before signing and asks you to accept the new price.

If a bucket was bought only partway, it stays in **My buckets** with a **Buy** button for each missing stock.

More detail:

- [How a bucket buy works](docs/how-a-bucket-buy-works.md)
- [Safety checks](docs/safety-checks.md)

## What you can do

- **[Stocks] tab**: 43 Coinbase tokenized stocks on Base, as listed on Dec 9, 2026. Each shows its price and 7-day change, and you can sort by volume, top gainers or top losers.
- **Theme buckets**: 8 to start. Big Tech Basket, Following Elon Musk, Jensen's Leather Jacket, Pre-IPO Giants, AI Chips, Memory Supercycle, Crypto Stocks and Meme Stocks.
- **Chat**: buy several named stocks in one line, or call a theme bucket by name.
- **After the buy**:
  - The stocks show up in your portfolio.
  - My buckets tracks each bucket's value since you bought it.
  - You can share a bucket as an image card on X.
  - A sell card sells 25%, 50% or all of a bucket in one batch.

Base has announced 77 tokenized stocks. DeSpell lists only the ones with enough liquidity on Base: a stablecoin pool above a liquidity floor, or market-maker quotes within 2% of the market price. On Dec 9, 2026 that was 43.

## Built during Stocks Maxxing (Nov 5 – Dec 12, 2026)

| Date | Shipped |
|---|---|
| Nov 15 | Stock buckets on Base: batch buy, share, ledger, sell, Builder Code |
| Nov 16 | Default theme buckets |
| Nov 17 | [Stocks] tab with 12 stocks and volume / gainers / losers sorting |
| Nov 18 | Buy the missing stocks of a partly bought bucket |
| Nov 19 | Stock-buy quest that counts proven buys |
| Nov 20 | Stocks in the portfolio, 7-day lines on share images, one summed approval for wallets without batches |
| Nov 26 | X share card for each buy |
| Dec 2 | 12 → 43 stocks; stocks with no pool opened on market-maker quotes; 5 more theme buckets (8 in total) |
| Dec 3 | Requote only the moved stock; buy a theme bucket by name in chat |

DeSpell itself (the chat-based onchain AI service, swaps and bridges) existed before the campaign. The stock features above are new.

## Onchain examples

Two real buys on Base mainnet from the demo, each one transaction from one signature:

- Pre-IPO Giants, 10 USDC → ANTc + SPCXc: [0xbfd45569…9329](https://basescan.org/tx/0xbfd45569c4da725ecf21d7aa5bc3fa9dd552f434a37fed4920c1552caf7d9329)
- $3 each of MUc, AMDc, PLTRc: [0x56f11d0c…dd3c](https://basescan.org/tx/0x56f11d0ce9ee770eb97677866166b4519c341bafe3fcfff5a4078c232e92dd3c)

## Legal

- The stocks shown are Coinbase tokenized stocks on Base. Tokenized stocks do not confer shareholder rights.
- Not available to US persons. Every buy asks the user to confirm they are not a US person or a person the issuer terms prohibit.
- DeSpell is not affiliated with or endorsed by Base, Coinbase or the issuers of these stocks. Company names are used only to identify the tokenized stocks.
- Nothing here is investment advice or an offer to buy or sell any security.
