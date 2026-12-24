# GDPR Article Assessment Matrix

Status is based on the assumed facts in the [case study](../case-study/GDPR-Privacy-Compliance-Assessment.md).

| Article | Requirement in plain words | Finding | Status | Action | Gap |
|---|---|---|---|---|---|
| 5 | Keep data limited, accurate and not longer than needed | Nothing is ever deleted | Not met | Retention schedule and deletion job | G1 |
| 6 | Have a legal basis for each purpose | Not documented | Not met | Lawful basis register | G2 |
| 7 | Be able to prove consent and allow withdrawal | No date or source stored | Partial | Consent log | G3 |
| 12-14 | Tell people clearly what happens to their data | Old, incomplete notice | Partial | Rewrite notice | G4 |
| 15 | Give access and a copy | No standard way to gather data | Partial | Export and reply template | G5 |
| 16-18 | Correct, erase, restrict | Changes not passed across systems | Partial | Request workflow and system owners | G5 |
| 19-20 | Notify recipients, data portability | No process | Partial | Processor notices, machine-readable export | G5 |
| 21 | Let people object, always for direct marketing | No route for profiling objections | Partial | Opt-out controls | G5 |
| 22 | Limits on solely automated decisions with serious effects | Recommendations are unlikely to have such effects | Watch | Review if used for pricing or eligibility | - |
| 25 | Privacy by design and by default | Not part of development | Not met | Privacy review in project checklist | G6 |
| 28 | Contracts with processors | Some missing | Partial | Sign agreements, list vendors | G7 |
| 30 | Record processing activities | No record | Not met | [Record](../records/Record-of-Processing-Activities.md) | G8 |
| 32 | Security that matches the risk | Staff access too wide | Partial | Role-based access, MFA, reviews | G9 |
| 33-34 | Report breaches | No procedure | Not met | [Incident response](../workflows/Privacy-Incident-Response.md) | G10 |
| 35 | DPIA for likely high risk processing | No screening | Not met | [DPIA](DPIA-Risk-Assessment.md) | G11 |
| 37 | Appoint a DPO in certain cases | Not assessed | Review | Record the decision. Large scale regular monitoring could trigger it | G12 |
| 44-46 | Protect data sent outside the EEA | Transfer basis not checked | Partial | Verify certification or use SCCs | G7 |

Separately, loading analytics cookies before consent breaks ePrivacy rules (G3).
