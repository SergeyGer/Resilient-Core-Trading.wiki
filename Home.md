# Resilient Core Trading

A synthetic EUR/USD execution venue that lets an operator trace a retried client order to its
original fills, recover the book after a process failure and reconcile the buyer's session
turnover. The reference incident is a buyer whose trade commits while its reply is lost; the
system must distinguish two genuine partial fills from a repeated delivery and show exactly
what counts against the post-trade limit.

## Guided tour

| Guide | What it covers |
| --- | --- |
| [Market Context and Relevance](Market-Context) | The spot FX domain, trading life cycle, terminology and why the project matters |
| [Overview and Streaming Demo](Overview-and-Streaming-Demo) | The acceptance trade, what the demo proves and how to reproduce it |
| [Domain and Units](Domain-and-Units) | Integer ticks, lots, cents, matching rules and the canonical book hash |
| [Architecture and Contracts](Architecture-and-Contracts) | Writer model, journal, snapshots, events and the API surface |
| [Architecture Decisions](Architecture-Decisions) | The ADRs that constrain future changes |
| [Analyst and AI Extensions](Analyst-and-AI-Extensions) | ML Sentinel and the local incident assistant |
| [SRE and Failure Drills](SRE-and-Failure-Drills) | Failure matrix, readiness, evidence and verdict semantics |
| [Deployment and Releases](Deployment-and-Releases) | Compose profiles, Make commands and the release process |

## Repository

Source, contracts, fixtures, failure tests and release evidence live in
[SergeyGer/Resilient-Core-Trading](https://github.com/SergeyGer/Resilient-Core-Trading).
The binding development and acceptance specification is versioned under
[docs/specification](https://github.com/SergeyGer/Resilient-Core-Trading/tree/main/docs/specification).
Work is tracked as [issues](https://github.com/SergeyGer/Resilient-Core-Trading/issues) and
shipped as tagged releases with attached evidence.

The repository files are the editable source of these pages. Publish updates with
`scripts/sync_wiki.sh`; do not edit the Wiki in the browser.
