# Quality gate

Evaluate applicable checks as Pass, Fail, Not verified, or Not applicable. Record evidence or reason for each non-pass result. Never treat Not verified as Pass.

| ID | Acceptance check | Verification method |
|---|---|---|
| QA-01 | Implementation identifiers, capitalization and types match source | Compare diagram symbols against declarations; automate with a reliable parser when available |
| QA-02 | Diagram covers required components, relationships and business rules at its declared scope | Trace to SRS and implementation; semantic review |
| QA-03 | UML notation, direction, multiplicity and relationship semantics are correct | Structural validator plus semantic review |
| QA-04 | Diagram style matches project references | Compare style properties and rendered output |
| QA-05 | No unnecessary notes or explanatory prose in diagrams | Inspect labels and rendered output |
| QA-06 | Reused diagrams reflect current implementation or explicitly declared intended design | Compare against current source revision and SRS |
| QA-07 | Reader can understand diagram using SRS and report alone | Independent reader-perspective review |
| QA-08 | Required platforms and distinctive features have genuine implementation evidence | Inspect captured evidence and requirement mapping |
| QA-09 | Applicable performance requirements are measured when feasible; method, environment, results and limitations are recorded | Execute safe tests; inspect raw results and thresholds |
| QA-10 | Document conforms to actual reference template | Compare native styles, structure and rendered pages |
| QA-11 | drawio-skill was loaded and followed for applicable diagram tasks | Verify actual skill invocation and checks |
| QA-12 | Previous explicit corrections are applied and checked for regression | Review known feedback; run existing validators and affected checks |

## Exit criteria
Correct all fixable failures within scope and recheck. For unresolved failures or unverified checks, identify the affected artifact, reason, and remaining action. Do not describe an artifact as fully verified while applicable checks remain failed or unverified. Keep the checklist result concise; no standalone QA report unless requested.
