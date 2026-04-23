# Test Coverage

## Summary
Total Test Cases: 27
Modules Covered: 8
Execution Time: ~2 minutes
Pass Rate: 100%

## Module wise Coverage

| Module | TC Range | Total | Smoke | Regression | Sanity | Status |
|---|---|---|---|---|---|---|
| Login | TC001 — TC007 | 7 | 1 | 6 | 0 | ✅ Pass |
| Homepage | TC008 — TC009 | 2 | 0 | 1 | 1 | ✅ Pass |
| New Customer | TC010 — TC016 | 5 | 2 | 3 | 0 | ✅ Pass |
| New Account | TC012 — TC020 | 6 | 2 | 4 | 0 | ✅ Pass |
| Edit Customer | TC021 — TC022 | 2 | 1 | 1 | 0 | ✅ Pass |
| Withdrawal | TC023 — TC024 | 2 | 1 | 1 | 0 | ✅ Pass |
| Fund Transfer | TC025 — TC026 | 2 | 1 | 1 | 0 | ✅ Pass |
| Logout | TC027 | 1 | 1 | 0 | 0 | ✅ Pass |
| **Total** | **TC001 — TC027** | **27** | **9** | **17** | **1** | **✅ All Pass** |

## Data Flow

- 👤 **New Customer**
  - TC010 — Creates Male Customer
  - TC011 — Creates Female Customer
  - 💾 Saves **Customer ID** → `customerData.json`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⬇️ Customer ID flows down

- 🏦 **New Account**
  - TC012 — Creates Savings Account
  - TC013 — Creates Current Account
  - 📖 Reads **Customer ID** ← `customerData.json`
  - 💾 Saves **Account Number** → `customerData.json`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⬇️ Splits into two paths

- ✏️ **Edit Customer** ← receives Customer ID
  - TC021 — Updates City and State
  - TC022 — Validates blank and invalid Customer ID

- 💸 **Withdrawal** ← receives Account Number
  - TC023 — Processes debit transaction
  - TC024 — Validates blank and invalid inputs

- 💱 **Fund Transfer** ← receives two Account Numbers
  - TC025 — Processes fund transfer between accounts
  - TC026 — Validates blank and invalid inputs

- 🚪 **Logout** ← no data dependency
  - TC027 — Ends session and validates login page

## Live Flow Diagram
https://rajveer-saxena-qa.github.io/playwright-bfsi-automation/test-flow-diagram.html