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
┌─────────────────────────────────┐
│         New Customer            │
│  TC010 — Creates Male Customer  │
│  TC011 — Creates Female Customer│
│  Saves → Customer ID to JSON    │
└────────────┬────────────────────┘
│ Customer ID
▼
┌─────────────────────────────────┐
│         New Account             │
│  TC012 — Creates Savings Account│
│  TC013 — Creates Current Account│
│  Reads ← Customer ID from JSON  │
│  Saves → Account Number to JSON │
└────────┬────────────────────────┘
│                    │
│ Customer ID        │ Account Number
▼                    ▼
┌────────────────┐   ┌────────────────────────┐
│ Edit Customer  │   │  Withdrawal  TC023      │
│ TC021          │   │  Fund Transfer TC025    │
│ Reads Customer │   │  Reads Account Number   │
│ Updates City   │   │  Processes Transactions │
│ and State      │   └────────────────────────┘
└────────────────┘

## Live Flow Diagram
https://rajveer-saxena-qa.github.io/ai-qa-portfolio/test-flow-diagram.html