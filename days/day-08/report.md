# Day 8 field report: Meridian's systems

## 1. Summary for the COO

I tested the four systems that provide information for the claims process. Each system holds a different part of the information: claims, customer details, policy details and premium payments. The tests found three differences between the IT guide and the information returned by the systems. These differences could lead to incorrect payment checks, wrong waiting-period decisions or failed requests. Before we build, we should confirm which information is correct and agree on safe, read-only access to the systems.

## 2. The four systems, in one line each

- **ClaimDesk:** Holds each claim and its current status; I retrieved claim details through its API using `python3 pull_claim.py`.
- **CustomerHub:** Holds customer details and contact information; the same claim test retrieved its customer and policy-start information.
- **PolicyMaster:** Holds policy details, including status, start date, sum insured, covered members and waiting periods; the claim test retrieved these details through its API.
- **Finance file (FinPay):** Holds this year's premium-payment records in a CSV file in `finance-drop/`; I checked a payment row using `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv`.

## 3. The three mismatches, and why they matter for claims

1. **Premium amounts use different units.** The IT guide says Finance amounts are in rupees, but the CSV amount I checked is in paise. Paise must be divided by 100 to convert it into rupees. If we treat paise as rupees, the premium will appear 100 times larger than it really is and could cause incorrect payment or coverage checks. I checked this with `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv`.

2. **The policy start dates do not match.** The guide says CustomerHub's copied `policy_start` date is kept up to date and should match PolicyMaster. For claim C-1208, `python3 pull_claim.py C-1208` showed CustomerHub as `2021-10-01` and PolicyMaster as `01/10/2026`. This difference matters because the policy has a two-year waiting period for joint replacement. Using the earlier date could make the claim appear eligible when the PolicyMaster date indicates the waiting period may not have been completed.

3. **The PolicyMaster call limit differs from the guide.** The guide says PolicyMaster allows 60 calls per minute for all users together. In my test, `python3 check_limit.py` received 10 successful calls before later requests were rejected with HTTP 429 (a response meaning the system is refusing requests, such as when a limit is reached). If our program assumes 60 calls are available, it may receive errors and delay claim checks, especially when handlers and branches are also using the system.

## 4. Trusted sources

- Claim status – ClaimDesk: It is the trusted source for claim records and their current status.
- Customer contact details – CustomerHub: It is the trusted source for customer information, such as name, phone number and city.
- Policy start date and coverage – PolicyMaster: It is the trusted source for policy details, including start dates, sum insured, covered members and waiting periods.
- Premium payments – Finance file (FinPay): It is the trusted source for payment records. Amounts must be divided by 100 to convert paise into rupees.

For claim C-1208:
- CustomerHub showed the policy start date as 2021-10-01.
- PolicyMaster showed 01/10/2026.
- We should trust PolicyMaster because it is the trusted source for policy information.
- The earlier CustomerHub date could make the claim appear eligible under the two-year waiting period, leading to an incorrect approval.
- IT must confirm the date format and correct value before a final decision.

## 5. What we still need from IT
We need IT's help with the following:
- Confirming whether Finance stores payment amounts in paise and whether we should divide them by 100 to convert them into rupees.
- Clarifying PolicyMaster's actual shared call limit and suggest how we can avoid exceeding it.
- Verifying the correct policy start date and date format for claim C-1208, and check why CustomerHub shows a different date.
- Providing read-only access and a test copy for further testing, along with confirmation of when the access will end.