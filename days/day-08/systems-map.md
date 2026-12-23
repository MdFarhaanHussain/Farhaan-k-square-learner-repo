# Meridian's Systems Map

Fill in one block for each system. Use your own words. Write only what you saw yourself, or what the IT guide says and you checked.

**The connection ladder (best first):**

1. **Official API:** the system answers programs on purpose. It is the owner's promise.
2. **Database copy:** read-only, from a copy of the database, never the live one.
3. **File drop:** the system puts a file in a folder on a schedule.
4. **Screen automation:** a robot clicks the screens like a person. Only if nothing else exists.

**Exit plan:** if this connection stops working, or the system changes, what do we do?

---

## ClaimDesk

- \*\*What it holds:\*\*every claim: claim id, customer id, policy number, type, amount claimed, incident date, date received and status.
- **Trusted source for:** claims and their status.
- **Owner (who says yes to access):** Claims Operations. Technical contact: IT team.
- **How we connect (ladder step and how):** Step 1 – Official API. We retrieve claim details using the ClaimDesk API.
- **How fresh is the data:** Available when queried through the API.
- **Does the IT guide match what you saw?** The API connection worked during testing. No mismatch was identified in the claim details.
- **Exit plan:** If the API stops working or changes, contact the IT team and request updated API documentation. Until access is restored, use an approved manual process to retrieve claim information.

## CustomerHub

- **What it holds:**  customers: customer id, name, city, phone, the date they became a customer, and their policies.
- **Trusted source for:** customer contact details.
- **Owner (who says yes to access):** Sales and Service
- **How we connect (ladder step and how):** Step 1 – Official API. We retrieve customer information using the CustomerHub API.
- **How fresh is the data:** Customer information is available when queried. However, the copied `policy_start` field does not match the date in PolicyMaster.
- **Does the IT guide match what you saw?** No. The guide says the copied `policy_start` date is kept up to date and should always match PolicyMaster. Our test for C-1208 showed different dates.
- **Exit plan:** Use PolicyMaster as the trusted source for policy start dates. Contact the CustomerHub team to investigate and correct the outdated copied field.

## PolicyMaster

- **What it holds:**  every policy: holder, product, status, start date, sum insured, members covered and waiting periods.
- **Trusted source for:** policies and what they cover.
- **Owner (who says yes to access):** Underwriting. Technical contact: Raghav Iyer (the only person who knows this system well).
- **How we connect (ladder step and how):** Step 1 – Official API. We retrieve policy information through the PolicyMaster API.
- **How fresh is the data:** Available when queried through the API, but access is restricted by a call limit.
- **Does the IT guide match what you saw?** No. The guide says the system allows 60 calls per minute. Our test received only 10 successful calls before subsequent requests were rejected with HTTP 429.
- **Exit plan:** Contact Raghav Iyer and Underwriting to confirm the actual call limit. Implement request throttling, retries with delays and caching to avoid unnecessary API calls.

## Finance file (from FinPay)

- **What it holds:** the premiums received this year, one row per payment.
- **Trusted source for:** money received.
- **Owner (who says yes to access):** Finance
- **How we connect (ladder step and how):** Step 3 – File Drop. We read the CSV file provided in the `finance-drop` folder.
- **How fresh is the data:** Updated through a scheduled file drop. The file contains payment information up to its recorded date. The amount must be converted from paise to rupees
- **Does the IT guide match what you saw?** No. The guide says the amount is stored in rupees, but our test showed that it is stored in paise. The amount must be divided by 100 to convert it into rupees.
- **Exit plan:** Contact Finance if the file is missing or its format changes. Validate the file before processing it and convert paise into rupees before displaying or comparing amounts.

---

## The decision: one trusted source for each piece of data

| Piece of data     | Trusted source        | Why                                                                                                                           |
| ----------------- | --------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Claim status      | ClaimDesk             | ClaimDesk maintains the claim records and their current status.                                                               |
| Customer's phone  | CustomerHub           | CustomerHub is the source of customer contact details.                                                                        |
| Policy start date | PolicyMaster          | PolicyMaster is the trusted source for policy information. CustomerHub contains a copied date that did not match in our test. |
| Premium paid      | Finance file (FinPay) | Finance provides the payment records. The amount must be converted from paise into rupees before use.                         |
