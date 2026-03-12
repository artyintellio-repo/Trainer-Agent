# WHOOP Developer Dashboard Setup (Open Claw Trainer Agent)

Use this checklist to finish your WHOOP app configuration and connect live OAuth data.

## 1) Privacy Policy URL

In the WHOOP dashboard, set **Privacy Policy** to a real, publicly reachable URL (not `example.com`).

Recommended options:
- Your own site, e.g. `https://yourdomain.com/privacy`
- A hosted policy page (Notion/GitHub Pages) with a stable public URL

Minimum contents should include:
- What data you collect from WHOOP
- How you use/store data
- How users can request deletion
- Contact method

## 2) Redirect URL(s)

WHOOP requires a valid redirect URI. For your Mac mini local agent, pick one of these patterns:

### Option A (recommended): public HTTPS callback
Use a domain/subdomain that forwards to your trainer agent callback route.

Example:
- `https://trainer.yourdomain.com/api/whoop/callback`

### Option B: HTTPS tunnel for local testing
Use ngrok / Cloudflare Tunnel and register the tunnel callback URL.

Example:
- `https://abc123.ngrok-free.app/api/whoop/callback`

> If your tunnel URL changes, update both WHOOP dashboard and `.env.whoop`.

## 3) Keep redirect URIs exact

The redirect URI in WHOOP dashboard must **exactly** match the URI sent during OAuth (scheme, host, path, trailing slash).

## 4) Fill `.env.whoop`

Once WHOOP app values are ready, set:

- `WHOOP_CLIENT_ID`
- `WHOOP_CLIENT_SECRET`
- `WHOOP_REDIRECT_URI` (exactly one of your registered redirect URLs)

## 5) Quick validation flow

1. Start your trainer agent
2. Click Connect WHOOP
3. Authorize on WHOOP
4. Verify callback succeeds and tokens are stored
5. Confirm recovery/training views show live WHOOP data

## Suggested first values (copy/paste)

- Privacy Policy: `https://<your-domain>/privacy`
- Redirect #1: `https://<your-domain>/api/whoop/callback`

For local-only testing with tunnel:
- Redirect #1: `https://<your-tunnel-domain>/api/whoop/callback`
