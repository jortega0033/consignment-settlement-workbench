# Consignment Settlement Workbench

Phase 1 of [the program](https://github.com/jortega0033/consignment-settlement-workbench/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Pay each seller | Split the net amount without losing a cent | The example yields 376 and 375 |
| Handle a refund | Negate the stored entries exactly | Original and reversal sum to zero |
| Check a payout later | Replay and export a revision with its fee and share evidence | Both views show the same signed cents |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable input revisions and saved results. Export includes the input revision and exact output.

Phase 1 uses one currency, up to 100 sellers, 1,000 sale events, and fixed per-sale fee rates. A fixture ledger uses original fictional entries.

### Core method

1. Normalize seller shares and the fee to rational numbers. Calculate the shop fee in whole cents with a declared half-up rule. Allocate the remaining absolute cents across positive shares by flooring exact quotas and handing one cent at a time to the largest fractional remainders. Break equal remainders by seller key.
2. Represent a sale as balanced entries between cash, shop fee and seller payable accounts. Store the exact shares, cent postings, event ID and input revision. A reversal records the exact negation of the original entries atomically. Duplicate event IDs with the same payload reuse the stored result. A conflicting retry or second reversal writes nothing.
3. Replay immutable entries in event order to rebuild balances. Verify sum of debit and credit per event. Compare allocation with a reference that enumerates floor or ceiling choices and chooses the smallest total deviation with the same declared tie rule.

### Data contracts

- Sale has ID, whole gross cents, fee ratio, and sorted seller shares. Posting has immutable entry IDs and integer signed cents.
- Reversal references a posted sale. A settlement result includes account balances, exact quota evidence, and revision IDs.

### Local workflow and failure boundaries

Enter the worked sale, inspect both seller amounts, reverse the sale and export the balanced entries. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. A sale of 1,001 cents at a one-quarter fee gives 250 cents to the shop. Equal sellers A and B get 376 and 375 of the remaining 751 cents. Reversal gives exactly opposite entries.
2. One cent split equally across three sellers goes to the first seller key. Reordering source rows preserves that result.
3. Sending the same sale twice leaves one posting. A changed retry or second reversal leaves all balances unchanged.

Match exact cents and traces for 300 generated sale and reversal histories. The worked sale posts fee 250, seller A 376 and seller B 375.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/consignment-settlement-workbench/issues/1) lists the finish line. Estimated effort is 81 engineer hours.

1. Match exact cents and traces for 300 generated sale and reversal histories. The worked sale posts fee 250, seller A 376 and seller B 375.
2. Verify every event balances, all replays match, and a failed or duplicate request preserves the ledger.
3. In offline Chrome, post the worked sale, inspect the seller split, save and reverse, then reopen and export the same journal.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 CS-01 Define sales, shares and account inputs | The current scaffold | 13 |
| 2 | #3 CS-02 Allocate each cent exactly | #2 CS-01 | 13 |
| 3 | #4 CS-03 Post and reverse balanced entries | #3 CS-02 | 16 |
| 4 | #5 CS-04 Compare the independent settlement reference | #2 CS-01 | 13 |
| 5 | #6 CS-05 Build the shop settlement view | #4 CS-03 | 13 |
| 6 | #7 CS-06 Connect offline replay and statements | #5 CS-04, #6 CS-05 | 13 |

Freeze inputs in CS-01. The engine follows CS-02 and CS-03. Reference work in CS-04 can start after the input format is fixed. The browser and verification tickets bring the results together.
