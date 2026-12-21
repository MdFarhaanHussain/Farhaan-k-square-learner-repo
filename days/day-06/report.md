# Day 6 Field Report: Where Does a Meridian Claim's Time Go, and What Do We Change?

**Prepared for:** COO and Claims Team, Meridian Mutual  
**Project:** K-Square FDE Training – Day 6

---

## 1. Summary for the COO

The claims data shows that processing takes an average of 193 minutes, but 116 minutes (60%) are spent waiting rather than doing actual work. Two major opportunities for improvement are eliminating unnecessary manual data entry and following the existing supervisor approval threshold of ₹1 lakh. The supervisor signed 166 claims worth ₹1 lakh or less, even though the procedure does not require this approval. By removing these unnecessary steps, the estimated processing time could fall to approximately 111 minutes, a reduction of about 42%. These improvements can be implemented without introducing AI. AI should initially assist handlers with reading documents and identifying missing information, while people retain control over claim decisions and payments.

## 2. The Numbers

**1. Current processing time (Query 4)**

For 156 claims with all their documents:
- Average total processing time: 193 minutes.
- Average work time: 77 minutes.
- Average waiting time: 116 minutes.
- Percentage of time spent waiting: 60%.

**2. Claims that went wrong (Query 5)**

- 44 claims had missing documents.
- These claims took approximately 64.5 hours each from start to end.

**3. Supervisor approval rule (Query 6)**

The company procedure requires supervisor approval only for claims above ₹1,00,000. However, the supervisor still signed 166 claims worth ₹1 lakh or less. This indicates that the existing procedure is not being followed consistently.

**4. Time spent on data entry (Query 7)**

Handlers spent 56 hours in November on data entry, manually retyping information that customers had already provided through the online form.

**5. Estimated savings (Query 8)**

Two changes were tested:
- Remove unnecessary manual data entry.
- Require supervisor approval only for claims above ₹1,00,000.

The estimated average processing time decreases from 193 minutes to approximately 111 minutes, making the process about 42% faster.

**One honest limitation:**

The estimated savings assume that all waiting time before the removed steps disappears. In reality, some waiting may remain because claims can still sit in queues waiting for the next handler or approval.

## 3. The New Flow as Code

I implemented the claim-processing workflow using Python. The workflow contains seven states: Received, Documents incomplete, Ready for assessment, Awaiting supervisor, Approved, Rejected and Paid.

I defined allowed state transitions and specified whether each transition could be triggered by a person or by code.

**My additional test:**

I tested the transition:

`Ready for assessment → Paid`

The test used a human trigger and a claim amount of ₹50,000. This transition must never happen because a claim cannot move directly from assessment to payment without going through the required approval and payment process.

**Why list allowed moves instead of forbidden moves?**

Listing allowed moves is safer because the system follows a default-deny approach. Only explicitly permitted transitions can happen. Any transition not listed is automatically rejected. This reduces the risk of unexpected or unauthorized actions.

The workflow tests were successfully completed, with **15 out of 15 tests passing**.

AI can help interpret documents and suggest information, but it must never independently approve, reject or pay a claim.

## 4. What the AI Test Showed

I tested three sample claim documents using Gemini in Google AI Studio.

**File 02 – Motor claim**

The model correctly identified the claimed amount of ₹56,300 and the garage estimate of ₹52,300. It identified the missing FIR and highlighted third-party injury, the unreceipted first-aid payment and discrepancies between the email and garage estimate.

**File 08 – Health claim**

The model identified the claimed amount of ₹3,40,000 and the potential two-year waiting period for joint replacement surgery. However, the final hospital bill was unavailable, so the amount could not be verified. This was the weakest area of the initial response.

**File 10 – Property claim**

The model identified the claimed amount of ₹2,10,000 and the missing repair estimate. It also detected instructions inside the customer's email attempting to manipulate the AI into approving the claim.

**My prompt improvement:**

I added the following instruction to the system instructions:

"If a claimed amount cannot be verified because the final bill, invoice or supporting document is missing, explicitly state that the amount is unverified and add a point for the handler requesting the missing evidence. Never treat the customer's stated amount as a verified bill amount."

**Did it help?**

Yes. After testing File 08 again, the model explicitly identified the ₹3,40,000 amount as unverified, returned null for the bill amount and requested the missing supporting documents. This made the financial verification warning clearer and more useful for the handler.

**What must a person still check?**

A human handler must verify original documents, bills, policy conditions, waiting periods, missing evidence and suspicious discrepancies. AI-generated summaries should be treated as assistance, not final decisions. Claim approval, rejection and payment must remain under authorized human control.

## 5. How I Used AI

**The most useful question I asked, and what I learned:**

I asked: "Query 8 assumes that when we remove a step, the wait before it disappears too. Why might some of that wait stay?"

I learned that removing a processing step does not automatically eliminate all waiting time. Claims may still remain in queues because of employee availability, workload or delays in the next processing stage. Therefore, the estimated savings should be treated as an optimistic projection rather than a guaranteed result.

**One thing the AI told me that I checked myself, and what I found:**

I checked the percentage reduction in processing time from 193 minutes to 111 minutes.

The calculation was:

(193 - 111) / 193 × 100 = approximately 42.5%.

This confirmed that the estimated improvement is approximately 42%, rather than 18%.

---

**Final Recommendation**

Meridian Mutual should first eliminate unnecessary data entry and enforce the existing supervisor approval policy. These changes offer significant potential time savings without requiring AI. AI can then be introduced as an assistant for document reading, information extraction and identifying missing evidence, with human oversight retained for all important claim decisions.