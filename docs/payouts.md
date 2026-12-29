# Payouts — historical beneficiary design and current institutional posture

## Principle

Each discovered contributor may have a historically linked payout account. This is design and registration evidence only; no financial beneficiary is reassigned to the ISM designation. No beneficiary is reassigned to ISM.
The Fund never stores raw IBAN/card numbers.

## Paths

### 1. Historical payment beneficiary route (not presented as ISM’s own)

| Field | Value |
|-------|--------|
| GitHub | `@amcmorais` |
| Method | `eni_pagamentos` |
| Historical widget route | `/pagamentos` (historical beneficiary route; not an ISM solicitation) |
| API | `POST /api/payment-intent` with `purpose: "donation"` |
| Behaviour | Unique bank-transfer instruction; IBAN applied server-side, not indexed on the public page |

This describes a historical integration; do not present the historical widget as an ISM payment opportunity; separately verified obligations are unaffected. Existing beneficiary identifiers are retained, not reassigned.

### 2. Other contributors — verified account registration

1. GitHub OAuth login (stable `github_user_id`)
2. Explicitly confirm **public-domain email** (GitHub-registered preferred)
3. Register payout with an external provider
4. Fund stores only: `payout_provider`, `payout_recipient_id` (opaque), `status`

### 3. Other contributors — verified prepaid arrangement

1. Grantor selects an option from the **API-integrated prepaid catalog** (`GET /api/v1/prepaid-providers`)
2. Redirect to the provider purchase page
3. Card / instrument is sent to the contributor’s **GitHub-registered public-domain email**

No card PAN is stored in the Fund database.

## Separation

```
Fund Application  →  payout instruction / redirect  →  Provider  →  EUR/USD
```

## Epoch batch (Phase 3 — subject to actual authorised agreements)

1. Allocation approved against claimed profiles with active payout method
2. Historical `/pagamentos` references are not ISM beneficiary designations; protect any established obligations
3. Registered accounts: provider batch
4. Prepaid: grantor purchase + email delivery
5. Public epoch report lists amounts vs profiles — never private bank data
