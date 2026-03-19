# ShelfPilot Submission Package

## 1. Track breakdown

- Explicit ask:
  - Build an agent on Celo for fast, stablecoin-native, real-world payments.
  - Use Celo as an Ethereum Layer 2, not just as a badge on a generic app.
  - Show genuine utility where money movement matters.
- Implicit reward:
  - Judges want a product that feels obvious on Celo because of local stablecoins and low-cost payment rails.
  - They are more likely to reward an agent that turns an offchain business event into an onchain payment than another assistant UI.
  - The demo should be short, legible, and memorable: a real problem, a payment, and a clear business outcome.
- Standout demo:
  - A merchant will stock out before lunch.
  - ShelfPilot compares suppliers, selects the one that can deliver in time, converts treasury USDm into KESm, and pays the supplier on Celo.
  - The demo ends on a payment receipt and restored stock coverage.

## 2. Winning idea

- Product name: ShelfPilot
- Concept: An autonomous restock-and-pay agent for small merchants that prevents stockouts by paying suppliers instantly in local Celo stablecoins.

## 3. Product definition

- Problem:
  - Small merchants lose revenue when shelves empty, but reordering is still manual and urgent.
  - Supplier currency preference and treasury mismatch slow down the moment that matters.
- One-line concept:
  - ShelfPilot turns inventory risk into a supplier payment on Celo before the shelf goes empty.
- Why it wins this track:
  - The payment is not decorative. It is how the business problem gets solved.
  - Celo's stablecoin stack makes local-currency supplier payouts feel native instead of bolted on.

## 4. MVP scope

- User flow:
  - Merchant treasury starts in USDm.
  - Inventory watcher detects a staple item that will stock out before the lunch rush.
  - ShelfPilot ranks suppliers on ETA, reliability, and wallet readiness.
  - The agent plans a `USDm -> KESm` route on Celo and prepares the payout.
  - The dashboard shows the receipt and the restored delivery window.
- What is built:
  - deterministic supplier scoring
  - treasury route planning
  - payment trace and receipt
  - polished demo UI
  - README and submission assets
- What is simulated:
  - supplier APIs
  - FX fill data
  - transaction confirmation
  - delivery slot reservation

## 5. Architecture

- Frontend:
  - Hackathon implementation is a static dashboard.
  - Production shape maps directly to Next.js plus Tailwind.
- Backend:
  - Hackathon implementation is a zero-dependency Python server.
  - Production shape maps directly to FastAPI.
- Integrations:
  - Celo stablecoins
  - merchant inventory feed
  - supplier quotes and ETA feed
  - wallet signer or relayer in live mode
- Data flow:
  - telemetry -> stockout risk -> supplier ranking -> stablecoin route -> payout receipt

## 6. Code structure

- `backend/data.py`
- `backend/server.py`
- `frontend/index.html`
- `frontend/app.js`
- `frontend/styles.css`
- `skills/shelfpilot_skill.md`
- `contracts/SupplierPaymentReceipt.sol`
- `README.md`
- `SUBMISSION_PACKAGE.md`

## 7. Demo flow

1. Start on the inventory board and point out that cooking oil will stock out in 2.2 hours.
2. Click `Run ShelfPilot`.
3. Explain that the agent ranks suppliers and picks Gikomba Staples because it beats the stockout window and accepts KESm.
4. Show the route from treasury `USDm` to supplier `KESm`.
5. End on the receipt, payment ID, transaction hash, and restored stock coverage.

## 8. Submission content

### Project description

ShelfPilot is an autonomous restock-and-pay agent for small merchants. It watches inventory velocity, detects when a staple product is about to stock out, ranks suppliers by ETA and reliability, then pays the best supplier instantly in their preferred Celo stablecoin. In the core flow, a merchant treasury held in USDm is converted into KESm so a Nairobi supplier can confirm a same-day delivery before revenue is lost.

### One-line pitch

An AI merchant ops agent that prevents stockouts by paying suppliers instantly in local Celo stablecoins.

### 60-second pitch

Most agent demos stop at recommendations. ShelfPilot actually moves money. In our demo, a corner shop is about to run out of cooking oil before the lunch rush. The agent notices the stockout risk, compares supplier offers, and chooses the one that can deliver in 90 minutes. The merchant treasury is held in USDm, but the supplier wants KESm, so ShelfPilot plans the conversion on Celo and executes the payout over Celo's low-cost stablecoin rails. The result is simple and tangible: supplier paid, delivery slot locked, shelf saved. This is what agentic commerce on Celo looks like when the payment is the product.

### Demo script

- This store will stock out before lunch if nobody acts.
- I run ShelfPilot and it ranks three suppliers on ETA, reliability, and currency fit.
- The winner is Gikomba Staples because it can deliver in 90 minutes and accept KESm immediately.
- ShelfPilot converts treasury USDm into KESm and prepares the supplier payout on Celo.
- Now the receipt shows the payment status, delivery confirmation window, and the restored stock coverage.
