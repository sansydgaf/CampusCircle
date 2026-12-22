# Swiggy Campus Circle

A campus food network that turns nearby hostel demand into better prices, shared delivery trips and less wasted food.

Built as a concept for **Food for Thought 2.0 (Swiggy)**. This is a student prototype, not a Swiggy product.

## The problem
Students often order alone, even when they share a drop point. In our KIIT survey of 85 students:

| Finding | Share |
|---|---|
| Dropped a cart over price | 78% |
| Would join a nearby pool | 84% |
| Want end-of-day deals | 72% |

## Features
- **Find Your Food Mate:** join a pool for your drop point. The price falls as paid orders arrive (5% at 4, 10% at 7, 20% at 11).
- **Smart Batch:** orders share a rider only if none waits too long. Otherwise the batch splits.
- **Last Call Deals:** eligible unsold food at a lower price, with a quantity limit and expiry lock. Never leftovers.
- **Impact calculator:** test how students, order frequency and live weeks change orders and order value.

## Run it
1. Unzip the folder.
2. Open `index.html` in a modern browser. No installation or internet connection is needed.

## Two-minute demo
1. In Food Mate, pay and join a pool, then add neighbour orders until the price drops.
2. In Smart Batch, raise the Wow! China delay until it gets its own trip.
3. In Last Call, buy a portion and let the 90-second window close.
4. In Impact, adjust the live weeks.

## Built with
HTML, CSS and JavaScript in a single file, with no frameworks.

## Architecture

### Current prototype
Everything runs in the browser, inside `index.html`.

```mermaid
flowchart LR
  U[User input] --> J[JavaScript logic]
  J --> S[In-memory data]
  S --> J
  J --> P[Updated page]
```

- **Interface:** HTML sections for each feature, styled with CSS.
- **Logic:** JavaScript reacts to buttons, menus and sliders.
- **Data:** pool counts and PINs, kept separately for each drop point and food, plus Last Call stock and time left.

### Functions

| Function | What it does |
|---|---|
| `key()` | Identifies the selected drop point and food |
| `pool()` | Gets that pool, creating it with 3 sample orders |
| `off(n)` | Returns the discount for `n` paid orders |
| `mate()` | Redraws the count, discount ladder, price and PIN |
| `batch()` | Sorts orders by ready time and groups those within the waiting limit of the trip's first order |
| `lc()` | Shows stock and time left, and locks buying at zero |
| `reset()` | Restarts Last Call with 5 portions and 90 seconds |
| `impact()` | Calculates orders (students x monthly orders x weeks x 12/52) and order value at 200 rupees each |

### Proposed live system (not built)

```mermaid
flowchart TD
  A[Student app] --> B[Campus Circle backend]
  R[Restaurant dashboard] --> B
  B --> D[(Pools, orders, listings)]
  B --> E[Batching engine]
  E --> F[Delivery partners]
  B --> W[Authorised Swiggy services: checkout and tracking]
```

## What is simulated
Orders, restaurants' offers, prices, payments, PINs and timings are sample data. Data resets on reload. There is no backend, Swiggy or MCP integration, or machine learning model. Smart Batch uses a simple ready-time rule.

## Next steps
- Add a backend for real shared pools and individual orders.
- Collect restaurant timestamps to predict preparation times.
- Check route, ETA, capacity and rider pay before batching.
- Get restaurant, campus, platform, FSSAI and legal approvals before a live pilot.

## Pilot success gates
20%+ join-to-order rate, 40%+ repeat use in 30 days, 90%+ on-time delivery, and rider pay no worse than before.
