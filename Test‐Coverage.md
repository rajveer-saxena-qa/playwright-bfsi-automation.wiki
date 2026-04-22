# Test Coverage

## Summary
Total Test Cases: 27
Modules Covered: 8
Execution Time: ~2 minutes
Pass Rate: 100%

## Module wise Coverage
Login — TC001 to TC007 — 7 tests — Smoke Regression Edge
Homepage — TC008 to TC009 — 2 tests — Sanity Regression
New Customer — TC010 to TC016 — 5 tests — Smoke Regression
New Account — TC012 to TC020 — 6 tests — Smoke Regression
Edit Customer — TC021 to TC022 — 2 tests — Smoke Regression
Withdrawal — TC023 to TC024 — 2 tests — Smoke Regression
Fund Transfer — TC025 to TC026 — 2 tests — Smoke Regression
Logout — TC027 — 1 test — Smoke

## Data Flow
New Customer creates Customer ID → saved to customerData.json
New Account reads Customer ID → creates account → saves Account Number
Edit Customer reads Customer ID → updates city and state
Withdrawal reads Account Number → processes debit transaction
Fund Transfer reads two Account Numbers → processes transfer

## Live Flow Diagram
https://rajveer-saxena-qa.github.io/ai-qa-portfolio/test-flow-diagram.html