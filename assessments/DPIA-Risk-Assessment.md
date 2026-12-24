# DPIA: Customer Recommendation Engine

## 1. Description

The engine analyses purchases, browsing and stated preferences to suggest products on the website and in opted-in emails. It does not set prices or decide what customers can buy.

## 2. Screening

European guidance (WP248, endorsed by the EDPB) lists nine criteria. Meeting two or more usually means a DPIA is needed.

| Criterion | Applies? |
|---|---|
| Evaluation or profiling | Yes |
| Combining datasets | Yes |
| Systematic monitoring | Possibly (browsing) |
| Large scale | Possibly (50,000 customers) |
| Sensitive data | Not intended, but could be inferred |
| Automated decisions with legal effect, vulnerable people, new technology, blocking a right or service | No |

**Decision:** carry out a DPIA before launch.

## 3. Necessity and proportionality

- Basic suggestions can work from order history alone, so browsing data is opt-in.
- Browsing data is kept for 6 months only.
- Health, sexuality, religion and pregnancy related products are excluded from profiling.
- Customers who opt out can still shop normally.

## 4. Scoring

Likelihood and impact are each Low (1), Medium (2) or High (3). Score = likelihood x impact. 1-2 is Low, 3-4 Medium, 6-9 High.

## 5. Risk register

| ID | Risk | L x I | Before | Controls | L x I after | After | Owner |
|---|---|---|---|---|---|---|---|
| R1 | Collecting more browsing data than needed | M x H | High | Field limits, 6 month deletion | L x H | Medium | Product |
| R2 | Unauthorised access to profiles | M x H | High | Encryption, role access, logs | L x H | Medium | Security |
| R3 | Data reused for another purpose | M x H | High | Written purpose, approval for new use | L x H | Medium | Privacy lead |
| R4 | Wrong or unfair profiling | M x M | Medium | Testing, "why am I seeing this", reset option | L x M | Low | Product |
| R5 | Customers do not know it happens | H x M | High | Plain notice, consent prompt, settings page | L x M | Low | Privacy lead |
| R6 | Suggestions reveal something sensitive | M x H | High | Category exclusions, no sensitive items in email | L x H | Medium | Product |

## 6. Views of customers and the DPO

Before launch, test the consent wording with a small group of customers and get DPO or privacy lead advice. Neither has happened, as this is a simulation.

## 7. Outcome

No risk stays High if all controls are in place, so prior consultation under Article 36 is not needed. If any High risk remains, the DPC must be consulted before launch.

**Launch conditions:** all controls tested, notice updated, consent and opt-out working. Review after 6 months or when the data or purpose changes.
