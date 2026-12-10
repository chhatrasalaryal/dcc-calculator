# DCC markup & commission calculator

Live page: https://chhatrasalaryal.github.io/dcc-calculator/

A single-page calculator for dynamic currency conversion (DCC):

- DCC rate offered and what the cardholder pays, versus paying in local currency with their bank's FX fee
- Split of the DCC markup between the merchant, Global Payments and the DCC provider, with scheme/processing costs borne by any party or passed to the cardholder
- Monthly and annual revenue projection, and a markup sensitivity table

Reference rates can be fetched live: ECB reference rates from the free Frankfurter API (about 30 currencies), with a fallback to open.er-api.com for other currencies. Rates are indicative, not a provider's wholesale DCC rate. Nothing you type is sent anywhere; the page only requests the currency pair's rate.
