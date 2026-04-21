# BoostGram — Deploy Guide

## Step 1 — Push to GitHub
1. Create a new repo on github.com (call it "boostgram")
2. Upload all these files to it (drag & drop in GitHub UI)

## Step 2 — Deploy to Vercel
1. Go to vercel.com → New Project
2. Import your GitHub repo
3. Click Deploy (no build settings needed)

## Step 3 — Add Environment Variables in Vercel
Go to your project → Settings → Environment Variables and add:

| Name | Value |
|------|-------|
| STRIPE_SECRET_KEY | sk_live_51SYe4j... (your full secret key) |
| STRIPE_WEBHOOK_SECRET | whsec_... (get this in Step 4) |
| SMM_API_KEY | 22916536969dd079b24b63e9f037030f |
| SMM_API_URL | https://smmpanel.com/api/v2 |

Then go to Deployments → Redeploy.

## Step 4 — Set Up Stripe Webhook
1. Go to Stripe Dashboard → Developers → Webhooks
2. Click "Add endpoint"
3. URL: https://YOUR-VERCEL-URL.vercel.app/api/webhook
4. Select event: payment_intent.succeeded
5. Copy the "Signing secret" (whsec_...) → paste into Vercel env as STRIPE_WEBHOOK_SECRET
6. Redeploy on Vercel

## Step 5 — Get SMM Service IDs
1. Visit: https://YOUR-VERCEL-URL.vercel.app/api/services
2. You'll see all Instagram services with their IDs
3. Update the svc values in public/index.html PACKAGES config
4. Push updated file to GitHub → Vercel auto-redeploys

## Step 6 — You're Live! 🎉
- Customer pays → Stripe confirms → webhook fires → SMM order placed automatically
- Monitor orders in your Stripe dashboard and SMMPanel dashboard

## Important
- Keep credits topped up on SMMPanel or orders will fail
- Monitor your Vercel logs for any errors (Vercel → your project → Functions tab)
