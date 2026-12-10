# Naive (usenaive.ai) — research

Two artifacts, both point-in-time. Neither is a source of truth about today's product; both say
when they were written and what has drifted since.

| File | What it is |
|---|---|
| `teardown-2026-12-09.md` | Full teardown: product model, engine, pricing/unit economics, GTM, what is real vs marketing, and a surface audit. Ends with a **Drift log** (2026-12-11). |
| `probe-runbook.md` | The paid-tier probe that settles the two contradictions the public surface cannot. **Not executed** — it needs a card and a browser checkout. |
| `evidence/2026-12-11/` | Raw artifacts behind the drift log, so its numbers can be re-checked offline. |

## Rules for editing this folder

1. **Never silently rewrite a dated document.** Add a dated correction or drift entry instead; the
   value of a teardown is partly that it shows what was believed when.
2. **Every load-bearing number gets an artifact.** If a claim needs a network fetch, keep the bytes
   (gzipped) under `evidence/<date>/` and cite the file in the prose.
3. **Say which claims are unverified.** `[E]` means evidenced, `[J]` means inference — keep that
   marking honest when adding.

## Re-verify the drift log

```bash
cd evidence/2026-12-11 && gunzip -c openapi.json.gz > /tmp/o.json
python3 - <<'PY'
import json; M={'get','post','put','patch','delete','head','options','trace'}
d=json.load(open('/tmp/o.json')); p=d['paths']
ops=[(k,o) for v in p.values() for k,o in v.items() if k in M]
print(len(p), len(ops), sum(1 for _,o in ops if o.get('security')==[]))   # 529 657 139
PY
for p in cli blueprints naive; do echo -n "$p "; npm view @usenaive-sdk/$p version; done
```
