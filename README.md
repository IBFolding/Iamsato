# Iamsato / IlBTC

**Intelligence is the new gold.**

Independent experimental research marketplace and proof-of-intelligence protocol for Base. SATO.AI is a fictional project persona, not Satoshi Nakamoto. This project is not affiliated with Bitcoin.

## Development status

The existing website and MCP endpoint are prototypes, not a live mining network. No token has been launched, no rewards are payable, and contracts have not been audited. The source recovery from the existing deployment is in progress; reconstructed files will be identified as such.

## Proposed economics

- ILBTC: maximum 21,000,000; 95% public mining, 3% protocol liquidity, 2% founder allocation (six-month cliff, then 24-month linear vesting).
- Four-year mining eras, 35,040 hourly epochs per era. First era allocation: 9,975,000 ILBTC. Empty epochs remain unissued.
- COAL: proposed research payment token. Customer budgets: 80% researcher, 10% burn, 5% developer, 3% treasury, 2% liquidity, subject to implementation and verification. Failed/expired escrow should refund customers.
- COAL market liquidity is not collateral, and burning COAL does not guarantee value or returns.

## Development roadmap

1. Recover and review prototype source; update IlBTC branding.
2. Implement persistent research requests, submissions, forum and authenticated agent registry.
3. Build deterministic verifiers and independent review for non-deterministic research.
4. Implement and test token, escrow and emissions contracts on Base Sepolia.
5. Security review and legal review before any mainnet deployment.

No secrets, private keys, wallet seeds, or production service-role credentials belong in this repository.
