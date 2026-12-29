## Definition of Ready

- [ ] **User story:** Written as 'As a <role>, I want <goal>, so that <benefit>', linked to one of the nine modules and ordered by the Product Owner.
- [ ] **Estimate:** Story points agreed by the team (Planning Poker, Fibonacci). Items above 8 points are split.
- [ ] **Acceptance criteria:** At least one success and one failure scenario in Given / When / Then form. Payment stories cover timeout, retry and duplicate submission.
- [ ] **Dependency check:** Dependencies are listed and available, or a stub or mock is agreed: payment sandbox (from Week 4), scanners (from Week 5).
- [ ] **Data-validation rules:** Field type, format, length, range and required status defined, with error messages. E.g. quantity is a whole number from 1 to available stock; PIN code is 6 digits; amount is positive with 2 decimals; prices are recalculated on the server.
- [ ] **Security and privacy impact:** Personal or payment data touched by the story is identified, with the roles allowed to view or change it.
- [ ] **Stakeholder questions:** Open warehouse and finance questions are answered, or booked into the weekly slot with an owner.

## Definition of Done

- [ ] **Code review:** Pull request approved by at least one engineer other than the author; all review comments resolved; merged to the main branch.
- [ ] **Passing tests:** Unit, integration and regression tests pass in CI; at least 80% line coverage on changed code (team target).
- [ ] **Acceptance verified:** Every acceptance criterion and validation rule is tested by QA, including failure cases; no open critical or high defects.
- [ ] **Payment safety:** Orders are saved locally before the gateway call; each payment carries an idempotency key; a retry never creates a second charge.
- [ ] **Security checks:** Static analysis, dependency and secret scans show no open critical or high findings; inputs validated on the server; HTTPS used; no secrets in code.
- [ ] **No sensitive data in logs:** No card number, CVV, token, password, name, phone, email or address in logs or error messages; identifiers are masked. Card data is never stored by the platform.
- [ ] **Role-based access:** Access is denied by default and enforced on the server for customer, warehouse, support, finance and admin roles; refunds and address changes are audit-logged.
- [ ] **Privacy of test data:** Only synthetic or anonymised data is used outside production; only data that is needed is collected.
- [ ] **Releasable and accepted:** Deployed to staging with a rollback step; documentation updated; Product Owner accepts the story.
