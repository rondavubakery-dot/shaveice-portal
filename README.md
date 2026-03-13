# Shave Ice Portal — Platform

White-label parent prepay portal for shave ice vendors, powered by Stripe Connect.

## How It Works

1. Vendor fills out intake form → you customize their portal
2. Vendor connects their Stripe account at `/onboard`
3. Vendor gets their `acct_` ID → you paste it into their portal config
4. Parents order → Stripe splits payment automatically (vendor gets their amount, platform gets $0.50)

## Setup

### 1. Environment Variables (set in Vercel dashboard)

| Variable | Value |
|----------|-------|
| `STRIPE_SECRET_KEY` | Your Stripe secret key (sk_live_...) |
| `APP_URL` | Your Vercel deployment URL |

### 2. Enable Stripe Connect
- Go to [Stripe Dashboard](https://dashboard.stripe.com) → Settings → Connect
- Enable Connect for your account

### 3. Deploy to Vercel
- Push this repo to GitHub
- Import in Vercel
- Add environment variables
- Deploy

## Customizing for a New Vendor

In `public/index.html`, find `EVENT_CONFIG` and update:

```js
const EVENT_CONFIG = {
  businessName: "Vendor Business Name",
  eventName: "School Name Event Date",
  price: 4.50,  // vendor price + your $0.50
  vendorStripeAccountId: "acct_xxxxxxxxxxxxx",
  platformFeeInCents: 50,
  teachers: ['Teacher 1', 'Teacher 2', ...]
};
```

## File Structure

```
shaveice-portal/
├── api/
│   ├── create-checkout.js    # Creates Stripe Connect checkout session
│   ├── onboard-vendor.js     # Onboards new vendors to Stripe Connect
│   └── package.json
├── public/
│   ├── index.html            # Parent-facing order portal
│   └── onboard.html          # Vendor Stripe Connect onboarding page
├── vercel.json
└── README.md
```
