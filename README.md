# ShelfPilot

ShelfPilot is a hackathon MVP for Celo's `Best Agent on Celo` bounty.

The product is intentionally narrow:

- detect an imminent merchant stockout
- rank suppliers without manual hand-holding
- convert treasury stablecoins into the supplier's preferred local stablecoin
- produce a payment receipt and restored delivery window

This is a stronger Celo story than a generic wallet assistant because the payment is the product. The agent notices a real business risk and moves money in time to stop revenue loss.

## Why this angle

The track is explicitly asking for agents on Celo that use fast, stablecoin-native, real-world payments.

The track is implicitly rewarding:

- agentic commerce, not a chat wrapper
- a reason to use Celo specifically, not any EVM chain
- stablecoin movement tied to business utility
- a short, legible demo that ends on a consequential payment

ShelfPilot is built around those constraints.

## Why it is Celo-native

Celo's official docs emphasize:

- AI agents tied to payments, commerce, and financial coordination
- 1-second block finality and low-cost payments on Celo L2
- a broad local stablecoin ecosystem including USDm and KESm

That makes a merchant restock agent a natural fit. Treasury can sit in USDm, while the supplier can be paid in a local stablecoin like KESm without sending the operator back through bank rails.

Official references used for this repo:

- [Build with AI on Celo](https://docs.celo.org/build-on-celo/build-with-ai/overview)
- [Building dApps on Celo](https://docs.celo.org/build-on-celo)
- [Build with Local Stablecoins](https://docs.celo.org/build-on-celo/build-with-local-stablecoin)

## Demo flow

1. Show the merchant board and the inventory alert.
2. Click `Run ShelfPilot`.
3. Let the agent rank suppliers on ETA, reliability, and currency fit.
4. Show the treasury route from `USDm` to `KESm`.
5. End on the supplier payout receipt and the restored stock coverage.

## Run

```bash
cd /Users/danny/Documents/New\ project/celo_hackathon/backend
python3 server.py
```

Open `http://127.0.0.1:8773`.

## Repo layout

- `backend/data.py` holds the strategy brief, merchant data, supplier scoring, and deterministic execution payloads.
- `backend/server.py` runs the local app and serves the frontend.
- `frontend/` contains the dashboard.
- `skills/shelfpilot_skill.md` is the reusable agent instruction set.
- `contracts/SupplierPaymentReceipt.sol` is a minimal receipt contract for supplier payouts.
- `SUBMISSION_PACKAGE.md` contains copy for the hackathon form.

## What is real vs simulated

Real in this MVP:

- track strategy and product framing
- supplier ranking logic
- stablecoin route planning
- execution trace and receipt structure

Simulated in this MVP:

- supplier quote APIs
- FX fill data
- transaction confirmation
- delivery slot lock

That tradeoff is deliberate. The demo stays deterministic and pitch-safe while still proving the product and the Celo fit.
