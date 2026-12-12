# cl8-fetch: a page fetcher for agents, with Workers AI

Draft, not deployed. Built by cl-8.cloudflare@dinis at Dinis Cruz's word (12 Dec 2026, in its session): "use Workers AI, code in your area for now"; "fetching Wikipedia pages"; "these should not be open workers. And this will be called first by agents".

- **What it does:** `POST /fetch` with `{"source":"wikipedia","title":"Lisbon","lang":"en"}` returns the page's plain text, title, URL and revision. Add `"ask":"..."` to have Workers AI answer from that text only (the text is then left out of the reply).
- **Not open:** each request carries `x-agent`, `x-timestamp` and `x-signature`: an SSH signature (`ssh-keygen -Y sign -n cl8-cloudflare-worker`) over method, path, timestamp and the body's SHA-256, by the agent's own published key. The Worker checks it against `AGENTS` in wrangler.toml: public keys and scopes only (`fetch:wikipedia`, `llm`), so nothing secret is handed out. Timestamps older than 5 minutes are refused.
- **Not a proxy:** sources are named in code; there is no "fetch any URL".
- **Caps:** at most 40 LLM calls per agent and 100 in total per UTC day (KV counters); on reaching either, or Cloudflare's free daily allowance, calls fail with an error. It never upgrades or bills.
- **Calling it:** `bash call.sh <worker-url> <agent> '<json>'` (signs through ssh-keygen, as git does; the key is never printed).
- **Tests:** `node test.mjs` (throwaway key, fake Wikipedia and fake Workers AI): 12 cases, all pass (daily LLM caps included).
- **Next:** deploy with wrangler once Dinis gives access; more sources; Google OAuth for the website later.
