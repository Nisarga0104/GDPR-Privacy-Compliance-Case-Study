# Case Study: ShopSphere

## Scenario

ShopSphere sells products online and offers a paid subscription to customers across the EU. I have assumed that it is established in Ireland, so the Data Protection Commission (DPC) is its lead supervisory authority. It has about 50,000 customers, and accounts are limited to adults.

It collects names, contact details, addresses, orders, payment references, login data, IP addresses, device identifiers, browsing activity and marketing preferences. Card numbers are handled by an outside payment provider.

It now wants to launch a recommendation engine based on purchase history and browsing behaviour.

## Current state (assumed)

Findings need facts behind them, so these are the facts I assumed:

- There is a privacy notice, but it has not been updated in two years and gives no retention periods.
- There is no record of processing activities.
- Old accounts and order data are never deleted.
- Marketing consent is stored as a yes/no field with no date or source.
- Analytics cookies load before the visitor chooses.
- Customer requests arrive by email and are handled case by case.
- All support staff can see full customer profiles.
- Some vendors have no data processing agreement.
- There is no written breach procedure and no DPIA screening.

## Scope and method

I reviewed the processing activities, mapped each to a legal basis, checked the relevant GDPR articles against the facts above, screened the new feature for a DPIA and ranked the gaps. National law is only touched on where it matters.

## Focus areas

Articles 5, 6, 12 to 15, 16 to 18, 25 and 35 get a [detailed review](../assessments/Core-Provisions-Assessment.md).

## Summary of results

ShopSphere is not ready to launch the recommendation engine. The DPIA risks can be brought down to Medium or Low, but only if the controls are in place first. The basic records and procedures also need work. See the [gap assessment](../reports/Compliance-Gap-Assessment.md).

## Limitations

Because the company is fictional, I could not interview staff, test systems or check whether controls work. Ratings are my own judgement.
