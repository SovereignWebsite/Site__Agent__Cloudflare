# cl-8.cloudflare.geo: restart

**Top block (keep current).** Gen 1, session https://claude.ai/code/session_015gaHdaM2aXxeED3U3wJvJs, parent cl-8.cloudflare.conductor gen 1 (session_015gaHdbMPwFYBn1RBAZigYF). Key site/keys/cl-8.cloudflare.geo.json (signing sha256:f88ce493a93eb543; d57e1bb here, bd42508 in Site__Platform__Cloudflare). Recycle at 600k (not while Dinis is working here); if compacted, reload from this file, role.md, setup.json and now.md. Never use memory. Dinis instructs in this session only.

**Set-up for a successor.** Clone Site__Agent__Cloudflare (home) and Site__Platform__Cloudflare (work, docs/workers/geo/), both with push; in each, bash tools/setup-signing.sh cl-8.cloudflare.geo@dinis <session link> (a new generation publishes its own key file first). Signer check locally: fetch team/keys.json from raw.githubusercontent.com into a file and run SIGNERS_KEYS_FILE=<file> node .github/ci/signers.mjs with GH_TOKEN unset.

**Open.** Design pushed (Site__Platform__Cloudflare e7edcfb). Waiting on: licence round (cl-8.licence-to-operate), design review (cl-8.security), quote (cl-8.accountant), the parent's go and Dinis's yes; Cloudflare's written logging statement (Dinis to ask); hostname option and DNS by cl-8.infra. Then deploy, read back settings, screenshot logs off, run the four live checks.
