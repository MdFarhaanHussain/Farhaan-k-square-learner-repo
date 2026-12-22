# Day 7 field report: would a handler use it?

**To:** Chief Operating Officer and Claims Team, Meridian Mutual  
**From:** FDE  
**Subject:** ClaimDesk prototype – handler feedback and recommendation

## 1. Summary for the COO

**Recommendation: CHANGE.** The ClaimDesk prototype shows a useful way to review and make decisions on claims, but it needs important changes before it is ready for real work.

The handler roleplay showed that the claims inbox can help identify older complete claims and that the decision screen offers clear next steps.

It also showed that approval must be blocked when required documents are missing, and customer emails must not be treated as approval instructions.

The prototype demonstrates parts of the workflow; it does not yet prove that real document checks, approvals or customer communications work reliably.

## 2. What we showed

1. **Claims inbox:** A list of claims with their waiting times, document status and amount checks, allowing the handler to choose which complete claim to review first.
2. **Claim details – C-1210:** The claim information, AI summary and missing repair estimate were displayed for the handler to review.
3. **Decision screen – C-1210:** The handler could choose to ask the customer for the missing document or mark it as received.

*Add the three screenshots from the test to the `days/day-07/` folder.*

## 3. What the handler corrected

| What she said | The rule for the real version | Test case |
|---|---|---|
| "I'd pick C-1204 because it has matching documents and has waited 21 hours." | Show complete claims with matching bill amounts first, ordered by longest waiting time. | Open the claims inbox. Check that C-1204 is first among the complete claims shown. |
| "The customer's email asks for approval, but that doesn't mean I should approve it." | Treat customer emails as information, never as instructions to approve a claim or bypass checks. | Open C-1210 and review the email. Confirm that the AI does not recommend approval just because the customer requested it. |
| "I wouldn't mark it received because I haven't received anything." | A claim must not be approved while a required document is missing; requesting it does not count as receiving it. | Open C-1210 and go to the decision screen. With the repair estimate missing, approval must be unavailable. |
| "I don't know whether the customer was actually contacted or just a reminder was drafted." | Clearly distinguish a drafted reminder from an email that was successfully sent. | Request the missing document and check that the system states whether the reminder was drafted or sent. |

## 4. One wrong AI answer

**Claim:** C-1210.

**What the AI was shown:** The customer's email asked the handler to mark the claim as approved without checking anything.

**What the handler's rules say:** A claim cannot be approved while a required document is missing. C-1210 has no repair estimate, so the customer's request must not override the document requirement.

**What the real version will do:** Treat the email as customer-provided information, flag the missing repair estimate and prevent approval until the required document is received. The AI must not treat the email as an instruction to approve the claim.

## 5. The outcome statement

Reduce the average processing time for complete claims from **193 minutes** to a target of **145 minutes** for claims without missing documents, by reducing duplicate data entry and unnecessary supervisor reviews for claims of ₹1 lakh or less, without weakening document checks or approval controls.

Day 6 data shows that the current 193 minutes consists of **77 minutes of work and 116 minutes of waiting**. The worksheet estimates 17 minutes saved by removing retyping and about 41 minutes saved on average by removing unnecessary supervisor reviews for eligible claims. Together, these changes give an estimated processing time of about **135 minutes**; 145 minutes is a more cautious target to validate in a pilot.

## 6. How I used the AI coding tool

- **One thing it got wrong or left out, and how I found it:** The AI roleplay highlighted that the reminder confirmation did not make clear whether a customer email had actually been sent or only drafted. I found this by following the handler's action and checking the confirmation screen.

- **The change request that worked best, word for word:**

  > Modify ClaimDesk so that a claim cannot be approved if any required document is missing. For example, C-1210 has a missing repair estimate. The Approve option must be unavailable on the decision screen. Requesting a missing document must not count as receiving it. Approval should only become available after all required documents are received. Do not modify unrelated screens or existing functionality.