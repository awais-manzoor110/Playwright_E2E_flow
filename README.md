# Playwright E2E flow: Demoblaze

One end-to-end purchase test for the [Demoblaze](https://demoblaze.com/) demo store, written in JavaScript with Playwright and the Page Object Model.

The test signs in, opens a product, adds it to the cart, checks that the cart total matches the total on the order form, places the order and verifies the confirmation message.

## Structure

```
pages/
  login.js          sign in and check the welcome text
  add-to-cart.js    pick a product and add it to the cart
  checkout.js       cart, order form and confirmation
tests/
  demoblaze-e2e-flow.spec.js
playwright.config.js
```

## Setup

You need Node.js and npm.

```sh
git clone https://github.com/awais-manzoor110/Playwright_E2E_flow.git
cd Playwright_E2E_flow
npm ci
npx playwright install
```

Sign up for a free account on Demoblaze, then set its details as environment variables. The test does not sign in without them.

```sh
export DEMOBLAZE_USERNAME="your-username"
export DEMOBLAZE_PASSWORD="your-password"
```

## Run

```sh
npx playwright test --project=chromium
```

The config also has `firefox` and `webkit` projects; leave out `--project` to run all three. Browsers open in headed mode, which is set by `headless: false` in `playwright.config.js`.

Open the HTML report with:

```sh
npx playwright show-report
```
