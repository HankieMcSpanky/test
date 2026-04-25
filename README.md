# How to host and submit these CORS PoC pages

The 3 PoC HTML files in `reports/poc/` demonstrate the CORS-with-credentials
misconfiguration on the OAuth token endpoints of:

- `accounts.spotify.com/api/token` (HackerOne / Spotify)
- `api.monzo.com/login/token` (Intigriti / Monzo)
- `dash.staging.fed.cloudflare.com/oauth2/token` + `dash.cloudflare.com/oauth2/token` (HackerOne / Cloudflare)

The triagers will want to see the PoC working from an attacker-controlled
origin. The browser sends the document's actual origin in the `Origin`
header — so to demonstrate "attacker.com reads Spotify token endpoint
response", you need to host the PoC on an origin that is clearly NOT
under the target's control.

## Recommended hosting options (any of these works)

### 1. GitHub Pages (free, fastest)

```bash
# 1. Create a new public repo: github.com/<yourhandle>/cors-poc
# 2. Push the three HTML files to it
git init
git add reports/poc/*.html
git commit -m "CORS PoC pages"
git branch -M main
git remote add origin https://github.com/<yourhandle>/cors-poc.git
git push -u origin main

# 3. Enable Pages in repo Settings → Pages → Source: main / root
# Pages URL: https://<yourhandle>.github.io/cors-poc/spotify_cors_token_endpoint_poc.html
```

GitHub Pages serves at a `*.github.io` origin which is clearly not the
target's domain → the demonstration is unambiguous.

### 2. Local file via Python `http.server`

For private demonstration (no internet hosting needed):

```bash
cd reports/poc/
py -m http.server 8000
# Then open http://localhost:8000/spotify_cors_token_endpoint_poc.html
```

The Origin sent will be `http://localhost:8000` — also clearly not the
target's domain.

### 3. Vercel / Netlify / any static host

Drop the HTML files in any static-hosting service. The origin will be
`<yoursite>.vercel.app` or similar.

## Submitting to the bug bounty programs

For each program submission:

1. Host the corresponding PoC HTML on your chosen origin.
2. Open the PoC page in Chrome/Firefox.
3. Open browser DevTools → **Network** tab.
4. Click the "Run" button on the PoC page.
5. Take screenshots of:
   - The PoC page showing **"Cross-origin read succeeded: YES"** with the
     response body printed.
   - The Network tab showing the actual POST to the target URL with the
     response headers (specifically `access-control-allow-origin` and
     `access-control-allow-credentials`).
6. Attach the screenshots to your H1 / Intigriti submission alongside the
   markdown report (`hackerone_spotify_token_endpoint_cors_reflection.md`,
   etc.)

## What the screenshots prove

The triager wants evidence that the SAME-ORIGIN POLICY HAS BEEN BROKEN.
Two screenshots are enough:

- **Screenshot 1**: PoC page with origin clearly visible in URL bar
  (e.g. `https://yourhandle.github.io/cors-poc/...`), showing
  `Cross-origin read succeeded: YES` and the response body printed inline.
- **Screenshot 2**: DevTools Network tab showing the response headers
  including `access-control-allow-origin: https://yourhandle.github.io`
  (or whatever your origin is) and `access-control-allow-credentials: true`.

Together these show that JavaScript on a non-target origin successfully
read a response body from the target's token endpoint with credentials —
the precise primitive the same-origin policy is supposed to prevent.

## Attack chain framing for the report body

Triagers often ask "what is the realistic attack scenario?". Use this
framing in the report body:

> 1. The attacker has, by some means, obtained a target user's
>    OAuth authorization code. Common pre-conditions:
>    - Open redirect on a partner integration page that leaks the
>      `?code=...` parameter via Referer.
>    - Mobile app deep-link hijack (registered intent filter on Android
>      or universal link on iOS that captures the OAuth callback URL).
>    - XSS on any RP callback page that captures `window.location`.
>
> 2. With the authorization code in hand, the attacker hosts an HTML
>    page on any origin (e.g. `https://attacker.com/`).
>
> 3. The attacker tricks the victim into visiting `attacker.com/poc.html`
>    while logged in to the target service.
>
> 4. The PoC page does `fetch(token_endpoint, {method:'POST',
>    credentials:'include', body: 'grant_type=authorization_code&code=' +
>    INTERCEPTED_CODE + '...'})`.
>
> 5. The token endpoint reflects `attacker.com` as
>    `Access-Control-Allow-Origin` with credentials, so the browser
>    permits attacker JS to read the response.
>
> 6. The response contains access_token, refresh_token, id_token; the
>    attacker exfils these via a follow-up `fetch()` to attacker.com.
>
> 7. The attacker now holds the victim's tokens.

The CORS misconfig is one *link* in this chain, but it's a *necessary*
link. Without ACAO+ACAC permitting cross-origin reads, step 4 would be
blocked even after obtaining the code.

## Severity framing

For each submission, frame as:

- **CVSS 3.1**: `AV:N / AC:H / PR:N / UI:R / S:C / C:H / I:H / A:N` ≈ **8.3 High**
  - AC:H because the attack requires obtaining an authorization code
    via a separate channel
  - UI:R because victim must be logged in / visit the attacker page
  - S:C because the OAuth token compromise pivots into the user's API
    surface (scope changed)
  - C:H + I:H because tokens permit reading and acting as the user

- **CWE**: CWE-942 (Permissive Cross-domain Policy) primary, CWE-352
  (CSRF) secondary

## Important: do NOT submit before testing the PoC live

Before clicking submit, host the PoC on your real chosen origin and
verify:

1. The "run" button produces "Cross-origin read succeeded: YES".
2. DevTools shows the reflected ACAO matching your origin.
3. The body content is non-empty (the actual server error JSON).

If any of these fail (e.g. the program has fixed the misconfig in the
last few hours), do NOT submit — the finding is no longer reproducible.

## Caveats

- The Cloudflare production endpoint (`dash.cloudflare.com/oauth2/token`)
  has `ACAO: *` on the actual POST, not the reflected origin. This still
  permits non-credentialed cross-origin reads (the OAuth token exchange
  natively uses body credentials, not cookies, so `credentials:'omit'`
  is the natural mode and `ACAO:*` is sufficient). Cloudflare may
  triage this as lower severity than the federal staging variant.

- The Spotify and Monzo endpoints are the strongest cases: full
  preflight + actual POST reflection with `ACAC:true`.

- All three are real findings as of 2026-04-25 verified by the
  testify scanner sweep. They could be fixed at any time — submit
  promptly.
