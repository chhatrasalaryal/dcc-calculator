# DCC markup & commission calculator

Live page: https://chhatrasalaryal.github.io/dcc-calculator/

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
