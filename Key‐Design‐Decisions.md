# Key Design Decisions

## 1. Data Driven Testing — forEach Array
Used JavaScript array with forEach loop instead of separate test functions.
Adding new scenario = adding one row to array.
Scenario name in array becomes test name in Playwright report.
Maps directly to TC ID for traceability.

## 2. Promise.all for Alert Popups
Login negative and New Account tests trigger browser alert popups.
Listener must be registered BEFORE click — otherwise popup fires and dismisses instantly.
Promise.all registers listener and clicks simultaneously — reliable popup capture.

## 3. page.evaluate for Date Picker
Guru99 uses custom calendar picker that blocks keyboard input.
page.evaluate runs JavaScript directly in browser — sets value bypassing UI restriction.
dispatchEvent fires change blur and keyup events to trigger Guru99 validation listeners.

## 4. Direct URL Navigation for Transaction Pages
Guru99 ad banners intermittently block menu link clicks.
Solution — validate link is visible using toBeVisible then navigate directly via page.goto.
Separates link validation from navigation reliability.

## 5. Environment Variables for Credentials
Guru99 credentials stored in .env file — never committed to GitHub.
process.env.GURU99_USERNAME and GURU99_PASSWORD used throughout.
When credentials expire — update one file — all 27 tests automatically use new credentials.

## 6. Blur Event for Inline Validation
Edit Customer and Withdrawal forms validate on blur not on submit.
page.focus then locator.blur triggers inline error messages.
More accurate than submit click for fields with real time validation.

## 7. Retry Configuration
Guru99 demo server intermittently returns errors under load.
retries: 1 in playwright.config.js retries failed tests once automatically.
Distinguishes genuine failures from environmental instability.