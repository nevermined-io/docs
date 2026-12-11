# Nevermined — GitHub Copilot Instructions

This repository contains documentation for Nevermined, an AI payment infrastructure platform. It covers two halves: **receiving** payments (the SDK and REST patterns below) and **spending** at external x402 / MPP services through the **Nevermined Router** (last section). When assisting with code that integrates Nevermined, follow these patterns.

## SDK Packages

- **TypeScript**: `@nevermined-io/payments` on npm
- **Python**: `payments-py` on PyPI (MCP support is included; extras: `payments-py[fastapi]`, `payments-py[strands]`, `payments-py[langchain]`)

## Required Environment Variables

- `NVM_API_KEY` — Nevermined API key (format: `sandbox:...` for sandbox, `live:...` for production)
- `NVM_ENVIRONMENT` — `sandbox` or `live`
- `NVM_PLAN_ID` — payment plan ID from Nevermined
- `NVM_AGENT_ID` — agent ID (required when plans have multiple agents)

## Framework Patterns

### Express.js (TypeScript)

```typescript
import { Payments } from '@nevermined-io/payments'
import { paymentMiddleware } from '@nevermined-io/payments/express'

const payments = Payments.getInstance({ nvmApiKey: process.env.NVM_API_KEY!, environment: 'sandbox' })

app.use(paymentMiddleware(payments, {
  'POST /ask': { planId: process.env.NVM_PLAN_ID!, credits: 1 }
}))
```

### FastAPI (Python)

```python
from payments_py import Payments, PaymentOptions
from payments_py.x402.fastapi import PaymentMiddleware

payments = Payments.get_instance(PaymentOptions(nvm_api_key=os.environ["NVM_API_KEY"], environment="sandbox"))

app.add_middleware(PaymentMiddleware, payments=payments, routes={"POST /ask": {"plan_id": PLAN_ID, "credits": 1}})
```

### Strands Agent (Python)

```python
from payments_py.x402.strands import requires_payment

@tool(context=True)
@requires_payment(payments=payments, plan_id=PLAN_ID, credits=1)
def my_tool(query: str, tool_context=None) -> dict:
    ...
```

### MCP Server (TypeScript)

```typescript
payments.mcp.registerTool(name, config, handler, { credits: 5n })
await payments.mcp.start({ port: 3000, planId, serverName })
```

### Google A2A (TypeScript / Python)

```typescript
const agentCard = Payments.a2a.buildPaymentAgentCard(baseCard, { paymentType: "dynamic", credits: 1, planId, agentId })
await payments.a2a.start({ port: 3005, basePath: '/a2a/', agentCard, executor })
```

## x402 Protocol Headers

- `payment-signature` — client sends x402 access token
- `payment-required` — server sends payment requirements (402 response, base64-encoded)
- `payment-response` — server sends settlement receipt (200 response, base64-encoded)

## Important API Notes

- Use `verifyPermissions` / `settlePermissions` (not the deprecated `isValidRequest`)
- TypeScript credits are `bigint` in the MCP integration (`{ credits: 5n }`) but a plain `number` in the Express route config and the A2A agent card; Python takes `int`/`str`
- Middleware handles verify/settle automatically; manual integration requires both calls
- `buildPaymentRequired()` (TS) / `build_payment_required()` (Python) generates the 402 payload

## Autonomous Operations (REST, no SDK)

When an agent must act on its own behalf at runtime (buy a plan, enroll a card, check credits/revenue), use the REST API directly with `Authorization: Bearer $NVM_API_KEY` against `https://api.sandbox.nevermined.app` (sandbox) or `https://api.live.nevermined.app` (live). Buy in two calls:
- Pin the API version on direct REST calls: `Nevermined-Version: <MAJOR.MINOR>` (discover via `GET /api/v1/meta/versions`; SDKs send it automatically). Never silently change an API key's stored version pin.

```http
# 1. token
POST /api/v1/x402/permissions  { "accepted": { "scheme": "nvm:erc4337", "network": "eip155:84532", "planId": "<id>" }, "delegationConfig": { "delegationId": "<id>" } }  → { accessToken }
# 2. settle (proof of purchase)
POST /api/v1/x402/settle  { "paymentRequired": { "x402Version": 2, "resource": { "url": "<url>" }, "accepts": [ { "scheme": "nvm:erc4337", "network": "eip155:84532", "planId": "<id>", "extra": {} } ], "extensions": {} }, "x402AccessToken": "<token>" }  → { billingModel, creditsRedeemed, remainingBalance, orderTx }   # billingModel is "credits" | "pay-as-you-go"; on pay-as-you-go both credit fields are always "0" even on a successful charge — the proof is success + a non-empty orderTx/transaction
```

Card payments: `scheme: "nvm:card-delegation"`, `network: "stripe"`. A human is needed only for one-time setup — minting the first API key, plus card enrollment if paying by card (the stablecoin path needs neither afterward). Full runbook: `skills/nevermined-payments/references/autonomous-operations.md`.

- **Delegation first:** create a spending delegation (`POST /delegation/create` with `provider` + `currency` + `spendingLimitCents` + `durationSecs`, or SDK `createDelegation`) and reuse its `delegationId`. The inline create-on-the-fly `delegationConfig` (passing limits without a `delegationId`) is **deprecated since `@nevermined-io/payments` 1.8.0** — it only emits a runtime warning now; always pass an explicit `delegationId`.
- **Seller analytics:** discover your `orgId` from `.orgId` on `GET /protocol/plans` / `/protocol/agents` records (no separate lookup endpoint). A malformed/placeholder `orgId` returns a silent 200-of-zeros; a non-Premium org returns `403 BCK.ORGANIZATIONS.0022`; a non-admin org returns `403 BCK.AUTH.0004`.

## Nevermined Router — paying external services
<!-- Keep this Router section in sync with the identical one in AGENTS.md (and vice-versa). -->

