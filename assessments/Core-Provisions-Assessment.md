# Core Provisions Assessment

A closer look at the six areas at the centre of this project. Findings rest on the assumed facts in the [case study](../case-study/GDPR-Privacy-Compliance-Assessment.md).

## 1. Article 5: Data processing principles

| Principle | Finding at ShopSphere | Fix |
|---|---|---|
| Lawfulness, fairness, transparency | Legal bases undocumented, notice outdated | Basis register, new notice |
| Purpose limitation | No check before data is reused | Approval for any new use |
| Data minimisation | No review of which fields are needed | Field-by-field review |
| Accuracy | No routine checks | Let customers edit details, yearly review |
| Storage limitation | Nothing is deleted | Retention schedule and deletion job |
| Integrity and confidentiality | Staff access too wide | Role-based access, MFA |
| Accountability | Little written evidence | Keep records, decisions and test results |

## 2. Article 6: Lawfulness and legal basis

Each purpose needs its own basis: contract for accounts and orders, legal obligation for invoices, consent for marketing and browsing-based recommendations, and legitimate interests for fraud checks and purchase-based suggestions. Reasoning and balancing tests are in the [lawful basis assessment](Lawful-Basis-Assessment.md).

## 3. Articles 12 to 15: Transparency and access

| Article | What it requires | What ShopSphere should do |
|---|---|---|
| 12 | Clear, easy language and a reply within one month | Plain notice, request log with due dates |
| 13 | Information when data is collected from the person | Short notice at sign-up and checkout, linking to the full one |
| 14 | Information when data comes from elsewhere | Tell customers about data received from other sources, such as fraud results from the payment provider, unless an exception applies |
| 15 | Confirmation, a copy of the data and details about its use | Standard export and cover letter |

An access reply should cover purposes, data categories, recipients, retention, the person's rights, the right to complain, the source of the data, any relevant automated decision-making and transfer safeguards. Other people's information must be protected.

**Test case:** a customer asks, "What do you hold about me?" The reply should include account, order, support, marketing and browsing data, not only the account page.

## 4. Articles 16 to 18: Rectification, erasure and restriction

| Right | When it applies | How ShopSphere handles it | Limits |
|---|---|---|---|
| Rectification (16) | Data is wrong or incomplete | Correct it in every system | Check evidence where accuracy matters |
| Erasure (17) | For example, data no longer needed, consent withdrawn or unlawful processing | Delete and tell processors | Legal retention duties and legal claims |
| Restriction (18) | Accuracy disputed, unlawful processing, data needed for a legal claim, or an objection is being checked | Flag the record so it is stored but not used | Other use needs consent or a listed reason |

Under Article 19, recipients must be told about corrections, erasure and restriction unless this is impossible or takes disproportionate effort. The steps are in the [rights workflow](../workflows/Data-Subject-Rights-Workflow.md).

**Test case:** a customer disputes an order flagged as fraud. Restrict the record while accuracy is checked, then tell the customer before lifting the restriction.

## 5. Article 25: Data protection by design and default

| Area | Default or design rule |
|---|---|
| Browsing-based recommendations | Off until the customer opts in |
| Marketing | Boxes unticked |
| Cookies | Only essential ones before consent |
| Staff access | Only what the role needs |
| Retention | Automatic deletion built in |
| Analytics | Pseudonymised IDs where possible |
| New features | Privacy review before development and before release |

**How to show it works:** test a new account and confirm every optional setting is off.

## 6. Article 35: Data Protection Impact Assessment

A DPIA is needed before processing that is likely to be high risk. The recommendation engine meets at least two screening criteria (profiling and combining datasets), so I carried one out. It covers the description, necessity, risks, controls and residual risk. See the [full DPIA](DPIA-Risk-Assessment.md).
