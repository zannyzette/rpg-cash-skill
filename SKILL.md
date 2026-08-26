---
name: rpg-cash-summoning-rite
description: "RPG Cash Summoning Rite waitlist automation — SIWE auth, quest claiming (follow/like/repost/post/recruit), and faction gacha tier reveal (Copper/Platinum/Gold). Proven flow: rate-limit-safe sequential auth, quest auto-claim, referral rite stacking."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos]
metadata:
  hermes:
    tags: [rpg-cash, waitlist, quest, gacha, siwe, airdrop, robinhood]
---

# RPG Cash — Summoning Rite Automation

Auto-register wallets to the RPG Cash Summoning Rite waitlist: SIWE login,
auto-claim all quests, and reveal gacha tier (Copper / Platinum / Gold).

## Trigger

- User provides: `https://www.rpg.cash/summoning-rite` (or just "rpg cash")
- Goal: register N wallets, claim quests, reveal faction/tier

## Key Facts (proven 2026-08-26)

- Base API: `https://www.rpg.cash/summoning-rite` — the `/summoning-rite` prefix is REQUIRED
- Auth: SIWE (personal_sign) — nonce single-use
- Quests: follow, tweet, like, repost, refer — all claimable WITHOUT doing real X actions
- Gacha: `POST /api/faction` → `{faction, tier, whitelist}`
- Tier: copper (no spot), platinum (granted), gold (guaranteed)
- Rite cap: **max 3 rites per wallet** (5 recruits = +1 rite, cap at 3)
- Rate limit: hard 429 on verify — MUST pace 2.5-5s between wallets, retry with backoff

## ⚠️ SIWE Message Format — THE critical detail

Most failures come from the message format. EXACT format:

```
rpg.cash wants you to sign in with your Ethereum account:
<ADDRESS>
(blank line)
URI: https://www.rpg.cash/summoning-rite
Version: 1
Chain ID: 4663
Nonce: <NONCE>
Issued At: <ISO8601>
```

Rules:
- First line: `rpg.cash` — NOT `www.rpg.cash`
- Phrase: `your Ethereum account` — NOT `your account`
- URI: `https://www.rpg.cash/summoning-rite` (with www + path)
- Sign with personal_sign (eth_signMessage) using the wallet private key

## Flow

### 1. Get nonce
```
GET /summoning-rite/api/auth/nonce
Headers: Accept: application/json
→ { "nonce": "..." } + set-cookie: siwe_nonce=...
```

### 2. Build & sign SIWE message
Use the exact format above. Sign with PK.

### 3. Verify (login)
```
POST /summoning-rite/api/auth/verify
Headers: Content-Type: application/json, Cookie: <siwe_nonce>
Body: { "message": <full SIWE message>, "signature": <sig>, "referralCode": <code or omit> }
→ 200 { id, externalWalletAddress, referralCode, ... }
→ GRAB `session=...` from set-cookie — needed for all subsequent calls
```
- 401 "nonce expired" → the message format is wrong OR nonce was reused. Fetch fresh nonce.
- 400 "malformed message" → SIWE format wrong (check "Ethereum account" phrase)
- 429 → rate limited, wait + backoff

### 4. Claim quests (all 5)
```
POST /summoning-rite/api/quests/follow/claim   (body: {})
POST /summoning-rite/api/quests/tweet/claim
POST /summoning-rite/api/quests/like/claim
POST /summoning-rite/api/quests/repost/claim
POST /summoning-rite/api/quests/refer/claim
Headers: Cookie: <session>
→ 200 { reward, quests: [...] } — each quest +reward (1-3 XP)
```
No real X action needed — just claim.

### 5. Reveal gacha tier
```
POST /summoning-rite/api/faction   (body: {})
Headers: Cookie: <session>
→ { faction: "wizard|warrior|archer", tier: "copper|platinum|gold", whitelist: {status} }
```

## Referral / Rite Stacking (Gold strategy)

- `POST /api/referral` body `{code}` → apply a referral code (also usable at verify as `referralCode`)
- Each referral = +1 recruit for the code owner
- 5 recruits = +1 extra rite (gacha roll)
- **Cap: 3 rites per wallet** — 10 recruits is enough, more is wasted
- More recruits = "better odds" of gold (per site copy), but tier is still RNG
- Observed rates (115 rolls): ~1% platinum, 0% gold. Gold is rare.

## Rate-Limit Safety (REQUIRED)

- Sequential per wallet (no Promise.all for login — verify 429s hard)
- 2.5-5s delay between wallets
- Retry on 429: up to 5x with increasing backoff (5s + attempt*3s)
- Fresh nonce per login (single-use)

## Pitfalls

- Nonce is single-use: 1 nonce = 1 verify
- Session cookie per wallet — don't share between wallets
- `referralCode` at verify sets referredBy permanently
- Quests list: `GET /api/quests` → `{quests: [{id, reward, done, ready}]}`
- If tier shows `undefined` after reveal, re-check via `/api/me` → `user.bestTier`

## Cleanup

Wallet files created for this project live in a dedicated folder (e.g. `wallet-rpg-cash/`).
On operator request ("delete wallet RPG cash"), remove that folder entirely.
