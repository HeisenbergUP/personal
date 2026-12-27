# Grace City Benevolence Desk

> **Fictional request:** “I’m $450 short on rent this month. Can you help?”

Visitors choose rent or utilities and add a sample document. Only deacons open cases in Benevolence Desk. The simulation sends no requests or payments. Its rules are examples, not church policy.

```mermaid
flowchart TD
    accTitle: From a simulated request for help to a vote
    accDescr: The desk masks identifying details and replays a saved review packet. Code checks whether approval is possible. Two different deacons must agree to approve or decline. A split leaves the case open for a third vote.

    request(["Visitor picks<br/>a sample case"]) --> redact["Desk masks<br/>names and<br/>contact details"]
    redact --> packet["Desk replays<br/>a saved AI<br/>review packet"]
    packet --> checks["Code checks<br/>limits, funds<br/>and payee"]
    checks --> votes{"Deacons vote"}
    votes -->|2 yes votes| approved(["Approved"])
    votes -->|Split vote| pending(["Still open"])
    votes -->|2 no votes| declined(["Declined"])

    style votes fill:#d2f4ec,stroke:#137363,color:#103c35
```

**What’s in the packet?** A summary of the redacted request and a list of any missing documents. AI prepared it in advance, not during the demo.

**Why might a smaller request fail?** The rent request passes. Another household’s $300 utility request would put its total aid over the demo limit. That blocks approval but doesn’t count as a no vote.

**Who decides?** Each deacon votes once and must give a reason to vote no. Two different deacons must agree. If the first two split, a third deacon decides.

**What happens after the vote?** After approval, a treasurer rechecks the figures before recording a simulated payment to the landlord. Two declines close the case unpaid. The visitor sees the outcome, not individual votes.