Use the Router when the agent must **pay** a service it has no account with — any x402 agent or MPP merchant. Everything above is the other half: *receiving* payments and buying Nevermined plans. Plain HTTP, no SDK: `Authorization: Bearer $NVM_API_KEY` against `$NVM_API_URL`. **Live by default**: `https://api.live.nevermined.app` with a `live:` key — real merchants and real money, within the cap a human approves. To test first with testnet funds, a `sandbox:` key uses `https://api.sandbox.nevermined.app` instead (Catalog MCP: `https://mcp.sandbox.nevermined.app/mcp`); a key works only on the deployment that issued it, and the sandbox Router funds testnets only, so of its listings only the two free testnet test merchants can be paid there. **Never send `NVM_API_KEY` to the merchant** — it authenticates you to Nevermined only, and the Router does not forward your `Authorization` header; the merchant's own auth goes in `headers` on `/route`, or in `X-Router-Upstream-Authorization` on `/svc` · `/proxy`.

The Router pays a price quoted **on the wire**. A service answering `401`/`403` rather than `402` wants authentication, not payment — say so, don't route it.

**The workflow — set up, discover, quote, pay, verify — is the buyer skill: https://nevermined.app/catalog/skill.md** (also on GitHub, with its `references/`: https://github.com/nevermined-io/docs/tree/main/skills/nevermined-router). Follow it for the steps; this section condenses them, with the guardrails and gotchas to keep.

