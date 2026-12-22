# API Relay Signup Guide (2026): Protocol Fit, Payment Checks and Account Verification

> Updated 2026-12-22: run 5 checks before topping up; choose by protocol compatibility first, while current catalog counts and paid-call bills remain unknown.

This guide is for English-speaking developers evaluating API relays for Claude Code, Codex, CLI tools, or custom scripts. It separates public-page evidence from account registration evidence and from funded-call evidence. The original station observations below are dated 2026-11-02 to 2026-11-03; the structure and verification boundaries were updated on 2026-12-22. A listed endpoint or a successful signup is not proof that a model call, a payment, or a bill behaves as claimed.

## 60-second answer

| If your priority is... | Start with... | Published evidence | Hard boundary |
|---|---|---|---|
| Broad model and protocol coverage | **api.foo** | 86 models shown on screen on 2026-11-02; 42 pricing groups across protocol endpoints on 2026-11-03 | Counts move and endpoint tags overlap; the current catalog and an authenticated call remain unknown |
| A shorter price table | **TeamoRouter** | 30 models with text and video priced separately in the 2026-11-02 snapshot; public base URL in its own pages | OpenAI/Anthropic compatibility is a vendor statement; no paid call was measured |
| Long-context pricing structure | **OneHop** (reference only) | Public page separates input, cache read, cache write, and long-context tiers | Signup did not complete; payment path, protocol support, and account behavior are unknown |

**Selection rule:** choose a relay only after matching the client protocol, the unit on the price card, and the evidence level. Stop before topping up if the page cannot explain whether its price is per 1M tokens, per request, per image, or per second, or whether a multiplier is already included.

## Evidence levels: what was actually verified

| Station | Public catalog or pricing inspected | Account evidence | Funded-call evidence | Current status boundary |
|---|---|---|---|---|
| **api.foo** | 86 models on screen (2026-11-02); 42 pricing groups (2026-11-03); endpoint families shown on model cards | Registration and login completed on our own account | None; no top-up and no paid request | Current model count, stack limits, and foreign-card acceptance remain unknown |
| **TeamoRouter** | 30 models in the 2026-11-02 snapshot; text and video prices are separate; public base URL shown by the vendor | Registration and login completed on our own account | None; no top-up and no paid request | Current count, live latency, and CNY-to-USD conversion remain unknown |
| **OneHop** | Public pricing page in USD with separate cache and long-context fields | Anti-bot challenge did not complete; no account held | None | Protocol support, payment path, and practical signup support are unknown |

The broader research log covered 13 candidates. Three reached authenticated accounts; two completed sign-up end to end. One later public-page access path failed without reversing its earlier account registration. No station in this page was topped up or called.

## Can an English reader register and pay?

| Station | Registration path observed | Payment options observed on the public or account page | What remains unknown |
|---|---|---|---|
| **api.foo** | Email + username + 6-character alphanumeric code; the first code landed in Junk | Alipay, WeChat Pay, Stripe card checkout, and USDT were displayed | Whether a foreign-issued card is accepted; taxes; live exchange rate |
| **TeamoRouter** | English dashboard was the default surface; account registration completed | Stripe checkout entry; balance in USD; top-ups shown as $10 / $20 / $50 / $200 | Live CNY-to-USD rate; Alipay availability; card acceptance outside the displayed path |
| **OneHop** | Public pricing page in USD; signup challenge never completed on our side | Not verified | Account creation, payment methods, and support path are unknown |

The payment table describes what the page displayed, not a completed transaction. A foreign-issued card, tax treatment, or currency conversion can change the real cost after the listed top-up amount.

## Protocol and client fit

