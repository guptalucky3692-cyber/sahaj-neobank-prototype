# Sahaj — Vernacular Neo-Bank Prototype

A dependency-free, mobile-friendly browser prototype for vernacular onboarding, simulated KYC, demo account details, explainable alternative-credit scoring, and a local underwriter view.

## Run locally

Open `index.html` in a recent browser, or serve this folder with any static file server. For example, from this folder:

```powershell
py -m http.server 8000
```

Then visit `http://localhost:8000`. No account, package install, build step, or backend is needed. The app supports Hindi and English.

## Demo flow

1. Choose **ग्राहक / Customer** and enter a demo name, 10-digit placeholder number, business type, and six-digit placeholder PIN code. Do not use real identity or banking data.
2. Enter sample sales, expenses, income regularity, bill-payment regularity, and digital sales share; accept the demo notice.
3. Review the simulated account number, placeholder IFSC and UPI ID, score, sample limit, and factor-by-factor explanations. The latest result is restored after a page reload in the same browser.
4. Open **अंडरराइटर / Underwriter** to review applicants in this browser. Clear demo data from that view when finished.

## Scoring and safety boundaries

The transparent demonstration score is a weighted combination of reported cashflow surplus (35%), self-reported income consistency (25%), self-reported utility-payment regularity (20%), and digital-sales share (20%). A sample offer is shown only when the score is at least 45 and the reported monthly surplus is at least ₹3,000. The illustrative amount is capped at ₹50,000 and tied to both surplus and score. The customer sees the exact unmet threshold when no offer is indicated, and the underwriter view shows each factor score with lower-scoring signals called out.

This is **not AI underwriting**, a real bank, a real KYC flow, an account-opening service, or a lending offer. Account identifiers and OTP/KYC are simulated. No actual UPI, utility, voice, identity, or credit-bureau data are fetched. Data is stored in browser `localStorage` on the device and is not encrypted or synchronized; the underwriter view is not an authenticated admin system. Use fictional data only. Do not use the prototype to make real credit decisions.

## Public hosting

The folder is static and can be deployed to any static web host (for example, GitHub Pages, Netlify, or Cloudflare Pages) by publishing this folder as the site root. A public URL requires a hosting account and deployment authorization; this project does not deploy itself.

## Three-minute demo outline

- **0:00–0:35** — Introduce the Hindi-first customer flow and the demo-only privacy notice.
- **0:35–1:15** — Complete the simple profile step and cashflow signals.
- **1:15–2:10** — Show the generated placeholder account details, sample limit, score, and individual explanation factors; switch to English if useful.
- **2:10–2:45** — Open the underwriter view and discuss weak signals and local-only persistence.
- **2:45–3:00** — Reiterate the simulation boundary and how a production version would require regulated partners, secure backend storage, consented verified data, and an authenticated review workflow.
