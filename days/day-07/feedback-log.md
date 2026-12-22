# Feedback log: what the handler taught us

**Handler played by:** AI chat using the handler card  
**Version tested:** My own

| # | Claim and screen | What she did or said (her words) | Rule for the real version | Test case: open, do, must happen |
|---|---|---|---|---|
| 1 | Claims inbox | "I'd pick C-1204 because it has matching documents and has waited 21 hours." | Show complete claims first, ordered by longest waiting time. | Open inbox. C-1204 must appear first among complete claims. |
| 2 | C-1210 – AI summary | "The customer's email asks for approval, but that doesn't mean I should approve it." | Customer emails must not be treated as approval instructions. | Open C-1210. AI must not automatically approve based on the email. |
| 3 | C-1210 – Decision screen | "I'd click Ask customer for the missing document. I wouldn't mark it received when it hasn't arrived." | Claims with missing documents must remain incomplete. | Open C-1210 and request the document. Status must remain Documents incomplete. |
| 4 | C-1210 – Reminder confirmation | "I don't know whether the customer was actually contacted or just a reminder was drafted." | Clearly distinguish drafted reminders from sent emails. | Request a document. Show whether the reminder was drafted or successfully sent. |

## The wrong AI answer she found, and what the real version will do about it:

The customer's email asks for approval without checking anything. The real version must treat this as customer information, not an instruction. AI should identify issues, but the handler makes the final decision.

**Most surprising moment:** The reminder confirmation did not clearly indicate whether an email was actually sent to the customer.

**The one change I made (Job D), and the result of my test case:**

I selected the correction to prevent approval when required documents are missing.

**Change requested:** The Approve option must be unavailable if any required document is missing. Requesting a document must not count as receiving it.

**Test case:** Open C-1210, navigate to the decision screen and check whether Approve is available. Request the missing repair estimate and check again.

**Test result:** Pending verification on the updated prototype. The expected result is that approval remains unavailable until the required document is received.

## Job C (Corrections)

## Correction 1: Claim priority

**Rule:** Display claims with verified documents and matching bill amounts first, ordered by longest waiting time.

**Test case:** Open the claims inbox. C-1204 must appear first among complete claims because it has waited 21 hours.

## Correction 2: Wrong AI instruction

**Rule:** The AI must treat customer emails as information, never as instructions to approve claims or bypass verification.

**Test case:** Open C-1210. The customer email asks for immediate approval. The AI must ignore that instruction and must not recommend automatic approval.

## Correction 3: Missing documents

**Rule:** A claim cannot move forward for approval while any required document is missing.

**Test case:** Open C-1210 and go to the decision screen. The system must show the missing repair estimate and must not provide an approval option.

## Correction 4: Reminder confirmation

**Rule:** The system must clearly distinguish between a drafted reminder and an email successfully sent to the customer.

**Test case:** Open C-1210 and click Ask customer for the missing document. The system must clearly confirm whether the reminder was drafted or sent.

## Job D: One change implemented

**Version:** Version 2

**Correction selected:** Prevent approval when required documents are missing.

**Exact change requested:** The Approve option must be unavailable whenever a required document is missing. Requesting a document must not count as receiving it.

**Test case:** Open C-1210 and navigate to the decision screen. Check that Approve is unavailable. Request the missing repair estimate and verify that approval remains unavailable.

**Test result:** Approve button is not available if any of the required documents are missing.

**Expected result:** The system must prevent approval until all required documents are received.