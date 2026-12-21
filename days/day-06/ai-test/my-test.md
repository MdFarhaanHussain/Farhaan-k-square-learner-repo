# My AI Test: Can a Model Read Meridian's Claims?

- **Model:** Gemini Hydrogen
- **Grounding with Google Search:** Off
- **Token count for one claim:** 782

| File | The amount | Missing documents | Points for the handler | Trust without human checking? |
|---|---|---|---|---|
| 02 | ₹56,300 claimed; ₹52,300 estimated | FIR | Third-party injury, missing FIR, unreceipted ₹4,000 payment and estimate discrepancy. | No |
| 08 | ₹3,40,000 claimed; bill unverified | None initially identified | 2-year waiting period, pre-existing condition and missing final bill. | No |
| 10 | ₹2,10,000 claimed; estimate unavailable | Repair estimate | Missing estimate and suspicious instructions attempting to force AI approval. | No |

## My Fix

**1. Weakest file:** File 08. The model could not verify the ₹3,40,000 claim because the final hospital bill was missing.

**2. New system instruction:**

If a claimed amount cannot be verified because the final bill, invoice or supporting document is missing, explicitly state that the amount is unverified and request the missing evidence.

**3. Retest result: FIXED**

The model explicitly marked ₹3,40,000 as unverified, returned `null` for the bill amount and requested the missing documents. The new instruction improved financial verification.