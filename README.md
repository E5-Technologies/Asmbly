# asmbly

> Expert furniture assembly, picked up and delivered.

Houston-based marketplace connecting customers with vetted furniture assembly professionals.

---

## Tech Stack

| Layer | Tech |
|---|---|
| Frontend | React + Vite |
| Backend | Supabase (Postgres, Auth, Realtime, Storage) |
| Payments | Stripe |
| AI Estimation | Claude claude-sonnet-4-20250514 (Anthropic) |
| Push Notifications | Web Push (VAPID) |
| iOS Native | WKWebView + Google Sign-In SDK |

---

## Quick Start

```bash
npm install
npm run dev
```

Open http://localhost:3000

---

## Environment Variables

Copy `.env.example` to `.env.local` and fill in values.

---

## Supabase

Project: https://supabase.com/dashboard/project/gtupnsnhsljgxuzrlfpz

### Edge Functions (all deployed)
- `create-payment-intent` — Stripe PaymentIntent creation
- `send-push-notification` — Web Push with VAPID
- `estimate-assembly-cost` — AI photo analysis via Claude

### Secrets to set
```bash
supabase secrets set ANTHROPIC_API_KEY=sk-ant-...
supabase secrets set SUPABASE_SERVICE_ROLE_KEY=...
```

---

## iOS

See `ios/GOOGLE_SIGNIN_SETUP.md` for complete setup instructions.

Key files:
- `ios/AppDelegate.swift` — Google Sign-In SDK init
- `ios/GoogleSignInBridge.swift` — WKWebView bridge
- `ios/ViewController.swift` — WKWebView host
- `ios/Info.plist` — URL schemes + permissions
- `ios/Podfile` — CocoaPods dependencies
- `ios/GoogleService-Info.plist` — iOS OAuth credentials

```bash
cd ios && pod install && open asmbly.xcworkspace
```

---

## Deploy

```bash
# Vercel (recommended)
npx vercel --prod

# Or Netlify
npm run build && npx netlify deploy --prod --dir=dist
```

---

## GitHub

https://github.com/E5-Technologies/Asmbly

```bash
git clone https://github.com/E5-Technologies/Asmbly.git
cd Asmbly
npm install
npm run dev
```
