# Where the IT Guide and the Systems Do Not Match

## Mismatch 1: The Finance Amount (Found in Class)

- **The guide says:** The premium amount in the Finance file is stored in rupees.
- **What I saw (and the command):** The amount in the Finance CSV file is stored in paise. I verified this using the following command:
  grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv

  The amount must be divided by 100 to convert paise into rupees.

- **What would go wrong if we trusted the guide:** The program would interpret the paise value as rupees and display the premium as 100 times its actual value. This could lead to incorrect comparisons with the sum insured and incorrect policy checks.

## Mismatch 2: Policy Start Date

- **System:** CustomerHub shows the policy start date as `2021-10-01`, whereas PolicyMaster shows it as `01/10/2026`. The dates do not match, even though the guide says they should be identical.

- **The guide says:** Each policy in a customer's record also shows its start date (`policy_start`), allowing sales and service staff to answer policy-date questions directly from the customer screen without opening PolicyMaster. This date is copied from PolicyMaster, and IT keeps it up to date, so both systems should always show the same start date.

- **What I saw (and the command):** The policy start dates in CustomerHub and PolicyMaster were different. I verified this by running:
python3 pull_claim.py C-1208

- **What would go wrong if we trusted the guide:** A handler might use the incorrect policy start date when checking the two-year waiting period for joint replacement. This could result in a claim being wrongly approved or rejected, causing financial losses for Meridian Mutual.

## Mismatch 3: PolicyMaster Call Limit

- **System:** PolicyMaster accepted only 10 calls before rejecting subsequent requests.

- **The guide says:** PolicyMaster can handle 60 calls per minute across all users.

- **What I saw (and the command):** I ran the following command: python3 check_limit.py
  The system accepted 10 calls, but rejected the remaining calls with the HTTP 429 error: `TOO MANY CALLS, TRY LATER`.

- **What would go wrong if we trusted the guide:** We would design our program assuming that PolicyMaster can handle 60 calls per minute. In reality, it may reject requests much earlier, causing failed operations, delays for claim handlers, and disruption when multiple branches use the system simultaneously.