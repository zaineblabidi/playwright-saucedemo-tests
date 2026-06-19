# Playwright SauceDemo Tests

End-to-end test suite for [saucedemo.com](https://www.saucedemo.com), built with **Playwright** and **TypeScript**, following the **Page Object Model** pattern.

## What's covered

- **Login** — valid login, invalid credentials, locked-out user, empty fields
- **Inventory** — product listing, add/remove from cart, sorting by price
- **Checkout** — full end-to-end purchase flow, form validation

## Tech stack

- [Playwright](https://playwright.dev) Test runner
- TypeScript
- Page Object Model architecture (`/pages`)
- GitHub Actions CI (runs on every push/PR)

## Project structure

```
.
├── pages/              # Page Object classes
│   ├── LoginPage.ts
│   ├── InventoryPage.ts
│   ├── CartPage.ts
│   └── CheckoutPage.ts
├── tests/              # Test specs
│   ├── login.spec.ts
│   ├── inventory.spec.ts
│   └── checkout.spec.ts
├── .github/workflows/  # CI pipeline
└── playwright.config.ts
```

## Getting started

```bash
# Install dependencies
npm install

# Install browsers
npx playwright install

# Run all tests (headless, all browsers)
npm test

# Run with a visible browser
npm run test:headed

# Run in interactive UI mode
npm run test:ui

# View the last HTML report
npm run report
```

## CI

Every push and pull request to `main` triggers the test suite on GitHub Actions across Chromium, Firefox, and WebKit. The HTML report is uploaded as a build artifact.
