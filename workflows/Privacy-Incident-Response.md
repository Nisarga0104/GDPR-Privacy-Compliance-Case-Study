# Privacy Incident Response

## Steps

1. Report to the privacy lead and security immediately.
2. Contain: block access, reset sessions, preserve logs.
3. Find out what data and how many people are affected.
4. Assess the risk to those people.
5. Decide on notification.
6. Record everything, including reasons for not notifying (Article 33(5)).
7. Fix the cause and review.

## When to notify

| Risk to people | DPC (Art. 33) | Customers (Art. 34) |
|---|---|---|
| Unlikely to result in risk | No, record only | No |
| Risk | Yes, within 72 hours of awareness where feasible | Not required |
| High risk | Yes | Yes, without undue delay, unless an exception applies |

Processors must tell ShopSphere without undue delay. A late report to the DPC needs reasons, and details can be sent in phases.

## Practice scenario (fictional)

**What happened:** attackers used passwords leaked from another website to log in to 1,200 ShopSphere accounts. They could see names, addresses and order history. Full card numbers were not stored.

| Time | Action |
|---|---|
| Hour 0 | Unusual logins detected, incident opened |
| Hour 2 | Sessions ended, passwords reset, rate limiting added |
| Hour 20 | Affected accounts confirmed |
| Hour 30 | Risk rated High: targeted phishing and account misuse are likely |
| Hour 48 | DPC notified |
| Hour 60 | Affected customers told what happened and what to do |

**Lessons:** offer multi-factor login, screen passwords against known leaks and alert on unusual login volume.
