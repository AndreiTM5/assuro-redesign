# Assuro Assurance · Portfolio concept

[Explore in French](https://andreitm5.github.io/assuro-redesign/) · [Explore in English](https://andreitm5.github.io/assuro-redesign/en/)

Independent design study inspired by [Assuro Assurance](https://assuroassurance.com/). The original English navigation uses “Home” for two destinations. This prototype distinguishes Home insurance and lets visitors switch languages without losing their place.

## Walkthrough

Start on Accueil, open Auto, expand collision coverage, then select a quote and switch to English. The matching product stays highlighted. Business and special vehicle pages offer a broker conversation instead. Quote and phone controls open explanations only. No leads, calls, prices or personal data are processed.

## Development

Use Node 24 and npm. Run `npm ci`, then `npm run dev`. Run `BASE_PATH=/assuro-redesign/ npm run build` to generate the Pages build in dist. The Pages workflow publishes main. Update the QR origin in src/pages if moving to a different host.

The bilingual copy and routes live in src/data.js. Three layouts share navigation and styles. Original AI-generated illustrative photography, a concept wordmark and Manrope via Fontsource. All names belong to their respective owners. Confirm brand use, coverage wording, phone routing and provider URLs with the broker before any production use.
