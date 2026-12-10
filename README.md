# DCC markup & commission calculator

Live page: https://chhatrasalaryal.github.io/dcc-calculator/

Product story (interactive presentation): https://chhatrasalaryal.github.io/dcc-calculator/vision/

A single-page calculator for dynamic currency conversion (DCC):

- DCC rate offered and what the cardholder pays, versus paying in local currency with their bank's FX fee
- Split of the DCC markup between the merchant, Global Payments and the DCC provider, with scheme/processing costs borne by any party or passed to the cardholder
- Monthly and annual revenue projection, and a markup sensitivity table

Reference rates can be fetched live: ECB reference rates from the free Frankfurter API (about 30 currencies), with a fallback to open.er-api.com for other currencies. Rates are indicative, not a provider's wholesale DCC rate. Nothing you type is sent anywhere; the page only requests the currency pair's rate.

## Features (December 2026 rework)

- Responsive layout that fits laptop, projector and phone screens.
- Live reference rates load on open, on every currency or corridor change, and on a swap (ECB rates via Frankfurter, market rates via open.er-api.com as a fallback).
- Seven corridor presets, a currency swap button and editable party names.
- Share link: every input is kept in the page URL, so a copied link reopens the same scenario.
- Copy summary, Print / save PDF, and Reset buttons.
- Revenue-vs-markup chart with the shopper's bank-fee line and the revenue peak.

## DCC product story (`/vision/`)

An interactive, presentable product narrative for DCC. Press **P** (or the Present button) for full screen and use the arrow keys to move between sections.

1. The moment of choice: hero with live reference-rate ticker
2. Why it matters: shopper certainty, business margin, trust
3. Checkout simulator: a payment terminal showing both currency options, the shopper's DCC vs bank-fee outcome and an animated markup split
4. Pricing sweet spot: revenue vs markup curve with the revenue-maximising and trust-adjusted markup
5. Corridors: illustrative corridor cards that load into the simulator
6. Opportunity sizing: annual markup revenue and its split
7. Product vision: rate engine, offer decisioning, transparent checkout, reconciliation agent, insight layer
8. Roadmap and metrics: now / next / later, KPIs and north star
9. Close: compliance guardrails and principle

Works offline with approximate fallback rates if the rate APIs can't be reached. Corridor and revenue figures are illustrative.
