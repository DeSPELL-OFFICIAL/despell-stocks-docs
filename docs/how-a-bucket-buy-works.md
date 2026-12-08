# How a bucket buy works

A **bucket** is a weighted basket of Coinbase tokenized stocks on Base, for example Pre-IPO Giants: ANTc 50% / SPCXc 50%. You pay in USDC on Base. The stock tokens arrive in your own wallet, because DeSpell never holds your funds.

## 1. From intent to a card

There are three ways in:

- Pick a bucket in the [Stocks] tab, then follow it and choose an amount.
- Type the stocks in chat: "buy $3 each of Micron, AMD, Palantir on base".
- Call a theme bucket by name in chat: "buy Pre-IPO Giants $10".

All three end at the same **bucket card**. It shows:

- what goes out: USDC and the amount
- what comes in: each stock with its weight, its expected amount and its minimum received
- the route providers
- the tokenized-stock disclosure and a "not a US person" checkbox

Nothing is sent until you check the box and press **Buy**.

If your USDC balance is too low, DeSpell says so instead of making a card, and offers a smaller amount.

## 2. Quotes

Each stock is quoted separately for your wallet and amount:

- If the stock has a pool on Base, DeSpell uses the best pool or aggregator route.
- If the stock has no pool, DeSpell uses a market-maker quote (RFQ) through an aggregator.

A stock is listed in the [Stocks] tab only when one of two things is true:

- It has a stablecoin pool on Base above a liquidity floor.
- Market-maker quotes for it, at both $20 and $200, come within 2% of the market price.

Each live quote is checked against the same band. That is why the list (43 on Dec 9, 2026) is shorter than the 77 stocks Base has announced.

## 3. Preparing the batch

When you press Buy, DeSpell prepares one swap per stock. It checks the eligibility you confirmed on the card again. It adds an approval for each swap, for the exact amount that swap needs.

A route provider may requote a stock while the batch is being prepared. If that happens, only that stock is prepared again, up to twice. If the new minimum is more than 0.5% worse than the one you last saw, the card stops before signing and asks you to accept the new price.

## 4. Simulation

The whole batch is simulated once against the current chain state, in the same order it will run. The simulation must pass before the wallet is asked to sign. If it fails, the card says why (for example, not enough balance or gas), and nothing is sent.

## 5. One signature

If your wallet supports EIP-5792, the approvals and swaps go out as one atomic batch (`wallet_sendCalls` with atomic execution required). You sign once and get one transaction.

If your wallet does not support batches, it usually signs one approval for the summed amount, then one swap per stock. Otherwise it signs one approval and one swap per stock.

The calls carry DeSpell's Base Builder Code as an ERC-8021 data suffix.

## 6. After the transaction

When the receipt arrives, DeSpell checks two things:

- what each stock leg actually delivered
- that every approval it granted is back to zero

A buy is marked complete only when both checks pass. If the outcome cannot be proven (for example, the receipt is late), the buy is locked instead of retried. A **Check again** step reads the receipt, the pending nonce and the allowances to settle it.

If only some stocks were bought, the bucket stays in **My buckets** with a **Buy** button for each missing stock.

## 7. Selling

Selling a bucket uses the same path in reverse. Pick 25%, 50% or All on the sell card. Only that bucket's share of each stock is sold back to USDC. The batch is simulated, then signed once.
