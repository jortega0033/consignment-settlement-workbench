# Consignment Settlement Workbench

Independent consignment shop seller settlements. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8851/ in Chrome.

    python -m consignment_settlement_workbench serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline settlement engine with exact allocation, event replay and reversals. Extend it to versioned fee schedules, partial refunds, payout batches and reproducible owner statements.

**Score.** Count wrong cent allocations, unbalanced entries and failed replay checks against an independent reference. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Post an exact consignment split and reverse it safely. Match exact cents and traces for 300 generated sale and reversal histories. The worked sale posts fee 250, seller A 376 and seller B 375. | 81 | [#1](https://github.com/jortega0033/consignment-settlement-workbench/issues/1) |
| 2 | Versioned fee schedules. Sixty historical reruns reproduce the original fees exactly. | 85 | [#9](https://github.com/jortega0033/consignment-settlement-workbench/issues/9) |
| 3 | Partial refunds. Eighty partial-refund sequences preserve line and account balances. | 88 | [#10](https://github.com/jortega0033/consignment-settlement-workbench/issues/10) |
| 4 | Grouped payout batches. Fifty batch fixtures reconcile every seller payable. | 87 | [#11](https://github.com/jortega0033/consignment-settlement-workbench/issues/11) |
| 5 | Backdated corrections. Eighty event corrections replay with the expected ending account balances. | 92 | [#12](https://github.com/jortega0033/consignment-settlement-workbench/issues/12) |
| 6 | Statement export and assurance. Thirty independent statement rebuilds match all totals and sources. | 90 | [#13](https://github.com/jortega0033/consignment-settlement-workbench/issues/13) |

Phase 1 is estimated at 81 engineer hours. The full program is estimated at 523 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/consignment-settlement-workbench/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
