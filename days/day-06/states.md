# The new claim flow, as a state machine

A **state** is where a claim is right now (like the status of a food order: placed, preparing, out for delivery, delivered).
A **move** takes a claim from one state to the next. Each move is triggered by a person, plain code, or AI.

# The new claim flow, as a state machine

## States

Received, Documents incomplete, Ready for assessment, Awaiting supervisor, Approved, Rejected, Paid

## Moves

| From | To | When | Triggered by |
|---|---|---|---|
| Received | Documents incomplete | A required document is missing | Code / AI |
| Received | Ready for assessment | All required documents are there | Code / AI |
| Documents incomplete | Ready for assessment | The customer sends the missing document | Code |
| Ready for assessment | Approved | Amount up to Rs 1 lakh, handler agrees | Person |
| Ready for assessment | Awaiting supervisor | Amount above Rs 1 lakh | Code |
| Awaiting supervisor | Approved | Supervisor agrees | Person |
| Awaiting supervisor | Ready for assessment | Supervisor sends it back | Person |
| Ready for assessment | Rejected | Not covered by the policy | Person |
| Approved | Paid | Payment confirmed by Finance | Code |

## One move that must never happen

**Received → Paid**

Why: A claim must go through document verification, assessment and approval before payment. The system must prevent direct payment without authorization.