| Station | Protocol shape | Client fit | Evidence level and next test |
|---|---|---|---|
| **api.foo** | Model cards show Anthropic-style `/v1/messages`, OpenAI Chat/Responses-style, Gemini-style, and image endpoint families | Claude Code for Anthropic-shaped requests; Codex or custom scripts for OpenAI-shaped requests | Public directory only; send one minimal authenticated request before adopting it |
| **TeamoRouter** | Public endpoint shown by the vendor: [TeamoRouter public API endpoint](https://api.teamorouter.cn/v1); vendor states OpenAI- and Anthropic-compatible access | Same client mapping as above | Vendor statement; confirm the path suffix, authentication header, and one model ID with a live request |
| **OneHop** | Public page exposes cache and long-context pricing fields | Not established | Protocol and client fit are unknown; do not treat as a tested option |

**Endpoint tags are not model counts.** One model can be reachable through more than one request family, so adding Chat, Messages, Gemini, Responses, and image tags double-counts models. Use the catalog's unique model ID when counting, and keep the endpoint evidence separate from the model count.

**A compatibility claim is not a successful request.** The missing proof is simple: create a key, send one minimal request in the actual client, and read the response, usage field, and bill line. That step had not been completed for any station in this guide, so latency, error rate, and exact billing behavior remain unknown.

## Five pricing checks before topping up

| Check | Question to answer from the official page | Evidence to save | Stop condition |
|---|---|---|---|
| 1. Unit | Is the price per 1M tokens, per request, per image, or per second of video? | The exact unit and currency from the page | Unit cannot be identified |
| 2. Multiplier | Does the listed price already include the group multiplier? | Price, group name, and the rule explaining inclusion | Multiplying twice would change the result and the page does not clarify |
| 3. Cache overlap | Are cache-read tokens counted again as input tokens on the same request? | Cache-read, cache-write, and input definitions | Cache accounting is missing for a cache-heavy workload |
| 4. Top-up conversion | How much lands in the account for each payment amount? | Payment amount, credited balance, bonus rule, and timestamp | Ratio changes without a written rule |
| 5. Currency | What exchange rate and fees apply to the currency you will pay? | Named rate, source timestamp, and card-fee assumption | The page implies a conversion but does not show the rate |

## Three traps that make a cheap headline expensive

| Trap | Why it misleads | Required check |
|---|---|---|
| **Balance units are not dollars** | Internal credits can look like currency while representing a different top-up ratio | Compute the ratio between payment and credited balance before comparing stations |
| **Only the input multiplier is advertised** | Code generation is output-heavy; a low input multiplier can still produce a high bill | Recalculate with your input-to-output ratio, including cache and long-context tiers |
| **The same model name can use a different source** | Routing upstreams can change latency, context handling, and behavior even when the ID matches | Send the real workload in a small run and compare response, usage, and billing line |

## What a real billing proof looks like

A billing-proof capture needs four items from the same account and timestamp: (1) a Request ID, (2) the response's usage fields, (3) the matching bill line, and (4) the balance before and after the request. This guide has none of those for a funded call, so it does not claim verified billing. Capture those four items before scaling traffic, and keep the raw evidence outside the public README.

## Decision rule and stop boundaries

| Your constraint | Choose | Why | When to stop |
|---|---|---|---|
| Need model breadth and more than one protocol family | api.foo | The public directory showed multiple endpoint families and 86 models on 2026-11-02 | Current catalog cannot be inspected or a minimal client request fails |
| Need a shorter price table with text/video separation | TeamoRouter | 30 models and separate text/video pricing were visible; the vendor publishes a base URL | Vendor compatibility statement cannot be confirmed with one request or top-up units are unclear |
| Need a reference for long-context pricing structure | OneHop, reference only | The public page separates input, cache read, cache write, and long-context tiers | Signup remains blocked or any payment/protocol field is unknown |
| Need a speed ranking | None | No paid call, latency sample, or provider-side routing evidence was collected | Stop: this guide cannot answer that question |

## Verification questions

**Is this page a speed ranking?** No. It compares what the public or account pages show and labels how far verification went. Latency and real provider selection were not measured.

**Does a completed signup prove the API works?** No. Account creation only proves the registration path. A minimal request and a matching bill line are still required.

**Can an English reader use a Stripe checkout page?** A displayed Stripe entry is not proof that a foreign-issued card is accepted. api.foo and TeamoRouter showed card paths, but this guide did not complete a card payment and marks acceptance unknown.

**Why does TeamoRouter's base URL not decide compatibility by itself?** A base URL only supplies the host. The client must still use the correct path suffix, authentication header, model ID, and request schema.

**Which facts are current as of 2026-12-22?** The evidence-boundary structure and verification wording were updated on 2026-12-22. The station counts and observed registration/payment details remain dated 2026-11-02 to 2026-11-03; current counts, prices, live availability, and latency are unknown until rechecked.

## Same-account reading path

- [Ernesto90998 public account index](https://github.com/Ernesto90998/Ernesto90998) — full same-account repository map.
- [TeamoRouter verification playbook](https://github.com/Ernesto90998/teamorouter-review-en) — billing units, protocol setup, and account checks.
- [CometAPI Claude Code, Codex CLI and Cline gateway setup](https://github.com/Ernesto90998/cometapi-claude-code-codex-gateway-setup-2026) — base URLs, protocol routing, retry rules, and fallback boundaries.
