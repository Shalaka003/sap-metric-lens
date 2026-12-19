# Metric lens · SAP

**Ask what “sales” means before showing a number.** An analyst selects the business definition in the answer itself. The amount, reporting date and visible source change together.

[Open the interactive concept](https://shalaka003.github.io/sap-metric-lens/) · [One-page proposal](brief.pdf) · [Product reference](https://www.sap.com/products/data-cloud/business-data-fabric.html)

![Interactive preview of Metric lens](preview.png)

## Try both paths

Start in **Joule · May close**. These examples use simulated records.

| Choose | Expected behavior |
| --- | --- |
| Use order date | May orders total $120,000. Source · sales orders by order date. This view includes unbilled orders. |
| Use posting date | May invoices of $108,000 less $8,000 in credits yield $100,000. Source · finance ledger. |

Open **Explore the model** to inspect the underlying scenarios. You can change inputs and replay the decision without affecting a real account.

## Design rationale

SAP describes a semantic layer for shared metrics and business logic. I’d sit with Sales and Finance to collect ambiguous questions, then ask each metric owner to approve its definition, date field, allowed audience and refresh window. Test one team before expanding.

## Pilot and rollback

**Primary measure** · Answers with an approved metric definition

Replay 50 approved questions in shadow mode for two weeks. Have owners grade correct answers, clarifications and refusals per eligible question against the current experience. Track unnecessary refusals separately. Block rollout after any unauthorized answer or stale figure. Restore the approved report link and retest every failed case.

## Run locally

Download the repository and open `index.html` in a browser. The preview and `sandbox.html` work without dependencies, accounts, API keys or a build step. Open the proposal from the preview to inspect the experiment design. Reload to reset local state.

## Scope

Independent product exploration by [Shalaka Deshpande](https://github.com/Shalaka003). The examples illustrate a hypothesis. They do not report company performance or imply an affiliation with SAP. No production connections, transactions or live writes.
