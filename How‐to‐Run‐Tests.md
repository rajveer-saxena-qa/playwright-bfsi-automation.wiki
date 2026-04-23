# How to Run Tests

## Prerequisites
Node.js v18 or higher
Playwright installed

## Setup
1. Clone the repository
   git clone https://github.com/rajveer-saxena-qa/playwright-bfsi-automation.git

2. Install dependencies
   npm install
   npx playwright install

3. Create .env file in root directory
   GURU99_USERNAME=your_username
   GURU99_PASSWORD=your_password

4. Get credentials from demo.guru99.com
   Credentials expire every 20 days — renew at demo.guru99.com

## Run Commands
Run all tests
npx playwright test --project=chromium

Run specific module
npx playwright test tests/smoke --project=chromium

Run specific test file
npx playwright test tests/smoke/tc-login-positive-smoke.spec.js --project=chromium

Run with HTML report
npx playwright test --project=chromium
npx playwright show-report

## Test Types

| Type | Purpose | When to Run | Command |
|---|---|---|---|
| 🟢 Smoke | Validates critical happy path flows only | After every deployment or code change | `npx playwright test tests/smoke` |
| 🔵 Regression | Full positive negative and edge case coverage | Before every release or major change | `npx playwright test tests/regression` |
| 🟡 Sanity | Quick stability check of core navigation | After environment changes or restarts | `npx playwright test tests/sanity` |
| 🔘 All | Complete suite — all 27 test cases | Full regression cycle | `npx playwright test` |

## Known Limitations
Tests run against Guru99 demo site which is a free shared server.
Occasional intermittent failures may occur due to server load.
Re-running the suite usually resolves them.
Deposit and Balance Enquiry modules return HTTP 500 intermittently — excluded from suite.