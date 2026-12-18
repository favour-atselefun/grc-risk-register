# GRC Risk Register — fictional SME

A learning project showing how I would build and maintain a risk register as a GRC analyst. The organisation (“Northgate Legal Services”, a fictional 120-person UK law firm) and all data are invented for practice.

## Method
1. Identify assets and threats (client data, email, endpoints, suppliers, cloud services).
2. Score inherent risk: likelihood (1–5) × impact (1–5).
3. Record existing controls and score residual risk.
4. Assign an owner, treatment option (mitigate / accept / transfer / avoid), actions and review date.
5. Escalate anything scoring 15+ residual to senior management monthly.

## What this shows
- Risk language a non-technical owner can act on.
- The difference between inherent and residual risk.
- Treatment plans with owners and dates, not vague intentions.
- Review discipline: every risk has a next review date.

See `risk-register.csv` for the register.

## What I learned
The hardest part is not scoring — it is writing a risk statement that names a cause, an event and a consequence clearly enough that an owner can decide what to do. “Cyber attack” is not a risk statement; “phishing leads to mailbox compromise, exposing client matters” is.
