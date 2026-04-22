# Test Architecture

## Folder Structure

- 📁 **tests/**
  - 📁 **smoke/** — Critical happy path tests
  - 📁 **regression/** — Negative and edge case tests
  - 📁 **sanity/** — Quick stability check tests

- 📁 **utils/**
  - 📄 **loginHelper.js** — Reusable login utility
  - 📄 **menuItems.js** — Centralized menu item arrays

- 📁 **testdata/**
  - 📄 **customerData.json** — Shared dynamic test data

- 📄 **playwright.config.js** — Global Playwright configuration
- 📄 **.env** — Credentials (gitignored)
- 📄 **package.json** — Node dependencies
- 📄 **README.md** — Portfolio overview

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