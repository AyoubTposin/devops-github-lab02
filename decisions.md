# Transaction decisions
- APPROVE: Required checks passed.
  - Example: all checks are green and the amount is within the limit.
- VERIFY: A required check is inconclusive, so the transaction needs manual review.
  - Example: the address check timed out, so a person must confirm it.
- DECLINE: The transaction failed a required check.
  - Example: the card was reported stolen, so the payment is refused.
