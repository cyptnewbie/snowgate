# ❄️ SnowGate — the agent that says no, and files the receipt

A personal agent living on a **Fly.io Sprite**, built for **Hack-mas 2026**
(Dec 26, 2026 – Jan 1, 2027).

Paste any opportunity — a hackathon, a bounty, a grant, a too-good giveaway.
Three deterministic sub-agents debate it on the Sprite:

- **🔭 Scout** — upside: reward size, reward/hour, is the brief judgeable?
- **🧐 Skeptic** — 6 hard-flag checks: paid entry, KYC/identity gate,
  engagement farming, deposit/stake, prompt-injection/secret grab, dead
  deadline. **A hard flag beats any score.** A $50,000 "prize" that wants an
  entry fee and your seed phrase is a NO-GO, full stop.
- **💰 Treasurer** — radar score 0–100 with every point explained.

Verdict: **GO / CAUTION / NO-GO**, bound to a **SHA-256 approval hash** of the
exact payload. Change one field — reward, deadline, a word — and the approval
is void. The UI proves it live with a Verify button.

Every verdict becomes a **receipt archived to Box through a Sprites connector
gateway** (GitHub issue as fallback). The credential stays in the Fly.io
organization; **the key never enters the Sprite** — the agent only ever learns
a gateway URL, discovered at runtime via `sprite-env connectors find`.
If no connector is configured, the receipt status says so honestly instead of
faking success.

Verdict history and your personal rules (free-only, no-KYC, no-engagement,
minimum GO score) **persist on the Sprite disk** — sleep, wake, memory intact.
There's also an optional ugly-sweater mode. 🧶

No LLM, no model key, no API key in the Sprite: the agent is deterministic
Python stdlib, so it costs nothing to run and has nothing to leak.

## Run locally

```bash
python3 app.py            # http://localhost:8080
python3 tests/test_app.py # screening + hash tests
```

## Run on a Sprite

```bash
# 1. Connect Box (or GitHub) in the Fly.io dashboard → Connectors,
#    and grant your Sprite access in the connector's access policy.
# 2. Copy this repo onto the Sprite, then register it as the HTTP service:
sprite-env services create http --http-port 8080 --restart always -- \
  /usr/bin/python3 /home/sprite/snowgate/app.py
# 3. Make the URL public:
fly sprites config update -s <sprite> --url-auth public
```

The app discovers the connector gateway at runtime
(`sprite-env connectors find box` → `gateway_base_url`), or you can pin it
with `BOX_GATEWAY_URL` / `GITHUB_GATEWAY_URL`. Receipts upload via
`POST <gateway>/2.0/files/content` — no `Authorization` header is ever sent
by the Sprite; the gateway attaches the stored credential.

## How the verdict works

| Signal | Effect |
|---|---|
| Any of 6 hard flags | **NO-GO**, regardless of score |
| Score ≥ 55 (configurable) | **GO** |
| Score 40–54 | **CAUTION** — only if time is idle |
| Score < 40 | **NO-GO** |

Negations are understood: "no KYC, without deposit" does not trip the flags.
Every score point is listed with its reason — no black box.

MIT licensed.
