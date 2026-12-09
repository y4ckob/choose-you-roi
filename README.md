# Choose You - pricing and ROI proposal generator

A one-page sales tool: prices a client on Foundation plus Stability or Growth, and works out the return on investment from lower staff turnover.

Version 2, 9 December 2026.

## What it does

- **Proposal tab.** Enter the client's staff and salaries by level, current and target turnover, and any add-ons. The page prices both care tiers side by side (Foundation, care tier, add-ons, all-in cost per head, quarterly invoice, year two), highlights the proposed tier, and shows the return from turnover alone: return per rupiah, net saving, payback months and the turnover cut needed to break even.
- **Price list and settings tab.** The agreed price list (7 December 2026, Ian's model), the "to test" Foundation prices, add-on prices, VAT, invoicing terms and the tier allowances the platform applies (sessions, time to a psychologist, video topics, group sessions, training days). Save as defaults in this browser, reset to the agreed prices, or download and load the settings as a JSON file.
- **Optional extra benefits.** Absence and low-performance costs from the Duke-NUS 2025 Indonesian study, with Ian's prevention shares, shown as "what if" on top of the turnover headline.
- **Copy link** stores every input in the link; **Print or save as PDF** gives a clean client-facing version.

## Agreed prices (per employee a month, IDR)

| Staff | Stability | Growth |
|---|---|---|
| 100–199 | 109,000 | 159,000 |
| 200–499 | 99,000 | 149,000 |
| 500–1,999 | 89,000 | 139,000 |
| 2,000+ | 79,000 | 129,000 |

Foundation: IDR 70m year one, IDR 35m renewal (testing 60m / 45m).

It is a single `index.html` with no build step. Nothing is sent anywhere; inputs stay in the browser. To publish, turn on GitHub Pages for the main branch.

Sources: ATD; Manatal; Center for American Progress (replacement costs). Aon Salary Increase and Turnover Study 2025 (Indonesian attrition). Duke-NUS 2025 (absence and low-performance costs).
