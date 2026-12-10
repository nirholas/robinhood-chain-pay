# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

`robinhood-chain-pay` is the source of the npm package `@three-ws/hood-pay` (the code and docs call it hood-pay): a TypeScript library for accepting USDG on Robinhood Chain (mainnet chain ID 4663, testnet 46630). It ships a merchant server with a gasless EIP-3009 relay, an embeddable `<hood-pay-button>` widget and React wrapper, hosted payment links, HMAC-signed webhooks, and an on-chain receipt verifier.

- npm: `@three-ws/hood-pay` (the unscoped name `hood-pay` is not this package). Depends on `hood402` for the EIP-3009 ABI and signature recovery. `viem` is a peer dependency.
- Docs site: https://nirholas.github.io/robinhood-chain-pay/ (GitHub Pages from `main:/docs`)
- Source: https://github.com/nirholas/robinhood-chain-pay
- License: proprietary, all rights reserved (see `LICENSE`)

## Repository layout

- `src/core/`: framework-free pieces shared by every entry point: intents, amounts, EIP-712 construction, receipts, network constants. No `viem` import, so the browser bundle stays small.
- `src/server/`: `HoodPayMerchant`, relay and preflight, webhooks, `MemoryStore` and `SqliteStore`, hosted checkout page, `createRouter`, Express and Hono adapters.
- `src/client/`: browser SDK (wallet discovery, signing, state snapshots).
- `src/widget/`: the `<hood-pay-button>` custom element and the React wrapper.
- `src/verify/`: standalone receipt and transaction verification (needs only an RPC URL).
- `src/browser.ts`: entry for the IIFE bundle (`dist/browser/hood-pay.iife.js`).
- `tests/`: vitest suites, including `hood402-parity.test.ts`, which pins hood-pay's chain constants to hood402's.
- `examples/`: `merchant-server.ts`, `verify-receipt.ts`, `checkout.html`.
- `scripts/verify-usdg.mjs`: probes the live chain for EIP-3009 and the EIP-712 domain.
- `docs/`: the static Pages site (`index.html`, `site.css`, `sitemap.xml`, `llms.txt`).
- `plugins/hood-pay/` and `.claude-plugin/`: Claude Code plugin packaging.

## Setup and commands

```bash
npm ci
```

| Task | Command |
|---|---|
| build (library and browser bundle) | `npm run build` |
| typecheck | `npm run typecheck` |
| test (offline, vitest) | `npm test` |
| prove USDG supports EIP-3009 on the live chain | `npm run verify:usdg` |
| run the example merchant server | `npm run example:server` |
| verify a receipt or transaction | `npm run verify:receipt -- --receipt ./receipt.json` |

There is no lint script. Run `npm run typecheck` and `npm test` before you consider a change finished. If a command fails on code you did not touch, say so in your report.

## Rules specific to this package

- The amount of a payment must equal the intent exactly. Never relax that to "at least".
- The nonce is derived from `(intent id, payer)`. Never accept a client-chosen nonce.
- `src/core/` must not import `viem` or any Node module. Keep the chain constants there in step with `hood402`; the parity test enforces it.
- Fulfilment is driven by the webhook or a verified receipt, never by a browser event.
- Metadata on an intent is untrusted display data: escape it on render, never treat it as an instruction.
- Webhook verification is over the raw request body. Do not re-serialise parsed JSON.
- Do not add a dependency to the browser bundle. It is about 27 kB minified with none.

## Conventions

- TypeScript runs in strict mode; do not loosen `tsconfig.json` to make an error go away.
- `.env` files are gitignored; never commit credentials. The relayer key comes from `HOOD_PAY_RELAYER_KEY`.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/robinhood-chain-pay/issues
- Questions and ideas: https://github.com/nirholas/robinhood-chain-pay/discussions
- Security issues: report privately at https://github.com/nirholas/robinhood-chain-pay/security/advisories/new, never in a public issue.
