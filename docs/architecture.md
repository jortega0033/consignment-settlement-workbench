# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `consignment_settlement_workbench/server.py` | CS-01 | Loopback entry point and static resource allowlist. |
| `consignment_settlement_workbench/contracts.py` | CS-01 | Define sales, shares and account inputs. |
| `consignment_settlement_workbench/allocation.py` | CS-02 | Allocate each cent exactly. |
| `consignment_settlement_workbench/ledger.py` | CS-03 | Post and reverse balanced entries. |
| `consignment_settlement_workbench/oracle.py` | CS-04 | Compare the independent settlement reference. |
| `consignment_settlement_workbench/browser.py` | CS-05 | Build the shop settlement view. |
| `consignment_settlement_workbench/verification.py` | CS-06 | Connect offline replay and statements. |

The input module freezes data shapes used by the engine. Tests compute expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
