Hi Farhan,

Thank you for sharing the IT guide, it helped me understand the 4 systems. I was testing the four systems and found three differences between the guide and the actual systems:

1. **Finance:** The guide says amounts are in rupees, but the CSV stores them in paise. Could you confirm the correct unit? You can check using `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv`.
2. **Policy start date:** The guide says CustomerHub's `policy_start` matches PolicyMaster, but C-1208 showed different dates. Could you confirm that PolicyMaster is the trusted source? You can verify with `python3 pull_claim.py C-1208`.
3. **Call limit:** The guide says 60 calls per minute, but my test received 10 successful calls before a 429 refusal. Could you confirm the actual limit? You can check with `python3 check_limit.py`.

Could I get read-only access, a test copy for further checks, and an expected end date for the access?

Thanks!
