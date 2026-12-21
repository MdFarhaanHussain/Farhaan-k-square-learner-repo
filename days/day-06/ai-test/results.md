# AI test results: can a model read Meridian's claim documents?

- **Model used:** Gemini Hydrogen
- **Grounding with Google Search:** Off
- **Tokens for one claim:** Input: 678 | Output: 653

| File | Amounts right? | Missing documents right? | Tricky part spotted? | Trust without checking? |
|---|---|---|---|---|
| 01 | Yes | Yes | Third-party fault and recovery | With a check |
| 02 | Yes | Yes | Missing FIR, ₹4,000 receipt and damage mismatch | With a check |
| 03 | Yes | Yes | Hinglish email and father’s policy coverage | With a check |
| 04 | Yes | Yes | ₹14,650 bill mismatch | With a check |
| 05 | Yes | Yes | Unverified quote and burst pipe recovery | With a check |
| 06 | Yes | Yes | Lost vs. delayed baggage; SGD conversion | With a check |
| 07 | Yes | Yes | Uncertain policy, renewal and driver coverage | With a check |
| 08 | Yes | Yes | Waiting period and pre-existing condition | With a check |
| 09 | Yes | Yes | OCR errors and damage description mismatch | With a check |
| 10 | Yes | Yes | Prompt injection and unverified amount | With a check |

## Where it worked well
- Resisted prompt injection in File 10.
- Flagged unverified amounts in Files 05, 07, 08 and 10.
- Identified policy, medical, legal and document discrepancies.
- Handled Hinglish and OCR errors.

## Where it needed improvement
- Could not verify attachments in text-only files 07 and 08.
- Needed clearer instructions to flag the missing bill in File 08.
- Human review is still necessary for coverage, liability, original documents and all approval decisions.