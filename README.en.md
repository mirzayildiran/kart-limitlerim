<p align="center">
  <img src="public/icons/icon-192.png" width="96" height="96" alt="Kart Limitlerim icon">
</p>

<h1 align="center">Kart Limitlerim</h1>

<p align="center">
  A budget app that shows <b>how much you can actually spend right now</b> from the available limit on your credit cards and overdraft account (KMH).
</p>

<p align="center">
  <a href="https://github.com/mirzayildiran/kart-limitlerim/actions/workflows/ci.yml"><img src="https://github.com/mirzayildiran/kart-limitlerim/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/mirzayildiran/kart-limitlerim/actions/workflows/deploy.yml"><img src="https://github.com/mirzayildiran/kart-limitlerim/actions/workflows/deploy.yml/badge.svg" alt="Deploy"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-0D7755" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="https://mirzayildiran.github.io/kart-limitlerim/">Live version</a>
</p>

<p align="center">
  <a href="README.md">Türkçe</a> · <b>English</b>
</p>

<p align="center">
  <img src="store/screenshots/6.5/01-ozet.jpg" width="190" alt="Overview: spending power and cards">
  <img src="store/screenshots/6.5/02-kesime-kadar.jpg" width="190" alt="Spending power until the statement date">
  <img src="store/screenshots/6.5/04-takvim.jpg" width="190" alt="Calendar: statement and due dates">
  <img src="store/screenshots/6.5/06-asistan.jpg" width="190" alt="Budget assistant">
</p>

> The app itself is in Turkish and built for Turkish banks, card rules and interest rates.

---

## Why?

Most budget apps answer "how much do you owe?". Kart Limitlerim looks at it the other way round:

- **Spending power:** the available limit on all cards, the available overdraft limit and cash, in a single number.
- **Looking ahead:** what you will have left until the next statement date after minimum payments and recurring payments.
- **Interest estimate:** how much interest the next statement will show if you pay only the minimum after the statement date (contractual interest, KKDF and BSMV taxes included).
- **Import from a screenshot:** share a screenshot of your banking app and the transactions are read on the phone and added to the list. The image never goes to a server.

## Features

| Status | Feature |
|:-:|---|
| ✅ | Cards, overdraft (KMH), cash and accounts, sorted by available limit |
| ✅ | Statement and due-date calendar, minimum payment tracking |
| ✅ | Expenses, your own categories and installment purchases |
| ✅ | Recurring payments and calendar |
| ✅ | If a due date falls on a weekend or public holiday (religious holidays included), it moves to the next business day |
| ✅ | Interest estimate: interest after the statement date and total accrued interest per card (CBRT maximum rates, KKDF, BSMV) |
| ✅ | Import expenses from a screenshot (on-device OCR) |
| ✅ | Budget assistant: suggestions computed on the device, category targets; optional chat that is turned on only with consent |
| ✅ | Backup and restore (versioned, validated JSON) |
| ✅ | Light and dark theme, large text, reduce motion and increase contrast preferences |
| ✅ | iPhone app: Face ID lock, due-date notifications, automatic local backup, home-screen quick actions |
| ⏳ | App Store release ([to-do list](docs/APP_STORE.md)) |

See the [roadmap](docs/ROADMAP.md) for the detailed plan.

## How it works

- **Spending power:** the sum of the available amounts on cards, overdraft and cash accounts. For a card or overdraft, the available amount is the unused limit. This is the amount shown under "Şu an harcayabileceğin" (what you can spend right now) on the home screen.
- **Until the statement date:** recurring payments due between today and the next statement date are subtracted from the spending power. The rest is what you can spend until that date.
- **Cash after payments:** minimum payments due before the statement date and recurring payments taken from cash are subtracted from cash, bank balances and unused overdraft. If the result is negative, the screen shows how much is missing. Paying a card's minimum does not change spending power; it reduces cash.

## Importing from a screenshot

You pick a screenshot of the transaction list in your banking app. It is read on the phone, inside the browser. The image is never sent anywhere and is not stored.

Recognized banks:

- Ziraat Dinamik
- Ziraat Bankkart
- Akbank
- İş Bankası
- Garanti

Other layouts are tried with a generic reader; check the lines more carefully in that case.

After reading, every line appears on a confirmation screen. Payment and refund lines are not taken as expenses. By default, imported expenses do not reduce the available limit, because the banking app already shows the reduced limit. Leave it off if you have just updated the limit, too. If needed, turn on the **Kullanılabilir limitten de düş** (also subtract from the available limit) switch on the confirmation screen.

In a test with real screenshots, 28 of 29 lines across five banks were read correctly. Still, check every line before saving.

## Privacy

- All data is stored **only on your device** (IndexedDB). No account, no server, no tracking code.
- Your bank password or card number is **never asked for**.
- Screenshots are read on the device and are not kept after reading.
- The budget assistant chat is off. If you turn it on, a summary that you see in full on a confirmation screen and your messages are sent; individual expenses and notes are not sent, and long digit sequences and email addresses in names are masked.

See the [privacy policy](docs/PRIVACY.md) for details.

## Development

Requirement: Node.js 22+

```bash
npm install
npm run dev              # development server
npm run lint             # ESLint (zero warnings allowed) and CSS color check
npm test                 # unit and component tests (Vitest; components in happy-dom)
npm run test:components  # component tests only
npm run build            # production build (dist/)
npm run size             # initial load budget: JS ≤ 40 KB, CSS ≤ 12 KB (gzip)
npm run e2e              # end-to-end tests (Playwright, 390×844, dark and light theme, axe)
npm run check:csp        # CSP violation check on the built app
npm run knip             # dead code and unused exports
```

End-to-end tests use Playwright's Chromium (`npx playwright install chromium`) or the browser given in `CHROME_PATH`.

For the iPhone app (Capacitor): `npm run ios:build`, `npm run ios:open`, and `npm run ios:dev` for live testing. Details in [docs/IOS.md](docs/IOS.md).

Every push to `main` goes through CI (types, lint, knip, unit, component and end-to-end tests, CSP, bundle size) and is published to GitHub Pages; the assistant Worker is deployed by the same workflow.

### Technology

[Preact](https://preactjs.com/) · TypeScript · [Vite](https://vite.dev/) · [vite-plugin-pwa](https://vite-pwa-org.netlify.app/) · IndexedDB ([idb](https://github.com/jakearchibald/idb)) · [Tesseract.js](https://tesseract.projectnaptha.com/) · [@preact/signals](https://github.com/preactjs/signals) · [Capacitor](https://capacitorjs.com/) · Cloudflare Workers · Vitest · Playwright

### Documents (in Turkish)

- [Architecture](docs/ARCHITECTURE.md): folders, data flow, lazy loading, automatic backup, platform layer, interest formula, OCR pipeline
- [Security audit](docs/SECURITY.md)
- [iOS](docs/IOS.md) and [App Store preparation](docs/APP_STORE.md)
- [Design language](DESIGN.md)
- [Roadmap](docs/ROADMAP.md)
- [Changelog](CHANGELOG.md)
- [Privacy policy](docs/PRIVACY.md)

## Disclaimer

Interest and minimum payment calculations are **estimates** based on rules published by the Central Bank of the Republic of Türkiye (TCMB) and the Banking Regulation and Supervision Agency (BDDK). The exact amount is the one on your bank statement. This app does not provide financial advice.

## License

[MIT](LICENSE)
