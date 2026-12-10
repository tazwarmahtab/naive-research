# Naive — paid-tier probe runbook

**Why this exists.** The two remaining contradictions in the teardown cannot be settled without an
authenticated organization:

1. **No trial / 7-day trial.** `usenaive.ai/pricing` FAQ says "No trial". `skill.md` documents a 7-day
   trial with $10 of credit, card required, gated on a `trial_eligible` flag. Both are live artifacts.
2. **Teams "coming soon" / "available now".** `skill.md` says multiagent teams are coming soon;
   `docs/capabilities/team` says coordinators, rosters, delegation and the board are available now.

Neither is answerable from outside, because `GET /v1/harnesses`, `GET /v1/agents` and
`GET /v1/organizations/{id}/roadmap` all require a key. **I could not run this pass myself: it needs
a card and a browser checkout, and only the operator can pay.** Nothing below has been executed.

---

## Step 0 — decide the spend

Standard is **$20** and grants 1,000 credits (= $20 of usage), so an evaluation that consumes <$20 of
usage is effectively free beyond the float. Cancel anytime; the plan runs to end of the paid month,
unused credit rolls over and never expires.

If `skill.md` is right and `trial_eligible` is true, step 2 offers a **7-day / $10-credit** trial
instead — check `trial_eligible` in the response before paying.

---

## Step 1 — install and authenticate

```bash
npm i -g @usenaive-sdk/cli
naive --version

naive auth register --email <you@example.com> --password '<pw>'   # sends a confirmation mail
# click the link, then:
naive login --email <you@example.com> --password '<pw>'
naive whoami
```

Registration returns `confirmation_required: true`. Do not retry in a loop;
`naive auth resend-confirmation --email …` if the mail never arrives.

## Step 2 — read the trial flag *before* paying

```bash
naive plan show          # look at: status, plan, trial_eligible, trial_end
```

- `trial_eligible: true` → `naive plan subscribe` may start a 7-day trial. **Settles contradiction #1.**
- `trial_eligible: false` → the pricing FAQ is right and `skill.md` is stale.

`naive plan subscribe` prints an `action_url`. Open it and pay in the browser — nothing changes until
the provider callback lands, then re-run `naive plan show` / `naive credits show` once.

## Step 3 — probe what the marketing cannot tell you

```bash
# A. Which harnesses are actually runnable for THIS org?
curl -s -H "Authorization: Bearer $NAIVE_API_KEY" https://api.vetta.sh/v1/harnesses | jq '.data[] | {name, runnable}'
#   → is `vetta` (the zero-idle-cost loop) open, or still allow-listed?

# B. What is the model catalogue, and is any price published?
curl -s -H "Authorization: Bearer $NAIVE_API_KEY" https://api.vetta.sh/v1/models | jq '.data | length'
#   → replace the "deliberately unpublished" finding with real model ids, or prove there are none.

# C. Is the fintech layer live or a schema?
curl -s -H "Authorization: Bearer $NAIVE_API_KEY" https://api.vetta.sh/v1/organizations | jq -r '.[0].id'   # ORG
curl -s -X POST -H "Authorization: Bearer $NAIVE_API_KEY" -H 'Content-Type: application/json' \
   -d '{"name":"probe"}' https://api.vetta.sh/v1/organizations/$ORG/identities | jq .
#   → then: GET /v1/identities/$ID/wallet and /cards
#   → 404/402/403 = schema only; 200 = the KYC/card rails are real for a $20 account.

# D. Teams: real or stale doc?
curl -s -H "Authorization: Bearer $NAIVE_API_KEY" https://api.vetta.sh/v1/agents | jq '.data[0] | {multiagent, harness}'
#   → settles contradiction #2. If multiagent accepts a roster on PATCH, docs win and skill.md is stale.

# E. The ledger, to see the real spread on a 5-cent job
curl -s -H "Authorization: Bearer $NAIVE_API_KEY" \
  "https://api.vetta.sh/v1/credits/ledger?limit=5" | jq
curl -s -H "Authorization: Bearer $NAIVE_API_KEY" \
  "https://api.vetta.sh/v1/agents/<ID>/spend?by=component" | jq
#   → this is the number the whole teardown's §03 rests on: what a real finished task costs.
```

## Step 4 — one real job, then stop

Cheapest meaningful test of the §03 thesis: one `media/clipping`-class job or one ~5-minute agent run,
then read the ledger. Expected from their rate card: computer ≈ 3.4 credits/hour, web_search ≈ 0.08,
email 0.04, Mira ≈ 23 credits per 15-second clip.

```bash
naive template media --template clipping   # or skip the clone entirely:
naive install media clipping               # CLI 1.1.0+; no claim, no apply
naive agent list
naive agent spend <agent> --by component
naive credits ledger --limit 20
```

## Step 5 — cancel

```bash
naive plan show
# billing portal:
curl -s -X POST -H "Authorization: Bearer $NAIVE_API_KEY" \
  https://api.vetta.sh/v1/credits/billing_portal | jq -r .url
```

---

## Guardrails for whoever runs this

- **Never put a key in argv.** Pipe it (`read -rs KEY && printf '%s\n' "$KEY" | naive login`) or use
  `NAIVE_API_KEY`; `--api-key` lands in shell history and `~/.npm/_logs`.
- `naive up --dry-run` first, always — their own manual says "a crew is money".
- Do not run `naive up` on the `agency` blueprint unless you want 8 agents with cron schedules.
- Anything that touches `identities/{id}/trading` or `/wallet/pay` is live money. Don't.
- Keep the probe org separate from any real one; the plan is per organization.

## What each result updates

| Result | Teardown section to revise |
|---|---|
| `trial_eligible` true / false | §04 audit row "Is there a free trial?" |
| `vetta` harness `runnable` | §02.3 harness matrix, §06 watch list |
| model catalogue non-empty | §03.2 "deliberately unpublished" note |
| wallet/cards reachable | §02.5 identity claims, §04 "built, live-ness unverified" |
| `multiagent` accepted | §02.7 gap table, §04 contradiction #2 |
| real ledger numbers | §03.1 gross-margin thesis |
