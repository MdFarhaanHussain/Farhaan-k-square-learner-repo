# Decision: Commit, Change or Stop

**To:** Chief Operating Officer, Meridian Mutual
**Subject:** ClaimDesk – Prototype evaluation and recommendation

## 1. My recommendation

**CHANGE** – The prototype demonstrates useful improvements, but critical approval safeguards and real-world functionality need to be implemented and tested before investment.

## 2. What the handler showed us

**Two things that worked:**

1. The claims inbox makes it easier to identify and prioritise older complete claims.
2. The decision screen provides clear actions for handling missing documents.

**One thing that must change first:**

The system must prevent approval when required documents are missing, and must not blindly follow approval instructions found in customer emails.

## 3. Three checks before spending money

- **Business priority:** Ask the COO whether faster claims handling is among the company's top five priorities.
- **Decision authority:** Confirm whether the COO can approve the new supervisor rule or whether approval is required from another authority.
- **Real bottleneck:** Day 6 data shows that complete claims take 193 minutes: 77 minutes of actual work and 116 minutes of waiting. Waiting accounts for approximately 60% of total time.

## 4. The outcome statement

**Reduce** average processing time for complete claims **from** 193 minutes **to** approximately 140 minutes **for** claims without missing documents **by** eliminating duplicate data entry and unnecessary supervisor reviews for claims of ₹1 lakh or less, **without** compromising document verification or approval controls.

*The estimated improvement is approximately 63 minutes, giving a theoretical processing time of 140 minutes. The 145-minute target leaves a reasonable buffer.*

## 5. What the first real version must do

1. **Claim priority:** Display the oldest complete claim first.
2. **Amount verification:** Ensure every claim amount matches the supporting bill.
3. **Approval control:** Prevent approval when documents are missing and require supervisor approval for claims above ₹1 lakh.

The AI must also treat customer emails as information, not approval instructions.

## 6. What is not built yet

The current prototype demonstrates the workflow but does not establish that all real-world operations work.

- Real document verification and amount matching need to be implemented and tested.
- Approval and supervisor-signing controls need proper enforcement.
- AI recommendations need validation against the company's business rules.
