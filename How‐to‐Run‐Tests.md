# How to Run Tests

## Prerequisites
Node.js v18 or higher
Playwright installed

## Setup
1. Clone the repository
   git clone https://github.com/rajveer-saxena-qa/ai-qa-portfolio.git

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
Smoke — Critical happy path — run after every deployment
Regression — Full positive negative edge coverage — run before release
Sanity — Quick stability check — run after environment changes

## Known Limitations
Tests run against Guru99 demo site which is a free shared server.
Occasional intermittent failures may occur due to server load.
Re-running the suite usually resolves them.
Deposit and Balance Enquiry modules return HTTP 500 intermittently — excluded from suite.