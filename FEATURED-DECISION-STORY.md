# Featured product decision: approval is not booking confirmation

**Portfolio format:** Reconstructed decision narrative; not an employer decision or claim of a shipped feature.

## Context
Corporate travel involves employees, arrangers, approvers, operations, finance and external suppliers. A request can be approved internally while supplier booking or ticketing remains pending. Collapsing these states creates misleading status and unsafe retry behaviour.

## Decision question
How should the product represent and recover from a supplier booking attempt when the supplier response is delayed or unknown?

## Options and trade-offs
1. **Single approved/failed status:** simple, but hides supplier uncertainty.
2. **Blind retry:** may recover transient errors, but risks duplicate transactions.
3. **Explicit lifecycle and reconciliation:** adds states and operations tooling, but preserves transaction integrity and status accuracy.

**Selected:** explicit lifecycle and reconciliation. Approval, supplier booking, ticketing and cancellation remain distinct. An ambiguous timeout is surfaced as unknown and reconciled before another create attempt.

## MVP boundary
Include policy checks, approval routing, booking initiation, idempotency, clear state display and an operations reconciliation queue. Defer predictive spend insights, autonomous supplier switching and AI itinerary recommendations. Keep human approval for policy exceptions.

## Proposed measures
| Outcome | Measure | Baseline approach |
|---|---|---|
| Trustworthy status | Status comprehension in usability tests | Task-based prototype test |
| Fewer duplicates | Duplicate confirmed bookings / total confirmed | Supplier reconciliation records |
| Faster recovery | Median time to reconcile unknown outcomes | Timestamped operations queue |
| Lower support burden | Booking contacts / booking attempts | Categorised support tickets |

Set targets only after baseline data and customer expectations are established.

## Assumptions to validate
Supplier APIs expose lookup/reconciliation; users value accurate status; operations can own an exception queue; idempotency keys can be retained for a provider-specific window.

## Validation
Interview travellers, arrangers and operations; map exceptions; validate supplier capabilities; prototype the state model; test comprehension; pilot with one supplier; compare baseline and pilot measures.

## What this demonstrates
Problem framing, stakeholder needs, alternatives, trade-offs, MVP scope, dependencies, risk controls and measurable validation. This is a reconstructed portfolio exercise, not a claim of a specific shipped feature or employer decision.
