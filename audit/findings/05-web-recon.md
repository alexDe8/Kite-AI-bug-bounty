# Finding 05 — Web reconnaissance on `gokite.ai` (deferred)

## Status: NOT DONE

The audit environment blocks outbound traffic to `gokite.ai` and
`docs.gokite.ai` (`HTTP 403 host_not_allowed`). The web property side of the
in-scope assets (per README "All production properties under .gokite.ai")
could not be enumerated from inside this sandbox.

Even passive reconnaissance — fetching headers, JS bundle, robots.txt,
sitemap, identifying tech stack — requires reachability that this environment
does not have.

## What to do externally

Run the following from a machine with internet access. None of these involve
fuzzing, scanning, or excessive traffic, all of which the program prohibits.

```bash
# Surface enumeration
curl -sI https://gokite.ai
curl -s https://gokite.ai/robots.txt
curl -s https://gokite.ai/sitemap.xml
curl -s https://gokite.ai/.well-known/security.txt
curl -s https://gokite.ai/_next/static/...   # extract bundle URLs from HTML
nslookup gokite.ai
dig +short MX gokite.ai
dig +short TXT gokite.ai
```

Look for:

- **Subdomains visible in DNS / certificate transparency** (`crt.sh?q=gokite.ai`).
  Anything reachable but not in the docs (e.g. `staging.gokite.ai`) is **out
  of scope** per the program rules; skip.
- **JS bundles referencing internal endpoints, API keys, or RPC URLs**.
  Production frontends often leak alchemy/infura keys, sentry DSNs,
  Segment write keys, etc. Leaked keys with rate-limited or read-only scope
  are typically Info-only; leaked keys with write/admin scope can be
  Critical.
- **Auth / session handling on the dashboard**. JWT in localStorage with no
  rotation, predictable nonce in SIWE, missing CSRF on state-changing
  endpoints, etc. Check `gokite.ai/dashboard` or wherever the wallet
  connect / agent registration UI lives.
- **Postmessage / clickjacking on iframe-embedded widgets**. Any wallet-
  signing flow inside an iframe must check `event.origin`.
- **Account-abstraction RPC endpoints (`bundler.gokite.ai`?)** — if reachable
  publicly, see whether they validate `paymasterAndData` correctly. Out of
  scope without authentication evidence.

## Important program reminders

- "Automated scanning or fuzzing that generates excessive traffic or
  degrades service for real users" is **prohibited**.
- "Denial of service attacks against KiteAI infrastructure" is **prohibited**.
- "Staging, test, and non-production environments at *.gokite.ai* are not in
  scope, unless explicitly added by Kite AI."

Stick to passive recon and lightweight authenticated testing only after
confirming the asset is in scope.
