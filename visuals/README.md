# Grace City Benevolence Desk

> **Fictional request:** “I’m $450 short on rent this month. Can you help?”

Visitors can practice making a request, but only deacons open cases in Benevolence Desk. The simulation sends no requests or payments. Its rules are examples, not church policy.

```mermaid
flowchart TD
    accTitle: From a simulated request for help to a vote
    accDescr: The desk masks identifying details and replays a saved review packet. Code checks whether approval is possible. Two different deacons must agree to approve or decline. Otherwise the request stays open.

    request(["Visitor enters a request"]) --> redact["Desk masks names<br/>and contact details"]
    redact --> packet["Desk replays a saved<br/>AI review packet"]
    packet --> checks["Code checks limits,<br/>funds and payee"]
    checks --> votes{"Deacons vote"}
    votes -->|2 yes votes| approved(["Approved"])
    votes -->|Otherwise| pending(["Open"])
    votes -->|2 no votes| declined(["Declined"])

    style votes fill:#d2f4ec,stroke:#137363,color:#103c35
```

**What’s in the packet?** A summary of the redacted request and a list of any missing documents. AI prepared it in advance, not during the demo.

**Why might a smaller request fail?** The rent request passes. Another household’s $300 utility request would put its total aid over the demo limit. That blocks approval but doesn’t count as a no vote.

**Who decides?** Each deacon gets one vote and must give a reason to vote no. The case stays open until two different deacons agree.

**Does approval pay the rent?** No. A treasurer records the vendor payment separately after the checks pass again.
