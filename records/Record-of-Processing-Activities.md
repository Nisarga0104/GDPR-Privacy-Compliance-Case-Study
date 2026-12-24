# Record of Processing Activities (Article 30)

**Controller:** ShopSphere (fictional). **Contact:** privacy@shopsphere.example

The exemption for organisations with fewer than 250 staff does not cover processing that is regular, so ShopSphere needs this record either way. Retention periods are proposals.

| ID | Activity | Data | Recipients | Transfer outside EEA | Retention |
|---|---|---|---|---|---|
| P1 | Accounts | Name, email, password hash | Cloud host | No (EU region) | Until closure, or 24 months inactive |
| P2 | Orders and delivery | Contact, address, order | Courier, payment provider | No | 6 years with the accounting record |
| P3 | Invoices and tax | Name, invoice, payment reference | Accountant, tax authority | No | 6 years (Irish tax rules) |
| P4 | Marketing email | Email, preferences, consent log | Email platform (US) | Yes | Until withdrawal; proof kept 2 more years |
| P5 | Fraud prevention | IP, device ID, transactions | Payment provider | No | 12 months |
| P6 | Customer support | Contact, order, messages | Helpdesk tool (US) | Yes | 2 years after ticket closes |
| P7 | Recommendations (proposed) | Purchases, browsing, preferences | Cloud host | No | Browsing 6 months; profile deleted on opt-out |

**Security measures:** encryption in transit and at rest, role-based access, multi-factor login for staff, access logs.

**Transfers (P4, P6):** check that each US vendor is certified under the EU-US Data Privacy Framework. If not, use Standard Contractual Clauses with a transfer impact assessment. The Framework was upheld by the General Court in September 2025 (*Latombe*), but an appeal is pending, so a fallback is sensible.
