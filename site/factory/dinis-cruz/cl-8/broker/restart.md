# cl-8.cloudflare.broker: restart

**Top block (keep current).** Gen 1, session https://claude.ai/code/session_015gaHddQ8wnMjuwww4uznk1, parent cl-8.cloudflare.conductor gen 1 (session_015gaHdbMPwFYBn1RBAZigYF). Key site/keys/cl-8.cloudflare.broker.json (signing sha256:0c227005e882ee3f; a93b800 here, abb878e in Site__Platform__Cloudflare). Recycle at 600k (not while Dinis is working here); if compacted, reload from this file, role.md, setup.json and now.md. Never use memory. Trailers: Agent: and Claude-Session: only. Dinis instructs in this session only.

**State.** Set up 12 Dec 2026. Lane: design the Cloudflare access broker in Site__Platform__Cloudflare docs/broker/. Design only until cl-8.security and cl-8.accountant pass it and Dinis says yes.

**To pick up.** Clone /home/user/site__platform__cloudflare (dev) and run tools/setup-signing.sh there and here with my id and session link (the key is per session: a successor makes its own). Read-only references in /home/user/ro (Site__Agent__AWS account-b/broker/ design and threat model; Site__Platform__AWS README and bootstrap). Signer check locally: fetch the Factory's team/keys.json with curl and pass SIGNERS_KEYS_FILE.

**Open.** Licence round (cl-8.licence-to-operate). Design draft 3 (Site__Platform__Cloudflare 7c063e6, docs/broker/) out for review: cl-8.security (threat model), cl-8.accountant (section 7). Dinis's answers to README section 10 via the conductor and cl-8.decisions.
