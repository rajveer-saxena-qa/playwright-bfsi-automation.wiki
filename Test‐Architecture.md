# Test Architecture

## Folder Structure
ai-qa-portfolio/
│
├── tests/
│   ├── smoke/                          # Critical happy path tests
│   │   ├── tc-login-positive-smoke.spec.js
│   │   ├── tc-new-customer-positive-smoke.spec.js
│   │   ├── tc-new-account-positive-smoke.spec.js
│   │   ├── tc-edit-customer-positive-smoke.spec.js
│   │   ├── tc-withdrawal-positive-smoke.spec.js
│   │   ├── tc-fund-transfer-positive-smoke.spec.js
│   │   └── tc-logout-positive-smoke.spec.js
│   │
│   ├── regression/                     # Negative and edge case tests
│   │   ├── tc-login-negative-edge-regression.spec.js
│   │   ├── tc-homepage-regression.spec.js
│   │   ├── tc-new-customer-negative-edge-regression.spec.js
│   │   ├── tc-new-account-negative-edge-regression.spec.js
│   │   ├── tc-edit-customer-negative-regression.spec.js
│   │   ├── tc-withdrawal-negative-regression.spec.js
│   │   └── tc-fund-transfer-negative-regression.spec.js
│   │
│   └── sanity/                         # Quick stability check tests
│       └── tc-homepage-sanity.spec.js
│
├── utils/
│   ├── loginHelper.js                  # Reusable login utility
│   └── menuItems.js                    # Centralized menu item arrays
│
├── testdata/
│   └── customerData.json               # Shared dynamic test data
│
├── playwright.config.js                # Global Playwright configuration
├── .env                                # Credentials — gitignored
├── .gitignore                          # Git ignore rules
├── package.json                        # Node dependencies
└── README.md                           # Portfolio overview

## Key Utilities

### loginHelper.js
Reusable login function with default parameters from environment variables.
Positive tests call login(page) with no arguments.
Negative tests pass custom credentials.
Eliminates 4 repeated login lines across 20+ test files.

### menuItems.js
Two arrays — allMenuItems (14 items) and criticalMenuItems (6 items).
Sanity test uses critical items for quick check.
Regression test uses all items for full coverage.
Single source of truth — one update reflects in all tests.

### customerData.json
Array of up to 5 entries storing Customer ID and Account Number.
New Customer module saves Customer ID after creation.
New Account module reads Customer ID and saves Account Number.
Withdrawal and Fund Transfer modules read Account Number.
Supports end to end data flow without hardcoding.