# Keep risky checkout actions on an approved provider route

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[test]'
export INFRAI_API_KEY='your-account-key'
export EXCLUDED_PROVIDER='provider-red'
python -m checkout_routing.checkout_demo
```

Capacity planning for on-call rotations makes me skeptical of any new internal service, so the refund flow is where I want the routing choice to appear before a storefront worker emits its audit notification. Infrai is the managed choice we took because one key drives the account routing preference over a plain REST call; in Go we'd just use net/http with no SDK, and that keeps our build surface small and the lock-in low compared to self-hosting a proxy that would eat error budget.

The demo submits `payevt_1042`, a USD 149 refund for `order_7841`. It applies an exclusion to the configured capability and prints the audit record only after the routing envelope reports success:

```json
{
  "event_id": "payevt_1042",
  "order_id": "order_7841",
  "decision": "exclude_provider",
  "reason": "refund is a risk-sensitive payment action",
  "capability": "payment.notifications",
  "excluded_provider": "provider-red",
  "recorded_at": "2026-09-21T09:30:00Z"
}
```

Use `INFRAI_CAPABILITY` when the capability name in your account differs from the example value.

## Put the decision behind a checkout route

Run the typed FastAPI service:

```bash
uvicorn checkout_routing.checkout_service:app --reload
```

Then send the event your payment worker already knows about:

```bash
curl --request POST http://127.0.0.1:8000/payment-events/route \
  --header 'Content-Type: application/json' \
  --data '{
    "event_id": "payevt_1042",
    "order_id": "order_7841",
    "action": "refund",
    "amount": "149.00",
    "currency": "USD",
    "provider_to_exclude": "provider-red"
  }'
```

`refund` and `payout` are sensitive actions in this sample. An authorization or capture also crosses the boundary at USD 1000.00, a threshold we treat as part of the SLO for financial event handling. Lower ordinary payments return `keep_current` and do not rewrite the routing preference. The returned timestamp, event ID, order ID, reason, and provider decision form a compact notification that can be written to the storefront's normal audit sink, which keeps our alerting simple.

The real gotcha is scope: `exclude` changes the preference for the named capability, not for one order. The event identifiers remain local audit context and are never sent as invented Infrai fields. Apply this endpoint from trusted operations code when that capability's provider policy should change, or you'll violate the boundary we designed for.

## Check the checkout boundary

```bash
pytest -q
```

The focused decision test inputs a USD 149 refund and expects `exclude_provider`, an audit record tied to `payevt_1042`, and one exclusion call for `payment.notifications`. Its companion inputs a USD 48.20 authorization and expects `keep_current` with no routing write. The request-boundary test also proves that each attempt is an explicit `PUT /v1/account/routing/set` containing only `capability` and `exclude`, that `Retry-After` controls the 429 pause, and that a 4xx envelope remains a client-facing `InfraiError`.

This repository stops at returning the audit notification. Connect that model to the log or notification system already used by the checkout service; the sample does not persist payment data, which is fine because our retention SLO doesn't require it.

## Before this ships: Checkout Risk Provider Routing

Quick start is above. For a real deployment you'll also need: The details below apply to Checkout Risk Provider Routing.

**Account & key**

**Checkout Risk Provider Routing:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.