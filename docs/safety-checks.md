# Safety checks

DeSpell prepares transactions, and your own wallet signs them. These checks run before and after each stock bucket buy or sell.

| When | Check | If it fails |
|---|---|---|
| Card | Balance is enough for the amount | No card. DeSpell offers a smaller amount or a top-up |
| Card | User confirms they are not a US person or a person the issuer terms prohibit | Buy stays disabled |
| Prepare | The eligibility you confirmed is checked again for this order | The swap is not prepared |
| Prepare | Each approval is for the exact amount its swap needs | Unlimited approvals are never requested |
| Prepare | A requoted stock is at most 0.5% worse than the minimum you last saw | Stops before signing and asks you to accept the new price |
| Before signing | The whole batch is simulated against the current chain state | Stops, and nothing is sent |
| Signing | The batch is sent as one atomic EIP-5792 call | If one call fails, none of them run |
| After | Every approval is read back and must be zero | The buy is not marked complete |
| After | The outcome must be proven by a receipt, a nonce or a user rejection | The run is locked until **Check again** settles it, and it is never resent blindly |

## What DeSpell does not do

- It does not hold your funds or keys. The stock tokens go straight to your wallet.
- It does not sign for you. Every buy and sell needs your wallet's signature.
- It does not offer tokenized stocks to US persons.
- It does not claim shareholder rights. Coinbase tokenized stocks do not confer them.