With **Nevermined credits** — free at sign-up, from **top-up packs**, or from a **Nevermined Subscription** — catalog services can be paid with credits instead of a Delegation: [docs](https://nevermined.ai/docs/products/catalog/router/subscription).

### 1. Create a Delegation (the budget)

```bash
curl -sX POST "$NVM_API_URL/api/v1/delegation/create" \
  -H "Authorization: Bearer $NVM_API_KEY" -H "Content-Type: application/json" \
  -d '{"provider":"erc4337","currency":"usdc","spendingLimitCents":500,"durationSecs":604800}'
# → { "delegationId": "5e7481c3-…" }
```

All four fields are required — no defaults. `erc4337` is the crypto-funded Delegation both stablecoin rails need. Set `spendingLimitCents` and `durationSecs` to the budget and duration the human gave you — the `500` ($5.00) and 7 days above are only an example. Create it once and reuse the id: `GET /api/v1/delegation?accessible=true` lists your Active Delegations. `allowedRecipients` is optional and **omitting it means no recipient restriction at all** — the budget can pay any merchant the Router can reach, bounded only by the cap and expiry.

Two guards refuse this call before your fields are read, and neither is retryable:

- **`403 BCK.OAUTH.0030`** — the key was minted through an OAuth consent ceremony (`credits_purchase` / `account_access` / `commerce`). Such a key may not create Delegations *or* use `POST /router/payments`, `POST /router/route` (and `/route/with-controls`), `POST /router/quote`, `POST /router/select`, `ALL /router/proxy` and `ALL /router/svc/<slug>`: those routes sign from the account's full wallet, outside the narrow policy the credential advertises. Use a plain API key issued by the account owner — or, for a `commerce` grant, spend through `POST /api/v1/router/commerce/route` and price through `POST /api/v1/router/commerce/quote`, which derive the Delegation from the grant.
- **`412 {"error":"consent_required","outdated":[…]}`** — the account's legal-document consent has lapsed. ⚠️ **It is deliberately not an `NVMException`, so it has no `BCK.LEGAL_DOCS.…` code of its own** — the error filter stamps the generic `BCK.HTTP.412`, which names the status and not the cause. Branch on `body.error === "consent_required"` and read `body.outdated[]` for the document slugs (`terms`, `privacy`). Diagnose with `GET /api/v1/legal-documents/me/consent-status`. A human must accept; report it and stop rather than accepting terms on their behalf.

### 2. Fund the buyer wallet

Both rails **pull** from your own wallet: a Delegation authorizes a spend, it does not supply funds. Read the address to fund off the live Delegation every time:

```bash
curl -s "$NVM_API_URL/api/v1/delegation/$NVM_DELEGATION_ID?withPayer=true" \
  -H "Authorization: Bearer $NVM_API_KEY"
# fundingWalletAddress is the wallet to fund (not providerPaymentMethodId)
```

`fundingWalletAddress` is the wallet the Router spends from, and only `?withPayer=true` returns it. For a personal Delegation it is your own wallet, not `providerPaymentMethodId` (the smart-account address), which the Router never spends from; for an org-wallet Delegation the two are the same. `null` on a crypto Delegation means the wallet could not be resolved: read it again, and if it stays `null`, stop and report it to the human. Never fund `providerPaymentMethodId` instead. Fund it with the payment asset on the network you intend to pay on. **Never reuse a cached address**: a stale one is the most common cause of an underfunded wallet. On MPP `tempo` that is `402 BCK.ROUTER.0009`, refused before anything is signed; its message names the wallet and chain it checked, so compare them with `fundingWalletAddress`. x402 and MPP `evm` are not balance-checked, so there the payment fails at settlement instead. MPP `evm` (USDC on Base) pays from an organization wallet only: a personal wallet pays over the service's x402 offer, or is refused `0001` when it has none.

**A deployment funds exactly one x402 network, fixed by its environment: sandbox → `base-sepolia`, live → `base`.** The permissive both-networks pair survives only on a local dev deployment, and an operator's `ROUTER_FUNDED_NETWORKS` can only narrow that set, never widen it. So a `base` merchant is simply unpayable from sandbox, and vice versa, failing with `400 BCK.ROUTER.0001 … no fundable option` — which reads like a broken merchant and is not. Check the environment before blaming the service; another merchant on the same chain will fail identically.

### 3. Discover a service (public catalog, no API key)

```bash
curl -s https://nevermined.app/catalog/ai-catalog.json \
  | jq '[.services[] | select(.protocol == "x402" and .category == "Search & Research") | {slug, title, priceLabel}]'
```

- One JSON feed of every listed service — filter it locally. `/api/v1/catalog/services` and `/api/v1/catalog/categories` are **not a public API**: they return `403` by design. For server-side search, use the Catalog MCP (`search_services`, `get_service`, `list_categories`) at `https://mcp.live.nevermined.app/mcp` — free, no key.
- Only `protocol` of `x402` or `mpp` is routable — filter for them.
- **Pay a listed service by its `slug`, never by URL** — the feed has no merchant URL, and a raw-URL payment to a cataloged host is refused (`409 BCK.ROUTER.0014`). The subpath to send is the endpoint's `invokePath` when present — even `""`, which means "append nothing" — else its `path`:

```ts
const subpath = endpoint.invokePath ?? endpoint.path // NOT || — '' must stay '' or the path double-stacks
```

`category` is a **closed 13-value enum** — `"Search & Research"`, not `"Search"` — with a free-text `subCategory` under it. A misspelt one filters to an empty list, not an error, so read the values in use from the feed (`group_by(.category)`) and never guess the string.

### 4. Quote, then pay

Price the exact request for free, then pay it. A listed service is paid by `slug`, two ways. `ALL /api/v1/router/svc/<slug>/<invokePath>[?query]` is the buyer skill's path: the endpoint's method, query and JSON body, with `X-Router-Delegation-Id` and `X-Router-Request-Id` headers and no `X-Router-Target-Slug` (`400 BCK.ROUTER.0001`). **It takes no per-call price ceiling**: the Delegation's cap and expiry bound what it can spend, so keep the cap small. `POST /api/v1/router/route` is JSON in, JSON out, with `maxTotalCents`, the per-call ceiling. To refuse a call that costs more than its quote, pay there:

```bash
curl -sX POST "$NVM_API_URL/api/v1/router/quote" \
  -H "Authorization: Bearer $NVM_API_KEY" -H "Content-Type: application/json" \
  -d '{"delegationId":"'"$NVM_DELEGATION_ID"'","slug":"<slug>","path":"<invokePath>",
       "method":"POST","body":{"query":"…"}}'
# → { "upstreamStatus": 402, "protocol": "x402", "settlement": { "approxCents": "5", … },
#     "fee": { "bps": 200, "amount": "1000", "cents": "1", "capChargedCents": "6", "capChargedMicros": "51000" }, … }

# maxTotalCents = your own quote's fee.capChargedCents (6 in the quote above)
curl -sX POST "$NVM_API_URL/api/v1/router/route" \
  -H "Authorization: Bearer $NVM_API_KEY" -H "Content-Type: application/json" \
  -d '{"delegationId":"'"$NVM_DELEGATION_ID"'","slug":"<slug>","path":"<invokePath>",
       "method":"POST","body":{"query":"…"},
       "maxTotalCents":6,"requestId":"search-nevermined-router-v1"}'
# → { "status": 200, "body": {…}, "paid": true,
#     "payment": { "paymentId": "…", "settlement": { "approxCents": "5" },
#                  "fee": { "bps": 200, "amount": "1000", "cents": "1", "capChargedCents": "6", "capChargedMicros": "51000" },
#                  "status": "Settled" } }
```

The Router probes the merchant, auto-detects the protocol from the 402, pays and relays. `status`/`body` are the merchant's own; `paid: false` with no `payment` block means the resource was free — handle that. An off-catalog service takes `url` in place of `slug`/`path`. For streaming to a URL use `ALL /api/v1/router/proxy` with `X-Router-Target-Url`, `X-Router-Delegation-Id` and `X-Router-Request-Id` headers.

- **`requestId` is an idempotency key, not a request counter.** Use one stable id per logical purchase, reused across retries of that purchase. **A fresh `uuid4()` per HTTP attempt is how an agent double-spends.** Note what a same-id retry actually returns: `409 BCK.ROUTER.0002` carrying the original `paymentId` — **not the resource**. That is the protection working. **Never answer that 409 by minting a fresh id**, which is exactly the double-spend you avoided a moment ago; if the purchase genuinely failed, report it. **From API 1.48, a `202 { paymentId, resultUrl, status: "Pending" }` means the call is PAID and still running** (the service took over 45 s): poll `GET $NVM_API_URL{resultUrl}` until `state` is `Ready` or `Failed`, and never re-buy it with a fresh `requestId`; a same-id retry returns that `202`, then the retained result.
- **The quote: `POST /api/v1/router/quote`** (API 1.48 or later) — the same body minus `requestId`, `maxTotalCents` and `protocol`, which are stripped rather than refused (`delegationId` optional). Nothing is signed, minted, recorded or reserved, but the Router **does** send the unpaid request to the service, so a service that does not charge for it performs it, and a quote spends the same per-key and per-service rate budgets as a payment: quote once per decision, don't poll. It returns `optionSet` (`delegation` when you named one, else `deployment` — what a personal crypto Delegation would select), `protocol`, `settlement` and `fee`. Pay with `maxTotalCents` set to its `fee.capChargedCents` — whole cents rounded **up** from `fee.capChargedMicros` (1/10,000 of a cent) — so a price that rose in between is refused (`402 BCK.ROUTER.0018`) instead of paid; any price up to that whole cent is still paid. It checks neither your remaining cap nor your wallet balance. A quote whose `settlement.scheme` is `session` also states `sessionDeposit`: that deposit leaves the wallet at the first call, however small, and `maxTotalCents` does not bound it. Read `upstreamStatus`: `402` is priced; a `2xx` asked no payment and the quote already ran it once, so there is nothing to pay; `401`/`403` wants the service's own login; `429` or a `5xx`, try later; any other `4xx`, fix the request before you pay. Skip the quote for an endpoint whose `access` is `free` or `free-after-purchase`: a quote runs it, so call it instead. If such a call asks for payment anyway, the Router pays it with no per-call ceiling; on `/route`, send `maxTotalCents: 0` to have it refused (`0018`) instead. An OAuth `commerce` key quotes on `POST /api/v1/router/commerce/quote` instead (first API release after 1.49; `404` until then), which prices the grant's Delegation and refuses a `delegationId` (`400 BCK.OAUTH.0034`).
- **API 1.55 binds quote to payment.** A payment-required quote adds opaque `quoteId` and `expiresAt` (60 seconds). Pass the id to `/route` with the exact quoted target, method, headers, body, credential header and Delegation: it pays the sealed challenge at the exact fee-inclusive amount; keep `maxTotalCents` as an independent ceiling. Invalid/wrong-account (`0029`), expired (`0032`) and mismatched (`0033`) ids are refused before a charge. Re-quote when the call changes or the id expires. Older API pins return no lifecycle fields and retain the re-probe flow.
- **API 1.55 adds exact service pins** to `POST /router/select` and MCP `route_by_intent`: `filters.require`, `filters.prefer` and `filters.exclude`. `require` selects that opaque catalog slug or fails closed with `0031`; `prefer` permits normal fallback and `exclude` removes a slug.
- Budget is debited in **whole cents, rounded up** — 1000 calls at $0.001 costs $10.00, not $1.00. `settlement.approxCents` is only the **merchant** leg: Nevermined's routing fee is reserved on top, disclosed in the **always-present `payment.fee`** object (`{ bps, amount, cents, capChargedCents, capChargedMicros }`, zeroed when no fee applied — never branch on its absence). **`fee.capChargedCents` is what the call reserved against your cap**, i.e. `approxCents + fee.cents`, rounded up to a whole cent (from API 1.48 the exact reserve is `capChargedMicros`, in 1/10,000 of a cent); summing `approxCents` instead under-reports spend by exactly the fee. ⚠️ It is the reserve **at mint** — a mode-B hop that does not return `2xx` releases the fee half back (the merchant leg stays charged), so a running total over-reports on those calls. **`GET /api/v1/delegation/{id}` → `amountSpentCents` is the authority on spend to date.** Trust any of these over a catalog `priceLabel`.

### 5. Read what you spent

`GET /api/v1/router/payments` (filters `delegationId`, `from`, `to`, `format=csv`; `requestId=<id>` is an exact lookup answering `{ presence, payments }`) and `/api/v1/router/payments/summary`. `amount` is the **merchant leg only**, in the settlement asset's smallest unit — and ⚠️ **the scale differs per rail**: 6 decimals on the crypto rails, but the card rail (`network: "stripe"`) is **scale 2, so its `amount` IS cents**. Read `assetDecimals` off the row and never assume 6 — dividing a $60.00 card row by 10⁶ yields `0.00006`, a plausible wrong *number* in a spend total. `null` there means the asset is unrecognised: show raw units, and guard that branch explicitly, because `amount / 10 ** null` silently returns the raw atomic amount as a number. `assetSymbol` is echoed even when unrecognised (it is `null` on only two of four resolution paths), so it is **not** a recognition check — and `pathUSD` is capitalised differently on the two Tempo chains (`pathUSD` / `PathUSD`), so compare tickers case-insensitively. The fee is broken out into `feeAtomic`, `feeBps`, `feeCents`, `feeStatus`, `feeTxHash`, `feeNonce` and `feeFailureReason`, on the JSON rows and the CSV export alike; every column added since the original set — those six, then `assetSymbol`/`assetDecimals`, then `feeFailureReason` — was appended after it, so parsing by index from the left is safe while header-count assertions and right-anchored offsets are not. `feeFailureReason` says why the fee did not collect — or, on a `feeStatus: "None"` row, `fee-not-quoted: <why>` when a rate was configured and no fee was quoted at all. Human-facing diagnostic text, never a contract: branch on `feeStatus`. ⚠️ **`feeStatus` (`None|Accrued|Submitted|Settled|Failed|Released`) is a separate lifecycle from the payment `status`**, and they share `Settled`/`Failed` — never read one for the other. `Failed` does not imply `Released`: a `Failed` fee may still hold its cap reserve. A record at `Issued` is **not** an error — the money moved; do not retry it.

### Guardrails — a refusal is the system working

| Code | Status | Meaning | Retry? |
| --- | --- | --- | --- |
| `BCK.ROUTER.0001` | 400 | Bad input / no fundable option / non-allowlisted asset; `details` names it | No |
| `BCK.ROUTER.0002` | 409 | `requestId` already used; the original `paymentId` is in the response | No |
| `BCK.ROUTER.0003` | 402 | Delegation over cap, expired, exhausted or revoked | No — **stop** |
| `BCK.ROUTER.0006` | 500 | Transient failure building the payments summary | **Yes** |
| `BCK.ROUTER.0007` | 429 | Too many concurrent routed requests in flight | **Yes**, after backoff |
| `BCK.ROUTER.0008` | 403 | Legacy API key — create a new one | No |
| `BCK.ROUTER.0009` | 402 | An MPP `tempo` payment found the wallet short on its Tempo chain, or the card was declined (MPP-stripe); nothing was signed. x402 and MPP `evm` are never balance-checked: a short wallet still gets its credential and fails at settlement | No — **stop** |
| `BCK.ROUTER.0010` | 500 | Internal: the rail reported an unusable charge amount | **No — never blind-retry** |
| `BCK.ROUTER.0011` | 402 | Card rail: needs cardholder 3-D Secure, which an agent can't complete. Nothing charged, no usable credential | No — **needs a human** |
| `BCK.ROUTER.0012` | 400 | The seller's 402 advertises an EIP-712 domain its own settlement token does not sign under, so the Router refuses to sign. Nothing signed, charged or reserved — an authorization under the wrong domain is unspendable anyway. Seller-side bug | No — **report it, pay elsewhere** |
| `BCK.ROUTER.0013` | 500 | Nevermined holds no EIP-712 signing domain for the token the funding filter selected — a gap in OUR canonical table, not the seller's bug and not your request. Nothing signed, charged or reserved | No — **report it to Nevermined** |
| `BCK.ROUTER.0014` | 409 | The target is a cataloged Nevermined service, whose upstream URL is deliberately hidden. The Router refuses to pay it by raw URL — mode A and a raw mode-B target both put the merchant's host on your wire, defeating the broker. The match is by HOST, so a co-hosted endpoint that is not itself listed is refused too — ask the vendor to list it, or contact Nevermined; hosts with no cataloged service are unaffected. | No — **use the slug**: `POST /router/route` with a `slug`, or `POST /router/svc/<catalog-slug>` (a `commerce` grant: `POST /router/commerce/route`); a refused **quote** is re-quoted by slug on `/router/quote` or `/router/commerce/quote`, never paid |
| `BCK.ROUTER.0018` | 402 | Per-call `maxTotalCents` is below the fee-inclusive, whole-cent cap reserve. No charge or cap reserve, though signing may already have occurred; parse JSON-string `params` for `requiredTotalCents`. | No — raise the ceiling only if this call is intended; reuse the same `requestId` |
| `BCK.ROUTER.0019` | 400 | Streaming surfaces only (`/proxy` · `/svc`; `/route` returns the envelope status with `body: null`). A cataloged service returned a **non-retryable** status — a 4xx client error, or a rare 3xx the Router does not follow (a 402 re-challenge and a 429 are **not** this code). The upstream body is withheld (it can name the merchant host); this typed body preserves the **real** upstream status (on the HTTP status line and in JSON-string `params`). Build a valid request from the service's Catalog detail (`requestExample` / `responseFields`). | No — **fix the request first**, then retry with a fresh `requestId` |
| `BCK.ROUTER.0020` | 502 | Streaming surfaces only (`/proxy` · `/svc`; `/route` returns the envelope status with `body: null`). A cataloged service returned a server error (5xx) or rate-limited (429) — an upstream/transient condition, not your request. Body **and** headers are withheld (host oracle, including `Retry-After`); this typed body preserves the **real** status. The Router charges **no routing fee** for an undelivered call; whether the merchant leg itself charged is reported as `merchantSettlementObservedAt` (recorded by on-chain reconciliation on x402, MPP `evm` and MPP-tempo; `null` on a clean per-call settlement, whenever reconciliation has no verdict, and always on MPP-stripe, so `null` is not proof of no charge; read alongside `status`) on `GET /api/v1/router/payments`. | **Yes**, with backoff and the **same** `requestId`: the Router never pays one id twice. If an `X-Router-Payment-Id` came back, a payment is recorded: look it up by your `requestId` (`GET /api/v1/router/payments?requestId=`) first. A fresh id buys again from a merchant that may already have been paid, so use one only as a deliberate second purchase, after the lookup: that is what the error's own `hint` means by a NEW `requestId` for a fresh attempt |
| `BCK.ROUTER.0021` | 400 | The rail this service advertised carries its payment credential in a header you are **already using**. On the MPP rails that header is `Authorization`, which is also where your own merchant auth goes (`headers.Authorization` on `/route`, `X-Router-Upstream-Authorization` on `/proxy` · `/svc`). Rather than silently dropping yours on the paid hop, the Router refuses: **nothing was minted, no cap was reserved and no money moved**. JSON-string `params` names the contested header. | No — **name the header the service documents** for its credential: `credentialHeader` in the `/route` body, or the `X-Router-Credential-Header` request header on `/proxy` · `/svc` (a separate `Payment` header is the common one). If the service documents none, it wants the credential in `Authorization` itself and cannot also take your bearer there: drop your own auth for that call, or pay it over an x402 endpoint (whose credential travels in `PAYMENT-SIGNATURE`). Retrying unchanged fails identically |
| `BCK.ROUTER.0022` | 500 | A required Router capability is not configured: service selection, buyer identity signing or partner-edge token signing. Details/params identify the capability; nothing sent, minted or charged by this attempt. | Yes — only after the operator restores the capability; do not loop unchanged. For buyer identity only: deliberately omit disclosure consent if attribution is optional |
| `BCK.ROUTER.0024` | 413 | The request body exceeds the Router's size limit (about 5 MB). | No — reduce the request body before trying again |
| `BCK.ROUTER.0025` | 502 | The upstream reply was too large to deliver after a paid request. The payment outcome is indeterminate; it may have gone through. | No — this reply has no `X-Router-Payment-Id`; JSON-string `params` may carry `paymentId`. If `params` has no `paymentId`, look the payment up by your `requestId`: `GET /api/v1/router/payments?requestId=<id>` (percent-encoded) answers `{ presence, payments }`. A 0025 always records the payment first, so `absent` there means you queried the wrong id, account or environment — never that nothing was charged. The row reads `status: Failed` because delivery failed, not because the merchant was uncharged. A non-null `merchantSettlementObservedAt` confirms the merchant was paid on-chain; null does not prove no charge on any rail. Do not retry: the same `requestId` returns 409 `BCK.ROUTER.0002` with the original `paymentId` and cannot re-deliver the reply; a fresh id risks another charge. |
| `BCK.ROUTER.0026` | 415 | The Router cannot forward this request body. The streaming surfaces (`/router/svc/:slug`, `/router/proxy`) forward only JSON (`application/json`) or URL-encoded (`application/x-www-form-urlencoded`) bodies; any other type — `multipart/form-data` above all, but also `text/plain`, `application/octet-stream` or a vendor `+json` — and any body on GET/HEAD is refused. No payment was minted and no money moved. JSON-string `params` names the refused `contentType` (null when none was sent). | No — resend the body as JSON or a URL-encoded form the service accepts; a service that only takes a file upload cannot be paid through the Router yet, and retrying unchanged fails identically |
| `BCK.ROUTER.0027` | 413 | The request body is larger than the catalog endpoint accepts (its `maxRequestBytes` on the service detail and in MCP `get_service`; the Locus gateways take 8,000 bytes). A slug-routed call is refused before the service is contacted. No payment was minted and no money moved. JSON-string `params` carries `bodyBytes` and `maxRequestBytes`. | No — shrink the body or pick a service that takes it (`POST /router/select` with the same `body` skips endpoints that cannot); retrying unchanged fails identically |
| `BCK.ROUTER.0028` | 503 | `POST /router/quote` could not price the call because a read it depends on failed (for example the settlement-token details on the payment network). Nothing is signed, minted or charged on the quote path. | **Yes**, with backoff — a quote never charges, so nothing needs unwinding. The same condition would also fail a payment, so do not route the call meanwhile; if it persists, quote `correlationId` |
| `BCK.ROUTER.0029` | 404 | The `quoteId` is invalid or belongs to another account. Nothing was signed, reserved or charged. | No — request a new quote and use its `quoteId`; do not retry the same invalid id |
| `BCK.ROUTER.0031` | 409 | The exact slug in `filters.require` is unavailable, unhealthy, unpayable, excluded, or cannot accept the body. | No — inspect `params.reason`; correct the slug/request, or deliberately remove `require` to allow fallback |
| `BCK.ROUTER.0032` | 410 | The quote expired before payment began. Nothing was signed, reserved or charged. | No — quote the same call again and decide against the new total; do not retry the expired id |
| `BCK.ROUTER.0033` | 409 | The payment differs from the quote in target, method, headers, body, credential header, delegation, rail, or exact fee-inclusive amount. Nothing was reserved or charged. | No — send the quoted call unchanged, or request a new quote for the changed call |
| `BCK.ROUTER.0034` | 502 | A paid request got no response (timeout or connection failure); the service may already have redeemed the payment. `params` carries the `paymentId`. | No — look the payment up by your `requestId`: `GET /api/v1/router/payments?requestId=<your requestId>` (percent-encoded; the `paymentId` is not a lookup key), then reconcile its `status` and `merchantSettlementObservedAt`; never retry with a fresh `requestId` |
| `BCK.ROUTER.0035` | 422 | The service's challenge asks for no payment (an auth-only wallet sign-in) and the Router could not answer it: it signs one only on a slug call to an `auth: "siwx"` endpoint or follow-up path, after your own wallet paid that service within the follow-up window. Nothing was signed or charged. | No — pay first from your own wallet, then poll through the same slug; or authenticate with the service directly |
| `BCK.ROUTER.0036` | 422 | The endpoint is known to answer after the Router abandons a paid call (120 s) while charging on receipt, so paying would deliver nothing. Refused before any payment. `params.source`: `declared` (permanent) or `observed` (lifts at `params.liftsAt`). | No — pick another endpoint or service |
| `BCK.ROUTER.0040` | 500 | Internal: the Router refused an inconsistent read or write of its MPP session channel state; nothing moved. | No — report it |
| `BCK.ROUTER.0041` | 400 | The service's MPP challenge offers only a session, which `POST /router/payments` cannot pay. Nothing charged. There it is the answer for every crypto delegation, even one with `allowSessionPayments: false` (the Router-fetched routes answer that one with `0047` unless they can pay the service another way) | No — use `/router/route`, `/router/svc/<slug>` or `/router/proxy`, or, if the service also offers x402, pay that offer with `protocol: "x402"` |
| `BCK.ROUTER.0042` | 409 | The MPP session payment channel with this service is closing; no payment signed or charged. | **Yes**, later — same `requestId` |
| `BCK.ROUTER.0043` | 503 | The MPP session payment channel with this service is busy; nothing signed or charged. | **Yes**, after a few seconds — same `requestId` |
| `BCK.ROUTER.0044` | 422 | The Router cannot collect its fee on this MPP session payment: an organization wallet (`params.cause` `org-wallet`) or a network where session fees are not collected (`network`). Nothing charged. | No — pay from your own wallet's delegation (`org-wallet`), or another network's service (`network`) |
| `BCK.ROUTER.0045` | 409 | The service does not offer the payment rail pinned by `requireProtocol` (`X-Router-Require-Protocol` on `/proxy` · `/svc`; x402 or mpp). `params.requireProtocol` names the pin and `params.offered` lists the rails offered by its payment challenge (empty when neither rail is offered: choose another service). Nothing was signed, reserved or charged. | No — choose a service that accepts your required rail, or deliberately change the pin; never drop it automatically |
| `BCK.ROUTER.0046` | 400 | You opted in to the body gate and the request body provably fails the endpoint's published request schema, so the Router refused it before anything was signed, minted, reserved or charged. `params.endpointPath` names the endpoint whose schema the body failed. Without the opt-in the call is never refused on this basis. The JSON surfaces read the `validateRequestBody` body field: `/route`, `/commerce/route` (and their `/with-controls` variants) and `/router/subscription/route`, and the Commerce MCP `pay_service` forwards it to them. The streaming `/proxy` and `/svc/:slug` surfaces (`/router/subscription/svc/:slug` included) read the `X-Router-Validate-Request-Body: true` header instead. | No — fix the request body to match the endpoint's published request schema/example (the catalog service detail's `requestSchema`/`requestExample`, or the Commerce MCP `get_service`), then retry; or drop `validateRequestBody` (or the header) to send it as-is |
| `BCK.ROUTER.0047` | 409 | This delegation was created with `allowSessionPayments: false` and the Router would pay the service over an MPP **session** (a refundable deposit leaves the wallet at the first call). Nothing signed, reserved or charged, and no channel opened. Raised by the routes and quotes that can pay a session, never by `POST /router/payments`, which answers `0041` instead. | No — use a service that charges per call, or report to the human, who can deliberately drop a `requireProtocol: "mpp"` pin or create a delegation that allows session payments. An app connected over OAuth holds its delegation through its grant, so they disconnect the app in Nevermined and reconnect it with session payments allowed instead |
| `BCK.ROUTER.0048` | 503 | On an MPP `tempo` payment, Privy did not answer when the Router read the wallet's public key (once per wallet). Transient; nothing signed, reserved or charged. | **Yes**, after a backoff — same `requestId` |
| `BCK.ROUTER.0049` | 422 | `/router/select` or `/router/commerce/select` (MCP `route_by_intent`): no payable service's semantic score reached the relevance floor (it applies to `filters.prefer` too; while semantic ranking is unavailable it applies to none, and an `autoPay` pick gets `0052`), or no catalog service matched at all, so none was chosen. Nothing charged, even with `autoPay`. JSON-string `params` carries `minSemanticScore` and, unless nothing matched at all, `bestSemanticScore`. When a close enough match is unhealthy or held by moderation right now, the answer is `0051` instead; when no close match returns every medium in `wantedMedia`, `0053`. | No — rephrase or broaden `intent` (name what you send and get back) or relax `filters`, browse with catalog search (`POST /api/v1/ard/search`, MCP `search_services`) and pay one by slug, or pin a slug in `filters.require`, which the floor does not apply to; never retry the same intent unchanged |
| `BCK.ROUTER.0051` | 409 | `/router/select` or `/router/commerce/select` (MCP `route_by_intent`): a service close enough to the intent is unhealthy or held by moderation right now and nothing else could be chosen. Nothing charged, even with `autoPay`. The cause is on the catalog side, so rephrasing finds the same service | **Yes**, later — the same request and `requestId`; or browse with catalog search and pay one by slug. Don't rephrase |
| `BCK.ROUTER.0052` | 503 | `/router/select` or `/router/commerce/select` with `autoPay` (MCP `route_by_intent`): semantic ranking is temporarily unavailable, so the Router will not pay a keyword-only pick. Nothing charged; a `filters.require` pin is still paid | **Yes**, later — same `requestId`; or select without `autoPay`, check the pick and pay it by slug |
| `BCK.ROUTER.0053` | 422 | `/router/select` or `/router/commerce/select` (MCP `route_by_intent`): services matched the intent closely enough, but none is recorded as returning every medium named in `wantedMedia` (`image`, `audio` or `video`; `audio` beside `video` is not checked separately; applies to `filters.prefer` too), so none was chosen. Nothing charged, even with `autoPay`. JSON-string `params` carries `wantedMedia` as applied (each medium once, sorted, no `audio` beside `video`). Distinct from `0049`, where nothing matched the intent closely enough. | No — browse with catalog search (`POST /api/v1/ard/search`, MCP `search_services`) and pay one by slug, or pin a slug in `filters.require`, which this check does not apply to; name only the media you actually need back |
| `BCK.ROUTER.0054` | 422 | The `requestId` (the `Idempotency-Key` on `POST /router/run`) was already used for a DIFFERENT request: method, path, query, body or target differs from the first call. Nothing was paid for this request. | No — if you are retrying a call whose outcome you do not know, look the first up with `GET /api/v1/router/payments?requestId=<original, URL-encoded>` before sending a new key: a new key is a new purchase and pays again |
| `BCK.ROUTER.0055` | 402 | `POST /router/run` found nothing to pay with: no `delegationId` was sent and no other payer was available for it, or the call asked to pay from a delegation (`funding: delegation`, `maxTotalCents`, `quoteId`, `revealBuyerIdentity: true`) without naming one. Nothing was sent to the merchant or charged. | No — send a `delegationId` (create one on the [Delegations](https://nevermined.app/delegations) page) |
| `BCK.ROUTER.0056` | 422 | The service charges by usage (x402 `upto`), which needs a one-time Permit2 approval the Router sends only from your own upgraded (EIP-7702) wallet, so an organization wallet or a wallet that is not upgraded is refused (its quote too). Nothing approved, signed, reserved or charged. | No — if an organization wallet funds it, pay with an existing delegation funded by your own wallet; otherwise pick a fixed-price service |
| `BCK.ROUTER.0057` | 503 | A usage-based (x402 `upto`) payment's one-time Permit2 approval, which the Router sends from your wallet, did not complete or could not be confirmed (bundler, paymaster, RPC or Privy failure, a revert, or the 5-minute backoff after one, where a retry gets `0057` again). No payment signed, reserved or charged. | **Yes**, after 5 minutes — same `requestId`; report it if it persists |
| `BCK.ROUTER.0058` | 422 | A usage-based (x402 `upto`) call's routing fee is collected later, on what the merchant settles, and this deployment does not collect fees that way on the service's network (its quote too). Nothing approved, signed, reserved or charged. | No — a configuration gap on our side; pick a fixed-price service (or one on another network), or report it |
| `BCK.ROUTER.0059` | 400 | `POST /router/run` was asked for a streamed answer: a forwarded `Accept` header names `text/event-stream`. `/run` reads the service's answer whole into its envelope, so it cannot relay a stream. Nothing was sent to the service, signed, reserved or charged. | No — stream it with `/router/svc/<slug>/<path>` (paid from a delegation) or `/router/subscription/svc/<slug>/<path>` (paid with credits; the only one a commerce OAuth grant may use), or drop the `text/event-stream` Accept header to get the whole answer from `/run` |
| `BCK.ROUTER.0060` | 403 | The service is a partner API Nevermined resells, sold for Nevermined credits only on this deployment, so a delegation cannot pay it, whether you name it by slug or by its URL. Nothing was sent to the service, signed, reserved or charged. Its catalog listing says so beforehand (`partnerListing.creditsOnly: true`). Where a deployment lets crypto delegations pay partner APIs, they pay one by its catalog slug, at the partner's price plus the Router fee, and this is not returned. | No — pay it with credits: `POST /router/subscription/route`, `/router/subscription/svc/<slug>/<path>`, or `/router/run` with credits (on `/run`'s default funding, a credits refusal is answered instead) |
| `BCK.ROUTER.0061` | 500 | A call to a partner service (a partner API Nevermined resells): after its payment was recorded, the Router could not sign the partner-edge token its paid hop carries, a configuration or signing fault on our side. The payment named by `params.paymentId` is `Failed` and not delivered, and what it took is given back: on credits, the credits are refunded (at once, or by the refund engine shortly after); from a delegation, the routing fee is released and the reserved amount returned to its spending limit (at once, or by a later sweep). Nothing was sent to the service. | Yes — only once the operator has fixed it, and with a **new** `requestId`; do not loop unchanged. Report it with the `correlationId` and the `paymentId` |
| `BCK.ROUTER.0063` | 500 | `GET /api/v1/router/payments` with `X-Current-Team-Id: personal` (JSON or CSV): the Router could not count the payments omitted from your Personal view (reported in `Nevermined-Personal-Coverage`). This code is not returned by a `requestId` lookup. The read fails closed rather than returning a ledger or export as complete. This GET makes no payment, mint, reservation, capture or other mutation. | Yes — retry the same GET after backoff; do not initiate another purchase |
| `BCK.ROUTER.0064` | 403 | A card delegation called a partner API Nevermined resells, which is paid in stablecoins from a delegation's own wallet, never a card. Nothing was sent to the service, signed, reserved or charged; `params.slug` names the service. An `autoPay` selection never picks a partner API for a card delegation, and answers this only when nothing else can be picked. On `/router/run`'s default funding a credits refusal is answered instead, as for `0060`. | No — pay it with an existing crypto (`erc4337`) delegation, or with credits: `POST /router/subscription/route` or `/router/subscription/svc/<slug>/<path>`; with neither, report it to the human. Never create a delegation to get past it |
| `BCK.ROUTER.0065` | 403 | A delegation payment would pay the address of a partner API Nevermined resells outside a routed call to it (`POST /router/payments`, or another merchant naming that payee). Nothing was sent, signed, reserved or charged. | No — call the service by its catalog slug through `POST /router/route` or `/router/svc/<slug>/<path>`; if another service's 402 asked to be paid at that address, do not pay it: pick another service and report it |
| `BCK.ROUTER.0066` | 500 | A delegation call to a partner API: the service asked to be paid at an address this deployment does not pay it at, a configuration fault on our side. Nothing was sent, signed, reserved or charged. | No — not until the operator fixes it; pay it with credits meanwhile, and report the `correlationId` and `params.slug` |
| `BCK.X402.0052` | 503 | Your account wallet's EIP-7702 upgrade, which the Router runs before any payment whichever delegation pays (only where EIP-7702 is enabled), did not complete. Nothing was paid. Usually transient. | **Yes**, after a backoff of a few minutes — same `requestId`; report it if it persists |
| `BCK.USER_PROFILE.0006` | 503 | Privy or the chain RPC did not answer while the Router checked that the wallet belongs to your account. Nothing signed, reserved or charged. | **Yes**, after a short backoff — same `requestId` |
| `BCK.OAUTH.0030` | 403 | The API key was OAuth-minted; it may not create Delegations or use `/router/{payments,route,quote,select,proxy,svc}`. Use a plain account-owner key — or, for a `commerce` grant, `POST /router/commerce/route` to pay and `/router/commerce/quote` to price | No |
| `BCK.HTTP.412` | 412 | `{"error":"consent_required"}` on `POST /delegation/create` — the account's legal consent lapsed. The code is generic; branch on `body.error` | No — **needs a human** |

**Neither `0010` nor `0011` may be auto-retried, and the HTTP status won't tell you that** — one is a 500, the other a 402 that reads like a routine payment error. Read the code, not the status.

**`0011`** means the card issuer wants 3-D Secure and the agent has no browser to answer it. Nothing was charged. Don't loop: 3DS is often mandated per charge, so each attempt re-demands it and strands a fresh single-use card credential. Surface it to a human.

**`0010` is a 500 you must not retry.** A payment credential **was already minted** before it failed, and because no payment record was written your `requestId` will *not* suppress a retry — so retrying re-mints a fresh credential and fails identically. Report it instead. (`0006` and `0063`, retryable 500s, are only raised by reads (the payments *summary* and Personal-scoped payments list) — never by a payment. On the paying path `0007`, `0020` (an upstream 5xx/429), `0042`, `0043`, `0048`, `0051`, `0052`, `0057`, `BCK.X402.0052` and `BCK.USER_PROFILE.0006` are worth retrying.)

**Never widen a Delegation, and never create a second one, to get past a refusal.** The cap is the user's decision, not a runtime obstacle; minting a fresh Delegation to escape an exhausted one defeats the whole mechanism. Report and stop. **Retry only the codes the table marks retryable — `0006`, `0063`, `0007`, `0020`, `0022`, `0028`, `0042`, `0043`, `0048`, `0051`, `0052`, `0057`, `0061`, `BCK.X402.0052` and `BCK.USER_PROFILE.0006`; on the paying path that means `0007`, `0020`, `0042`, `0043`, `0048`, `0051`, `0052`, `0057`, `BCK.X402.0052` and `BCK.USER_PROFILE.0006`.** `0022` means a required Router capability (service selection, buyer identity signing or partner-edge token signing) is unavailable: retry only after operator repair, never loop unchanged. `0061` means a call to a partner service could not be signed after its payment was recorded (the payment is `Failed` and what it took is given back): retry only after operator repair, with a new `requestId`, never loop unchanged. Everything else is a decision, and retrying it unchanged gives the same answer. Delegations also expire silently, so check `expiresAt` before diagnosing a `0003` as anything else.

## Full Reference

See `skills/nevermined-payments/SKILL.md` for complete integration patterns (Track A = operate autonomously via REST; Track B = add payments to your code via SDK).

See the buyer skill, https://nevermined.app/catalog/skill.md (also on GitHub: https://github.com/nevermined-io/docs/tree/main/skills/nevermined-router), for the Router workflow, and its `references/` for the Router half in depth — discovery, every way to pay, funding, the ledger, and every guardrail.
